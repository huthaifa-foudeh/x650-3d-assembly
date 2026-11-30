# X650 3D Assembly Guide

An interactive 3D animation that walks through assembling the **Holybro X650 development kit** with a **Pixhawk 6X** flight controller, one step at a time. The page is in Arabic and English.

**Live page:** https://huthaifa-foudeh.github.io/x650-3d-assembly/

## What it shows

- 13 steps, from the kit contents on the bench to a hover test
- The parts and screw sizes used in each step
- Pixhawk 6X wiring, as in PX4's wiring guide:
  - PM02D power module → `POWER1` (6-wire cable)
  - ESC signals → `I/O PWM OUT` (MAIN 1–4)
  - Arm LED data → `FMU PWM OUT` (AUX 1–4)
  - GPS → `GPS1`, telemetry radio → `TELEM1`
- PX4 Quad X motor numbering and spin directions
- An exploded view, a see-through wiring view, part labels and hover tooltips

## Controls

- Play, pause, step buttons and a clickable timeline
- Drag to orbit; scroll or pinch to zoom
- Hover a part to see its name; click it to focus the camera
- Space plays or pauses; the arrow keys change steps

## Notes

- This is a simplified illustration built from Holybro's parts list and PX4's Pixhawk 6X wiring guide, not a CAD model. Exact hole and screw positions are in Holybro's official assembly guide.
- Stock PX4 doesn't support the NeoPixel LEDs on the arms. Holybro offers an experimental custom firmware, or you can use ArduPilot.
- Not affiliated with Holybro or PX4.

## Sources

- [Holybro X650 development kit documentation](https://docs.holybro.com/drone-development-kit/x650-development-kit)
- [PX4: Holybro Pixhawk 6X wiring quick start](https://docs.px4.io/main/en/assembly/quick_start_pixhawk6x)

## Run it locally

Open `index.html` in a browser. The page loads three.js r128 from jsDelivr, so it needs an internet connection.

---

<div dir="rtl">

## دليل تجميع X650 ثلاثي الأبعاد

رسم متحرك ثلاثي الأبعاد يشرح تجميع طائرة **Holybro X650** مع وحدة التحكم **Pixhawk 6X** خطوة بخطوة، بالعربية والإنجليزية.

- 13 خطوة، من محتويات العدة حتى التحويم.
- القطع ومقاسات البراغي في كل خطوة.
- توصيل Pixhawk 6X حسب دليل PX4.
- ترقيم المحركات واتجاه دورانها، وعرض مفكك، وعرض للأسلاك.

هذا رسم توضيحي مبسّط، وليس نموذجاً هندسياً دقيقاً. المواضع الدقيقة للثقوب والبراغي موجودة في دليل التجميع الرسمي من Holybro.

</div>
