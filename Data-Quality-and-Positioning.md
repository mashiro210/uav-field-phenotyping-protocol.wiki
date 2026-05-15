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