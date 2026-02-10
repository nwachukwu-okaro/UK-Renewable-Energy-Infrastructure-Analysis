# Project Overview
This project visualizes the spatial distribution and capacity of renewable energy infrastructure across the United Kingdom. Utilizing the Renewable Energy Planning Database (REPD), the dashboard maps various technologies—including wind, solar, and battery storage—to identify regional clusters and capacity trends. 

# 2. Key Objectives

**Spatial Distribution:** Map the density of renewable energy sites across England, Scotland, Wales, and Northern Ireland. 


**Technology Diversification:** Categorize sites by type (Onshore/Offshore Wind, Solar PV, Biomass, etc.). 


**Capacity Analysis:** Use proportional symbology to represent the power output (MW) of individual installations. 

# 3. Step-by-Step Technical Approach
**Phase I:** Data Acquisition & Pre-processing

Sourcing: Acquired the Renewable Energy Planning Database (REPD) sample dataset containing site coordinates, technology types, and capacities. 


Data Cleaning: Cleaned the attribute table to ensure uniform naming conventions for technologies like "Solar Photovoltaic" and "Advanced Conversion Technologies." 

**Phase II:** Geographic Visualization

Base Map Selection: Applied a "World Hillshade" and light-themed topographic base map to ensure the colorful data points remained the primary focus for the viewer. 


Coordinate Transformation: Projected the data accurately to ensure correct placement across the UK landmass and the North/Celtic Seas. 

**Phase III:** Symbology & Design

Categorical Mapping: Assigned unique color hex codes to 10+ energy types (e.g., Red for Solar, Blue for Wind, Purple for Battery) to allow for instant visual differentiation. 


Proportional Scaling: Implemented graduated symbols where the circle size corresponds to the energy capacity, ranging from 0.15 MW to 1,800 MW. 


Cartographic Elements: Added a scale bar (miles/km), north arrow, and a detailed legend for professional readability. 

# 4. Key Insights from the Map

Solar Dominance in the South: A high density of Solar Photovoltaic sites (red) is concentrated in Southern England. 


Wind Power Hubs: Significant Onshore and Offshore wind clusters are visible in Scotland and the North Sea. 


Emerging Tech: The map identifies specialized installations such as Hydrogen and Anaerobic Digestion scattered across the Midlands.
