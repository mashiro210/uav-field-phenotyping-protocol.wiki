# Operational and Installation Protocol for Ground Control Points (GCPs)

This protocol outlines the essential procedures for utilizing Ground Control Points (GCPs) to ensure high-precision data acquisition in UAV-based remote sensing, particularly for field phenomics.

---

## 1. Purpose of Ground Control Points (GCPs)

### Improved Matching Accuracy
In drone remote sensing for agricultural land and forests, the use of GCPs is indispensable. Compared to urban areas, vegetation-heavy landscapes often exhibit **low visual diversity** (texture similarity). This frequently leads to failures in the **Feature Matching** and **Image Alignment** phases—the initial steps of orthomosaic construction.

Among various marker types, **Agisoft Metashape-compatible Coded Markers** are the most practical. Since each marker possesses a unique design, the software can automatically detect them and pinpoint the center of the marker with high precision. This automation significantly reduces manual processing time and ensures consistent accuracy regardless of the operator's skill level.

### Coordinate Correction
Beyond improving reconstruction accuracy, GCPs are vital for ensuring the reliability of the geographic coordinate information embedded in deliverables like GeoTIFFs.

In phenotyping workflows, it is standard practice to use Open Source Software (OSS) such as [**EasyIDP**](https://github.com/UTokyo-FieldPhenomics-Lab/EasyIDP) to crop plot-level data from orthomosaics, DSMs, and point clouds using **Shapefiles** [1](https://easyidp.readthedocs.io/en/latest/jupyter/crop_outputs.html). In this context, a coordinate shift of even a few centimeters can result in fatal errors in data extraction, making high-precision alignment a strict requirement.

---

## 2. Current Status of RTK Drones and Correction Processes

### Challenges of RTK-equipped Drones
While the adoption of RTK-equipped drones has drastically improved positioning accuracy, it is not uncommon to see coordinate **"drift"** of several to dozens of centimeters depending on satellite conditions and surrounding obstacles. Furthermore, there is always a risk of signal instability, such as the RTK status switching from **"Fixed"** to **"Float"** during a flight mission.

### Recommended Correction Workflows
To mitigate these daily variations, the following operations are recommended:

#### A. Standard Operation (Using GNSS Rovers)
Measure the center coordinates of the GCPs in advance using an RTK-precision GNSS rover (e.g., **Drogger**, **FJD Trion V10 series**). By using these surveyed values as a reference (**Ground Truth**) during SfM processing, you can maintain stable absolute coordinates across different dates.

#### B. Special Operation (Signal-Blocked Environments like Forests)
In environments where RTK signals are unstable (e.g., under forest canopies), fix the GCPs to the ground for the duration of the observation period. Define the coordinates estimated from the first sensing's orthomosaic as the **"Reference Coordinates."** By applying these reference values to all subsequent datasets, you can strictly align the relative positions across a multi-temporal time series.

---

## 3. Placement and Installation Strategy

### Placement in Open Fields
*   **Perimeter:** Markers should first be placed to encompass the entire survey perimeter.
*   **Density:** For expansive areas, additional markers should be placed at the four corners, at midpoints along the edges, and within the field interior.
*   **Validation:** After installation, always perform a **test flight** to verify that the alignment quality meets the required standards.

### Placement and Visibility in Forested Areas
In forests, the canopy often obscures the ground, severely limiting potential placement sites. 

*   **Scouting:** Use satellite imagery (e.g., Google Maps) to scout potential gaps in the canopy before heading to the field. 
*   **Reconnaissance:** Physical site reconnaissance (locating **"sky windows"**) is essential to confirm which spots are actually visible from above.
*   **Visibility Enhancement:** At high flight altitudes common in forest sensing, Metashape’s automatic detection may fail to recognize coded markers. In such cases, **affixing patterns of high-visibility reflective tape** (red, yellow, etc.) to the markers can drastically improve visibility, making manual identification much faster and more accurate.

# Terrain Following in Rugged Environments

This section describes the necessity and implementation of **Terrain Following** (Terrain Awareness) for high-precision UAV remote sensing in hilly and mountainous regions.

---

## 1. Limitations of Takeoff-Relative Altitude

In most drone missions, the flight altitude is set based on the **relative altitude from the takeoff point**. However, in environments with significant elevation changes, such as orchards in mountainous areas or forest lands, this approach has several drawbacks:

*   **Inconsistent Ground Sampling Distance (GSD):** As the distance between the aircraft and the ground (AGL: Above Ground Level) fluctuates, the image resolution becomes inconsistent, hindering fair comparisons between plots.
*   **Irregular Overlap Rates:** Variations in altitude cause fluctuations in forward and side overlap, which often leads to failures in SfM image alignment and orthomosaic construction.
*   **Safety Hazards:** In mountainous terrain, a fixed relative altitude may cause the drone to encounter obstacles like trees or the slope itself, potentially obstructing the sensing mission or leading to a collision.

---

## 2. Solution: Terrain Following (Terrain Awareness)

Terrain Following addresses these issues by utilizing a pre-acquired **Digital Elevation Model (DEM)**. The flight controller or app adjusts the drone's altitude in real-time according to the terrain's topography.

### Key Benefits
*   **Uniform Resolution:** Maintains a constant GSD across the entire site, ensuring high-quality data for phenotyping.
*   **Enhanced Safety:** Automatically maintains a set clearance (altitude) from the slope, even in steep areas, minimizing collision risks.
*   **Stable Overlap:** Ensures consistent image overlap, leading to higher success rates in SfM processing.

---

## 3. Data Acquisition and Requirements

### 3.1 Obtaining Terrain Data
The most efficient method to create a high-quality terrain map is through **LiDAR scanning**.

*   **Recommended Equipment:** 
    *   DJI Matrice 300/350 RTK + Zenmuse L1/L2
    *   DJI Matrice 400 RTK + Zenmuse L3
*   **Software:** Use **DJI Terra** to generate a DEM from the captured point cloud.
*   **Alternative (SfM-derived DSM):** If LiDAR is unavailable, a DSM generated from RGB images via SfM can be used. However, this is limited to bare agricultural fields or areas without significant vegetation/obstructions.

### 3.2 Technical Requirements for DJI Pilot 2
To ensure compatibility with **DJI Pilot 2**, the DEM must strictly adhere to the following settings. Using incorrect settings will result in errors during flight plan creation:

*   **Coordinate System:** **WGS84 (EPSG: 4326)**
*   **Height Reference:** **Ellipsoidal Height** 
    *   *Note: Do NOT use Geoid-based (orthometric) height.*

---

## 4. Operational Constraints and Best Practices

*   **Data Coverage Area:** Terrain Following missions cannot be executed in areas where terrain data is missing. This restriction applies not only to the data acquisition phase but also to transit movements (moving from the takeoff point to the survey area).
*   **Buffer for Oblique Imagery:** When performing **Oblique Photography**, the drone's flight path often extends beyond the boundaries of the **Region of Interest (ROI)** to capture angles. Therefore, it is essential to acquire terrain data for a buffer zone significantly wider than the actual ROI.
*   **Initial Verification:** Always verify the imported terrain map on the controller's 3D preview to ensure the flight path correctly follows the elevation before starting the mission.