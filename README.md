# BMW CIC HIGH Sport Data RU/EN and ATF

[Русская версия](README.ru.md)

A non-commercial modification for the native CarPlay split screen on BMW CIC HIGH. Select **Sport Data** in iDrive's split-screen content picker. The stock pane title is supplied by CIC. The pane displays coolant, engine oil, transmission fluid temperature (ATF), battery voltage and remaining fuel. The full Sport Data page still provides engine RPM.

## Compatibility and status

| SP-Daten series | Diagnostic/programming records reviewed |
| --- | --- |
| E60 | GS19, GS19A, GS19B, GS19D, SMG_60; GKE191/194/195/211/214/215 and GKE11 coding records |
| E70 | GS19C, GS19D, GSB233; GKE195/215/233 and GKE11 coding records |
| E90 family (E89 SP-Daten set) | GS19, GS19A/B/C/D, GS1912, GSB233, EGS_CAS3; GKE191/195/211/215/233 and GS40 programming records |

| ATF profile | Diagnostics identification | Evidence |
| --- | --- | --- |
| GS19 / GS19A / GS19B / GS19C | 0200 / 0201 / 0202 / 0203 | Group identification and temperature decoding exercised with synthetic responses through local SP-Daten 67.1 and EdiabasLib. Vehicle test pending. |
| GS19D | 0204 | Same offline checks. The 0204/534C variant previously supplied live ATF in the BMW-CIC-mod project on an E60. This integration build has yet to be verified in the car. |
| GSB233 (ZF 8HP) | 1220 | Identification and temperature decoding checked with synthetic responses using SP-Daten 67.1. Vehicle test pending. |
| Other EGS / SMG | — | No verified runtime profile in this build. EGS_CAS3 is a coding job set. Firmware directory names alone do not identify a diagnostic profile. |

ATF uses a read-only request to the identified EGS. Missing, invalid and stale values appear as a dash. The application subscribes to CIC's language model for the split pane. Russian CIC selects Russian, other reported languages select English, and a missing language update leaves the Russian fallback. The full page retains its existing language selector. The CIC units payload still needs a hardware capture and validation, so this build displays °C, liters and kilometers.

## Install

[Download v1.1.6-b1107.1](https://github.com/trayracord1-dotcom/bmw-cic-sport-data-ru-en/releases/tag/v1.1.6-b1107.1) for **CIC HIGH B1107-501-1121A Build 11**. The ZIP includes the HmiMain profile. Split-screen layout was checked against HmiMain and simulated on Windows. Vehicle testing is pending.


1. Back up your existing setup. Download the installation ZIP from Assets and extract it into the root of a FAT32 USB drive. Retain the component licenses and notices.
2. Use your own authorized MFi files for native CarPlay. Place them at `MFI/certificate.p7b` and `MFI/identity.pk8`. Check the upstream coding instructions for HU_CIC. REMOTE_HMI and SVS require aktiv.
3. After CIC boots, insert the drive in the glovebox USB port. Choose **Install CarPlay** for a first install or **Update CarPlay** for an existing installation. Wait for the restart and remove the drive.
4. In CarPlay press OPTION, enable Split Screen and select **Sport Data**. Check the third row for ATF. Consult SDATA_INSTALL.log if installation fails.

The package targets the CIC's own CarPlay integration. An external MMI box draws its own interface. For a vehicle test, check language switching and compare cold and warm ATF against a diagnostic reference. Record the CIC and EGS variants and omit VINs and credentials when sharing results.

## Source and credits

The source patch applies to DotRhAM commit `13343e5`. Sport Data is built with QNX 6.3.0 GCC 3.3.5 for SH; the combined installer is based on DotRhAM's 2026.12.24 release. The upstream [build instructions](https://github.com/DotRhAM/bmw-cic-cpl-sd-int/blob/13343e5/BUILDING.md) and [component licenses](https://github.com/DotRhAM/bmw-cic-cpl-sd-int/blob/13343e5/LICENSE.md) describe the separate components. Credits for the base integration, CarPlay and Sport Data are in [upstream CREDITS](https://github.com/DotRhAM/bmw-cic-cpl-sd-int/blob/13343e5/CREDITS.md).
