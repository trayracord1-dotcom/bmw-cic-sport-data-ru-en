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
| Other EGS / SMG | — | No verified runtime profile in this build. GSB233 has a distinct temperature representation. EGS_CAS3 is a coding job set. Firmware directory names alone do not identify a diagnostic profile. |

ATF uses a read-only request to the identified EGS. Missing, invalid and stale values appear as a dash. The application subscribes to CIC's language model for the split pane. Russian CIC selects Russian, other reported languages select English, and a missing language update leaves the Russian fallback. The full page retains its existing language selector. The CIC units payload still needs a hardware capture and validation, so this build displays °C, liters and kilometers.

## Install

1. Extract the installation ZIP into the root of a FAT32 USB drive. Retain the component licenses and notices.
2. Use your own authorized MFi files for native CarPlay. See the upstream instructions for CIC coding and installation.
3. For an existing installation of the combined package, select **Update CarPlay**. Restart as instructed by the installer, then select **Sport Data** in the native split screen.

The package targets the CIC's own CarPlay integration. An external MMI box draws its own interface. For a vehicle test, check language switching and compare cold and warm ATF against a diagnostic reference. Record the CIC and EGS variants and omit VINs and credentials when sharing results.

## Source and credits

The source patch applies to DotRhAM commit `13343e5`. Sport Data is built with QNX 6.3.0 GCC 3.3.5 for SH; the combined installer is based on DotRhAM's 2026.12.24 release. The upstream [build instructions](https://github.com/DotRhAM/bmw-cic-cpl-sd-int/blob/13343e5/BUILDING.md) and [component licenses](https://github.com/DotRhAM/bmw-cic-cpl-sd-int/blob/13343e5/LICENSE.md) describe the separate components. Credits for the base integration, CarPlay and Sport Data are in [upstream CREDITS](https://github.com/DotRhAM/bmw-cic-cpl-sd-int/blob/13343e5/CREDITS.md).
