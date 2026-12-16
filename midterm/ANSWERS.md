# Midterm Assignment – Answer Sheet

**Student name:** Prosenjit Barman
**Date:** 16-12-2026

## Preparation: existing Digital Twins

### Example 1: _name of the Digital Twin_
### N-LUMIT: Neighbourhood Land-Use, Mobility & Intelligent Transport Twin   

**Link for access:** _URL_

| Question | Answer |
| --- | --- |
| What is the goal of the Digital Twin? | _Your answer here.
Design and develop a neighbourhood-scale digital twin prototype that integrates 3D building information, land-use characteristics, multimodal transport networks, and available traffic and public transport information to support neighbourhood planning and mobility-related decisions.

| What questions can it answer? | _Your answer here._ |
What happens when we change neighbourhood land use and building density through residential infill or mixed-use development and reallocate street space, and how do these changes interact with transport conditions, including road congestion and public transport performance, to affect multimodal accessibility and neighbourhood liveability?

| What is positive? | _Your answer here._ |
The proposed N-LUMIT project has a clear research focus and a manageable study area, Afrikaanderwijk in Rotterdam. It combines 3D building information, land-use analysis, multimodal accessibility and ITS-related data in a single digital twin framework. The prototype is technically feasible, scalable and potentially useful for sustainable neighbourhood planning thanks to the use of open datasets and interoperable technologies such as PostGIS, Python, OGC API Features and MapLibre.

| What would you have done differently? | _Your answer here._ |
I would have focused initially on static and openly available transport data rather than depending on real-time ITS feeds, whose availability and reliability may be uncertain. I would have developed a small working prototype first, integrating 3D buildings, land use and mobility indicators, before adding scenario modelling and advanced functionalities.

| Who are the target audience and stakeholders? | _Your answer here._ |
The main user will be a municipal spatial planning and mobility planner at Gemeente Rotterdam. The potential user could be in the fields of neighbourhood development, mobility planning, public space allocation or transport network management.

| How are outcomes measured? | _Your answer here._ |
Outcomes will be measured by evaluating the completeness and functionality of the N-LUMIT prototype and comparing baseline conditions with the proposed planning scenarios. Key performance indicators will include building density (FSI), land-use mix, walking and cycling accessibility, road travel time and public transport delay.

### Example 2: _name of the Digital Twin_

**Link for access:** _URL_

| Question | Answer |
| --- | --- |
| What is the goal of the Digital Twin? | _Your answer here._ |
| What questions can it answer? | _Your answer here._ |
| What is positive? | _Your answer here._ |
| What would you have done differently? | _Your answer here._ |
| Who are the target audience and stakeholders? | _Your answer here._ |
| How are outcomes measured? | _Your answer here._ |

## 1. Decision Making

### 1.1 Your study case

**Study case:** _Your answer here._
The study area is the Afrikaanderwijk, a CBS-defined neighbourhood in the district of Feijenoord in Rotterdam, the Netherlands.
Afrikaanderwijk is a rather small and dense urban neighbourhood. Published CBS-derived 2025 figures show approximately 8,640 residents and 3,749 homes, which affords a setting suitable for studying the relationship between urban density, land-use patterns and mobility infrastructure.

There are three reasons to choose this:
1. Urban characteristics: Its compact and dense urban form provides opportunities to explore building density, land-use combination, pedestrian and cycling accessibility and the distribution of public space.
2. Data availability: Access to data on buildings, topography, neighbourhood and transport network from Dutch national geospatial infrastructures.
3. Research relevance: A TU Delft DigiTwins4PEDs dataset is available for a Rotterdam case study in the broader Feijenoord area. It contains inputs and outputs for building energy simulation and CityGML/Energy ADE information. This provides a relevant reference for research on a neighbourhood-scale digital twin.

**What is your Digital Twin goal?**

_Your answer here._
Design and develop a neighbourhood-scale digital twin prototype that integrates 3D building information, land-use characteristics, multimodal transport networks, and available traffic and public transport information to support neighbourhood planning and mobility-related decisions.
The proposed prototype will investigate how changes in building density, land-use mix and street-space allocation may influence multimodal accessibility and transport performance. 

**What questions can your Digital Twin answer?**

- _Your answer here._
What happens when we change neighbourhood land use and building density through residential infill or mixed-use development and reallocate street space, and how do these changes interact with transport conditions, including road congestion and public transport performance, to affect multimodal accessibility and neighbourhood liveability?

**Who are your target audience and stakeholders?**

Add one row for each stakeholder.

| Stakeholder | Who are they? | What would make them happy? | What do they demand from a Digital Twin? | Geoinformation literacy (low / medium / high) | Domain knowledge of the theme (low / medium / high) |
| --- | --- | --- | --- | --- | --- |
| _Name_ | _Your answer here._ | _Your answer here._ | _Your answer here._ | _Level and short reason_ | _Level and short reason_ |

| Stakeholder | Who are they? | What would make them happy? | What do they demand from a Digital Twin? |
|---|---|---|---|
| **Municipal urban planners** | Spatial planning and urban development departments of Gemeente Rotterdam. | Better land-use decisions, sustainable neighbourhood development and evidence-based planning. | 3D building visualisation, land-use indicators, development scenarios and clear planning-support tools. |
| **Transport and mobility planners** | Municipal mobility, road and public transport planning departments. | Improved accessibility, reduced travel times and better integration of transport modes. | Walking, cycling and public transport networks, accessibility analysis, traffic information and scenario comparison. |
| **ITS and traffic management authorities** | Traffic operators and transport-system management organisations. | Improved traffic flow, reliable public transport and better understanding of network performance. | Time-stamped traffic information, transport performance indicators and simulated ITS interventions. |
| **Local residents and communities** | Residents, neighbourhood organisations and local community groups in Afrikaanderwijk. | Safer streets, accessible public transport, improved public spaces and a better living environment. | Understandable visualisations, transparent planning scenarios and information about potential neighbourhood impacts. |
| **Data providers and technical organisations** | CBS, Kadaster, PDOK, NDW, OpenStreetMap and public transport data providers. | Appropriate data use, attribution, interoperability and responsible reuse. | Standardised data services, metadata, data quality information and compliance with licensing conditions. |
| **Researchers and academic institutions** | Urban planning, GIS, GeoAI and digital twin researchers. | Reproducible analysis, research collaboration and opportunities for further innovation. | Accessible datasets, documented methodologies, analytical models, scenario outputs and interoperable services. |


**Summary of the user requirements: what are the expected outcomes and measurements?**

_Note_: this is not related to the performance of the Digital Twin nor to the quality of your work. Think of what are the users expectations and what are the things they want to see in the Digital Twin.

_Your answer here._
The prototype should be able to:
1.	Display the neighbourhood boundary, buildings, land-use surfaces and transport infrastructure.
2.	Visualise available 3D building representations and building-height information.
3.	Display walking, cycling and road networks.
4.	Represent public transport stops, routes and scheduled services.
5.	Calculate selected walking, cycling and public transport accessibility indicators.
6.	Allow users to compare baseline and alternative planning scenarios.
7.	Present outputs through an interactive map, KPI charts and information panels.
8.	Communicate data provenance, assumptions, uncertainty and limitations.


**How will you measure these outcomes?**

Define a few SMART indicators. Each indicator must be Specific, Measurable, Achievable, Realistic and Timely.

| Indicator name | Description | Unit of measurement | Frequency |
| --- | --- | --- | --- |
| _Example: Shaded sidewalks_ | _Sidewalk in shade at 15:00, measured with a 3D GIS shadow analysis._ | _% of sidewalk length_ | _Monthly_ |
| _Indicator 1_ | _Your answer here._ | _Your answer here._ | _Your answer here._ |
| _Indicator 2_ | _Your answer here._ | _Your answer here._ | _Your answer here._ |

Add as many indicators as you need.

| Indicator name | Description | Unit of measurement | Frequency |
|---|---|---|---|
| **Building footprint and development intensity** | Measure the total building footprint and estimated Gross Floor Area (GFA) and Floor Space Index (FSI) to show the intensity of built development in Afrikaanderwijk. | m² of building footprint; m² GFA; FSI (ratio) | Baseline and annually or per scenario |
| **Land-use mix** | Measure the distribution and diversity of land-use functions, such as residential, commercial, mixed-use and public facilities. | % of area by land-use class; land-use mix index | Baseline and per scenario |
| **Green and public-space availability** | Measure the share of neighbourhood area occupied by green spaces and public spaces to help planners understand the availability of open space. | % of total neighbourhood area | Baseline and annually or per scenario |
| **Walking and cycling accessibility** | Measure the share of residents or selected destinations reachable within 10- and 15-minute walking and cycling travel times using the street network. | % of residents or destinations within the catchment | Baseline and per scenario |
| **Public transport accessibility** | Measure the number or share of residents and key destinations within a defined walking distance or travel time of public transport stops and stations. | % of residents/destinations; walking minutes or metres | Baseline and per scenario |
| **Road travel time and observed speed** | Measure available travel times and observed speeds along selected road corridors to identify variations in traffic conditions. | Minutes per corridor; km/h | By available observation period (e.g. hourly or daily) |
| **Public transport service conditions** | Compare scheduled and, where available, real-time transit headways and delays to identify differences in service conditions. | Minutes of delay; minutes between services | Per available GTFS/GTFS-RT update or service period |
| **Scenario-based accessibility change** | Compare baseline and proposed land-use, street-space or transport scenarios to show how accessibility and mobility conditions may change. | Percentage change (%); minutes gained or lost | For each scenario comparison |


## 2. Collection and Interactions

### 2.1 Data needs

Explain which data you need, whether it is available, and whether it is open source or proprietary.

| Data needed | Purpose in the Digital Twin | Available? (yes / no / partly) | Open source or proprietary | Source and link | How you will collect or access it |
| --- | --- | --- | --- | --- | --- |
| _Dataset_ | _Your answer here._ | _Your answer here._ | _Your answer here._ | _Your answer here._ | _Your answer here._ |

Add as many datasets as you need.

| Data needed | Purpose in the Digital Twin | Available? (yes / no / partly) | Open source or proprietary | Source and link | How you will collect or access it |
|---|---|---|---|---|---|
| **CBS neighbourhood boundary (Wijk- en Buurtkaart)** | Define the official boundary of Afrikaanderwijk and provide the spatial reference for neighbourhood-level analysis. | Yes | Open data – CC BY 4.0 (check the selected product/version) | [CBS Wijken en Buurten – PDOK](https://www.pdok.nl/ogc-apis/-/article/cbs-wijken-en-buurten) | Access the CBS OGC API Features or download the neighbourhood boundary. Select Afrikaanderwijk and save the geometry for GIS processing. |
| **3D building models (3D BAG)** | Visualise buildings in 3D and obtain building geometry, height and Level of Detail (LoD) information. Support building footprint and estimated development-intensity analysis. | Yes | Open data – CC BY 4.0 | [3D BAG Download](https://3dbag.nl/en/download) | Download the relevant Rotterdam tiles in CityJSON or GeoPackage format, or use the available 3D web services. |
| **Large-scale topography (BGT)** | Identify buildings, roads, water, vegetation and public-space surfaces. Support land-use and public-space analysis. | Yes | Open data – CC BY 4.0 (verify the selected dataset record) | [PDOK BGT services](https://www.pdok.nl/ogc-apis/-/article/basisregistratie-grootschalige-topografie-bgt) | Use the BGT download service or OGC API Features to retrieve features within the study-area boundary. |
| **Road and active-mobility network (OpenStreetMap)** | Develop walking and cycling networks, analyse network connectivity and calculate travel-time accessibility. | Yes | Open data – ODbL 1.0 | [OpenStreetMap](https://www.openstreetmap.org/) / [Copyright and licence](https://www.openstreetmap.org/copyright) | Download the Rotterdam road network using Geofabrik or an OSM extraction tool. Filter road, footway, cycleway and pedestrian features for network analysis. |
| **Public transport schedules (GTFS)** | Identify public transport stops, routes, trips and scheduled services. Calculate walking access to stops and public transport connectivity. | Yes, subject to access to the relevant collection | Open data – CC0 conditions are stated for relevant OV Data source data; verify the selected collection | [OV Data / REISinformatiegroep](https://reisinformatiegroep.nl/ndovloket) / [NDOV data portal](https://data.ndovloket.nl/) | Register for the required OV Data collection if necessary, accept the access conditions and download the available GTFS files. Extract Rotterdam-area stops, routes and schedules. |
| **Real-time public transport information (GTFS-RT)** | Explore vehicle positions, trip updates and service disruptions. Support analysis of actual service conditions where coverage is available. | Partly | Feed-specific conditions; do not assume a universal open licence | [NDOV data portal](https://data.ndovloket.nl/) / [OpenOV](https://openov.nl/) | Check available feeds and whether the required Rotterdam operators and services are covered. Treat this as optional input rather than a core dependency. |
| **Road traffic information (NDW)** | Examine available road speeds, traffic intensity and corridor travel times to describe traffic conditions. | Yes, subject to location and measurement coverage | Open data – generally CC0 1.0 unless a specific dataset states otherwise | [NDW Open Data](https://opendata.ndw.nu/) / [NDW documentation](https://docs.ndw.nu/) | Download available traffic-speed and travel-time observations or use the relevant NDW services. Filter observations for selected roads and corridors around Afrikaanderwijk. |
| **Historical traffic data (NDW Dexter)** | Compare historical traffic speeds, intensities and travel times to understand variations in road traffic conditions. | Partly | Public-sector data; access to Dexter may require an account or request | [NDW Dexter](https://www.ndw.nu/applicaties/dexter) | Check access requirements with NDW. If access is granted and suitable data are available, export observations for selected corridors. |
| **Rotterdam municipal open data** | Supplement the model with local information about infrastructure, public space, traffic and other neighbourhood conditions. | Partly – depends on the specific dataset | Open data where published; check individual dataset conditions | [Rotterdam Open Data](https://data.rotterdam.nl/) | Search the municipal portal for relevant spatial and transport datasets. Download available files or access published services and check each dataset's licence. |
| **Population and household statistics (CBS)** | Provide neighbourhood demographic context and support accessibility analysis by relating transport access to population and households. | Yes | Open data – generally CC BY 4.0 for relevant CBS products | [CBS StatLine Open Data](https://www.cbs.nl/en-gb/our-services/open-data/statline-as-open-data) | Retrieve relevant population and household statistics through the CBS StatLine API or download tables. Join statistics to neighbourhood codes where available. |

## Important access and licensing considerations

1. **CBS boundaries and statistics:** Check the selected Wijk- en Buurtkaart year. Boundary geometry and statistical attributes may not be released at the same time or in the same service. If necessary, use the latest suitable boundary version and a compatible CBS statistics year.
2. **3D BAG:** The dataset is available under CC BY 4.0. Include the attribution: *© 3DBAG by tudelft3d and 3DGI*, link to the licence and indicate modifications. Downloading only the tiles covering the study area is more practical than downloading the complete national dataset.
3. **BGT:** Check the licence in the government record for the exact BGT product or service. Where CC BY 4.0 applies, provide attribution to Kadaster and identify modifications.
4. **OpenStreetMap:** OSM is licensed under ODbL 1.0. Provide attribution to OpenStreetMap contributors and consider the share-alike requirements when distributing an adapted database.
5. **Public transport data:** OV Data/NDOV provides Dutch public transport data, but some collections require registration and acceptance of access conditions. Check the selected collection's licence and terms. GTFS-RT availability and conditions may differ by feed.
6. **NDW traffic data:** NDW open data is generally provided under CC0 1.0 unless a specific dataset has different conditions. Historical data through Dexter may require separate access.
7. **Rotterdam Open Data:** The municipal portal contains datasets with dataset-specific metadata and conditions. Confirm that the required traffic or neighbourhood information exists before relying on it.


## 3. Process and Analysis

### 3.1 How can the data interact with each other?

_Your answer here._
Layer 1: Data Sources and External Services Consumed
The prototype will use the following datasets and services:
Spatial and building information
•	CBS Wijken en Buurten through the PDOK OGC API Features service for the official neighbourhood boundary and available statistical attributes.
•	3D BAG for 3D building geometry, height and building attributes. LoD1.2 will be used as the initial representation, with LoD2.2 considered if needed.
•	PDOK BGT for detailed topographic features, including buildings, roads, water and other public-space surfaces.
•	OpenStreetMap for road, walking and cycling networks and selected points of interest.
Transport information
•	National GTFS data available through the OVapi ecosystem for public transport stops, routes, trips and schedules.
•	GTFS-RT vehicle positions and trip updates through an accessible public feed, if its terms and reliability are suitable.
•	NDW open data for available traffic observations, such as road speeds and other relevant traffic information.
Population and contextual information
•	CBS neighbourhood statistics for population and household context.
•	TU Delft DigiTwins4PEDs Rotterdam dataset as supplementary research material for understanding existing 3D city-model and building-energy applications in the Feijenoord area.
Layer 2: Data Storage
PostgreSQL with PostGIS will be used as the central spatial database.
Proposed database tables include:
•	neighbourhood_boundary: CBS neighbourhood geometry.
•	buildings_3d: Building footprints, heights, LoD and attributes.
•	landuse_bgt: BGT surface objects and land-use-related classes.
•	network_edges: Road, walking and cycling network features.
•	transit_stops: Public transport stop locations.
•	transit_routes: Public transport route and service information.
•	its_telemetry: Available time-stamped road and transit observations.
•	scenario_parameters: User-defined planning interventions.
•	scenario_runs: Calculated indicators and scenario outputs.
All spatial datasets will be transformed into a common projected coordinate reference system suitable for Rotterdam. 



### 3.2 How can you process the data?

_Your answer here._
Python will be used for spatial data preparation, network analysis and scenario calculations.
Three analytical components will be developed:
A. Land-use and building analysis
Building footprints, height information and available functional attributes will be used to estimate building intensity, floor-area characteristics and land-use mix. GFA and FSI will only be calculated where the required height, floor-count and floor-area assumptions are documented.
B. Multimodal mobility analysis
OSM networks and GTFS information will be used to analyse walking, cycling and public transport accessibility. The analysis will calculate selected 10- and 15-minute accessibility indicators using defined travel-speed and service assumptions.
C. Traffic and scenario analysis
Available NDW or municipal traffic observations will be used to describe road travel-time or speed conditions. A simple link travel-time scenario model will be developed to investigate how assumed changes in network conditions influence accessibility.
Layer 4: Services Provided
The prototype will provide standardised access to selected processed spatial information and scenario outputs.



### 3.3 Flowchart

Show the relationships and processes that need to occur in your Digital Twin. Save an image in `figures/` or write the flowchart in [Mermaid](https://docs.github.com/en/get-started/writing-on-github/working-with-advanced-formatting/creating-diagrams).

<!-- Uncomment and update this line to show your image:
![Flowchart of the Digital Twin](figures/methodlogy_workflow.png)
-->

### 3.4 Methods and tools

| Step | Method | Tool | Why this choice? |
|---|---|---|---|
| Study-area definition | Select the official Afrikaanderwijk neighbourhood boundary and define a separate buffer or network-analysis extent for nearby transport connections. | CBS Wijk- en Buurtkaart; PDOK; QGIS | CBS provides an authoritative neighbourhood boundary. QGIS supports boundary selection, map preparation and creation of a separate analysis extent. |
| Data acquisition | Retrieve building, topographic, road-network, public transport, population and available traffic datasets. | PDOK, 3D BAG, BGT, OpenStreetMap, GTFS/NDOV, CBS, NDW; Python | These sources provide the core spatial and transport information required for the prototype. Python can automate downloads and data access where services permit. |
| Data inspection | Review data formats, coordinate reference systems, attributes, spatial coverage, dates and licence conditions. | QGIS; Python (GeoPandas; Rasterio where relevant); dataset metadata | Early inspection identifies missing attributes, incompatible formats and coverage limitations before integration. |
| Spatial preprocessing | Clean, filter, clip and reproject datasets to a common coordinate reference system (EPSG:28992). | Python (GeoPandas, Shapely); QGIS; GDAL | These tools support reproducible spatial processing and ensure that datasets can be overlaid and analysed consistently. |
| Spatial database development | Store and organise building, land-use, public-space, network and transport datasets in a central spatial database. | PostgreSQL with PostGIS | PostGIS supports spatial storage, queries, joins and integration of multiple vector datasets. |
| 3D building and land-use analysis | Combine 3D BAG building geometry and attributes with BGT surface information to derive building footprints, height, estimated GFA/FSI where data allow, land-use patterns and green/public-space indicators. | Python (GeoPandas, Shapely); PostGIS; QGIS; 3D BAG; BGT | These tools support building and surface analysis. GFA and FSI will be estimated only where floor information or clearly documented assumptions are available. |
| Walking and cycling network analysis | Prepare the OSM street and active-mobility network; calculate network-based travel times and 10-/15-minute catchments. | OpenStreetMap; Python (OSMnx, NetworkX); QGIS | OSM provides the network data, while OSMnx and NetworkX support network construction, routing and accessibility analysis. |
| Public transport accessibility | Process GTFS stops, routes, trips and schedules; connect stops to the walking network and assess access to public transport. | GTFS/NDOV; Python (Pandas, GeoPandas); OSMnx; PostGIS | GTFS provides scheduled service information and can be linked spatially to the pedestrian network to assess stop accessibility. |
| Traffic and transit-condition analysis | Inspect available NDW traffic observations and, if accessible, GTFS-RT information. Summarise observed speeds, travel times or transit delays where coverage is adequate. | NDW services; GTFS/GTFS-RT; Python (Pandas, GeoPandas) | These sources can provide observed or real-time conditions. Their use depends on availability, temporal coverage and feed conditions; missing information will not be assumed. |
| Baseline indicator calculation | Calculate building, land-use, green/public-space, walking/cycling and public transport accessibility indicators for the existing neighbourhood. | Python; PostGIS; QGIS | Python and PostGIS enable repeatable calculations, while QGIS supports spatial checking and thematic mapping. |
| Scenario modelling | Compare the baseline with land-use/building infill or mixed-use development and street-space reallocation scenarios. Apply documented assumptions and update relevant spatial indicators and network travel times. | Python; PostGIS; OSMnx/NetworkX; QGIS | These tools allow transparent, reproducible scenario calculations. Scenario outputs will be identified as simulated rather than observed conditions. |
| Data publication | Publish selected spatial layers and scenario outputs through interoperable web services. | pygeoapi or GeoServer; OGC API Features | These services can expose selected geospatial layers for use by the web interface and other compatible clients. |
| Web visualisation | Build an interactive neighbourhood dashboard with 2D/3D building views, land-use and mobility layers, scenario selection and indicator comparisons. | MapLibre GL JS; web technologies; published geospatial services | MapLibre supports interactive web mapping and can display spatial layers and scenario results in a browser. |
| Testing and review | Check data integration, map layers, indicator calculations, scenario comparisons and whether the interface presents information clearly for planning users. | QGIS; Python; PostGIS; web browser; documented test cases | These checks help identify data and workflow issues and ensure that the prototype communicates the intended planning information. |



## 4. Insights

### 4.1 UI mockup

Create the mockup by hand, in Figma or with a similar tool, and save an image in `figures/`.

<!-- Uncomment and update this line to show your image:
![UI mockup of the Digital Twin](figures/Digital_Twin_interface.png)
-->

### 4.2 User interaction and expected outcomes

**How does the user interact with the Digital Twin?**

_Your answer here._
The interface we propose is a web-based dashboard for neighbourhood planning.
The main map will show 3D buildings, land-use surfaces, street infrastructure and public transport connections. A side panel will show selected building and neighbourhood indicators.
The user can toggle between the baseline and the proposed land-use, street-space and public transport interventions through scenario controls. A KPI section will show a comparison of selected indicators like building density, land-use mix, walking/cycling accessibility, road travel time and transit delay.



**What are the expected outcomes?**

_Your answer here._

| **Expected output** | **What users will be able to see or understand** |
|---|---|
| **Interactive 3D neighbourhood model** | A spatial representation of Afrikaanderwijk showing buildings, land-use patterns and public-space characteristics. |
| **Integrated land-use and building information** | Building footprints, building heights, estimated Gross Floor Area (GFA), Floor Space Index (FSI) where data permit, land-use distribution and green/public-space share. |
| **Multimodal mobility visualisation** | Walking and cycling networks, public transport stops, routes and scheduled services. |
| **Accessibility maps** | Areas and destinations reachable within 10- and 15-minute walking and cycling travel times, alongside accessibility to public transport stops and stations. |
| **Traffic-condition overview** | Available road speeds and corridor travel times, with public transport delays or headway information included only where suitable data are available. |
| **Scenario comparison dashboard** | Visual comparison of existing neighbourhood conditions with proposed land-use development and street-space reallocation scenarios. |

