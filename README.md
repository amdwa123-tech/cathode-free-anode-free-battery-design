# cathode-free-anode-free-battery-design

An interactive 3D explainer for a dual-electrode-free zinc-manganese battery: a cell that starts with two bare
carbon current collectors and grows both electrodes out of its electrolyte on the first charge.

## What is here

- `index.html`: the whole model in one file. Open it in a browser. It needs an internet connection the first
  time, to load three.js and the fonts from their CDNs.

## What the model shows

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
