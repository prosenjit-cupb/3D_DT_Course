# Exercises – Answer Sheet

### LIST OF EXERCISES

**Student name:** Prosenjit Barman
**Date:** 16-12-2026

The exercises count for 5% of the final grade (results 2% + reflection 3%). Completing the other track as well gives a bonus of +2%.

## How to fill in this sheet 

1. Choose **one** track and tick it below.
2. For each exercise in your track, give:
   - **Result:** one or two screenshots, an output file or a link that shows the exercise works.
   - **Reflection:** about half a page that answers the three questions.
3. Put your screenshots and output files in [`figures/track-a/`](figures/track-a/) or [`figures/track-b/`](figures/track-b/) and link or embed them with relative paths, e.g. `![Exercise 1](figures/track-a/ex1_result.png)`.
4. For the bonus, also fill in the section of the other track. Delete the section of a track you did not do.

## Chosen track

- [ ] **Track A – no programming:** the 5 initial exercises
- [x] **Track B – advanced (programming needed):** cross-domain digital twin and sensor data integration
- [ ] **Bonus:** I completed both tracks


---

## Track B – advanced

### Exercise B1: Cross-domain digital twin

**Result**

![Exercise B1 result](figures/track-b/3D scene.tiff)
![Exercise B1 result](figures/track-b/buildings_gas m3 yr.tiff)
![Exercise B1 result](figures/track-b/BAG viewer compare building.png)

_Optional: link to your code, an output file or an online result._

**Reflection**

- **What did you do?**
In this exercise, I created a neighbourhood-scale digital twin of Twekkelerveld, Enschede by combining open geospatial datasets from different sources. I used Python and the geospatial libraries GeoPandas, Shapely and Rasterio to retrieve, process and integrate data from CBS, BAG, 3D BAG, AHN and OpenStreetMap.
First, I defined the neighbourhood boundary based on CBS data and used EPSG:28992 as the common coordinate reference system for spatial analysis. Next, I created a building-level dataset by joining BAG building footprints, residential units and 3D BAG building attributes using the common building identifier (pand_id). I also worked on three key urban domains: energy, ecology and mobility. These comprised estimating building energy demand and rooftop solar potential, deriving tree-canopy information from AHN elevation data, and analysing proximity to public transport and EV charging facilities. Lastly, I merged the outputs into a GeoPackage and used QGIS to inspect, visualise and explore the neighbourhood in 2D and 3D.

- **What did you struggle with, and how did you solve it?**
The main challenges were integrating datasets from different providers. One of the specific challenges was the raster processing, especially using AHN DSM and DTM data for extracting tree-canopy information. I struggle with 3D visualization also, later I have completed. 

- **How useful is it for your own digital twin? Will you use it in your final?**
The exercise is very useful for my intended 3D city digital twin, as it shows how different urban datasets can integrate into a common spatial framework. The building-level integration approach lays down the basis for coupling physical building information to energy, environmental and mobility indicators. I plan to apply this approach to my final digital twin project. Specifically, I want to enhance the building-level model with additional remote sensing data, 3D building information and GeoAI-based analysis. The exercise also made me realise that a digital twin should not only provide a 3D visualisation but should connect reliable datasets, indicators and analytical outputs.


### Exercise B2: Sensor data integration

**Result**

![Exercise B2 result](figures/track-b/sensor_twin.png)
![Exercise B2 result](figures/track-b/sensor_twin_alnternative.png)
![Exercise B2 result](figures/track-b/sensor-twin_static.png)

_Optional: link to your code, an output file or an online result._

**Reflection**

- **What did you do?**
For this exercise, I created a sensor-based geographic digital twin using real-time environmental sensor data from the RIVM Samen Meten platform. The case study used measurement box SMC_19460 in Enschede, Thing ID 12324 and temperature Datastream ID 55965. The sensor information identified a Sensirion SHT31 temperature sensor with measurements in degrees Celsius.
I reviewed the structure of sensor information in the RIVM SensorThings API, where Things, Datastreams and Observations are the main elements. I then used Python, FastAPI and HTTPX to retrieve and organise the sensor information through a local backend. I displayed and styled the dashboard using HTML and CSS, fetched and updated the data with JavaScript, and showed the sensor location on a map using Leaflet with OpenStreetMap. The application combined the sensor location, most recent temperature reading, observation history and source information into a single web-based interface. I also checked the configuration options for data-refresh intervals, temperature thresholds and observation freshness, and got to know how the application could be adapted to another sensor.

- **What did you struggle with, and how did you solve it?**
The main challenges were to understand the structure of SensorThings API and to connect the backend with the frontend. First, it was necessary to differentiate between a Thing, which is the measurement box, a Datastream, which is a specific measured variable and an Observation, which is an individual measurement. I also had some difficulty setting up the python environment, installing the required libraries and organising the project files. I created a separate project environment, installed the necessary dependencies and tested the application step by step to solve those issues. Another big challenge was to figure out how the API data could be passed through FastAPI and displayed correctly with JavaScript. I went through the process of checking the API responses, testing the backend endpoint, and inspecting browser requests.
- **How useful is it for your own digital twin? Will you use it in your final?**
This exercise is particularly helpful for my future digital twin as it introduces the dynamic aspect of a digital twin. However, static geospatial datasets do not have environmental conditions information that is updated regularly. Mapping these observations onto a geographic interface shows how a digital twin can model the object’s location in physical space, as well as the changing state of the object over time.
I would like to take this approach, and implement it in my final digital twin, linking observations from environmental sensors like temperature and potentially air quality to a 3D urban model. This could help to explore environmental conditions across neighbourhoods and support more informed urban planning. I will be able to reuse the techniques for API-based data retrieval, back-end development and web-mapping from this exercise. Overall, this exercise provides an important basis for a more dynamic and interactive digital twin, integrating 3D geospatial information, environmental monitoring and analysis based on GeoAI.


