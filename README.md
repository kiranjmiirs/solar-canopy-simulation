# Solar Canopy Simulation for Pond Evaporation Mitigation

This repository contains Python-based spatial modeling scripts designed to simulate 3D tree canopy shadows over open water bodies. The primary objective of this model is to optimize tree planting layouts around ponds in Assam to maximize shade coverage and reduce water evaporation.

## Overview
Reducing evaporation in agricultural and estate ponds requires a careful balance of ecological engineering. This model allows for the procedural generation of planting layouts (earthwork beds and perimeter planting) and simulates the exact solar physics of mature tree canopies throughout the day and year.

By parameterizing the layout angles, the model helps evaluate the trade-offs between **maximizing solar shading** and **creating aerodynamic baffles** against warm prevailing winds.

## The Physics Model: Pure Floating Ellipses
The model treats mature trees not as solid blocks from the ground up, but as 3D spherical canopies suspended on bare trunks. This is a critical distinction for accurately calculating early morning and late afternoon shade gaps.

* **Canopy Geometry:** The model assumes a mature tree with a 10m diameter crown (5m radius) suspended at a central height of 10m.
* **Solar Projection:** Using the `pvlib` library, we calculate the precise solar elevation ($\alpha$) and azimuth for the specific latitude and longitude in Assam for any given hour.
* **Shadow Ellipse:** The shadow cast by the spherical canopy onto the flat water surface is projected as an ellipse. The distance from the trunk to the center of the shadow is determined by:
  $$Distance = \frac{H_c}{\tan(\alpha)}$$
  where $H_c$ is the height of the canopy center. 
* **Detached Shadows:** At low solar elevations (e.g., dawn/dusk), the shadow detaches from the trunk base and is cast far across the water, accurately allowing sunlight to pass *underneath* the canopy.

![Upload your hourly_shadow_animation_corrected.gif here]

## Layout Optimization Parameters
The model dynamically generates tree planting grids based on customizable parameters. The most critical parameter is the `ingress_angle_deg`, which rotates the internal earthwork beds.

### 1. The 0° Layout (East-West)
* **Focus:** Maximum shade generation.
* **Mechanism:** Beds run perfectly horizontal (East-West). Because the sun predominantly travels through the southern sky in the Northern Hemisphere, this layout casts the thickest, most continuous shadow bands across the open water gaps directly to the North.

### 2. The 135° Layout (North-West to South-East)
* **Focus:** Wind baffling & aerodynamic disruption.
* **Mechanism:** Beds are angled to sit perpendicular to warm prevailing winds coming from the North-East. While this sacrifices some pure shade efficiency compared to the 0° layout, it creates a physical barrier that breaks up wind currents, reducing wind-driven evaporation.

![Upload your 135 degree cumulative heatmap here]

## Key Evaluation Metric: Open Water Day Shadow Index
To quantitatively compare layouts, the model calculates the **Day Shadow Index**, which represents the percentage of daylight hours a specific 0.5m x 0.5m pixel of water spends in the shade.

To ensure accuracy, the physical extent of the tree crowns (the 5m radius circles) is mathematically masked out of the final calculation. This prevents the area *directly under the leaves* from artificially inflating the score. The final spatial mean represents the **true cast-shadow efficiency over the open water gaps**.

## Libraries and Dependencies
To run these scripts, you will need a Python environment (like Google Colab or Jupyter) with the following libraries installed:
* `geopandas`
* `shapely`
* `rasterio`
* `pvlib`
* `matplotlib`
* `numpy`
* `pandas`

## Usage
The scripts in this repository are broken down into layout generation, hourly animation rendering, and cumulative spatial mean calculations. Adjust the `ingress_angle_deg` and `date_to_simulate` variables at the top of the scripts to test different geographic configurations and seasonal sun angles.
