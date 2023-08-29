# Global Inspection Tiles Plugin - User Guide

Welcome to the User Guide for the Global Inspection Tiles Plugin for QGIS. This guide aims to provide you with step-by-step instructions on how to make the most out of this versatile tool.

## Table of Contents

1. [Installation](#installation)
2. [Getting Started](#getting-started)
3. [Features](#features)
   - [Sample Generation for Pastures](#sample-generation-for-pastures)
   - [Bing Image Support](#bing-image-support)
   - [Customizable Inspection Settings](#customizable-inspection-settings)
4. [Troubleshooting](#troubleshooting)
5. [FAQs](#faqs)
6. [Contribution & Feedback](#contribution--feedback)

---

# Installation Guide for Inspection Tiles Plugin in QGIS

This guide is aimed at helping you install the Inspection Tiles Plugin in QGIS.

## Prerequisites

Before proceeding with the installation, please make sure you have the following:

- **QGIS installed on your computer.**  

## Recommended QGIS Version

For optimal performance and compatibility, we recommend the following software versions:

- QGIS version: 3.28.9-Firenze  
- QGIS code revision: 66f4d63a  
- Qt version: 5.15.8  
- Python version: 3.9.9  
- GDAL/OGR version: 3.5.2  
- PROJ version: 8.2.1  
- EPSG Registry database version: v10.041 (2021-12-03)  
- GEOS version: 3.11.2-CAPI-1.17.2  
- SQLite version: 3.36.0  
- PDAL version: 2.4.3  
- SpatiaLite version: 5.0.1  
- QWT version: 6.1.5  
- QScintilla2 version: 2.11.6  
- OS version: KDE Flatpak runtime

## Installation Steps

Follow these steps to install the Inspection Tiles Plugin:

### Step 1: Open QGIS

Launch the QGIS application on your computer.

### Step 2: Go to Plugins

In the upper menu, navigate to `Plugins` and then select `Manage and Install Plugins...`

### Step 3: Install from ZIP

1. In the "Manage and Install Plugins" window, go to the `Install from ZIP` tab.
2. Download the Inspection Tiles Plugin ZIP file from [this GitHub link](https://github.com/lapig-ufg/inspection-tiles/releases/download/v3.0.0/inspection-tiles.zip).
3. Click on the `...` button next to the "ZIP file" field to browse your computer and locate the downloaded ZIP file.
4. Select the ZIP file and click the `Open` button.
5. Now, click on the `Install Plugin` button to start the installation.

Wait for the installation process to complete. Once done, you should see a message saying that the plugin was successfully installed.

### Step 4: Activate the Plugin

Make sure to activate the Inspection Tiles Plugin by checking its corresponding checkbox in the "Installed" tab of the "Manage and Install Plugins" window.

### Step 5: Verify Installation

Verify that the Inspection Tiles Plugin has been added to your QGIS plugins and is available for use.

---

## Getting Started

### First-Time Setup

The first time you open the Inspection Tiles Plugin, a demo configuration will appear. This demo aims to walk you through the various features of the plugin, showcasing its capabilities and functionalities. Follow the guided steps to familiarize yourself with the plugin's user interface and features.

### Understanding the Plugin Environment

After spending some time with the demo, you'll become acquainted with the plugin's operations, workflow, and navigation. This will prepare you for more advanced tasks and features that the plugin offers.


### Creating a New Inspection

#### Introduction

Creating a new inspection is a straightforward process but involves several crucial steps to ensure you gather the most accurate and useful data. Below is a comprehensive guide that will walk you through each step.

---

#### Configuration Steps

##### Step 1: Interpret Name

Navigate to the `Config` tab and locate the **Interpret name** field. Enter the name of the person who will be responsible for conducting the inspections. This will be useful for tracking purposes and future reference.

---

##### Step 2: Tiles File (.gpkg)

- **Requirement**: The plugin specifically needs a GeoPackage file (.gpkg) to proceed.
- **Action**: Click on the `Open` button next to the **Tiles file (.gpkg)** field to browse your computer and select the .gpkg file containing the areas you want to inspect.

---

##### Step 3: Working Directory

- **Action**: Define the working directory where all tiles with inspected pixels will be saved. This allows for easier access and better organization of your inspection data.

---

##### Step 4: Load Config From

- **Options**: You can load the configuration from either a **Local** source or a **URL**.
- **Action**: Select the appropriate option based on your preference.

##### If "Local" is Selected:

You will need to fill the **Local Config** field with a JSON object like the following:

```json
{
    "bing_maps_key": "Your_Bing_Maps_Key_Here",
    "cell_size": 10,
    "classes": [
      {
            "class": "SEEDED GRASS",
            "selected": false,
            "rgba": "255,255,0,77"
        },
        {
            "class": "NATURAL OR SEMI-NATURAL GRASS",
            "selected": false,
            "rgba": "255,165,0,77"
        },
        {
            "class": "OTHERS",
            "selected": true,
            "rgba": "255,51,0,77"
        }
    ]
}
```
#####  Explanation of JSON Fields:

- **bing_maps_key**: As the plugin utilizes Bing services to obtain image dates, you'll need to enter your Bing Maps Key. The demo includes a generic project key, but creating your own is recommended.

- **cell_size**: Defines the size of the "virtual pixels" in meters. For instance, a cell size of 10 will create a grid with 10x10 meter pixels.

- **classes**: An array listing the classes or labels you wish to inspect. 
    - **class**: The class name to be stored in the final GeoPackage.
    - **selected**: Controls which class is selected. Only one class can be set to `true`.
    - **rgba**: Defines the color to represent the class. The last value controls the transparency, which should be configured carefully to ensure effective inspections.

#####  If "URL" is Selected:

- **Action**: Fill in the **Local URL** field with a URL that returns a JSON object similar to the local config JSON.

    - **Note**: This feature allows organizations to standardize inspection configurations, ensuring all interpreters use the same classes by delivering the configuration JSON via a centralized API.

#####  Step 5: Show Import Classification Button

- **Action**: Toggle this config to control the visibility of a button that allows you to import Bing classifications.

---

#####  Final Steps

After completing all the above fields, press the `Init Inspections` button to begin your inspections.


---

## Features

### Sample Generation for Pastures

- **How to use**: Navigate to `Options` > `Sample Generation`.
- **Benefits**: Speeds up the mapping process and improves the accuracy of pasture classifications.

### Bing Image Support

- **How to use**: Navigate to `Options` > `Bing Images`.
- **Benefits**: Expands the available data sources for your mapping project, offering more versatility.

### Customizable Inspection Settings

- **How to use**: Navigate to `Options` > `Customize Settings`.
- **Benefits**: Allows for a more tailored inspection process, fitting specific project needs and requirements.

---

## Troubleshooting

Please refer to the [GitHub Issues](https://github.com/lapig-ufg/inspection-tiles/issues) section to report problems or see existing solutions.

---

## FAQs

- **Q**: _Your frequently asked question here._
- **A**: _The answer to the frequently asked question._

---

## Contribution & Feedback

For details on how to contribute or provide feedback, please refer to the [Contribution & Feedback](https://github.com/lapig-ufg/inspection-tiles#feedback--contribution) section in the README.


