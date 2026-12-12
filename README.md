# Mitsubishi Lancer Evolution X AEM Gauge Vent Pod

![Evo X AEM gauge vent pod](assets/picture.jpg)

> Above is a failed print; the real one is in my car, and I forgot to take a picture of it :P

OpenSCAD model for an AEM 35-8460 gauge integrated into an Evo X vent. Designed for my 2011 Ralliart.

## Use

Open `evo-x-aem-35-8460-final.scad` in OpenSCAD and export for 3D printing.

The main options are at the top of the file:

- `rear_stud_arms`: enable the optional rear arms for the gauge mounting studs.
- `right_hand_drive`: mirror the pod for a right-hand-drive vehicle.

## Material

ABS or higher is recommended, to withstand the hottest and coldest temperatures inside the vehicle. I had trouble printing the gauge retaining arms (which is why I made them optional with the `rear_stud_arms` option), and instead used a couple layers of masking tape to friction fit the gauge in place.

## Frame Fit

The fit is not 100%, but is better than any of the models/products I could buy online. The frame itself is not parametric, as it was an aforementioned STL I bought, tweaked, and eventually overhauled. Once installed, it sits snugly without much flex.

## Other Gauges

The fit is relatively standard, but I would check the bezel of your gauge to ensure it doesn't hit against the frame. Any tweaks can be made in OpenSCAD before printing.
