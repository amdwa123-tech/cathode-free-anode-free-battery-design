# cathode-free-anode-free-battery-design

Interactive 3D explainers for unusual battery ideas. The main one is a dual-electrode-free zinc-manganese
battery: a cell that starts with two bare carbon current collectors and grows both electrodes out of its
electrolyte on the first charge.

## What is here

- `index.html`: the zinc-manganese cell model, in one file.
- `positron-battery.html`: a second model, a proposed positron annihilation battery. It shows a sodium-22
  source, a magnetic trap and a gamma-to-electricity converter, then the numbers that explain why such a
  machine stores almost no energy. It is a thought experiment, not a build plan.

Open either file in a browser. They need an internet connection the first time, to load three.js and the
fonts from their CDNs.

## What the zinc-manganese model shows

- **The parts.** Case and vent, graphite foil, carbon felt, separator, electrolyte, and the outside circuit,
  with a pull-apart view.
- **How it works.** Zinc plates on the negative collector and manganese dioxide grows on the positive one
  during charge. Both dissolve again on discharge.
- **What goes wrong.** Zinc dendrites, dead MnO2 flakes and hydrogen gas.
- **How to build one.** Electrolyte recipe, stacking order, test procedure and safety notes.

It is a teaching model, not a simulation. The spacing is stretched so the inside is visible, and the voltage
readout is a sketch rather than measured data.

## Source

Based on the dual-electrode-free cells reviewed in
[Batteries 2025, 11, 171](https://www.mdpi.com/2313-0105/11/5/171).
