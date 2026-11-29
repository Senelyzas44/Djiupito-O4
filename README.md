# TBS Chupito cage for the standard DJI O4

Print one of each STL in PETG. The files are oriented with the outer skins on the bed. A 0.2 mm layer height and four perimeters are a starting point. The STEP contains both cage halves. Print at 100% scale.

## Hardware

- **Cage halves:** Four M3 heat-set inserts, 3.6 mm outside diameter × 4 mm long. The VTX-side pockets are Ø3.30 × 5.00 mm and open onto the mating face. Check one pocket or a test hole against your insert before setting all four. Set the inserts flush. Use four M3 × 12 mm button-head screws with heads no wider than 5.7 mm. With the nominal seat depth the screws engage about 3 mm into the inserts.
- **VTX:** Four CNC Kitchen M2 × 3 mm heat-set inserts or equivalents that use Ø3.20 × 4.00 mm pockets. Set them flush. Use four 1 mm thick electrically insulating spacers, about 4 mm outside diameter, between the post tops and the PCB mounting lands. Size the M2 screws for 2.5–3 mm engagement after the PCB and spacers. The DJI board has Ø2.6 mm holes on a 25.5 mm square pattern.
- **Camera:** Use the stock DJI camera bracket and four M2 × 5 mm socket-head screws with heads no more than 3.8 mm wide and 2.0 mm high. The screws engage about 2 mm in the bracket. Check bracket orientation and lens clearance before closing the cage.

## CAD fit check

- Each half matches the supplied STEP's overall envelope, 73.000 × 43.949 × 12.000 mm. The original projected nose outline bounds the new bosses. The two forward cage screw centers moved 0.45 mm aft and 0.42 mm toward the center vertically to leave material around the M3 inserts. The rear centers match the source STEP.
- The VTX bay clears a 30.60 × 30.60 × 6.30 mm envelope for DJI's nominal 30.00 × 30.00 × 6.00 mm module. The 6.30 mm envelope starts at the nominal PCB position with the 1 mm spacers installed. If using DJI's recommended M2 damping balls, check the resulting stack height and screw engagement on the actual hardware.
- The camera mount provides a 14.50 mm gap for DJI's 14.00 mm bracket and matches its 16.00 mm hole pitch. The CAD clears the camera bracket's 13.98 mm depth and 20.00 mm height.
- Trial-route the camera coax and check connector access before joining the halves. Route the stock antenna out of the airframe. DJI recommends keeping the antenna at least 50 mm from the camera, VTX, metal, and carbon-fiber parts. Antenna placement and cable routing depend on the airframe.

## Cooling and fit

Keep the side vents clear and verify airflow with the cage installed in the nose. Use a fan for powered bench work and check the O4 temperature with the airframe assembled. Brass inserts provide metal threads. PETG around them can still soften with heat.

The cage follows the supplied nose profile. TBS describes the stock cage as friction-mounted. A rear stop that bears on a solid battery-tray rib is needed to positively resist rearward motion on a nose landing. Its dimensions depend on the installed gap and rib position. This revision has no fitted rear stop and has not been impact-tested.

[DJI mounting drawings and cooling instructions](https://dl.djicdn.com/downloads/DJI_O4_Air_Unit_Series/UM/DJI_O4_Air_Unit_Series_User_Manual_v1.0_en.pdf) · [TBS Chupito manual](https://www.team-blacksheep.com/media/files/tbs-chupito-manual.pdf)

## Separate camera-pod retention clip

Print [TBS_Chupito_Camera_Pod_Clip.stl](TBS_Chupito_Camera_Pod_Clip.stl) as a third, separate piece. It is the supplied 13.0 × 8.9 × 11.0 mm STL from the [Thingiverse camera-pod clip project](https://www.thingiverse.com/thing:7150564/files). The clip is intended to help keep the cage from sliding back into the fuselage.

With the cage seated, dry-fit the clip against the cage and battery tray. Check that the clip bears on a solid part of the tray, takes up rearward play, and leaves the wiring free. Fit in the airframe and impact performance still need physical verification.
