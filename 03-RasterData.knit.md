# Raster data: Categorical and continuous vegetation data

Rasters are grids of equally-sized cells known as pixels to which values are assigned. 
Unlike vector data, which contain data only where a feature has been defined, the entire extent of a raster is gridded (if a cell does not have a value, it is given an NA). 
Values assigned in raster data can either be categorical---*e.g.* Small, Medium, Large---or continuous---*e.g.* real numbers between -1 and 1.
While continuous data can be categorized---*e.g.* Low, Medium, High---continuous and categorical data types cannot be stored in the same raster file.


``` r
# Load packages required for Week 2 (pacman will ignore if they are already loaded)
  pacman::p_load(tidyverse, sf)
# Re-load spatial vector data
  aoi_sf <- st_read('./CourseProject.gpkg', 'AOI')
  padus_sf <- st_read('./CourseProject.gpkg', 'padus') 
```



## Categorical land cover data

A common type of categorical raster data in landscape ecology is land cover classification. 
While there are numerous criteria and sources for land cover classifications, this example uses the [USGS National Land Cover Database](https://www.usgs.gov/centers/eros/science/annual-national-land-cover-database) for the conterminous US.

Land cover classifications from the National Land Cover Database can be retrieved with the `get_nlcd` function from the *FedData* package (@bocinsky2025), which takes the AOI and returns a cropped `SpatRaster` object. 
`SpatRaster` is the native format of the *terra* package, which is a good option for working with rasterized data in **R**.


``` r
pacman::p_load(FedData, terra)   
# fetch cropped raster
  lc_sr <- 
    get_nlcd( template = aoi_sf,
              label = "Unity",
              year = 2019, 
              force.redo = TRUE)
# save cropped raster locally
  writeRaster(lc_sr, file='./data/NLCD.tif')
```
      
*If running the above returns an error such as `Error in curl::curl_fetch_memory(url, handle = handle) : Error in the HTTP2 framing layer [www.mrlc.gov]`, just try to run it again. Some service on the other side was likely just busy in the moment you made your request.*

There are several options for visualizing these data. 
Firstly, *terra* supports the base `plot` function (Fig. \@ref(fig:lcaoiplot)): 


``` r
plot(lc_sr)
```

<div class="figure">
<img src="03-RasterData_files/figure-html/lcaoiplot-1.png" alt="Land cover data for the AOI from the National Land Cover Database plotted with the base plot function. Note that the default CRS for the NLCD gives this plot a major rotation to align data from the extreme east of the country (Maine) with North in a map projection centered over the US." width="672" />
<p class="caption">Land cover data for the AOI from the National Land Cover Database plotted with the base plot function. Note that the default CRS for the NLCD gives this plot a major rotation to align data from the extreme east of the country (Maine) with North in a map projection centered over the US.</p>
</div>
      
Secondly, the *tidyterra* package provides `geom_spatraster` to plot SpatRaster objects with `ggplot`, and works alongside vector data plotted with `geom_sf` from *sf* (Fig. \@ref(fig:lcaoigg)):













































