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

![Exercise A1 result_1](figures/track-a/Ex1__CROPPED_TERRA.png) 
![Exercise A1 result_2](figures/track-a/Exercise_1_Buildings.obj)

_Optional: link to an output file or online result._

**Reflection**

- **What did you do?**

For this exercise, I downloaded the DSM GeoTIFF data from the AHN website (https://www.ahn.nl/dataroom), which will be used for terrain creation. I then imported the GeoTIFF file into TerreSculptor, adjusted the terrain properties, and inverted the terrain because it interpreted higher elevation values as lower values and lower values as higher values. Therefore, I used Modify → Invert to represent the terrain correctly according to the DSM data. Next, I cropped the terrain based on the study area, changed its dimensions, and exported the cropped terrain DSM.

Then, I downloaded the 3D building footprints from 3D BAG. I obtained two OBJ files covering the terrain area. I imported the LOD 2.2 (Level of Detail 2.2) 3D building models into Blender and joined the two files togetherI changed the median X, Y, and Z values to reposition the buildings from their original real-world coordinates (Dutch RD New coordinate system) to a local origin, making the model easier to visualise and manipulate in Blender. I also set the Z coordinate to 0 and adjusted the north orientation. Finally, I exported the model as an OBJ file.

- **What did you struggle with, and how did you solve it?**

I did not face any major difficulties during this exercise. However, I initially encountered an issue when setting the median X, Y, and Z values to 0 in Blender. The changes did not work as expected, so I repeated the same steps, and it worked successfully the second time.

- **How useful is it for your own digital twin? Will you use it in your final?**
  
Through this exercise, I gained an understanding of terrain creation using DSM data in TerreSculptor and the process of combining 3D building models based on the study area in Blender. In addition, I learned some basic 3D editing techniques and modelling operations. I will apply the knowledge and skills gained from this exercise to develop a digital twin of my study area, as it has provided me with a fundamental understanding of terrain generation, 3D building integration, and basic modelling workflows.


### Exercise A2: _02 QGIS to Blender_

**Result**

![Exercise A2 result_1](figures/track-a/a2_result.png)
![Exercise A2 result_2](figures/track-a/a2_Outcome.blend)


_Optional: link to an output file or online result._

**Reflection**

- **What did you do?**

For this exercise, I created shapefiles in QGIS to develop a new building terrain. First, I created a polygon and an inner buffer to represent the water space. I then intersected these two layers to create a building basement without the water area. Next, I drew new outlet layers to connect the water body inside the building and saved all the layers.
I then imported the shapefiles into Blender one by one for further processing. In Edit Mode, I used the Merge by Distance tool to join overlapping vertices in the water body, as it consisted of two separate geometries. Next, using Face and Edge Select modes, I connected the opposite edges of the building layer to create faces. I then used Mesh → Knife Project to create the water passages beneath the building.
Finally, I exported an OSM reference image as a PNG from QGIS and imported it into Blender. I scaled and positioned the image beneath the building and water layers, aligning it as closely as possible with the 3D model.

- **What did you struggle with, and how did you solve it?**

Initially, I faced some difficulties while connecting the edges and scaling and positioning the OSM layer. If the layer had been georeferenced, it would have been much easier to align it correctly. However, I adjusted the X, Y, and Z coordinates to position it beneath the building as accurately as possible.

- **How useful is it for your own digital twin? Will you use it in your final?**

This exercise helped me understand how to edit vertices, edges, and faces, create a 2D building basement, and generate new objects in Blender. It also helped me understand how to create a 3D building model from scratch when pre-existing 3D building data is not available. The knowledge and skills gained from this exercise will be useful for completing my final assignment.


### Exercise A3: _03 3D building in Blender_

**Result**

![Exercise A3 result_1](figures/track-a/a3_result_1.png)
![Exercise A3 result_2](figures/track-a/a3_result_2.png)

_Optional: link to an output file or online result._

**Reflection**

- **What did you do?**

From this exercise, I learned about basic modelling tools like Subdivide, Extrude, Inset and Loop Cut. First, I pressed Tab to enter Edit Mode and selected faces to subdivide them. Similarly, I tried subdividing edges into smaller sections. Then, I used the Inset tool, which created a smaller face inside the selected face, and the Extrude tool to extend the selected faces. I also used the Bevel tool to create smooth edges.

Further, I tried adding different colours using Material Properties by creating new materials and changing their base colours. Then, I selected the building, entered Edit Mode and selected all faces. I went to the UV Editing tab and selected UV → Smart UV Project. After clicking OK, Blender automatically created a 2D UV map of the building. This UV map is used to apply textures to the 3D model, so materials like bricks, glass and roof tiles can fit properly on the building surfaces. By using these different tools, I learned how to modify the building shape, add colours and prepare the model for texturing.
After understanding these modelling tools, I imported my previous 2D building model into Blender. Using the Extrude tool, I created a four-storey building, and with Loop Cut, I divided the building into multiple sections. Then, I used the Inset tool to create window-like structures. Finally, I added different colours and materials to represent the glass, facade, roof and other parts of the building.

- **What did you struggle with, and how did you solve it?**

One difficulty I faced was using the Inset and Extrude tools correctly, as sometimes the faces were not selected properly, or the shape was not coming as expected. I also struggled with assigning different materials to specific parts of the building. To solve this, I practised selecting individual faces in Edit Mode and carefully used the Inset, Extrude and Assign tools.

- **How useful is it for your own digital twin? Will you use it in your final?**

I found this exercise helpful for improving my 3D modelling skills and developing the building model in more detail. I can use the knowledge from this exercise in my digital twin project to apply different colours and materials, making the building look more realistic and easier to understand.


### Exercise A4: _04 OSM to 3D model_

**Result**

![Exercise A4 result_1](figures/track-a/a4_result_1.png)

_Optional: link to an output file or online result._

**Reflection**

- **What did you do?**

In this exercise, In QGIS I created a new shape file named as project boundary around the newly created building. Then using Quick OSM plugin I added OSM layers. I used expression editor to select roads and create a buffer based on the road type for better visualization. Then I make layers permanent and stored in a folder.

Further one by one, I have imported buffered shape file (GIS -> Import -> Shapefile (.shp)). I using extrude gave some thickness to road. Then using Recalculate Outside to correct the direction of the faces (normals) and saved as .fbx file. 

- **What did you struggle with, and how did you solve it?**

Creating road buffers was the main difficulty I faced in this exercise. It was difficult to achieve the correct buffer size for different road types. Several time I tried to achieve perfect size to different road types. 

- **How useful is it for your own digital twin? Will you use it in your final?**

I feel it will help me understand to add roads s to the 3D building model. I can use this method in my final project to represent the surrounding road network with proper thickness and improve the overall visualization. 

### Exercise A5: _ 05 Twinmotion_

**Result**

![Exercise A5 result](figures/track-a/a5_exercise_result.png)


_Optional: link to an output file or online result._

**Reflection**

- **What did you do?**

In Twinmotion, I imported the DSM terrain PNG file using Import > Landscape, and then brought in the road layer through Import > Geometry. I aligned the road layer to its correct position using the Transform tool as well as manual adjustments, and applied an asphalt material from the library for better visualization. Similarly, I imported the existing buildings along with the newly created building and applied appropriate materials to them. Next, I used Sculpt Terrain > Dig to carve a connection from the water canal inside the new building to the nearby waterbody, then smoothed the edges and added some trees near the new building. Finally, I clicked Media > Video in the bottom panel, set up multiple camera angles to showcase the 3D model, and exported the final video.

- **What did you struggle with, and how did you solve it?**

Setting up the video in Twinmotion was initially challenging because finding the right camera angles and pacing to clearly showcase both the new building. I feel this is a trial and error process. Similarly, I think if I use some external video editing softwares after exporting video from Twinmotion. This will help for create better motion video.

- **How useful is it for your own digital twin? Will you use it in your final?**

This workflow is really helpful for my digital twin because it brings all the separate map layers—like the terrain, roads, and buildings—together into one realistic 3D scene where I can actually see how new changes fit into the surroundings. I will definitely use it in my final project, especially Twinmotion's video motion tools and built-in material library.


---

## Track B – advanced

### Exercise B1: Cross-domain digital twin

**Result**

![Exercise B1 result](figures/track-b/B1_Results.jpeg)
![Exercise B1 result](figures/track-b/3d_view_qgis_2.jpeg)


_Optional: link to your code, an output file or an online result._

**Reflection**

- **What did you do?**

First, I checked the Python environment to ensure that all the required packages were installed and functioning correctly. I also tested the connection to the PDOK API. As some libraries were missing, I used the Conda terminal to install the necessary packages: osmnx, requests, and pyogrio. After setting up the environment, I created a project named ‘twekkelerveld’ and set its coordinate reference system to RD New.

I started by running `01_area.py`, which checks the availability of different service APIs and downloads the neighbourhood boundary using its BUURTCODE. By changing the buurtcode, the same script can be adapted for other neighbourhoods. It also creates an area manifest containing CBS statistics and the assumptions needed for the subsequent analysis. After running the script, the `area_manifest.json` file was generated, and I updated the PDOK licence information in the manifest.

Next, I opened the `twin_twekkelerveld.gpkg` file in QGIS and loaded the neighbourhood boundary layer. I also installed the PDOK Services plugin and added the BRT Achtergrondkaart (standaard) as the background map.

I then moved on to `02_buildings.py` and `twin_utils.py` and completed the three TODO sections. By reading the code descriptions and examining the scripts, I understood how the building data was processed. This included selecting buildings located within the neighbourhood boundary, removing the prefix from 3D BAG identifiers to match them with BAG building identifiers, and combining roof-part information into a single record for each building. This aggregation was necessary because 3D BAG contains information about individual roof parts rather than one record for each complete building. I also learned that `twin_utils.py` provides shared functions used throughout the project to organise folders, manage data downloads, access services, and process datasets. After running the scripts, I loaded the VBO points and buildings layers from the `twin_twekkelerveld.gpkg` file into QGIS.

I then ran `03_energy.py`, which estimates building energy demand and rooftop solar potential using CBS statistics and data from the PVGIS API. For the ecology analysis, I ran `04_ecology.py` to estimate potential tree canopy cover. This involved subtracting the gap-filled DTM from the DSM to calculate the canopy height model (CHM), excluding building areas, and applying a minimum tree-height threshold of 3 m to identify potential tree canopy.

Next, I ran the mobility script, which uses the OpenStreetMap API to identify bus stops and public EV charging points. It also calculates the distance from each building to the nearest facility. Finally, I ran `06_integrate.py` to bring together the building, energy, ecology, and mobility data and calculate a combined opportunity score for each building in Twekkelerveld.

As a final step, I created a 3D visualisation in QGIS to explore the results spatially. The visualisation is included in the results section.

- **What did you struggle with, and how did you solve it?**

One of the main challenges I faced was that I did not have enough coding knowledge to fully understand the Python scripts. To overcome this, I referred to Exercise 8.a, which helped me understand the code and how different datasets and their metadata are used in the analysis. I also read the code descriptions and tried to understand each step before running it. This helped me gradually improve my understanding of the scripts and complete the exercise.

- **How useful is it for your own digital twin? Will you use it in your final?**

I am interested in studying heat vulnerability and the Urban Heat Island (UHI) effect to understand temperature variations between urban neighbourhoods. This exercise helped me understand how APIs work and how to access data through them. It also gave me a better understanding of project folder structures and how to integrate different datasets into a cross-domain digital twin.

In the future, I am also thinking of including wind speed and other sensor-based parameters, along with relevant CBS statistics, to gain a better understanding of neighbourhood conditions. This exercise gave me useful ideas and a foundation for developing this type of analysis further.


### Exercise B2: Sensor data integration

**Result**

![Exercise B2 result](figures/track-b/B2_Results.png)

_Optional: link to your code, an output file or an online result._

**Reflection**

- **What did you do?**

For this exercise, I first visited the RIVM Samen Meten data portal to find out what environmental data was available, which sensors were being used, and where they were located. I was particularly interested in this topic because I think sensor data could be useful for my future research.

To get started, I created the project folder, subfolders and files following the structure provided in the exercise. I then set up a basic FastAPI service and ran it locally using Uvicorn. After that, I created a simple HTML page and connected it to the FastAPI application so I could view it in my browser.

Next, I accessed the RIVM API and identified the SMC_19460 sensor in Enschede. I checked its location and temperature data and looked at how the measurements could be retrieved through the API. I also created a config.json file containing the sensor ID, temperature datastream ID and data update settings. This file was used to prepare the backend for retrieving and checking the sensor data.

I then replaced the temporary code in main.py with the full FastAPI backend, which connects to the RIVM API and retrieves and organises the temperature measurements. Once the backend was ready, I ran the server, checked whether the data was retrieved correctly, and compared the readings with the original RIVM data.

After completing the backend, I replaced the basic HTML page with the digital twin webpage structure. I added sections showing the sensor information, temperature readings, location map and recent observations. I changed the color of the page. Finally, I ran the completed digital twin and checked that all the information was displayed correctly. I also compared the temperature readings with the original RIVM measurements to make sure the displayed data was consistent. A minor change is i used conda terminal to connect, run my portal instead of terminal in VS code. 

- **What did you struggle with, and how did you solve it?**

As I had limited experience working with sensor data and APIs, Different languages like  understanding the data structure and how to access the information was a challenge. I explored the RIVM data portal and followed the exercise instructions one by one.

- **How useful is it for your own digital twin? Will you use it in your final?**

This exercise is useful for my digital twin because sensor data can help me understand local environmental conditions in more detail. I am particularly interested in using temperature, air quality, and other environmental measurements to study differences between neighbourhoods in Urban Heat Island. I would like to explore the possibility of including RIVM sensor data in my final digital twin, depending on data availability and its relevance to my research.