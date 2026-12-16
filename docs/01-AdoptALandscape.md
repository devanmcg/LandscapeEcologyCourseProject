# Adopt-a-Landscape {#AaL}





## Choosing your landscape

The critical first step for your course project is to select the landscape you wish to study. 
While the examples below focus on the landscape around Unity Environmental University's Pineland campus, you will be expected to complete a task each week on a different landscape that you've chosen to "adopt" for the project. 

Examples might include: 

* The area around where you work, or would love to work
* The area where you grew up, live, or want to live
* A place you like to travel to, used to visit, or would love to go to someday
* A landscape with features or species that you find interesting

Considerations: 

* Ensure the majority of the landscape is more or less rural. Too much urban or suburban area will make completing the assignments difficult.
* Conversely, avoid focusing on just one national park or forest; the assignments will be easier if you have a variety of land uses/owners in your landscape. You can definitely focus on something like a national park, but don't stay within the borders. 
* You are strongly encouraged to **stay within the continental United States**. The scripts for the worked examples, which are intended for you to modify and apply to your landscape, rely on freely-available geospatial data managed by US government entities. 
While you are free to focus on anywhere in the world, you will have to find your own data to complete weekly assignments. 
Unless you are experienced in finding and working with geospatial data, you are strongly advised to select a landscape in a CONUS state.

The main priority is to select an *interesting landscape*---in this case, one that has a diversity of land ownership and/or land uses, ideally with a variety of conservation-focused land, whether parks, wildlife management areas, or any other public land. 
Figure \@ref(fig:ThreeLandscapes) offers some examples of "boring" and "interesting" landscapes in terms of the course project.

<div class="figure" style="text-align: center">
<img src="./figures/ThreeLandscapes.png" alt="Three Midwestern landscapes with variable potential for analysis in the course project. Buffalo Center, Iowa, is almost entirely surrounded by cropland and isn't a good example of patchines or heterogeneity. The area around Forest City, Iowa, has some patches of green in the croploand matrix. The area northeast of Bemidji, Minnesota, appears to have a mosaic of land ownership." width="65%" />
<p class="caption">(\#fig:ThreeLandscapes)Three Midwestern landscapes with variable potential for analysis in the course project. Buffalo Center, Iowa, is almost entirely surrounded by cropland and isn't a good example of patchines or heterogeneity. The area around Forest City, Iowa, has some patches of green in the croploand matrix. The area northeast of Bemidji, Minnesota, appears to have a mosaic of land ownership.</p>
</div>

## Create an AOI from a point 

To create an AOI from a single point, one can either begin with known coordinates or use the *osmdata* package [@padgham2017].
The example course project focuses on Unity Environmental University, and starts with coordinates found on Google Maps (Fig. \@ref(fig:UnityGoogleMaps)). 

<div class="figure" style="text-align: center">
<img src="./figures/UnityGoogleMaps.png" alt="After right-clicking on the pin--or in this case, very near it--Google Maps gives the coordinates in WGS 84 format (EPSG:4326). Note that Google Maps reports latitude, longitude and the script below requires longitude, latitude." width="75%" />
<p class="caption">(\#fig:UnityGoogleMaps)After right-clicking on the pin--or in this case, very near it--Google Maps gives the coordinates in WGS 84 format (EPSG:4326). Note that Google Maps reports latitude, longitude and the script below requires longitude, latitude.</p>
</div>

As always, the first step in beginning an **R** session is to load the required packages. 
After restarting **R**, always make sure you have all the necessary packages loaded; remember, the full list of required packages are in the [package-checking chunk](#PackCheckChunk) above.


``` r
# Load required packages:
  pacman::p_load(tidyverse, sf, osmdata, OpenStreetMap)
```

An easy way to get a polygon feature from a point feature is to buffer it. 
Define the buffer, in meters, here. 
The example uses 5000 meters (5 km $\approx$ 3.1 mi). 
You might find that you want to use a larger buffer to create a more extensive AOI, in which case, you can repeat these steps after adjusting the value assigned here to `buff`. 
Considerations for adjusting this value for your landscape are discussed below.


``` r
# Define buffer size:
  buff = 5000   # 5km/3.1 mi buffer around point locations
```

### AOI from known point coordinates 


``` r
# If one knows the coordinates, create AOI from point (coords unique to example)
  unity_pt <-
    c(-70.25754, 43.905648) %>% # Known coordinates as Longitude, Latitude
    st_point() %>%  # convert coords to simple feature (sf) with point geometry
    st_sfc(crs = "EPSG:4326") %>%   # define original CRS for simple feasure
    st_transform(3857) %>%          # Convert CRS in degrees to CRS in meters
    st_buffer(buff)                 # Buffer the point by 'buff' meters
```

### AOI from a place-name lookup 

If coordinates for a place name are unknown, one option is to look them up in OpenStreetMap with `osmdata::getbb`. 
Because these exercises rely primarily on `sf` objects whenever possible, the format is set to `sf_polygon`. 
But the returned polygon can vary in size--the one for Unity's campus is very small. 
To ensure consistent output from these two alternative approaches to AOI creation, this script generalizes this process for any sized polygon by extracting and proceeding with a point determined as the centroid of the polygon:


``` r
# No coords? No prob: osmdata package facilitates look-up by name
  unity_osm <-  
    getbb(place_name = 'Unity Environmental University', # unique to example
          format_out = "sf_polygon") %>%
      st_transform(3857) %>%
      st_centroid() %>%
      st_buffer(buff) 
```
 
### Circular AOI as square 

Buffering around a point generates a circle. 
AOIs are often angular, which is more compatible with raster data. 
Convert circular AOIs to squares by redefining the AOI from the bounding box of the buffer circle (maximum spatial extent of the feature in X and Y dimensions): 


``` r
# Select accordingly based on how you defined the initial point
  # If you created your sf point feature with known coordinates:
    aoi_sf <-   
      unity_pt %>%
      st_bbox() %>%
      st_as_sfc()
  # If you created your sf point feature with the OSN place name lookup:  
    aoi_sf <-
      unity_osm %>%
        st_bbox() %>%
        st_as_sfc()
```
  
Either way you started, both `aoi_sf` polygons should be basically identical---perhaps off by a few meters at the centroid---and the script from this point will be the same.

### Query AOI details

Relevant details about the AOI include the center point, total area, and distance spanned in both dimensions. 
The following script works through each. 

To find the coordinates of a polygon's center point, use `st_centroid()` followed by `st_coordinates()`:


``` r
aoi_sf %>%
  st_centroid() %>%
  st_coordinates()
```

```
##             X       Y
## [1,] -7821017 5450853
```

While a meters-based CRS is essential for most analyses, the coordinates aren't intuitive with respect to latitude and longitude in degrees. 
Let's re-project: 


``` r
cent <-
  aoi_sf %>%
    st_transform(4326) %>%
    st_centroid() %>%
    st_coordinates() %>%
    round(2)
cent
```

```
##           X     Y
## [1,] -70.26 43.91
```

Area is easily calculated with `st_area`, but watch out, it defaults to square meters and ought to be converted to something more useful, like square kilometers:


``` r
SqKm <- 
  aoi_sf %>%
    st_area() * 1e-6 # arithmetic for sq meters to sq kilometers
as.numeric(SqKm)
```

```
## [1] 100.266
```

To calculate the spatial extent of the AOI, first find the corners of the *bounding box*---the smallest rectangle that encloses all features in the layer---with `st_bbox`:


``` r
bb <-
  aoi_sf %>%
    st_bbox()
bb
```

```
##     xmin     ymin     xmax     ymax 
## -7826022  5445845 -7816011  5455861
```

When in a meters-based CRS, distance is simply the difference of the extreme coordinates. 
To clean it up a bit, convert meters to kilometers: 


``` r
ew = bb[4] - bb[2]
ns = bb[3] - bb[1]
# use tibble to create a tidy table from scratch
tibble(EastWest = ew*0.001, # arithmetic for m to km
       NorthSouth = ns*0.001) %>%
  round(1) 
```

```
## # A tibble: 1 × 2
##   EastWest NorthSouth
##      <dbl>      <dbl>
## 1       10         10
```

One can build a neat little table that contains all of this information: 


``` r
# Enclose a column name with ` ` to include spaces and characters like ( )
tibble(`Centroid (deg Long Lat) ` = paste0(cent[1], ', ', cent[2]), 
       `Area (Sq Km)` = as.numeric(SqKm %>% round(1)), 
       `East-West (km)` = round(ew*0.001, 1), 
       `North-South (km)` = round(ns*0.001, 1)) %>%
  t() %>% # transpose (flip) columns to rows
  knitr::kable()
```



Table: (\#tab:unnamed-chunk-9)Basic descriptive statistics of the AOI.

|                        |              |
|:-----------------------|:-------------|
|Centroid (deg Long Lat) |-70.26, 43.91 |
|Area (Sq Km)            |100.3         |
|East-West (km)          |10            |
|North-South (km)        |10            |

### Write AOI to Geopackage on disk

Finally, save your AOI. 
You will use it in almost every assignment to develop your course project.
There are many format options for storing geospatial vector data. 
The ESRI shapefile format is common, and you are welcome to create and use shapefiles. 
However, the script will use the (more convenient) geopackage format: 

|Convenient feature                     |Shapefile (`.shp`) |Geopackage (`.gpkg`) |
|--------------------------------------:|:-----------------:|:-------------------:|
|Single file on disk                    |    No             |   Yes               |
|Multiple layers stored in one file   |    No             |   Yes               |
|Layer-specific and variable CRS      |    No             |   Yes               |



``` r
# Create a Geopackage called CourseProject in the current working directory.
# Add aoi_sf as a polygon feature as layer called AOI
  st_write(aoi_sf, './CourseProject.gpkg', 'AOI')
```

## Visualize AOI on map

One of the main drawbacks of using **R** as a GIS is the lack of base imagery when viewing data using standard plot devices. 
For example, it is difficult to assess an AOI when it just pops up as a square:


``` r
ggplot() + theme_bw() +
  geom_sf(data = aoi_sf)
```

<div class="figure" style="text-align: center">
<img src="01-AdoptALandscape_files/figure-epub3/unnamed-chunk-11-1.png" alt="The square AOI as it appears when plotted." width="50%" />
<p class="caption">(\#fig:unnamed-chunk-11)The square AOI as it appears when plotted.</p>
</div>

For the most part, you will find it much easier to use QGIS to visualize vector data over a base layer---as just one example, there is a QGIS plugin called "BasemapTiles" that offers several options for base layers.

But it is also possible to fetch base layer data to create more information-rich maps in **R**. 
This section demonstrates how to fetch OpenStreetMap data as a background for the AOI with the `openmap` function from the *OpenStreetMap*^[*OpenStreetMap* requires Java to be installed on your machine. If you don't have Java installed, you'll get an error such as "`error: JAVA_HOME cannot be determined from the Registry`". If you get such an error, go install Jave from [https://java.com/en/download/manual.jsp](https://java.com/en/download/manual.jsp) and come back.] package [@fellows2025]. 

### Tweak coordinates for request

Purely for aesthetic reasons, let's first put a buffer around the AOI so we can see better where it sits on the map---and what it excludes from the landscape. 
This script bumps the bounding box out 2km from the AOI and returns the coordinates of the upper left and lower right corners:


``` r
aoi_sf %>%
    st_buffer(2000) %>%
    st_transform(4326) %>%
    st_bbox()
```

```
##      xmin      ymin      xmax      ymax 
## -70.32032  43.86028 -70.19446  43.95099
```

Identifying which coordinates define upper left and lower right can be tricky. 
Create an object for each, defined as such. 
Note that to get a nice fit between your AOI and the map data that are pulled down from OpenStreetMap might take some tweaking of the tenths and hundreths of the coordinates; you'll need to play around with that on your own for your AOI.


``` r
# This might take some tweaking and re-running to get really nice:
  ul = c(43.985, -70.32)   # Y max, X min
  lr = c(43.815, -70.20)   # Y min, X max
# NOTE: These values are unique to the example! 
# Your landscape will have different values. 
# You cannot copy-paste this chunk without editing to complete your assignment.
```

*As you tweak, remember that since the earth is squished and not a perfect sphere, degrees are not the same size in both dimensions. Latitude (Y coordinates) are more sensitive, so use thousandths. Hundreths are often sufficient for longitude (X coordinates).*

### Complete imagery request

Define paramters for desired output and request map tiles via `OpenStreetMap::openmap`.

* `zoom` defines how much detail you want returned.
10 is about as small as you probably want to go; by 15, you'll probably be waiting a long time for the data to download. 
* `type` defines the format of the base map. Run `?openmap` to see your options, and try them out.


``` r
osm <- openmap(ul,
               lr,
               zoom = 13,    # level of detail. Larger = slower
               type = "osm", # Mainly formatting, some differences in info
               mergeTiles = TRUE )
```

### View and save

View the output (Fig. \@ref(fig:UnityOSM)): 


``` r
plot(osm)
```

<div class="figure" style="text-align: center">
<img src="./figures/UnityOSM.png" alt="OpenStreetMap base layer for landscape around Unity Environmental University." width="90%" />
<p class="caption">(\#fig:UnityOSM)OpenStreetMap base layer for landscape around Unity Environmental University.</p>
</div>

Next, overlay the AOI. 
This instance of `plot` will add object to the active plot device (Fig. \@ref(fig:UnityAOI)).


``` r
plot(aoi_sf, add = TRUE, lwd = 2)
```

<div class="figure" style="text-align: center">
<img src="./figures/UnityAOI.png" alt="The AOI over the OpenStreetMap base layer for landscape around Unity Environmental University." width="90%" />
<p class="caption">(\#fig:UnityAOI)The AOI over the OpenStreetMap base layer for landscape around Unity Environmental University.</p>
</div>

This is the image you need to complete the Week 1 assignment. 
If you are not using R Markdown to build your document for submission, you can save the map from R Studio: right-click on the plot and select "Save image as..." or use the Export menu in the plot view panel.

You are encouraged to view your AOI over a base layer in QGIS, which will allow you to zoom in and out and view more details about your landscape. 
You can also create and save your map in QGIS and submit this in your assignment, if you wish. 

To view your AOI in QGIS, simply open the `View` menu, expand `Add vector layer...` and navigate to your saved AOI `.gpkg` or however you saved it *e.g.* `.shp`. 
Explore plugins for base layers *e.g.* BasemapTiles. 
To create and export a map, find `New print layout...` under the `Project` menu. 

### Note on AOI revisions 

After you've viewed your AOI over a base map, determine if you ought to make adjustments.
Remember, you want an interesting landscape with different types of land uses, ownership, and features (Fig. \@ref(fig:ThreeLandscapes)). 
If you zoom in on your landscape and the basemap doesn't show any green or brown features, you will likely struggle to complete the course project. 
If this is the case, consider increasing the spatial extent, scooting your AOI a bit to capture a more interesting chunk of that area, or select a whole new area entirely. 
