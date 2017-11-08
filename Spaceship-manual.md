aka **How to update a project in the documentation**

# Update project_info.csv
This is the main point of entry of the docs. This where you can change several things:

* document?
* page/project name (slug)
* version
* Quickstart? : is there a quickstart ?
* Overview? : is there an overview ?
* Classification : Desktop GIS | Browser Facing GIS | Web Services | Data Stores | Navigation and Maps | Spatial Tools | Domain Specific GIS | Data | Geospatial Libraries
* last
* One Liner : one line description
* OpenHub name : are you registered to OpenHub ? Please provide your name here
* URL : URL of the project
* kind
* name

## document? : 
Y if the project documentation should be build or not

## page/project name (slug)
Page name used to construct logo-<page>.png <page>_screenshot.png <page>_overview.rst etc.
 
Examples:
- pgRouting is the real name of the project but the page name is pgrouting
- User-friendly Desktop Internet GIS is the real name of the project but udig is the page name
   - udig_overview.rst udig_quickstart.rst logo-udig.png udig-screensot.png

Page name can contains dashes, underscore, numbers or capital letters but no spaces.

## version
Version of the project

## Quickstart? 
Is there a quickstart ?

## Overview? 
Is there an overview ?

## Classification
Desktop GIS | Browser Facing GIS | Web Services | Data Stores | Navigation and Maps | Spatial Tools | Domain Specific GIS | Data | Geospatial Libraries

## last

## One Liner : one line description

## OpenHub name : are you registered to OpenHub ? Please provide your name here

## URL : URL of the project
## kind
## name

## files structure

# Update project logo
Project screenshots are stock in the images folder following this path:
  `images/projects/<project>/logo_<project>.png`

So if you want to change your project screenshot, just change the file there and that's it. 

# Update project screenshot
Like logos, project screenshots are stock in the images folder following this path:

  `images/projects/<project>/<project>_screenshot.png`

So if you want to change your project screenshot, just change the file there and that's it. 