# 3D Ocean Trench Bathymetric Diorama

A 3D cartographic cross-section ("block diorama") created in **ArcGIS Pro**, visualizing deep-sea bathymetry and major pelagic ocean depth zones from the upper twilight waters down to the hadal trenches.

📄 **[View Full High-Resolution Map (PDF)](./Exports/3D-diorama-of-ocean.pdf)**

---

## Preview

[![3D Ocean Trench Bathymetric Diorama](./Exports/3D-Diorama-of-Ocean.png)](./Exports/Exports/3D-Diorama-of-Ocean.pdf)

*(Click the preview above or use the PDF link to inspect the vector labels and terrain shading in full detail.)*

---

## Ocean Depth Zones Depicted

This visualization illustrates the vertical transition across three major deep-ocean zones:

| Zone Label | Oceanographic Zone | Typical Depth Range | Key Characteristics |
| :--- | :--- | :--- | :--- |
| **TWILIGHT** | Mesopelagic Zone | 200 m – 1,000 m | Faint sunlight penetrates; rapid temperature drop (thermocline) and steep continental slope drop-offs. |
| **ABYSS** | Abyssopelagic Zone | 4,000 m – 6,000 m | Complete darkness, near-freezing temperatures, immense hydrostatic pressure, and vast abyssal plains/ridges. |
| **TRENCHES** | Hadalpelagic Zone | 6,000 m – 11,000 m | Deepest subduction trenches on Earth, characterized by extreme pressure and steep tectonic walls. |

---

## Cartographic & GIS Workflow (ArcGIS Pro)

This 3D block diagram was constructed using the following workflow in **ArcGIS Pro**:

1. **Bathymetric Data Preparation**
   * Sourced global bathymetric elevation data (e.g., *GEBCO* / *ArcGIS Living Atlas Terrain*).
   * Defined a square area of interest (AOI) over a submarine trench and extracted the DEM using **Clip Raster**.
2. **3D Local Scene & Vertical Exaggeration**
   * Converted the 2D map into a **Local 3D Scene** (`View` → `Convert` → `To Local Scene`).
   * Assigned the clipped bathymetry DEM as a custom **Ground Elevation Surface** and applied **Vertical Exaggeration** to accentuate underwater relief and trench depth.
3. **Seabed & Subsurface Block Styling**
   * Styled the bathymetric surface with a multi-stop deep-blue color ramp and hillshade blending to highlight ridges and canyon walls.
   * Built the cutaway earth/crust walls, semi-transparent glowing water column cube, and rippled water surface cap to frame the terrain as a floating geological slice.
4. **Layout & Typographic Annotation**
   * Placed the 3D scene inside an **ArcGIS Pro Layout**.
   * Added subtle dashed depth-horizon lines along the front cube edge and aligned clean sans-serif labels (`TWILIGHT`, `ABYSS`, `TRENCHES`) to match the 3D isometric perspective.

---

## Repository Contents

* `exports/ocean-trench-diorama.pdf` — Final exported map layout in PDF format.
* `exports/ocean-trench-diorama.png` — Raster preview image rendered in this README.

---

## Tools & Software

* **GIS & 3D Cartography:** Esri ArcGIS Pro (3D Local Scene & Layout Engine)
* **Elevation Data:** Global Bathymetric Digital Elevation Model (DEM)
