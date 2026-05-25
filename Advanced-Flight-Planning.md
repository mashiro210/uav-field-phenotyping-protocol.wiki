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

# Arbitrary Waypoint Missions and LLM-Assisted Generation

## 1. Overview and Limitations of Existing Tools
In addition to standard mapping missions, DJI drones support **Waypoint flights**, allowing for targeted image or video capture at arbitrary locations. 

Typically, these missions are created using the DJI Pilot 2 app, DJI Flight Hub2, or third-party software (e.g., [DroneRoute](https://github.com/fcsonline/droneroute), [DJI-Mapper](https://github.com/YarosMallorca/DJI-Mapper), [Litchi Hub](https://hub.flylitchi.com)) and exported as KMZ files. However, because these tools rely on GUI pointer operations on a map, precise coordinate control and bulk waypoint generation are difficult. While Python libraries like [djikmz](https://github.com/zhzyx/djikmz) exist, they are still in development and lack full usability.

## 2. Internal Structure of DJI KMZ Files
If you export a flight plan from DJI Pilot 2 as a `.kmz` file and extract it, you will find two critical text-based files located inside the `wpmz` directory:

1.  **`template.kml`**: Defines the broad overview of the flight plan.
2.  **`wayline.wpml`**: Defines the exact coordinates for each waypoint, aircraft behavior, and fine-grained payload (camera/gimbal) controls.

*Note: For detailed explanations of the tags and elements contained within these files, refer to the "Common Elements" tab in the [official DJI API documentation](https://developer.dji.com/doc/cloud-api-tutorial/en/api-reference/dji-wpml/overview.html).*

## 3. LLM-Driven Script Generation
Because DJI's mission and API documentation is entirely text-based, using Large Language Models (LLMs) to generate mission scripts is a highly effective approach.

**Recommended Workflow:** 
Using Google Colab (which features built-in integration with Gemini) is highly efficient. By feeding the DJI XML specifications to the LLM as a prompt, you can interactively guide it to write Python scripts that read coordinates from GIS software (like Shapefiles) and automatically construct the necessary WPML files.

## 4. Bypassing Terrain Follow Limits & Coordinate Systems (CRITICAL)
The greatest advantage of generating custom KMZ files is bypassing the UI restrictions of DJI Pilot 2. While the app enforces a minimum altitude of 25m (Above Ground Level) for Terrain Follow missions, calculating the absolute altitude directly from a DEM allows you to create **ultra-low-altitude Terrain Follow flights (under 25m)**.

When implementing this via Python (using libraries like [pyproj](https://github.com/pyproj4/pyproj)), you **must strictly adhere to the following coordinate system rules**, otherwise the mission will fail to load:

*   **XY Coordinates:** Must always be [**WGS84 (EPSG: 4326)**](https://epsg.io/4326).
*   **Z Coordinates (Altitude):**
    *   In `template.kml`: Must use **EGM96** (Orthometric height).
    *   In `wayline.wpml`: Must use **WGS84 Ellipsoidal height**.

## 5. Mandatory Failsafe Configuration (Avoiding Safety Locks)
When running a custom KMZ mission in DJI Pilot 2, you **MUST** set the **"Signal Lost Action"** in the `wayline.wpml` file to **"Return to Home (RTH)"**. 

If this parameter is omitted or set to "Hover", the system will trigger a safety lock, and **the mission execution will be blocked**. Because ultra-low-altitude terrain following carries a high risk of radio signal loss, always explicitly instruct your LLM to include this failsafe setting in the script.

## 6. Repository Contents and Mission Templates

This repository has evolved into a comprehensive Python-based suite for generating advanced custom KMZ missions, tailored specifically for field phenomics and high-precision 3D reconstruction. 

### Supported Hardware
The generated mission scripts are fully optimized and compatible with the following enterprise platforms:
* **DJI Mavic 3 Multispectral (M3M)**
* **DJI Matrice 300 / 350 / 400 RTK + Zenmuse P1 (35 mm)**

### Available Mission Generation Templates
Alongside the foundational Python source code, the repository provides working examples and generators for various flight patterns:
* **Ultra-Low POI One-Shot:** Targeted missions that navigate to predefined Points of Interest (POI), hover, and capture a single high-precision shot before moving to the next.
* **Arbitrary Altitude Mapping:** Custom grid mapping missions that can be set to any specific altitude requirements.
* **CCO (Cross Circle Oblique) & Dome CCO:** Automated cylindrical and dome-shaped flight paths focusing on specific targets (e.g., individual tree crowns or complex structures) for flawless 3D model reconstruction.
* **Linear Interval Shooting:** Flight paths designed to follow specific transects or crop rows, capturing images at precise distance or time intervals.
---