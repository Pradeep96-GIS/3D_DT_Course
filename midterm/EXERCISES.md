# Exercises – Answer Sheet

### LIST OF EXERCISES

**Student name:** PRADEEP ELANGOVAN(S-3443558)
**Date:** 10/12/2026

The exercises count for 5% of the final grade (results 2% + reflection 3%). Completing the other track as well gives a bonus of +2%.

## How to fill in this sheet

1. Choose **one** track and tick it below.
2. For each exercise in your track, give:
   - **Result:** one or two screenshots, an output file or a link that shows the exercise works.
   - **Reflection:** about half a page that answers the three questions.
3. Put your screenshots and output files in [`figures/track-a/`](figures/track-a/) or [`figures/track-b/`](figures/track-b/) and link or embed them with relative paths, e.g. `![Exercise 1](figures/track-a/ex1_result.png)`.
4. For the bonus, also fill in the section of the other track. Delete the section of a track you did not do.

## Chosen track

- [x] **Track A – no programming:** the 5 initial exercises
- [x] **Track B – advanced (programming needed):** cross-domain digital twin and sensor data integration
- [x] **Bonus:** I completed both tracks

---

## Track A – no programming

### Exercise A1: _01 Visualizing existing data_

**Result**

![Exercise A1 result](figures\track-a\Ex1_Cropped_TIFF_R_34FN2.png)
![Exercise A1 result](figures\track-a\Exercise_1_Buildings.obj)

_Optional: link to an output file or online result._

**Reflection**

- **What did you do?**

_For this exercise, I downloaded the DSM GeoTIFF data from the AHN website (https://www.ahn.nl/dataroom), which will be used for terrain creation. I then imported the GeoTIFF file into TerreSculptor, adjusted the terrain properties, and inverted the terrain because it interpreted higher elevation values as lower values and lower values as higher values. Therefore, I used Modify → Invert to represent the terrain correctly according to the DSM data. Next, I cropped the terrain based on the study area, changed its dimensions, and exported the cropped terrain DSM.

Then, I downloaded the 3D building footprints from 3D BAG. I obtained two OBJ files covering the terrain area. I imported the LOD 2.2 (Level of Detail 2.2) 3D building models into Blender and joined the two files togetherI changed the median X, Y, and Z values to reposition the buildings from their original real-world coordinates (Dutch RD New coordinate system) to a local origin, making the model easier to visualise and manipulate in Blender. I also set the Z coordinate to 0 and adjusted the north orientation. Finally, I exported the model as an OBJ file._

- **What did you struggle with, and how did you solve it?**

_ I did not face any major difficulties during this exercise. However, I initially encountered an issue when setting the median X, Y, and Z values to 0 in Blender. The changes did not work as expected, so I repeated the same steps, and it worked successfully the second time._

- **How useful is it for your own digital twin? Will you use it in your final?**
  
_ Through this exercise, I gained an understanding of terrain creation using DSM data in TerreSculptor and the process of combining 3D building models based on the study area in Blender. In addition, I learned some basic 3D editing techniques and modelling operations. I will apply the knowledge and skills gained from this exercise to develop a digital twin of my study area, as it has provided me with a fundamental understanding of terrain generation, 3D building integration, and basic modelling workflows._


### Exercise A2: _02 QGIS to Blender_

**Result**

![Exercise A2 result](figures/track-a/a2_result.png)

_Optional: link to an output file or online result._

**Reflection**

- **What did you do?**
  _Your answer here._
- **What did you struggle with, and how did you solve it?**
  _Your answer here._
- **How useful is it for your own digital twin? Will you use it in your final?**
  _Your answer here._

### Exercise A3: _name of the exercise_

**Result**

![Exercise A3 result](figures/track-a/a3_result.png)

_Optional: link to an output file or online result._

**Reflection**

- **What did you do?**
  _Your answer here._
- **What did you struggle with, and how did you solve it?**
  _Your answer here._
- **How useful is it for your own digital twin? Will you use it in your final?**
  _Your answer here._

### Exercise A4: _name of the exercise_

**Result**

![Exercise A4 result](figures/track-a/a4_result.png)

_Optional: link to an output file or online result._

**Reflection**

- **What did you do?**
  _Your answer here._
- **What did you struggle with, and how did you solve it?**
  _Your answer here._
- **How useful is it for your own digital twin? Will you use it in your final?**
  _Your answer here._

### Exercise A5: _name of the exercise_

**Result**

![Exercise A5 result](figures/track-a/a5_result.png)

_Optional: link to an output file or online result._

**Reflection**

- **What did you do?**
  _Your answer here._
- **What did you struggle with, and how did you solve it?**
  _Your answer here._
- **How useful is it for your own digital twin? Will you use it in your final?**
  _Your answer here._

---

## Track B – advanced

### Exercise B1: Cross-domain digital twin

**Result**

![Exercise B1 result](figures/track-b/b1_result.png)

_Optional: link to your code, an output file or an online result._

**Reflection**

- **What did you do?**
  _Your answer here._
- **What did you struggle with, and how did you solve it?**
  _Your answer here._
- **How useful is it for your own digital twin? Will you use it in your final?**
  _Your answer here._

### Exercise B2: Sensor data integration

**Result**

![Exercise B2 result](figures/track-b/b2_result.png)

_Optional: link to your code, an output file or an online result._

**Reflection**

- **What did you do?**
  _Your answer here._
- **What did you struggle with, and how did you solve it?**
  _Your answer here._
- **How useful is it for your own digital twin? Will you use it in your final?**
  _Your answer here._
