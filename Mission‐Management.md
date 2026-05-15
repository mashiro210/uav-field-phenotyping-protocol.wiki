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