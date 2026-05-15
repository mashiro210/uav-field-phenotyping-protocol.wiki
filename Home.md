# Operational and Installation Protocol for Ground Control Points (GCPs)

This protocol outlines the essential procedures for utilizing Ground Control Points (GCPs) to ensure high-precision data acquisition in UAV-based remote sensing, particularly for field phenomics.

---

## 1. Purpose of Ground Control Points (GCPs)

### Improved Matching Accuracy
In drone remote sensing for agricultural land and forests, the use of GCPs is indispensable. Compared to urban areas, vegetation-heavy landscapes often exhibit **low visual diversity** (texture similarity). This frequently leads to failures in the **Feature Matching** and **Image Alignment** phases—the initial steps of orthomosaic construction.

Among various marker types, **Agisoft Metashape-compatible Coded Markers** are the most practical. Since each marker possesses a unique design, the software can automatically detect them and pinpoint the center of the marker with high precision. This automation significantly reduces manual processing time and ensures consistent accuracy regardless of the operator's skill level.

### Coordinate Correction
Beyond improving reconstruction accuracy, GCPs are vital for ensuring the reliability of the geographic coordinate information embedded in deliverables like GeoTIFFs.

In phenotyping workflows, it is standard practice to use Open Source Software (OSS) such as [**EasyIDP**](https://github.com/UTokyo-FieldPhenomics-Lab/EasyIDP) to crop plot-level data from orthomosaics, DSMs, and point clouds using **Shapefiles**. In this context, a coordinate shift of even a few centimeters can result in fatal errors in data extraction, making high-precision alignment a strict requirement.

---

## 2. Current Status of RTK Drones and Correction Processes

### Challenges of RTK-equipped Drones
While the adoption of RTK-equipped drones has drastically improved positioning accuracy, it is not uncommon to see coordinate **"drift"** of several to dozens of centimeters depending on satellite conditions and surrounding obstacles. Furthermore, there is always a risk of signal instability, such as the RTK status switching from **"Fixed"** to **"Float"** during a flight mission.

### Recommended Correction Workflows
To mitigate these daily variations, the following operations are recommended:

#### A. Standard Operation (Using GNSS Rovers)
Measure the center coordinates of the GCPs in advance using an RTK-precision GNSS rover (e.g., [**DJI DRTK-3**](https://enterprise.dji.com/d-rtk-3), [**Drogger**](https://www.bizstation.jp/en/drogger/), [**FJD Trion V10 series**](https://www.fjdtrion.com/jp/product/fjd-trion-v10i-rtk-system)). By using these surveyed values as a reference (**Ground Truth**) during SfM processing, you can maintain stable absolute coordinates across different dates.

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

# Advanced RTK Strategy: D-RTK 3 + Network RTK Hybrid Operation

This section describes a "Hybrid" RTK configuration that combines the stability of a local base station with the absolute accuracy of Network RTK (NTRIP), specifically using the **DJI D-RTK 3**.

---

## 1. Background: Issues with Standard Network RTK
In standard Network RTK (NTRIP/VRS) setups, the correction data flow is typically: `NTRIP Source → Remote Controller (RC) → Aircraft`. This configuration often suffers from an unstable "FIX" status due to:

*   **Communication Instability:** LTE signals are often weak in forests or valleys, and tethering/hotspot connections to the RC can be easily interrupted.
*   **Packet Latency:** Delays in the cellular network can increase the age of differential data, leading to a loss of FIX.
*   **Long Baselines:** If the Virtual Reference Station (VRS) or physical CORS is too far from the site, positioning quality degrades.

---

## 2. The Hybrid Solution
By using the **D-RTK 3** as a local base station while simultaneously correcting the base station's own coordinates via Network RTK, we establish a robust and high-precision environment.

### Data Flow Logic
1.  **NTRIP Injection:** The D-RTK 3 receives NTRIP corrections (e.g., from Jenoba or local CORS) to fix its own absolute position to centimeter-level accuracy.
2.  **Local Broadcast:** The D-RTK 3 then broadcasts these corrected coordinates to the UAV via DJI’s proprietary local data link.

**Workflow:** `Network RTK (CORS) → D-RTK 3 (Base) → Local RTK Link → UAV (Rover)`

---

## 3. Advantages of Hybrid Operation

### A. Superior FIX Stability (Short Baseline)
The aircraft operates in a **short baseline RTK** mode relative to a local base station (usually within hundreds of meters). This results in:
*   Higher FIX rates and faster recovery from "Float" status.
*   Minimal impact from LTE network latency once the base station is fixed.

### B. Resilience to LTE Signal Drops
In this setup, only the base station requires an active LTE connection. The aircraft no longer relies on the RC's internet connection for real-time corrections, making it far more reliable for long-range missions or low-altitude flights where signal blockage is common.

### C. Maintenance of Absolute Accuracy
Unlike a standalone base station that relies on "Averaging" (which can have meter-level errors), the Hybrid setup ensures that the **Base Station's coordinates** are fixed to cm-level absolute accuracy via NTRIP. This ensures the entire dataset is correctly georeferenced without post-processing.

---

## 4. Hardware Evolution: D-RTK 2 vs. D-RTK 3

| Feature | D-RTK 2 | D-RTK 3 |
| :--- | :--- | :--- |
| **Primary Role** | RTK Signal Transmitter | Intelligent GNSS Station |
| **Coordinate Acquisition** | Manual entry or basic Averaging | Supports **Network RTK**, PPP, and Rover Mode |
| **Intelligence** | Low (Acts as a dumb relay) | High (Can self-correct its absolute position) |

---

## 5. Operational Workflow in DJI Pilot 2

1.  **Deployment:** Place the D-RTK 3 in an area with a clear view of the sky (minimal multipath) and ideally at a high elevation.
2.  **Base Station Setup:** In the DJI Pilot 2 RTK settings, select the D-RTK 3 and configure the coordinate acquisition method.
3.  **Configure Network RTK:** Input the NTRIP credentials (Host, Port, Mountpoint, ID/PW) into the base station settings.
4.  **D-RTK 3 Self-Fix:** Wait for the D-RTK 3 status to reach **FIX**. At this point, the base station is at a cm-level absolute position.
5.  **Mission Execution:** The aircraft will now receive local RTK corrections based on the base station's high-precision absolute coordinates.

---

## 6. Practical Use Cases

*   **Recommended for:** 
    *   Forestry and mountainous sensing where LTE is unstable.
    *   Missions where a consistent FIX is critical (e.g., M350 RTK, Mavic 3 Enterprise).
    *   Long-duration projects requiring time-series consistency.
*   **Not suitable for:** 
    *   Areas with zero LTE coverage (requires standalone/manual coordinate entry).
    *   Environments with severe satellite sky-blockage.
    *   Millimeter-level legal cadastral surveys.

---

# Data Integrity through PPK (Post-Processed Kinematic)

While Real-Time Kinematic (RTK) is the primary method for field efficiency, Post-Processed Kinematic (PPK) provides the ultimate baseline for data integrity across all types of UAV-based remote sensing—whether using RGB, Multispectral, or LiDAR sensors.

---

## 1. Universal Advantages for All Sensors
PPK is not sensor-specific; it is a fundamental method to ensure the highest possible precision for the aircraft's trajectory, which directly translates to the quality of the final data product.

*   **Independence from Real-Time Links:** 
    Standard RTK requires a constant data link (NTRIP or Radio). If the link drops for even a few seconds due to terrain or distance, precision is lost. PPK eliminates this risk by processing raw GNSS logs offline, making it ideal for environments with unstable communication.
*   **Bi-directional Trajectory Processing:** 
    Real-time RTK only calculates positions "forward" in time. PPK software (like [DJI Terra](https://enterprise.dji.com/dji-terra)) processes the data both "forward" and "backward." This significantly increases the "FIX" rate, even in sections where the real-time signal was weak or in "Float" status.
*   **Consistent Multi-Temporal Baseline:** 
    For phenomics research requiring time-series analysis, PPK provides a stable coordinate system that is not affected by fluctuating network latencies on different sensing dates.

---

## 2. Benefits by Sensor Type

### For RGB & Multispectral Imaging
*   **Improved Image Alignment:** High-precision camera positions calculated via PPK lead to more stable "Feature Matching" during SfM processing, especially in areas with repetitive textures like forests or dense crop fields.
*   **Reduced Dependence on GCPs:** While GCPs are still recommended for validation, PPK-corrected image metadata significantly reduces the risk of "bowl effects" or geometric warping in orthomosaics, even if some GCPs are obscured.

### For LiDAR (L1/L2/L3)
*   **Precision in Motion:** LiDAR points are reconstructed by merging laser pulses with the drone's position and IMU (orientation). PPK is critical here to ensure a smooth, artifact-free trajectory, preventing the "double-layering" of point clouds.
*   **Artifact Removal:** PPK helps align individual flight strips seamlessly, ensuring that the point cloud represents the true structure of the vegetation or terrain.

---

## 3. Workflow Summary: The "Insurance Policy"
In modern UAV workflows, the most robust approach is to **fly with RTK but verify with PPK.**

1.  **Field Phase:** Conduct the mission using the "Hybrid RTK" setup (D-RTK 3 + NTRIP) to ensure immediate operational safety and terrain following.
2.  **Recording Phase:** Simultaneously record GNSS raw data (RINEX) on the base station.
3.  **Processing Phase:** Back at the office, import the base station logs into processing software (e.g., DJI Terra) to perform a final PPK trajectory optimization.

---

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

Typically, these missions are created using the DJI Pilot 2 app or third-party software (e.g., [DroneRoute](https://github.com/fcsonline/droneroute), [DJI-Mapper](https://github.com/YarosMallorca/DJI-Mapper), [Litchi Hub](https://hub.flylitchi.com)) and exported as KMZ files. However, because these tools rely on GUI pointer operations on a map, precise coordinate control and bulk waypoint generation are difficult. While Python libraries like [djikmz](https://github.com/zhzyx/djikmz) exist, they are still in development and lack full usability.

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

## 6. Repository Contents
This repository provides a working example of a custom KMZ mission featuring a **3m AGL Terrain Follow arbitrary waypoint flight**, alongside the Python source code used to generate it.

---

# Flight Plan Management and Cloud Integration

This section outlines the strategy for managing flight missions and spatial data using cloud-native tools, prioritizing accessibility and field mobility over traditional desktop GIS environments.

---

## 1. Challenges of Traditional GIS for Operational Management

While open-source GIS software like [**QGIS**](https://qgis.org) is powerful for spatial analysis, it often presents significant hurdles when used strictly for "operational management" and "field coordination":

*   **Lack of Cloud-Native Sync:** Desktop GIS software is generally file-based and lacks seamless, real-time synchronization between office PCs, drone controllers, and mobile devices.
*   **High Learning Curve:** The complexity of professional GIS tools can create a barrier for team members, leading to inconsistent data updates.
*   **Poor Mobile Accessibility:** Accessing complex GIS projects in the field (on a smartphone or tablet) is often cumbersome, hindering the ability to make quick decisions on-site.

---

## 2. Why Google My Maps?

In long-term phenotyping projects, there is a clear distinction between **Data Analysis** (where QGIS excels) and **Mission Management**. For the latter, **Google My Maps** offers a superior balance of simplicity and accessibility:

*   **Real-time Cloud Sync:** Any updates made on a browser are immediately reflected on mobile devices used in the field.
*   **Seamless Integration:** It links directly with Google Drive, allowing for a centralized repository of flight files and survey spreadsheets.
*   **High Mobility:** Researchers can use their smartphone's GPS to navigate survey sites and locate markers without specialized hardware.

---

## 3. Operational Workflow

To prevent flight plans from being "locked" within a single remote controller, we implement the following "Cloud-First" workflow:

### Step 1: Externalizing the Flight Plan
Export finalized flight plans from **DJI Pilot 2** as **KMZ files** and upload them to **Google Drive**. This creates a robust backup and prevents data loss in the event of controller failure.

### Step 2: Spatial Visualization on My Maps
Create a polygon representing the survey site on Google My Maps. In the description field, record essential metadata such as:
*   Target crop/species
*   Target altitude and overlap rates
*   Creation date and mission version

### Step 3: Centralized Linking
Insert the **Google Drive sharing link** of the KMZ file into the description of the corresponding polygon on My Maps. This creates a "one-click" dashboard where anyone in the team can visualize the site and immediately download the exact flight plan used for that specific mission.

---

## 4. Field Efficiency and GCP Tracking

Managing Ground Control Points (GCPs) within the same map further enhances field operations:

*   **Marker Visualization:** GCP coordinates (recorded via GNSS rovers) can be imported into My Maps via spreadsheets. Overlaying these points on the sensing area allows for easy visualization of marker distribution.
*   **Navigation in Forests:** In environments with low visibility, such as dense forests, researchers can open the My Maps app on their smartphones. By using the live GPS blue dot, they can navigate directly to hidden markers, significantly reducing the time spent on installation and recovery.
*   **Consistency Across Seasons:** For multi-year projects, this system ensures that markers are placed in the exact same locations each season, which is critical for maintaining coordinate consistency in multi-temporal analysis.

---

# Starlink: Unlocking the True Potential of Off-Grid Automated Observation with DJI Dock

While the **DJI Dock** system fully automates remote sensing in forests and expansive fields, the primary obstacles to its operation have historically been the **infrastructural walls of "communication" and "power."** This section explains how integrating satellite internet via **Starlink** with independent power systems creates a high-precision observation node that is truly "functional anywhere."

---

## 1. Starlink Basics: High-Speed Internet from Space

Starlink, provided by SpaceX, is a satellite internet service that differs significantly from traditional geostationary satellite systems through several groundbreaking features:

* **Low Earth Orbit (LEO) Constellation:** By operating thousands of small satellites at a low altitude (approx. 500 km), Starlink achieves extremely low latency, providing a response speed comparable to optical fiber.
* **High-Capacity & High-Speed Uploads:** It is capable of uploading massive datasets—such as tens of gigabytes of LiDAR point clouds or high-resolution orthomosaics—faster than standard LTE connections.
* **Ultimate Portability (Starlink Mini):** The latest **Starlink Mini** integrates the antenna and router into a single unit roughly the size of a laptop. Consuming only about **30W**, it can be powered by portable power banks or a vehicle’s cigarette lighter, offering incredible mobility.

---

## 2. Why Starlink is Mandatory for DJI Dock (The Communication Bottleneck)

An automated station like the **DJI Dock 3** only fulfills its potential when it maintains a constant connection to the cloud management system, **DJI FlightHub 2**.

* **Remote Command:** Receiving flight missions and schedules from a laboratory located hundreds of miles away.
* **Real-time Monitoring:** Viewing live camera feeds and aircraft telemetry during the mission.
* **Automatic Data Sync:** Immediately offloading and transferring heavy observation data to the cloud upon landing.

In typical research environments like forests or mountainous regions, cellular signals (LTE/5G) are often non-existent. No matter how advanced the Dock is, without communication, it remains nothing more than a "heavy steel box".

---

## 3. Energy Self-Sufficiency: Harnessing Solar and Micro-Hydroelectric Power

Even with a communication link, "power" remains the final hurdle. In remote fields, combining natural energy with portable power stations allows for complete off-grid autonomy.

### Solar Panels + Portable Power Station (Standard Configuration)
This is highly effective for open fields with good sun exposure.
* **Daytime Charging:** Solar panels charge a high-capacity power station (e.g., EcoFlow Delta series) during the day.
* **Load Management:** While the **Starlink Mini** consumes very little power for 24/7 connectivity, the power station can handle the temporary high-draw spikes (over 1000W) required for the Dock to rapidly charge the drone.

### Micro-Hydroelectric Power + Portable Power Station (Forestry & Mountain Specialized)
This is a "hidden ace" for use deep in the woods where the canopy blocks sunlight.
* **Weather-Independent Stability:** If a small stream or water flow is available nearby, a small hydroelectric generator can provide a continuous 24-hour base-load power supply regardless of the weather or time of day.
* **System Resilience:** Continuous "trickle charging" ensures that the Starlink and Dock standby systems never lose power, minimizing the risk of a total system shutdown.

---

## 4. A Paradigm Shift: "Operational Anywhere"

The convergence of "Communication Self-Sufficiency" via Starlink Mini and "Energy Self-Sufficiency" via solar or water power has triggered a true paradigm shift for DJI Dock operations.

* **Total Independence from Location:** There is no longer a need to worry about the proximity of cell towers or power outlets. Any location with a view of the sky can be transformed into a cutting-edge automated observation hub.
* **Mobile Research Hubs:** When paired with the vehicle-mounted capabilities of the **DJI Dock 3** and its **Matrice 4D/4TD** aircraft, researchers can simply drive to a site, activate the Starlink and power system, and establish a cloud-connected survey site within minutes.
