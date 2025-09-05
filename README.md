## 2023 Biostatistics Master of Science in Public Health Program Capstone

**Project Title:** Detecting Space-Time Clusters of Crowdsourced Smell Reports in Pittsburgh  
**Timeframe:** October 2022 – April 2023  
**Institution:** Department of Biostatistics and Bioinformatics, Rollins School of Public Health, Emory University  

---

## Project Overview

This project focused on analyzing odor pollution in Pittsburgh using crowdsourced smell reports collected through the **Smell MyCity** mobile application. Residents could submit smell intensity ratings and descriptive notes, which provided valuable spatio-temporal data on environmental quality.

The project integrated **geospatial visualization**, **space-time statistical analysis**, and **interactive dashboards** to better understand odor pollution clusters and their potential public health implications.

---

## Methods

- **Data Collection:**  
  Used smell reports from Smell MyCity (January 2023) containing geographic coordinates, timestamps, and textual smell descriptions.  

- **Visualization Dashboard (Tableau):**  
  Developed an interactive dashboard to visualize odor intensity across Pittsburgh neighborhoods.  
  👉 [View Dashboard](https://public.tableau.com/views/Smell_Reports/Dashboard1?:language=en-US&publish=yes&:sid=&:redirect=auth&:display_count=n&:origin=viz_share_link)

- **Space-Time Scan Statistics (SaTScan):**  
  Applied the Bernoulli model in SaTScan to detect significant odor clusters in both space and time.  

- **Statistical Mapping in R:**  
  - Imported SaTScan results into **R** to generate 2D spatial cluster maps.  
  - Utilized the **`rgl`** package to construct 3D space-time visualizations of odor clusters.  

---

## Key Findings

- Identified statistically significant odor clusters in **southern Pittsburgh** during January–February 2023.  
- Strong smell clusters were dominated by descriptors such as *industrial, sulfur, rotten eggs, chemical, and acrid*.  
- The largest detected cluster lasted for **16 days**, highlighting persistent odor issues in specific neighborhoods.  
- Results confirmed that the **southern region of Pittsburgh** consistently experienced higher odor intensities.  

---

## Poster

![Poster](capstone_poster.png)

---

## References

1. [Smell MyCity App](https://smellmycity.org/)  
2. Leitner M, Helbich M. Impact of Hurricanes on Crime: A Spatio-temporal Analysis in the City of Houston, TX. *Cartography and Geographic Information Science*. 2011; 37: 214–22.  
3. Gelfand AE, Diggle P, Guttorp P, Fuentes M, eds. *Handbook of Spatial Statistics*. CRC Press; 2010.  
4. Waller L. *Point Process Models and Methods in Spatial Epidemiology*. 2017.  
5. Kulldorff M. A spatial scan statistic. *Commun Stat: Theory Methods*. 1997; 26(6):1481–1496.  
6. [SaTScan Software](https://www.satscan.org/)  
7. Kulldorff M. Information Management Services, Inc. Software for the spatial and space-time scan statistics.  

---

## Skills & Tools

- **Tableau** (interactive dashboard design)  
- **SaTScan** (spatial and space-time scan statistics)  
- **R / rgl package** (2D and 3D geospatial visualization)  
- **Public Health Informatics** (environmental data analysis, exposure assessment)  
