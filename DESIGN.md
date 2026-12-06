# DESIGN.md — PES13 Arena Launcher 3.0 (compact, one clear action)

**Idea:** a small launcher with one job. A night-stadium scene sits behind frosted glass; the only loud thing on screen is the PLAY button.

## Choices
| Area | Decision | Why |
|---|---|---|
| Palette | Pitch-green ink `#0A1411` + volt lime `#D4FF3A` (dark). Light theme: pale grass `#EEF3EC` + deep green `#0F7A3E`. | Football colours, clearly different from stock blue/cyan launchers. Lime on dark gives 16:1 contrast. |
| Brand mark | A football patch (hexagon, pentagon, spokes) drawn as vectors (`BrandMark` in `Styles/Icons.xaml`); the ICO is the same shape on a dark tile. | Sharp at any size, readable at 16 px. Name stays **PES13 ARENA**; "ARENA" takes the accent colour. |
| Layout | Window 920×580. Home = PLAY panel (mark, name, tagline, status line, button) + one plain status list. Patch / Online / Settings are three small secondary pages. | Fewer things competing; nothing to decode. |
| Glass | Frosted panels over a pre-blurred copy of the scene, dark tint for legibility, gradient hairline border. 14 px corners. | Clearly glassy, no live blur: cheap on Intel HD / GT 720M. |
| PLAY | Flat lime plate with dark text (light theme: deep green with white text). | Highest contrast and size on the screen. |
| Status | Slim bar + a word (unknown = hollow bar). | Never colour-only. |
| Motion | 120 ms hover fade, 160 ms page fade. Off with "Reduce effects". | Old hardware. |
| RTL | Window FlowDirection flips with language; paths/versions stay LTR. | Real RTL. |

## Rule conflict note
The brief asked for strongly visible glass; Anti-Slop caps glass at 1–2 surfaces. Followed the brief, kept it cheap (images, no shadows, no live effects).
