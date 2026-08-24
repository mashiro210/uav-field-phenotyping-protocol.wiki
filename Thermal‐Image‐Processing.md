# Thermal Image Processing

This page introduces workflows for generating thermal orthomosaics from R-JPEG infrared images captured with DJI thermal cameras.

Two workflows are presented: direct processing with DJI Terra, and processing with Agisoft Metashape after conversion using the DJI Thermal SDK.

## What Is an R-JPEG?

When still images are captured with a supported DJI thermal camera, the thermal images are generally stored in R-JPEG (Radiometric JPEG) format. Depending on the aircraft and camera, matching visible-light and thermal images may be recorded at each capture position.

An R-JPEG can be opened as a standard JPEG image, but it also contains radiometric data recorded by the infrared sensor and parameters associated with the measurement. Compatible software can use this information to calculate temperatures for individual pixels after capture.

The pseudocolor image displayed by a standard image viewer is a visual representation of the temperature distribution. The displayed colors are not themselves the recorded temperature values. Temperature analysis therefore requires software capable of reading the radiometric data embedded in the R-JPEG file.

Radiometric information in DJI R-JPEG images can be read using [DJI Terra](https://enterprise.dji.com/dji-terra?backup_page=index&target=en), [DJI Thermal Analysis Tool](https://www.dji.com/downloads/softwares/dji-dtat3), or the [DJI Thermal SDK](https://www.dji.com/downloads/softwares/dji-thermal-sdk).

## Processing with DJI Terra

DJI Terra supports Thermal Infrared 2D Reconstruction using matching visible-light and thermal images.

DJI Terra performs aerial triangulation using the visible-light images and then maps the corresponding thermal images onto the reconstruction. This produces a thermal orthomosaic containing temperature information.

The basic workflow is as follows:

1. Capture visible-light and thermal images simultaneously.
2. Create a Thermal Infrared Reconstruction project in DJI Terra.
3. Import the visible-light and thermal images.
4. Configure the coordinate system, output resolution, emissivity, and other required parameters.
5. Run Thermal Infrared 2D Reconstruction.
6. Review the generated thermal orthomosaic.

After reconstruction, temperatures can be measured at points, along lines, or within selected areas. The displayed temperature range and color palette can also be adjusted.

## Processing with Agisoft Metashape

To process DJI R-JPEG images with Agisoft Metashape, first use the DJI Thermal SDK to extract the radiometric temperature data stored in each image.

The extracted pixel-level temperature data must then be converted into an image format that can be imported into Metashape, such as a single-band TIFF.

The basic workflow is as follows:

1. Use the DJI Thermal SDK to extract pixel-level temperature data from each R-JPEG image.
2. Convert the extracted temperature data into TIFF images.
3. Import the converted thermal images into Metashape.
4. Align the images.
5. Build depth maps.
6. Build the orthomosaic.
7. Export the thermal orthomosaic as a GeoTIFF.

After the R-JPEG images have been converted into images containing temperature values, the Metashape workflow is generally the same as the standard workflow used to generate an orthomosaic from RGB images.

If alignment using thermal images alone is unstable, matching visible-light images or a DEM generated from the visible-light images can be used to support the reconstruction.

