# Recipe: Path C — a PHC-slaved audio-clock endpoint (i.MX 8M Plus)

This recipe is the builder-facing companion to **M11 / Path C**.
It walks the hardware and Linux integration of a DIY Milan or AES67 endpoint whose audio output clock is *physically slaved to the PTP hardware clock* (PHC), rather than to a free-running DAC crystal.
For the *why* — the Milan-grade timing bar, the L-Acoustics measurements, and the reference-SoC rationale — read [`design.md`](design.md) §"M11 — Path C".
This document does not restate that argument; it tells you how to build the thing.

Path C is **transport-agnostic**.
gPTP (Milan, 802.1AS) and the PTPv2 default profile (AES67/Ravenna) discipline the *same* Linux PHC, and everything downstream of the PHC is identical for either transport — only the `ptp4l` profile and the userspace listener differ (M5 AVTP receiver for Milan, M9/M10 RTP receiver for AES67).
So this one hardware reference serves both.

## Scope

This is a **reference and integration guide, not a product design**.
It deliberately contains **no PCB layout, no schematic, and no bill of materials**.
It names mainline driver and device-tree facts a builder can act on, and it is explicit about where the "audio clock slaved to the PHC" behavior is *not* free from a stock kernel.

- Reference SoC: **NXP i.MX 8M Plus** (the same board you bring up in [`tier2-bringup.md`](tier2-bringup.md)).
- Documented alternative: **TI Sitara AM62x / AM64x** (lower power; see "Alternative SoC" below).
- Not Path C: a plain USB DAC on any Linux host reintroduces a free-running crystal, regardless of transport — that is Path A/B, covered by [`recipe-milan.md`](recipe-milan.md) and [`recipe-aes67.md`](recipe-aes67.md).

## The clock chain — and the one link that isn't free

The whole point of Path C is to make the converter's sample edges derive from the network media clock instead of a local crystal.
On the i.MX 8M Plus that chain is:

```
 gPTP grandmaster (AVB switch / talker)
        │  802.1AS (Milan)   or   PTPv2 default (AES67)
        ▼
  ENET_QOS MAC ── PHC (/dev/ptpN)            [mainline: stmmac + dwmac-imx]
        │  ptp4l disciplines the PHC; phc2sys → CLOCK_TAI
        │
        │   ┌───────────────── media-clock recovery — THE GAP (issue #29) ─────────────────┐
        │   │  capture audio-clock domain against the ENET_QOS 1588 timebase (on-die GPT),  │
        ├──▶│  run a servo, and clk_set_rate() the fractional audio PLL to track it.         │
        │   │  Capture + actuation primitives are mainline; the SERVO that closes the loop   │
        │   │  ships only in NXP's out-of-tree GenAVB/TSN stack (or you write/port it).      │
        │   └──────────────────────────────────────────────────────────────────────────────┘
        ▼
  Audio PLL1 / PLL2 (fractional-N, runtime-tunable)   [mainline clk-imx8mp]
        │  MCLK
        ▼
  SAI (I2S / TDM bus master, emits MCLK/BCLK/FS)       [mainline: fsl_sai]
        │
        ▼
  external jitter-attenuating clock cleaner            ← Si5345 / ZL3073x / AD9545
        │  clean 22.5792 / 24.576 MHz-family MCLK
        ▼
  I2S DAC  (ES9038Q2M / AK4493 / AK4458 …)
        ▼
  analog out
```

Every box except the dashed one is a first-class mainline citizen.
The dashed box — disciplining the audio clock to the PHC — is the integration work M11 exists to document, and it is tracked in issue #29.
Read the next two tables before buying anything.

### What mainline gives you for free

| Link | Mainline status | Driver / binding |
|---|---|---|
| ENET_QOS MAC + IEEE 1588 PHC + TSN (CBS/Qbv) | mainline | `stmmac` + `dwmac-imx`; `compatible = "nxp,imx8mp-dwmac-eqos", "snps,dwmac-5.10a"` |
| `ptp4l` / `phc2sys` disciplining the PHC and `CLOCK_TAI` | mainline | `linuxptp` (see [`ptp-setup.md`](ptp-setup.md)) |
| Fractional-N audio PLLs, **re-tunable at runtime** | mainline | `clk-imx8mp` (`PLL_1443X`); `clk_set_rate()` on `audio_pll1`/`audio_pll2` works |
| SAI as I2S / multi-lane TDM master, emits MCLK | mainline | `fsl_sai`; `compatible = "fsl,imx8mp-sai", "fsl,imx8mq-sai"` |
| USB-host UAC2 (if you fall back to a USB DAC = Path A/B) | mainline | `snd_usb_audio` |

### What is *not* in mainline (the integration budget)

| Link | Status | What you must do |
|---|---|---|
| **PHC → audio-PLL media-clock-recovery servo** | out-of-tree (NXP GenAVB/TSN) | Integrate NXP's GenAVB/TSN stack, or port/write the servo that reads the GPT/1588 capture and steers the audio PLL. **This is the defining Path C link.** |
| PHC → clock-cleaner discipline | no in-tree servo | Mainline can *instantiate and read* the cleaner, but disciplining its DPLL to `/dev/ptp` at runtime is your application's job |
| ES9038Q2M / AK4493 codec control | out-of-tree | No mainline codec driver (see "The DAC" below) |
| AD9545 clock-cleaner driver | out-of-tree (ADI fork) | `clk-ad9545` lives in `analogdevicesinc/linux`, not mainline — budget to carry it |

## Stage 0 — board, kernel, and the right netdev

Bring the board up per [`tier2-bringup.md`](tier2-bringup.md) first; Path C adds nothing to plain receive.
The one thing to get right early: the i.MX 8M Plus is **dual-MAC**, and only the **ENET_QOS** port carries the TSN/1588 PHC.
In mainline `imx8mp.dtsi` the aliases set `ethernet0 = &fec` and `ethernet1 = &eqos`, so on the NXP EVK the legacy **FEC commonly enumerates as `eth0` and ENET_QOS as `eth1`** — point `ptp4l` and AOEther's `--iface` at the ENET_QOS netdev.
Confirm with `ethtool -i <iface>` (driver `dwmac-imx`/`stmmac`, not `fec`) and `ethtool -T <iface>` (the ENET_QOS port reports `SOF_TIMESTAMPING_*_HARDWARE` and a PTP Hardware Clock index).

## Stage 1 — discipline the PHC and CLOCK_TAI

Use [`ptp-setup.md`](ptp-setup.md) verbatim; do not duplicate those configs here.
Summary of what Path C relies on:

- Run `ptp4l` against the ENET_QOS port with the **gPTP (802.1AS)** profile for Milan, or the **PTPv2 default** profile for AES67 — both discipline the same PHC.
- Run `phc2sys -s <eqos> -c CLOCK_TAI` so `CLOCK_TAI` tracks the PHC.
  This is the clock AOEther's talker reads under `--ptp` to stamp the AVTP presentation time (Mode B), so the talker and this endpoint share one time reference.
- Everything below this line is invisible to which PTP profile set the time.

## Stage 2 — SAI and the audio PLLs (device tree)

The on-die audio path is mainline: the SAI is an I2S/TDM bus master clocked from a fractional-N audio PLL.
By BSP convention the two PLLs are split by sample-rate family — `audio_pll1` for the 48 kHz family and `audio_pll2` for the 44.1 kHz family — reached through the AUDIOMIX block (`fsl,imx8mp-audio-blk-ctrl`); either PLL can in fact be set to either family.
Mainline defaults are `IMX8MP_AUDIO_PLL1 = 393216000 Hz` and `IMX8MP_AUDIO_PLL2 = 361267200 Hz`, but treat those numbers as *illustrative — verify against your BSP and your target rates*.

An illustrative SAI fragment (verify every line against your own `imx8mp.dtsi` and BSP):

```dts
/* ILLUSTRATIVE — not copy-paste. Confirm node names, clock IDs, and lanes. */
&sai3 {
    compatible = "fsl,imx8mp-sai", "fsl,imx8mq-sai";
    assigned-clocks       = <&clk IMX8MP_CLK_SAI3>;
    assigned-clock-parents = <&clk IMX8MP_AUDIO_PLL1_OUT>;   /* 48 kHz family */
    fsl,sai-mclk-direction-output;    /* SAI drives MCLK out to the DAC/cleaner */
    status = "okay";
};
```

`fsl,sai-mclk-direction-output` (documented in mainline `fsl,sai.yaml`) is what makes the SAI emit MCLK and act as the I2S master.
For 7.1.6 / 9.1.6 the SAI supports multi-channel TDM and multiple data lanes (`fsl_sai_set_dai_tdm_slot`); a single 8-channel TDM frame or wider/multi-lane configurations cover the standard Atmos arrays.

Because `audio_pll1`/`audio_pll2` are `PLL_1443X` fractional-N and `clk_pll1443x_set_rate()` computes fractional dividers on the fly, the audio clock **can be steered at runtime** with `clk_set_rate()` — which is exactly the actuation handle the media-clock-recovery loop needs (Stage 3).

## Stage 3 — the media-clock-recovery loop (the integration gap, #29)

This is the link that makes it Path C rather than "a nice SBC with an I2S DAC."

On the i.MX 8M Plus the hardware path exists: an on-die GPT timer input-capture channel can be fed by the ENET 1588 event signal, so the audio-clock domain is hardware-captured against the gPTP/1588 timebase, and the driver can then `clk_set_rate()` the fractional audio PLL to track the recovered media clock.
**But mainline Linux does not close this loop.**
It exposes the PHC (`/dev/ptpN`) and the runtime-tunable audio PLL *independently*; the servo that reads the capture and steers the PLL ships only in **NXP's GenAVB/TSN stack**, which is a separate, downloadable package (userspace + out-of-tree/BSP kernel modules), not part of upstream Linux.
NXP's documentation notes the 8M Plus EVK routes the required signals internally so hardware media-clock recovery works without rework (unlike the 8M Mini, which needs board rework), with a software fallback that samples PTP and the audio PLL.

So Path C's defining behavior comes from one of:

- **(a)** integrating NXP's out-of-tree GenAVB/TSN media-clock-recovery loop under AOEther's `la_avdecc` + `ptp4l` model, or
- **(b)** an external DPLL/clock-cleaner (Stage 4) that locks a clean audio clock to a PHC-derived reference, with your own PHC-to-cleaner discipline code.

Either way it is integration you supply — it is not free from the kernel.
This is the open item tracked in **issue #29**; AOEther supplies the software receive path (M5/M9/M10, shipped) and these notes, M11 closes the clock loop.

## Stage 4 — external clock cleaner → DAC MCLK

No applications-processor SoC has an audiophile-grade on-die DCO, so every Linux Path C build puts an **external jitter-attenuating clock cleaner between the PHC-derived reference and the DAC MCLK** to reach ES9038/AK4493-grade phase noise.
The SoC choice decides how much of the chain is integrated and mainline, not whether the cleaner is needed.

| Part | Role | Linux driver status |
|---|---|---|
| Skyworks **Si5345** | 10-output DSPLL jitter attenuator (~0.09 ps rms), synthesizes both 22.5792 and 24.576 MHz families | **mainline** clock provider (`clk-si5341`, covers Si5340/41/42/44/45); register image from ClockBuilder Pro |
| Microchip **ZL3073x** (Azurite) | DPLL / PTP / SyncE, up to 5 DPLL channels | **mainline** (`drivers/dpll/zl3073x`, recent — needs the kernel `DPLL` subsystem) |
| ADI **AD9545** | quad-input dual-DPLL 1588 jitter cleaner | **out-of-tree** — `clk-ad9545` ships only in ADI's `analogdevicesinc/linux` fork; budget to carry it |

Important honesty point: the mainline drivers *instantiate and read* these parts, but **mainline supplies no servo that disciplines the cleaner's DPLL to the ENET_QOS PHC at runtime**.
Input locking is configured statically (ClockBuilder Pro image / DPLL reference config); closing a PHC-to-cleaner loop is application code you write.
A DPLL part (ZL3073x / AD9545) can also *be* the recovery element in topology (b) above — locking a clean MCLK directly to a 1 PPS or recovered reference derived from the PHC — which is the path that avoids depending on the NXP GenAVB loop.

## Stage 5 — the DAC

The AOEther design names ES9038Q2M and AK4493 as example endpoints — but those are, in mainline terms, the *harder* choices:

- **ES9038Q2M (ESS Sabre):** **no mainline ALSA codec driver** exists (ESS publishes no open register docs; community drivers target the downstream Raspberry Pi kernel and are not portable to an i.MX mainline kernel as-is).
  Build it with `simple-audio-card` / `audio-graph-card` against a dummy codec (`spdif-dit` / `snd-soc-dummy`) and control volume/filters out-of-band over I2C — or carry an out-of-tree codec driver.
- **AK4493 (AKM):** also **not** matched by the mainline `ak4458` driver (its `of_device_id` table only lists `ak4458`/`ak4497`).

If you want a **stock-kernel** Path C build, prefer a DAC whose codec is already mainline:

- **AK4458 / AK4497** have a mainline driver (`sound/soc/codecs/ak4458.c`, `CONFIG_SND_SOC_AK4458`), and the mainline **`imx-card`** machine driver (`compatible = "fsl,imx-audio-card"`) already wires AK4458-class codecs to the SAI, including multi-DAC/TDM scenarios that fit 7.1.6 / 9.1.6.
- For a simple stereo SAI → I2S DAC with any in-tree codec, `simple-audio-card` (or `audio-graph-card`) is the generic mainline machine driver.

Pick the DAC for its mainline codec support if you value a clean upstream kernel; reserve ES9038Q2M / AK4493 for builders willing to maintain an out-of-tree codec.

## The switch — required for the Milan-grade bar

Realizing the timing bar on the wire requires a managed **AVB/TSN** switch implementing 802.1AS + 802.1Qav (CBS) + 802.1Qat (SRP); a dumb unmanaged switch cannot do CBS/SRP and **degrades the link to AES67-on-best-effort, which is an explicitly-labeled fallback, not the Path C reference** — see the transport/switch rationale in [`atmos-network-choice.md`](atmos-network-choice.md) and [`design.md`](design.md) §M11.

- **Netgear M4250 AV Line** — Avnu-certified for AVB/Milan; AVB is enabled via the switch's AVB port profile (off by default) and, per Netgear's documentation, is license-free on recent firmware (see the M4250 enablement note in [`design.md`](design.md) §M11).
  802.1AS Grandmaster capability on the M4250 requires firmware 13.0.4.23 or later (Netgear KB); for AOEther's purposes the talker or a dedicated grandmaster can also be the GM, with the switch as an 802.1AS-aware bridge.
- **MOTU AVB Switch** — a known-good alternative.

## Alternative SoC — TI AM62x / AM64x

Lower power, and most of the chain collapses onto one mainline die:

- CPSW3g exposes a **mainline PTP-locked periodic output** (`PTP_PEROUT` via CPTS GENF; drivable with `testptp -p`) alongside on-die **McASP** for I2S, plus gPTP (802.1AS).
- The catch: the GENF output is too coarse to clock a DAC MCLK directly, so you **still need the external cleaner** (Stage 4) — TI buys lower power and a simpler audio bring-up, not the elimination of the clock cleaner.
- Confirm the specific TSN feature set (Qbv/CBS) in your kernel/SDK rather than assuming parity with the i.MX 8M Plus GenAVB stack — TSN coverage on the TI parts is partly BSP-gated.

The reference platform stays the i.MX 8M Plus; the AM62x/AM64x is a documented port target, not a second reference.

## Bringing it together — verification

1. **Network clock:** `ptp4l` rms on the ENET_QOS port converges sub-µs against the grandmaster on a wired AVB/TSN switch ([`ptp-setup.md`](ptp-setup.md) §Validation).
2. **Audio path:** the AOEther receiver plays cleanly through the I2S DAC over `--transport avtp` (Milan) or `--transport rtp` (AES67), exactly as in [`recipe-milan.md`](recipe-milan.md) / [`recipe-aes67.md`](recipe-aes67.md).
3. **The Path C claim — audio clock actually slaved to the PHC:** with the talker stamping presentation time (`--ptp`, Mode B) and two identical Path C endpoints on one gPTP master, scope both DAC analog outputs on the same click track and measure inter-endpoint skew (the M11 / Tier 2 two-receiver scope-skew test, see [`design.md`](design.md) §M11 and [`tier2-bringup.md`](tier2-bringup.md)).
   Absolute alignment is bounded by the integer-frame floor (±1 sample); the gain over Path A/B is that the *sample clocks themselves* no longer drift apart, because both derive from the PHC rather than from independent crystals.

## Status and references

**Status:** [open, community-driven]. The mainline-reachable parts of this chain (ENET_QOS PHC, `ptp4l`/`phc2sys` → `CLOCK_TAI`, SAI/I2S output, a runtime-tunable audio PLL) work today; the PHC→audio-clock servo (Stage 3) and a clean codec story for the chosen DAC (Stage 5) are the integration work, tracked in **#29**.
AOEther core does not depend on Path C closing — M5/M9/M10 over a USB DAC (Path A/B) cover the realistic commercial-hardware deployment on either transport.

**References:**

- [`design.md`](design.md) §"M11 — Path C" — rationale, design bar, reference-SoC argument.
- [`tier2-bringup.md`](tier2-bringup.md) — board bring-up, netdev disambiguation, hardware checklist.
- [`ptp-setup.md`](ptp-setup.md) — `ptp4l`/`phc2sys` configs for gPTP and PTPv2, CLOCK_TAI discipline.
- [`atmos-network-choice.md`](atmos-network-choice.md) — transport/switch reasoning for multichannel.
- [`recipe-milan.md`](recipe-milan.md) / [`recipe-aes67.md`](recipe-aes67.md) — the userspace receive path on either transport.
- NXP i.MX 8M Plus Reference Manual (ENET_QOS, SAI, GPT, audio PLL chapters); NXP GenAVB/TSN User Guide (media-clock recovery).
- Mainline Linux: `drivers/net/ethernet/stmicro/stmmac/dwmac-imx.c`, `sound/soc/fsl/fsl_sai.c`, `sound/soc/fsl/imx-card.c`, `drivers/clk/imx/clk-imx8mp.c`, `drivers/clk/clk-si5341.c`, `drivers/dpll/zl3073x/`.
