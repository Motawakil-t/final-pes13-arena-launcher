# TEST-REPORT — PES13 Arena Launcher 3.0.0

Date: 2026-12-06. Environment of this report: Linux sandbox, **no Windows, no .NET SDK, no internet**.

## Bottom line
**The project has NOT been compiled and NOT been run.** No EXE exists yet. Everything under "Not done" is untested, not "passed".

## Design note (3.0)
The 3.0 design (volt/green palette, vector brand mark, compact layout, glass panels) was ported to XAML **without ever being rendered in WPF**. What was checked: both scene backgrounds, the new icon, and an approximate PIL mock of the Home screen in both themes (same colours, real font, English labels). The mock is not WPF output. Expect small layout fixes after the first real run (glass alignment in RTL, 125–150% DPI, long Persian text wrapping).

## Done (actually executed here)
| Check | Result |
|---|---|
| Static check `tools/check_resources.py`: all 12 XAML files well-formed; every `StaticResource`/`DynamicResource`/`Loc.Get` key used in XAML and code is defined; fa/en have identical 169 keys; Dark/Light define identical brushes; Core has no WPF reference; no `System.Windows.Shapes` + `Path.` clash (CS0104 guard); brace/paren balance in all .cs files | PASS |
| Font: WOFF2 converted to TTF; family `Vazirmatn`, weight 700, fsType 0 (embedding allowed), OFL 1.1; Persian letters (ی), Persian digits and ZWNJ present | PASS |
| Assets generated: multi-size ICO from the new brand mark (viewed), themed scene backgrounds dark/light (viewed) | PASS |
| Contrast ratios computed for both themes (table below) | PASS with one adjustment |

## Not done (needs Windows)
Compile · run the app · Dark/Light visual check · fa/en and RTL/LTR visual check · settings persistence in the real app · game detection on a real PES 2013 install · Patch flow on real files · button behaviour · RAM/CPU on the Dell E5440 · startup time · signing.

## Written but not yet run
`tests/PES13Arena.SelfTest` has 38 checks for the non-UI logic: SHA256 vector, https rules, settings round-trip/corruption/defaults, config sanitising, manifest validation, game validator (valid, small, non-PE, missing), locator, patch-state detection, Hosts parse/present/missing/conflict, zip-slip, zip install + backup + restore, wrong-hash refusal, mid-install rollback, root-file backup, download blocked for http / missing hash / unreachable server (no internet needed), patch service rejections, server probe (local open/closed port), troubleshoot skipped steps, launcher update not-configured, logger user-name removal. Run with `.\build\build.ps1`; the report is saved in `dist\selftest-report.txt`.

## Known risks to verify on the first Windows build
1. Compile errors are possible: the C# was written without a compiler. Send the error text and it will be fixed.
2. Embedded font lookup uses `pack://application:,,,/Assets/Fonts/#Vazirmatn`. If Persian shows in a fallback font, this is the first place to look.
3. `FrostPanel` aligns its blurred crop to the background through screen coordinates; check it under both RTL and LTR and at 125%/150% DPI.
4. Registry value names for the retail install (`HKLM\SOFTWARE\KONAMI\Pro Evolution Soccer 2013`, `installdir`) are from memory and unverified; folder scanning and manual selection are the fallbacks.
5. Retail vs Digital cannot be detected reliably, so the launcher asks.
6. Patch 1.04 source URL, SHA256, size, exe hashes, and all ThirteenServer data (website, status, Hosts lines) are **not in the project**, because no verified values were provided. They go in `arena.config.json`. Until then the Patch button stays disabled with the reason shown.
7. Targets .NET Framework 4.8 (built into Windows 10 1903+ and 11). Older Windows 10 builds need 4.8 installed.

## Contrast (computed, WCAG 2.x)
| Theme | Pair | Ratio | WCAG |
|---|---|---|---|
| Dark | Main text `#F2F7F4` on `#0A1411` | 17.29:1 | AAA |
| Dark | Secondary text `#A5B9AE` on `#0A1411` | 9.05:1 | AAA |
| Dark | Secondary on raised `#A5B9AE` on `#12261E` | 7.68:1 | AAA |
| Dark | Accent / link (volt) `#D4FF3A` on `#0A1411` | 16.20:1 | AAA |
| Dark | OK state `#46E6A0` on `#0A1411` | 11.67:1 | AAA |
| Dark | Warn state `#FFB84D` on `#0A1411` | 10.90:1 | AAA |
| Dark | Bad state `#FF7070` on `#0A1411` | 6.96:1 | AA |
| Dark | Ink on PLAY (volt) `#0A1411` on `#C2F02A` | 14.09:1 | AAA |
| Dark | Ink on primary button `#0A1411` on `#D4FF3A` | 16.20:1 | AAA |
| Light | Main text `#0E1A14` on `#EEF3EC` | 15.87:1 | AAA |
| Light | Secondary text `#4A5F53` on `#EEF3EC` | 6.11:1 | AA |
| Light | Secondary on white `#4A5F53` on `#FFFFFF` | 6.88:1 | AA |
| Light | Accent / link `#0B6A35` on `#EEF3EC` | 5.97:1 | AA |
| Light | OK state `#0B7A4B` on `#EEF3EC` | 4.79:1 | AA |
| Light | Warn state `#9A5B00` on `#EEF3EC` | 4.82:1 | AA |
| Light | Bad state `#C62828` on `#EEF3EC` | 5.00:1 | AA |
| Light | White on primary button `#FFFFFF` on `#0F7A3E` | 5.42:1 | AA |
| Light | White on PLAY top (26px) `#FFFFFF` on `#14924A` | 4.01:1 | AA (large text) |

All text pairs pass AA. White on the top of the light PLAY gradient is 4.0:1 and is used only for the 26 px label (large text).

## Anti-Slop Delivery Gate (self-assessment, not an automated run)
Glass ≤ 2 surfaces: **no, deliberately exceeded per the product brief** · gradient only on PLAY: yes · no decorative glow/orbs/loops: yes · status dots only for real states: yes · no invented metrics or server data: yes (empty config, "not set" shown) · every button has a real action or a stated disabled reason: yes · measured performance claims: **none made, none measured**.
