# Autonomous Lunar Rover Traverse Planner

An end-to-end pipeline that plans a safe, science-optimized rover traverse on the lunar surface using Chandrayaan-1 TMC (Terrain Mapping Camera) imagery and DTM (Digital Terrain Model) data, combined with a YOLOv11-based hazard detector.

## Overview

Given a landing region, this project automatically:

1. **Detects surface hazards** (craters, boulders) in an orthorectified image using a custom-trained YOLOv11 object detector.
2. **Computes terrain slope** from a Digital Terrain Model (DTM) to identify traversability-limiting inclines.
3. **Builds a navigation cost map** that fuses hazard and slope information into a single traversability grid.
4. **Finds a safe landing zone** and calculates the lowest-cost path between two points within it using Dijkstra-style pathfinding.
5. **Generates a science traverse plan**, placing investigation stops along the route based on local terrain and albedo characteristics.
6. **Visualizes** the planned route, landing site, and science stops overlaid on the lunar surface imagery.

## How It Works

### 1. Hazard Detection (YOLOv11)
A YOLOv11 model is trained on the [Chandrayaan crater dataset](https://universe.roboflow.com/) to detect craters (and can be extended to boulders/other hazards) in TMC orthoimages. Training is done with Ultralytics' `YOLO` API over 50 epochs at 640px resolution.

The trained detector is run over the region of interest, and every detected hazard is rasterized into a binary **hazard mask** aligned with the terrain grid.

### 2. Slope Computation
The DTM is downsampled and used to compute the elevation gradient (`np.gradient`), from which the terrain slope in degrees is derived at every pixel. Areas steeper than **15°** are flagged as high-risk for rover mobility.

### 3. Cost Map Generation
Slope risk, hazard detections, and non-navigable/no-data regions are combined into a single integer-valued **cost grid**:
- Traversable, hazard-free, low-slope terrain → low cost (~1)
- Steep slopes (>15°) or AI-flagged hazards → very high cost (effectively impassable)
- Sensor no-data / off-image regions → impassable

### 4. Landing Zone & Path Planning
The largest contiguous low-cost region is treated as the candidate landing zone. Two sufficiently distant points within it are selected as start and end, and `skimage.graph.route_through_array` computes the least-cost traverse path between them, honoring the cost grid.

### 5. Science Traverse Plan
Ten stops are distributed evenly along the computed path. Each stop is automatically annotated with a rationale based on local conditions:
- **Steep slope (>8°):** soil-mechanics investigation
- **High albedo (bright regolith):** potential fresh ejecta / subsurface material
- **Near a detected hazard:** close-up crater/boulder observation
- **Otherwise:** general survey and sample collection

### 6. Output
The pipeline prints a mission summary (total traverse length, max/average slope) and renders a map showing the planned route, landing zone, and labeled science stops.

## Requirements

```bash
pip install ultralytics rasterio scikit-image opencv-python reportlab
```

Key libraries:
- `ultralytics` — YOLOv11 training/inference
- `rasterio` — geospatial raster I/O (DTM/orthoimage)
- `scikit-image` — least-cost pathfinding (`route_through_array`), connected-component labeling
- `opencv-python` — image handling for detection input
- `numpy`, `matplotlib`, `scipy`

## Data

Chandrayaan-1 TMC Level-2 data products from ISRO's PRADAN/PDS archive:
- **DTM** (`*_d_dtm_d18.tif`) — elevation data
- **OTH** (`*_d_oth_d18.tif`) — orthorectified surface reflectance imagery

Two datasets were used in this run:
```
ch1_tmc_ndn_20090613T0155572771_d_{dtm,oth}_d18
ch1_tmc_ndn_20090613T1855304633_d_{dtm,oth}_d18
```

## Usage

1. Extract the raw `.tar`/`.zip` PDS data archives into local folders.
2. Update the file paths in `MISSION_CONFIG` (or the `ortho_files` / `dtm_files` lists) to point to your extracted `.tif` files.
3. (Optional) Train or point to a YOLOv11 crater/hazard detection model:
   ```python
   model = YOLO('yolo11n.pt')
   model.train(data='data.yaml', epochs=50, imgsz=640, batch=16)
   ```
4. Run the mission planning pipeline:
   ```python
   main()
   ```

### Configuration
Key parameters in `MISSION_CONFIG`:

| Parameter | Description |
|---|---|
| `ortho_image_sources` | List of orthoimage `.tif` paths |
| `dtm_sources` | List of DTM `.tif` paths |
| `yolo_model_path` | Path to trained YOLO weights |
| `dataset_index_to_use` | Which dataset pair to plan on |
| `downsample_scale_percent` | Resolution reduction for tractable processing (default 10%) |
| `min_traverse_length_pixels` | Minimum required path length between landing and destination |

## Example Output

```
--- LUNAR ROVER TRAVERSE MISSION SUMMARY ---

[ Mission Feasibility Metrics ]
  > Total Traverse Length: 101436.46 meters
  > Max Slope Encountered: 14.96 degrees
  > Average Path Slope:    6.23 degrees

[ Proposed Science & Investigation Plan ]
  - Stop S1: General survey and regolith sample collection.
  - Stop S2: Analyze soil mechanics on a significant slope.
  ...
  - Stop S10: Close-up observation of a nearby AI-identified feature (crater/boulder).
```

A rendered map is also produced showing the traverse (cyan), landing zone (green), and science stops (yellow) over the lunar surface.

## Safety Design Notes

- **Slope threshold (15°)** aligns with typical rover mobility limits and can be tuned per rover specification.
- **AI hazard detections** are treated as hard no-go zones rather than soft penalties, favoring conservative routing.
- **Solar power constraint:** since the rover is solar-powered, large shadowed regions are treated as impassable in the cost map, keeping the route on sunlit terrain to maintain continuous power.
- Landing zone selection restricts start/end points to the single largest safe contiguous area, avoiding fragmented or isolated safe patches.

## Limitations / Future Work

- Hazard detector currently trained primarily on craters; boulder and rille detection would improve robustness.
- Pathfinding does not currently account for rover turning radius or approach/departure geometry at each stop.
- Slope calculation uses a simple gradient method; a slope-aware, direction-dependent traversability cost (e.g., accounting for uphill vs. downhill vs. cross-slope risk) would be more realistic.
- No thermal/illumination time-of-day modeling beyond static shadow masking.
