# AutoLearn

Explore five car systems with interactive diagrams, short explanations and 30 practice questions. The app works offline in a single HTML file.

## Open the app

[Download AutoLearn](https://github.com/carrillocedric89-png/AutoLearn/archive/refs/heads/main.zip), extract the ZIP and open **index.html** in your browser. To update an older copy, download the current version again.

## Choose a lesson

| System | What to follow |
| --- | --- |
| Engine | How a piston turns the crankshaft |
| Brakes | How pedal force reaches the brake pads |
| Cooling | How coolant carries heat to the radiator |
| Drivetrain | How torque reaches the rear wheels |
| Suspension | How a MacPherson strut guides and damps wheel movement |

Select a number to inspect a part. **Take quiz** starts six shuffled questions for that system. After a round you can retry just the questions you missed. Only full rounds count toward your best score, stored locally when the browser allows it.

These simplified diagrams show example layouts. Actual designs vary by vehicle.

## Contribute

Open an issue with a correction or a lesson idea. Each entry in the systems array of index.html contains an SVG drawing and six parts. Each part contains its name, x and y coordinates on a 400 × 416 drawing, explanation, observation and quiz question. Check all six markers on mobile and desktop, then test a perfect round and a missed-answer retry.

MIT licensed. See [LICENSE](LICENSE).
