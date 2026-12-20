# AutoLearn

Pick one of eight cars and explore five systems. Each combination has six study cards and a matching quiz. Some questions cover principles shared by several cars. The garage artwork is AI-generated. Lessons use factory manual-transmission examples with standard brakes, regardless of cosmetic changes in the artwork.

## Open the app

[Download AutoLearn](https://github.com/carrillocedric89-png/AutoLearn/archive/refs/heads/main.zip), extract the ZIP and open **index.html** in your browser. To update an older copy, download the current version again.

All eight car images are embedded in **index.html**. You can move that file anywhere or use it offline. The original JPEGs are retained as source artwork. Pick a car, choose **Explore systems**, and use the system tabs to switch topics. **Quiz** tests the current system. **Garage** returns to the lineup. Switch cars to compare the same system.

## Learn with your car

Select a system, then use **Next** to review six cards or **Car quiz** to test yourself immediately. Try comparing the Corvette LS7 with the RX-7 rotary, or the Corvette rear transaxle with the Evo IX AWD system.

| System | Topics |
| --- | --- |
| Engine | Layout, displacement, engine family and induction |
| Brakes | Calipers, rotor size, ventilation and pad operation |
| Cooling | Coolant, charge air and oil cooling where applicable |
| Drivetrain | Driven wheels, manual gearbox, shaft and differential layout |
| Suspension | Front and rear geometry, springs and damping |

**Parts diagram** opens a separate, shared practice mode. Its example diagrams illustrate general concepts. They may differ from the selected vehicle. **Car lesson** switches back. Best full-round scores are stored locally per car and system. Diagram scores stay separate. Retry missed questions without changing the full-round score.

## Contribute

Open an issue with a correction or a lesson idea. Factory profiles and modelDeck in index.html supply car lessons. Each entry in the systems array of index.html contains an SVG drawing and six parts. Each part contains its name, x and y coordinates on a 400 × 416 drawing, explanation, observation and quiz question. Check all six markers on mobile and desktop, then test a perfect round and a missed-answer retry.

MIT licensed. See [LICENSE](LICENSE).
