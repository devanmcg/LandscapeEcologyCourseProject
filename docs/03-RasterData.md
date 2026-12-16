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

Land cover classifications from the National Land Cover Database can be retrieved with the `get_nlcd` function from the *FedData* package @[bocinsky2025], which takes the AOI and returns a cropped `SpatRaster` object. 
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
<p class="caption">(\#fig:lcaoiplot)Land cover data for the AOI from the National Land Cover Database plotted with the base plot function. Note that the default CRS for the NLCD gives this plot a major rotation to align data from the extreme east of the country (Maine) with North in a map projection centered over the US.</p>
</div>
      
Secondly, the *tidyterra* package provides `geom_spatraster` to plot SpatRaster objects with `ggplot`, and works alongside vector data plotted with `geom_sf` from *sf* (Fig. \@ref(fig:lcaoigg)):


``` r
pacman::p_load(tidyterra)
ggplot() + theme_void() + 
  geom_spatraster(data = lc_sr) +
  geom_sf(data = aoi_sf, fill = NA, size = 2) +
  coord_sf(crs = 3857) # correct the skew from NLCD's default CRS
```

<div class="figure">
<img src="03-RasterData_files/figure-html/lcaoigg-1.png" alt="Land cover data for the AOI from the National Land Cover Database plotted with a tidyterra geom. Note the projection correction and the AOI overlay (dark outline)." width="672" />
<p class="caption">(\#fig:lcaoigg)Land cover data for the AOI from the National Land Cover Database plotted with a tidyterra geom. Note the projection correction and the AOI overlay (dark outline).</p>
</div>

Thirdly, one can convert raster to vector and plot with packages like *sf* (Fig. \@ref(fig:lcaoivec)). 
Note that this is typically only a good solution with categorical data like these, or after continuous data have been categorized. 


``` r
lc_sf <-
  lc_sr %>% 
    as.polygons(dissolve = TRUE) %>%
    st_as_sf() %>%
    st_transform(3857)
```


``` r
lc_sf %>%
  ggplot() + theme_bw() +
    geom_sf(aes(fill = Class))
```

<div class="figure">
<img src="03-RasterData_files/figure-html/lcaoivec-1.png" alt="Land cover data converted from raster to vector and plotted with geom\_sf." width="672" />
<p class="caption">(\#fig:lcaoivec)Land cover data converted from raster to vector and plotted with geom\_sf.</p>
</div>

### Summarize land cover

Thanks to `tidyterra`, one can work with SpatRasters pretty much like any other object in **R**. 
While area isn't something one can directly calculate from the raster, a trick is to multiply the number of pixels in each class by the area of a single pixel, which can be found with `res` (note that this only works when the raster is projected in a meter-based CRS):


``` r
res(lc_sr)
```

```
## [1] 30 30
```

So 30 m $\times$ 30 m = 900 m^2^:


``` r
# From last week: total area (ha) of the AOI/landscape, to calculate proportions
  aoi_ha = as.numeric(st_area(aoi_sf) * 0.0001)
  lc_sr %>% 
    as_tibble() %>%
    group_by(Class) %>%
    summarize(Pixels = n()) %>% # Counts the number of pixels per class
    mutate(SqM = Pixels * 900,  # area of a 30 x 30 m pixel
           Ha = SqM * 0.0001,   # Convert default square meters to hectares
           `% landscape` = round((Ha/aoi_ha)*100, 1)) %>%
    arrange(desc(Ha)) %>%
      knitr::kable() # simple table function
```



Table: (\#tab:UnityClasses)Land cover classes in the landscape around Unity Environmental University.

|Class                        | Pixels|      SqM|      Ha| % landscape|
|:----------------------------|------:|--------:|-------:|-----------:|
|NA                           |  29804| 26823600| 2682.36|        26.8|
|Mixed Forest                 |  24971| 22473900| 2247.39|        22.4|
|Evergreen Forest             |  10963|  9866700|  986.67|         9.8|
|Pasture/Hay                  |   5938|  5344200|  534.42|         5.3|
|Woody Wetlands               |   4979|  4481100|  448.11|         4.5|
|Deciduous Forest             |   4077|  3669300|  366.93|         3.7|
|Developed, Open Space        |   2582|  2323800|  232.38|         2.3|
|Developed, Low Intensity     |   1915|  1723500|  172.35|         1.7|
|Developed, Medium Intensity  |    703|   632700|   63.27|         0.6|
|Emergent Herbaceous Wetlands |    613|   551700|   55.17|         0.6|
|Barren Land (Rock/Sand/Clay) |    538|   484200|   48.42|         0.5|
|Shrub/Scrub                  |    495|   445500|   44.55|         0.4|
|Grassland/Herbaceous         |    406|   365400|   36.54|         0.4|
|Developed High Intensity     |    204|   183600|   18.36|         0.2|
|Open Water                   |     21|    18900|    1.89|         0.0|

These data indicate that across the whole landscape, the most extensive land cover around Unity Environmental University is forest, especially Mixed Forest, and there are few developed areas (Table \@ref(tab:UnityClasses)). 
As for agricultural land, 5% of the landscape is classified as Pasture/Hay.
While Cropland is a classification in the NLCD, there is apparently so little around Unity that no pixels are classified as such in the NLCD.
Just over a quarter of the landscape has no classification in the NLCD.

### Combine raster and vector data

One can determine land cover classifications for specific areas of the landscape if they are included as features in vector data (Fig. \@ref(fig:PinelandLC)). 
Let's look at the largest protected area in the landscape, [Pineland Public Land](https://apps.web.maine.gov/cgi-bin/online/doc/parksearch/details.pl?park_id=62):


``` r
pl_lc <- 
  padus_sf %>%
    st_transform(5070) %>%          # CRS of NLCD
    filter(Name == 'Pineland') %>%  # Focus on Pineland state park 
    vect() %>%                      # convert to spatVector (terra's vector format)
    crop(lc_sr, ., mask = T)        # Crop NLCD data to Pineland
```
  

``` r
ggplot() + theme_void() + 
  geom_spatraster(data = pl_lc) +
  geom_sf(data = filter(padus_sf, Name == 'Pineland'), 
          fill = NA, size = 2) +
  coord_sf(crs = 3857)
```

<div class="figure">
<img src="03-RasterData_files/figure-html/PinelandLC-1.png" alt="Map of land cover classifications for Pineland Public Land, a state park near Unity Environmental University." width="672" />
<p class="caption">(\#fig:PinelandLC)Map of land cover classifications for Pineland Public Land, a state park near Unity Environmental University.</p>
</div>

In addition to cropping the maps, one can `extract` the data for vector features. 
Note that functions `vect` and `extract` are from the *terra* package, the former the vector data complement of `rast` that creates a `SpatVector` object.


``` r
padus_sf %>%
  st_transform(5070) %>%
  filter(Name == 'Pineland') %>% 
  vect() %>% 
 extract(lc_sr, .) %>%
  group_by(Class) %>%
  summarize(nCells = n()) %>%
  mutate(SqM = nCells * 900, 
         Ha = SqM * 0.0001) %>%
  arrange(desc(Ha)) %>%
    knitr::kable()
```



Table: (\#tab:PinelandCoverSum)Land cover classifications for Pineland Public Land.

|Class                        | nCells|     SqM|     Ha|
|:----------------------------|------:|-------:|------:|
|Evergreen Forest             |   2368| 2131200| 213.12|
|Mixed Forest                 |   2302| 2071800| 207.18|
|Deciduous Forest             |    219|  197100|  19.71|
|Woody Wetlands               |    205|  184500|  18.45|
|Shrub/Scrub                  |     58|   52200|   5.22|
|Developed, Open Space        |     38|   34200|   3.42|
|Developed, Low Intensity     |     25|   22500|   2.25|
|Developed, Medium Intensity  |      2|    1800|   0.18|
|Emergent Herbaceous Wetlands |      1|     900|   0.09|

As one might expect, Pineland is dominated by Evergreen and Mixed Forest, and as a state park property, it has very little developed area (Table \@ref(tab:PinelandCoverSum)). 

Finally, let's compare land cover across two tracts under different ownership, the largest state park (Pineland) and the Pisgah Hill Preserve we worked with earlier: 


``` r
pacman::p_load(spatialEco) # provides sf_dissolve() shortcut function
# Copy-Paste warning: place names and named object unique to example
# Combine the Pineland and Pisgah Hill conservation areas
  PinePisgah <-  
    bind_rows(
    filter(padus_sf, Name == 'Pineland') , 
    filter(padus_sf, str_detect(Name, 'Pisgah')) %>%
      mutate(Name = 'Pisgah Hill') )  %>%
    sf_dissolve("Name") 
# Crop the land cover data to the focal conservation areas
  comp_lc <- 
    PinePisgah %>%
      st_transform(5070) %>%
      vect() %>% 
      crop(lc_sr, ., mask = T)
```


``` r
# Plot
  PinePisgah %>%
    ggplot() + theme_void() + 
      geom_spatraster(data = comp_lc) +
      geom_sf(fill = NA, size = 2) +
     geom_sf_label(aes(label = Name), 
                   position = position_nudge(x = c(0, -2500), 
                                             y = c(-2000, 500))) + 
      coord_sf(crs = 3857) 
```

<div class="figure">
<img src="03-RasterData_files/figure-html/unnamed-chunk-5-1.png" alt="Land cover classifications for two conservation areas near Unity Environmental University: Pineland state park, and the Pisgah Hill private/NGO nature reserve." width="672" />
<p class="caption">(\#fig:unnamed-chunk-5)Land cover classifications for two conservation areas near Unity Environmental University: Pineland state park, and the Pisgah Hill private/NGO nature reserve.</p>
</div>

One can retrieve theland cover data for each conservation area from the NLCD raster with *terra* functions `vect` and `extract`:


``` r
# Extract and combine with Name column
  pp_rawLC <-
    bind_rows(  
      # Extract land cover data for Pisgah Hill Preserve
      padus_sf %>%
        filter(str_detect(Name, 'Pisgah'), 
               Owner != 'Private') %>%
        mutate(Name = 'Pisgah Hill') %>% 
        st_transform(5070) %>%         
        vect() %>% 
        extract(lc_sr, ., cells = T) %>%
        add_column(Name = "Pisgah Hill", .before = 1), 
      # Extract land cover data for Pineland Public Land
      padus_sf %>%
        st_transform(5070) %>%
        filter(Name == 'Pineland') %>% 
        vect() %>% 
        extract(lc_sr, ., cells = T) %>%
        add_column(Name = "Pineland", .before = 1)
    ) %>% tibble()
```

Now one can summarize land cover data by class within each conservation area. 
Here the proportions of each landscape are calculated and presented as a bar graph that compares the dominant land cover classes (Fig. \@ref(fig:PropBarGraph)): 


``` r
# Summarize  
  pp_rawLC %>%
    group_by(Name, Class) %>%
    summarize(nCells = n()) %>%
    mutate(SqM = nCells * 900, 
           Ha = SqM * 0.0001, 
           Prop = Ha / sum(Ha) ) %>%
# Limit to classes > 2% of landscapes
  filter(Prop > 0.02) %>%
# Plot as a bar chart
  ggplot() + theme_bw(14) +
    geom_bar(aes(x = reorder(Class, -Prop), 
                 y = Prop, 
                 fill = Name), 
             stat = 'identity', 
             position = position_dodge()) +
    labs(x = "Land cover classification", 
         y = "Proportion covered") +
    theme(legend.position = 'inside', 
          legend.position.inside = c(0.8, 0.75), 
          axis.text.x = element_text(color = 'black'), 
          panel.grid.major.x = element_blank())
```

<div class="figure">
<img src="03-RasterData_files/figure-html/PropBarGraph-1.png" alt="Proportion of two conservation areas near Unity Environmental University assigned to four land cover types in the NLCD." width="576" />
<p class="caption">(\#fig:PropBarGraph)Proportion of two conservation areas near Unity Environmental University assigned to four land cover types in the NLCD.</p>
</div>

## Continuous environmental data 

Recall from the readings that raster data can also be *continuous*---each pixel is assigned a numeric value. 
Many types of continuous data are available from space-based earth observation systems that begin with the raw data for each electromagnetic wavelength (band) collected by individual sensors. 
For analysis, these raw data are often used to calculate an index that represents (or at least estimates) some ecological property of interest. 
There is a [vast array of spectral indices](https://awesome-spectral-indices.github.io/awesome-spectral-indices/indices/) out there; purely for an example, this script uses the popular Normalized Differenced Vegetation Index (NDVI), which was mentioned in the readings. 

Recall also from the course readings that there are several options for remotely-sensed imagery available; again, purely for example purposes (and to be consistent with the resolution of data used above), this script uses data from [NASA's Landsat program](https://science.nasa.gov/mission/landsat/). 

And finally, there are many ways to access remotely-sensed imagery, each with advantages and disadvantages that tend to become more or less important depending on the quirks of a specific project.
The script here uses the *rsi* package @[rsi], which allows one to both (1) pull raw imagery from freely-available [SpatioTemporal Asset Catalogs](https://stacspec.org/en) and (2) calculate common spectral indices.  


``` r
# Load Remote Sensing Imagery package
  pacman::p_load(rsi)
```

### Fetch Landsat multispectral data 

*rsi* provides several functions to retrieve remotely-sensed imagery. 
Each function can take a lot of arguments to customize the request sent to the cloud-based imagery servers, and all of these options can be overwhelming. 
The script below is parameterized to make a fairly specific request for  generally clean data that serve the purpose of the example exercise. 
If this were a formal research context, the user must learn about each argument and understand how the data are being manipulated before being returned. 

This example retrieves Landsat data with the `get_landsat_imagery` function. 
Behind the scenes, *rsi* downloads raw image files---cropped to the defined AOI---and can stash them in a temporary folder on the local disk. 
This requires potentially handling a lot of data, but with the default stashing of raw imagery in a temp file, the data won't take up disk space very long. 

Still, handling a lot of data can make this step quite slow, especially on slow Internet connections. 
*rsi* does the compositing locally, and thus downloads all available scenes within the given timeframe, even though the output is a single image.
Two considerations to speed up data transfer include: 

* _Narrow time frame_. Here we want three seasons' worth of data, but retrieving every image between the first spring date and last fall date is unnecessary. 
Making a separate call for each season helps limit what gets downloaded and generally makes the compositing more straightforward even if there is repeated script in the workflow. 

* _Specify bands_. The more bands requested, the slower the download. NDVI only requires two bands (Red and NearInfraRed, aka NIR). `landsat_band_mapping` identifies available bands; here we use it in the `asset_names` argument to request only Landsat bands 4 and 5 (for Red and NIR, respectively).


``` r
# Composite imagery for bands 4 (Red) and 5 (NIR)
# Spring 2026
  spring_ls89 <- 
    get_landsat_imagery(
      aoi_sf,
      start_date = "2026-04-01",
      end_date = "2026-04-15",
      platforms = c("landsat-9", "landsat-8"),
      output_filename = tempfile(fileext = ".tif"),
      asset_names = landsat_band_mapping$planetary_computer_v1[c(4,5)],
      mask_function = landsat_mask_function, 
      composite_function = 'median' )
# Summer 2026
  summer_ls89 <- 
    get_landsat_imagery(
      aoi_sf,
      start_date = "2026-06-15",
      end_date = "2026-07-15",
      platforms = c("landsat-9", "landsat-8"),
      output_filename = tempfile(fileext = ".tif"),
      asset_names = landsat_band_mapping$planetary_computer_v1[c(4,5)],
      mask_function = landsat_mask_function, 
      composite_function = 'median' )
# Autumn 2026
  fall_ls89 <- 
    get_landsat_imagery(
      aoi_sf,
      start_date = "2026-10-10",
      end_date = "2026-11-11",
      platforms = c("landsat-9", "landsat-8"),
      output_filename = tempfile(fileext = ".tif"),
      asset_names = landsat_band_mapping$planetary_computer_v1[c(4,5)],
      mask_function = landsat_mask_function, 
      composite_function = 'median' )
```

### Calculate vegetation index 

The objects defined above are not the raster data themselves, but connections to the imagery stashed in the temp folder. 
To work with them as raster data, one must specifically bring them into the **R** session; here, using `terra::rast`.^[While this might seem like an unnecessary step, it saves one from having to deal with the awkward filenames involved with downloading and handling multiple remotely-sensed images.]


``` r
# load into session (from temp folder) as spatRaster
  spring_bands <- rast(spring_ls89)
  summer_bands <- rast(summer_ls89)
  fall_bands <- rast(fall_ls89)
```

A shortcut *rsi* provides is a connection to the spectral database [Awesome Spectral Indices](https://awesome-spectral-indices.github.io/awesome-spectral-indices/indices/) via the function `spectral_indices`, which retrieves the information necessary to calculate each of the available indices. 
Creating the object `NDVI` allows the information from ASI to be provided as an argument to the *rsi* function `calculate_indices`, which is applied here to each seasons' composite rasters for Landsat bands 4 and 5:


``` r
# Define desired spectral indices
  asi = spectral_indices(download_indices = TRUE) # all indices rsi can do
  NDVI = asi[asi$short_name == "NDVI", ] # get info rsi needs for NDVI

# Calculate NDVI and stash in temp folder (can also save locally)
  spr_vi <- 
    calculate_indices(
      spring_bands,
      NDVI,
      output_filename = tempfile(fileext = ".tif"),
      overwrite = T) 
  sum_vi <- 
    calculate_indices(
      summer_bands,
      NDVI,
      output_filename = tempfile(fileext = ".tif"),
      overwrite = T) 
  fall_vi <- 
    calculate_indices(
      fall_bands,
      NDVI,
      output_filename = tempfile(fileext = ".tif"),
      overwrite = T) 
```

Again, the objects created above are connections to the NVDI `.tif` files in the temp folder and need to be specifically brought into the **R** environment as raster data.^[If for whatever reason one wants to keep these data, one can assign a specific path and name in the `output_filename` argument.] 
In doing this, one can build a multi-layer raster file that stores each season as a named layer in a single raster:


``` r
# retrieve NDVI from temp folder & create multi-layer raster file to save locally  
  ndvi <- rast(spr_vi)          # Initiate with first layer
  names(ndvi) <- "Spring"       # rename with specific season
  ndvi$Summer <- rast(sum_vi)   # attach second layer to assigned name
  ndvi$Fall <- rast(fall_vi)    # attach second layer to assigned name
```

When multiple layers are stored in a single spatRaster object, `plot` automatically shows them all:


``` r
# sneak a peek 
  plot(ndvi)
```

<img src="03-RasterData_files/figure-html/unnamed-chunk-12-1.png" alt="" width="672" />

These NDVI data are what we ultimately wanted; while data so far have been stashed in the temp folder, now we can properly write the multi-layer NDVI raster to the local disk: 


``` r
# save to disk
writeRaster(ndvi, file = "./landsat_ndvi.tif", overwrite=T)
```

### Apply continuous data 

One can combine data types to address more specific research questions. 
For example, *How does NDVI change over the seasons for different forest types?* And to go even further, *Do these seasonal, forest type-specific trends vary between different tracts in the landscape?*

To address these questions, focus again on the Pineland/Pisgah Hill comparison. 
Get the land cover information for each tract in the vector format:


``` r
# Copy-Paste warning: PinePisgah is unique to the example!
pp_lc <-   
  lc_sf  %>%
    st_intersection(PinePisgah)

pp_lc %>%
  ggplot() + theme_void() +
    geom_sf(aes(fill = Class)) +
      # some ggplot wizardry to hack labels:
       geom_sf_label(data = . %>%
                       group_by(Name) %>%
                       slice(1) , 
                     aes(label = Name), 
                     # these values unique to example
                     position = position_nudge(x = c(000, -500), 
                                               y = c(-2500, 1500)))
```

<div class="figure">
<img src="03-RasterData_files/figure-html/CatLandClassesGG-1.png" alt="Categorical land cover classifications for two conservation areas near Unity Environmental University." width="576" />
<p class="caption">(\#fig:CatLandClassesGG)Categorical land cover classifications for two conservation areas near Unity Environmental University.</p>
</div>

The `extract` function accepts an optional argument, `fun`, that allows one to define one or more specific function(s) that will be used to return summaries of raster data retrieved from within the vector polygons, instead of simply returning each pixel's value. 
Here, the NDVI data are summarized as mean and standard deviation (with `mean` and `sd`, respectively) for each land cover type in both conservation areas. 
Binding the results with the original categories assigned in the vector data provide the columns of information one needs to interpret the summarized data:


``` r
# Copy-Paste warning: the filter on forests is unique to the example
pp_lc_sum <-
  pp_lc %>%
    vect() %>%  # convert to terra format
    extract(ndvi, ., 
            fun = c('mean','sd')) %>%   # summarize functions
    cbind(vect(pp_lc)) %>%    # bind NDVI summary stats to categorical data
    filter(str_detect(Class, 'Forest'))  # Focus on forests; unique to example

pp_lc_sum %>%
  mutate(across(where(is.numeric), ~ round(.x, 2))) %>%
    knitr::kable()
```



Table: (\#tab:ForestNDVI)Snippet of summarized NDVI in forested areas of conservation areas by season.

| ID| mean_Spring| mean_Summer| mean_Fall| sd_Spring| sd_Summer| sd_Fall|Class            |Name        |
|--:|-----------:|-----------:|---------:|---------:|---------:|-------:|:----------------|:-----------|
|  4|        0.51|        0.89|      0.66|      0.07|      0.02|    0.06|Deciduous Forest |Pineland    |
|  5|        0.66|        0.87|      0.76|      0.06|      0.02|    0.05|Evergreen Forest |Pineland    |
|  6|        0.62|        0.89|      0.70|      0.08|      0.01|    0.05|Mixed Forest     |Pineland    |
| 14|        0.56|        0.89|      0.67|      0.06|      0.01|    0.03|Deciduous Forest |Pisgah Hill |
| 15|        0.69|        0.87|      0.74|      0.07|      0.03|    0.04|Evergreen Forest |Pisgah Hill |
| 16|        0.64|        0.89|      0.70|      0.07|      0.02|    0.04|Mixed Forest     |Pisgah Hill |

One can use `tidyverse` functions to re-organize and visualize the summarized data, to plot changes in NDVI over the course of three seasons by forest type and conservation area:


``` r
pp_lc_sum %>%
  # First: use 3 dplyr functions to wrangle NDVI summary data
  # from terra's wide format into long format for ggplot
    pivot_longer(names_to = 'col', 
                 values_to = 'value', 
                 cols = c(mean_Spring:sd_Fall)) %>%
    separate(col, into = c('type', 'Season'), sep = '_' ) %>%
    pivot_wider(names_from = type, 
                values_from = value) %>%
  # Second: Further wrangling to make the plot intuitive to read
    mutate(Season = factor(Season, 
                           levels = c('Spring', 'Summer', 'Fall'))) %>%
  # Third: Create the plot
    ggplot() + theme_bw(14) +
      geom_line(aes(x = Season, y = mean,
                    color = Name, group = Name), 
                position = position_dodge(width = 0.25))+
      geom_errorbar(aes(x = Season, color = Name,
                        ymin = mean - sd,
                        ymax = mean + sd),
                    position = position_dodge(width = 0.25),
                    width = 0.5    ) +
      geom_point(aes(x = Season, y = mean, 
                     shape = Name, fill = Name), 
                 color = 'grey50', size = 4,
                 position = position_dodge(width = 0.25)) +
      labs(y = "Greenness (NDVI)") +
      scale_shape_manual(values = c(21:24)) +
      facet_wrap(~Class)
```

<div class="figure">
<img src="03-RasterData_files/figure-html/NDVItypes-1.png" alt="Seasonal trends in NDVI values for three forest types in two conservation areas near Unity Environmental University." width="768" />
<p class="caption">(\#fig:NDVItypes)Seasonal trends in NDVI values for three forest types in two conservation areas near Unity Environmental University.</p>
</div>

The result is a pretty straightforward visualization of deceptively complex data to answer an ecological question---*How does greenness in different forest types in different locations change with the seasons?* 

Given that the point of this exercise is to demonstrate how thing work, the answers aren't too surprising: Forests are greenest---thus, presumably, doing the most photosynthesis---in the summer, and evergreen forests are greener than deciduous forests in the spring and fall---presumably because the latter lost their leaves. 
We can also conclude there doesn't seem to be very much difference between the two conservation areas. 

But don't forget the data that went into Fig. \@ref(fig:NDVItypes) were initially collected over multiple days from sophisticated satellites orbiting over 400 miles (700 km) above the forests they were focused on. 
With just a few lines of **R** script, one can take 6963 composited pixel-level data points from the remotely-sensed data to create simple graphs.
