# Vector data: Protected lands ownership {#VecDat}

To better understand what types of natural areas are in your landscape, you will retrieve vector data from the US Geological Survey's Protectd Areas Database of the United States, or [PAD-US](https://www.usgs.gov/programs/gap-analysis-project/science/pad-us-data-overview):

> America's official national inventory of U.S. terrestrial and marine protected areas that are dedicated to the preservation of biological diversity and to other natural, recreation and cultural uses.

Protected areas include those owned and managed by governments---Federal, state, and local---as well as several owned by non-governmental organizations. 
Lots more information about PAD-US, including links to the  definitions of various entries and their criteria, [is here](https://www.usgs.gov/programs/gap-analysis-project/science/protected-areas-resources).

## Fetch and process PAD-US data


``` r
# Load packages required for Week 2 (pacman will ignore if they are already loaded)
  pacman::p_load(tidyverse, sf)
# Re-load AOI 
  aoi_sf <- st_read('./CourseProject.gpkg', 'AOI')
```




``` r
# FedData::get_padus returns PADUS data as a list to accommodate request for >1 layer
  padus_list <- FedData::get_padus(
                  template = aoi_sf,
                  label = "Unity",         # unique to example. A value is required.
                  layer = "Manager_Name")  # most relevant layer, also the default
# Convert list format to sf object
  padus_mn <- padus_list$Manager_Name 
# Wrangle PADUS data    
  padus_sf <- 
    padus_mn %>%
      st_transform(3857) %>% # Meters-based CRS for math operations
      mutate( # these are the steps to calculate area by feature:
              SqM = st_area(.),        # st_area returns square meters
              SqM = as.numeric(SqM),   # convert area class to numeric
              Ha = SqM * 0.0001,       # convert sq m to hectares
              Ha = round(Ha, 1) # rounding looks better in tables
             ) %>%
      select(Own_Type, Loc_Own, Unit_Nm, Ha) %>% # 4 relevant columns
      rename(OwnerType = Own_Type, # Class of owner (NGO, GOV, etc.)
             Owner = Loc_Own,      # Owner identity
             Name = Unit_Nm)       # Name of the tract
```

Sneak a peak at what the PAD-US data look like: 


``` r
padus_sf %>%
  tibble() %>%
  select(-geom) %>%
  slice(1:10) %>%
    knitr::kable()
```



Table: (\#tab:unnamed-chunk-2)First 10 rows of the PADUS data for landscape around Unity.

|OwnerType |Owner                           |Name                                             |    Ha|
|:---------|:-------------------------------|:------------------------------------------------|-----:|
|NGO       |Royal River Conservation Trust  |Bradley - Pineland Corridor                      |  84.6|
|DIST      |Maine Minor Civil Division      |Miscellaneous Municipal Lands                    |  46.7|
|DIST      |Maine Minor Civil Division      |Pownal Municipal Woodlot                         |  69.7|
|DIST      |Maine Minor Civil Division      |Pownal Municipal Woodlot-Allen Road              |  72.9|
|NGO       |Royal River Conservation Trust  |Bradbury-Pineland Corridor                       |  42.9|
|NGO       |Royal River Conservation Trust  |Fern Hollow Preserve-Fern Hollow Preserve: Cluff |   9.2|
|NGO       |Royal River Conservation Trust  |Pisgah Hill Preserve-Pisgah Hill Preserve - Snow |   1.5|
|STAT      |Maine Bureau of Parks and Lands |Pineland                                         |  78.2|
|STAT      |Maine Bureau of Parks and Lands |Pineland                                         | 300.2|
|DIST      |Maine Minor Civil Division      |Christopher Road Subdivision Open Space          |   7.6|
 
 To save the PAD-US data for your landscape, write it as a layer to `CourseProject.gpkg`:   
    

``` r
  st_write(padus_sf, './CourseProject.gpkg', 'padus')
```

Basic look at the tracts from PAD-US that fall into the AOI:


``` r
ggplot() + theme_bw() +
  geom_sf(data = aoi_sf) +
  geom_sf(data = padus_sf, 
          fill = 'lightgreen') 
```

<img src="02-VectorData_files/figure-html/unnamed-chunk-4-1.png" alt="" width="672" />

You can also plot the tracts over the map you made in Week 1. 
Seeing linear features like roads and waterways helps explain why a number of different tracts have the same name: 


``` r
plot(osm)
plot(padus_sf, add = TRUE, col = 'lightgreen')
plot(aoi_sf, add = TRUE, lwd = 2)
```

<div class="figure">
<img src="./figures/UnityPADUS.png" alt="PAD-US tracts in the landscape around Unity Environmental University. " width="75%" />
<p class="caption">(\#fig:UnityPADUS)PAD-US tracts in the landscape around Unity Environmental University. </p>
</div>

## Summarize land tenure

### View and clean data

Take a look at who owns land in your landscape:


``` r
padus_sf %>%
  tibble() %>%  # convert from geospatial object to data object
  select(OwnerType, Owner) %>% # focus on these columns
  lapply(unique) # lapply: applies function across all columns
```

```
## $OwnerType
## [1] "NGO"  "DIST" "STAT" "PVT"  "UNK" 
## 
## $Owner
## [1] "Royal River Conservation Trust"  "Maine Minor Civil Division"     
## [3] "Maine Bureau of Parks and Lands" "University of Maine System"     
## [5] "PVT"                             "UNK"                            
## [7] "Private"
```

One can consult the [PAD-US Data Dictionary](https://d9-wret.s3.us-west-2.amazonaws.com/assets/palladium/production/s3fs-public/media/files/PADUS_Standard_Tables_1.xlsx) to interpret the ownership codes. 
Around Unity, the protected areas in PAD-US are owned by non-governmental organizations (NGO), local government entities (DIST), state government (STAT), and private (PVT) and unknown (UNK) owners. 
For DIST, the data dictionary says "Regional Agency Special Districts (DIST) include limited purpose governmental units that exist separately from local governments such as county or municipal (e.g. some Regional Parks, Greenbelts, Water Management Areas)."

> **Be aware!** This is a case of script written specifically for the example. 
> It is highly unlikely that your landscape has NGOs called the Royal River Trust or towns named Pownal. 
> *Copy-paste these chunks for your own landscape analysis with caution.* 

One can also see that there are four main owners in this landscape. 
While one can probably guess from this list which owners fall under each ownership type, one can find out for sure: 


``` r
padus_sf %>%
  tibble() %>%
  select(-Ha, -geom, -Name) %>%
  group_by(OwnerType) %>%
  unique() %>%
    knitr::kable( ) 
```



Table: (\#tab:unnamed-chunk-7)Landowners around Unity Environmental University identified in the PAD-US dataset by ownership type.

|OwnerType |Owner                           |
|:---------|:-------------------------------|
|NGO       |Royal River Conservation Trust  |
|DIST      |Maine Minor Civil Division      |
|STAT      |Maine Bureau of Parks and Lands |
|STAT      |University of Maine System      |
|PVT       |PVT                             |
|UNK       |UNK                             |
|PVT       |Private                         |

The NGO is the Royal River Conservation Trust, and there are two state entities that own land around Unity: the Maine Bureau of Parks and Lands, and the University of Maine System. 

The local government entity, Maine Minor Civil Division, sounds vague. 
It turns out *minor civil divisions* are designations from the [US Census Bureau](https://www.census.gov/programs-surveys/popest/guidance-geographies/terms-and-definitions.html). 
Let's query the data and see what this refers to, specifically, in the landscape around Unity:


``` r
padus_sf %>%
  tibble() %>%
  filter(OwnerType == 'DIST') %>%
  select(-geom, -OwnerType)  %>%
  arrange(desc(Ha)) %>%
   knitr::kable( )
```



Table: (\#tab:LocalTracts)Local government-owned tracts ranked by area.

|Owner                      |Name                                    |    Ha|
|:--------------------------|:---------------------------------------|-----:|
|Maine Minor Civil Division |Pownal Municipal Woodlot                | 142.6|
|Maine Minor Civil Division |Pownal Municipal Woodlot-Allen Road     |  72.9|
|Maine Minor Civil Division |Pownal Municipal Woodlot                |  69.7|
|Maine Minor Civil Division |Miscellaneous Municipal Lands           |  46.7|
|Maine Minor Civil Division |Unknown                                 |  46.7|
|Maine Minor Civil Division |Town Gravel Pit                         |  25.0|
|Maine Minor Civil Division |Christopher Road Subdivision Open Space |   7.6|

There are seven tracts in the landscape. 
Three of them are owned by the town of Pownal and appear similarly named, although not named identically.
Let's see how these tracts are related spatially: 


``` r
# NOTE: Filtering by a place name is unique to the dataset
padus_sf %>%
  filter(str_detect(Name, 'Pownal')) %>% # filter any name with Pownal
  ggplot() + theme_bw() +
   geom_sf(fill = 'lightgreen') +
   geom_sf(data = aoi_sf, fill = NA) 
```

<img src="02-VectorData_files/figure-html/PownalTractsMap-1.png" alt="" width="672" />

The map shows two tracts on the east side of the landscape. 
But the dataset lists three tracts. 
Force a plot by the names given in the data:


``` r
# NOTE: AGAIN--Filtering by a place name is unique to the dataset
padus_sf %>%
  filter(str_detect(Name, 'Pownal')) %>% # filter any name with Pownal
  mutate(Name = str_remove(Name, 'Pownal Municipal')) %>% # shorten label for clarity
  ggplot() + theme_bw() +
  geom_sf(fill = 'lightgreen') +
  facet_wrap(~Name) # split map by tract names
```

<img src="02-VectorData_files/figure-html/unnamed-chunk-8-1.png" alt="" width="672" />

The "Allen Road" designation appears to be redundant---the "Pownal Municipal Woodlot" consists of two tracts, not three. 
So as to not overestimate the area in the landscape owned by municipalities, it is best to filter the redundant tract out. 
(There are several GIS tools to combine or join features that have overlapping geometries, but reviewing them all here is beyond the scope of this exercise.) 


``` r
# No longer pointing out that filtering by a place name is unique to the dataset
padus_sf <- filter(padus_sf, !str_detect(Name, 'Allen Road'))
# Confirm the removal of the Allen Road feature
  padus_sf %>%
    tibble() %>%
    select(Name, Ha) %>%
    filter(str_detect(Name, 'Pownal'))
```

```
## # A tibble: 2 × 2
##   Name                        Ha
##   <chr>                    <dbl>
## 1 Pownal Municipal Woodlot  69.7
## 2 Pownal Municipal Woodlot 143.
```

The dataset now has entries for just the two spatially-discrete tracts attributed to "Pownal Municipal Woodlot". 

Recall from above many individual tracts are listed in the data. 
The above steps ought to be repeated for each to ensure there are no other redundant entries. 

Something is particularly suspicious about several tracts owned by the NGO, the Royal River Conservation Trust (Fig. \@ref(fig:RRCT)):


``` r
padus_sf %>%
  select(-OwnerType) %>%
  filter(Name == 'Bradley - Pineland Corridor' |
         str_detect(Name, 'Pisgah Hill')) %>%
  ggplot() + theme_bw() +
  geom_sf(fill = 'lightgreen') +
  geom_sf_text(aes(label = Ha)) + 
  facet_wrap(~Name)
```

<div class="figure">
<img src="02-VectorData_files/figure-html/RRCT-1.png" alt="Potentially redundant tracts in the PAD-US database." width="672" />
<p class="caption">(\#fig:RRCT)Potentially redundant tracts in the PAD-US database.</p>
</div>

The large tract called Bradley - Pineland Corridor is repeated under Pisgah Hill Preserve (Fig. \@ref(fig:RRCT)). 
Why is this problematic?
It artificially inflates the amount of land that appears to be owned by the Royal River Conservation Trust (Table \@ref(tab:ExtraTract)). 


Table: (\#tab:ExtraTract)Effect of removing a redundant tract on the calculation of total area owned by the Royal River Conservation Trust.

| Tracts| Total area (ha)|
|------:|---------------:|
|      8|           236.2|
|      7|           151.6|

So let's remove that repeated feature, as we did above: 


``` r
  padus_sf <- filter(padus_sf, Name != 'Bradley - Pineland Corridor')
```

Meanwhile, tracts with "Pisgah Hill" in the name also seem to be kind of a mess (Table \@ref(tab:PGH)):


``` r
padus_sf %>%
  tibble() %>%
    select(Owner, Name, Ha) %>%
    filter(str_detect(Name, 'Pisgah Hill')) %>%
      knitr::kable()
```



Table: (\#tab:PGH)Different ownership information related to Pisgah Hill.

|Owner                          |Name                                              |   Ha|
|:------------------------------|:-------------------------------------------------|----:|
|Royal River Conservation Trust |Pisgah Hill Preserve-Pisgah Hill Preserve - Snow  |  1.5|
|Royal River Conservation Trust |Pisgah Hill Preserve                              | 35.8|
|Royal River Conservation Trust |Pisgah Hill Preserve                              | 83.8|
|Royal River Conservation Trust |Pisgah Hill Preserve                              |  8.5|
|Royal River Conservation Trust |Pisgah Hill Preserve                              | 14.0|
|PVT                            |Pisgah Hill Project                               |  8.0|
|Private                        |Pisgah Hill Preserve-Pisgah Hill Preserve - Chhem |  0.0|

For those identified as being owned by the Royal River Conservation Trust, a reasonable explanation is that the Trust acquired land for the Pisgah Hill Preserve at different times and/or from different owners. 
While this is not required for our purposes here, let's take a quick look at how to simplify features with a step called a *dissolve*: 


``` r
# group_by + summarize performs the dissolve
  padus_sf %>%
    filter(Owner == 'Royal River Conservation Trust',
          str_detect(Name, 'Pisgah Hill Preserve')) %>%
    mutate(Name = str_extract(Name, "Pisgah Hill Preserve")) %>%
    group_by(Name) %>%
    summarize(Ha = sum(Ha))
```

```
## Simple feature collection with 1 feature and 2 fields
## Geometry type: MULTIPOLYGON
## Dimension:     XY
## Bounding box:  xmin: -7819321 ymin: 5452014 xmax: -7817213 ymax: 5454921
## Projected CRS: WGS 84 / Pseudo-Mercator
## # A tibble: 1 × 3
##   Name                    Ha                                                geom
##   <chr>                <dbl>                                  <MULTIPOLYGON [m]>
## 1 Pisgah Hill Preserve  144. (((-7818563 5452319, -7818683 5452140, -7818850 54…
```

Now there is a single entry for all tracts in the 143.6-ha Pisgah Hill Preserve (Fig. \@ref(fig:dissolvedPGH)): 


``` r
padus_sf %>%
      filter(Owner == 'Royal River Conservation Trust',
             str_detect(Name, 'Pisgah Hill Preserve')) %>%
  mutate(Name = str_extract(Name, "Pisgah Hill Preserve")) %>%
  group_by(Name) %>%
  summarize(Ha = sum(Ha)) %>%  
  ggplot() + theme_bw() +
    geom_sf(fill = 'lightgreen') +
    geom_sf_text(aes(label = Ha)) + 
    facet_wrap(~Name)
```

<div class="figure">
<img src="02-VectorData_files/figure-html/dissolvedPGH-1.png" alt="The Pisgah Hill Preserve as a single multipolygon feature following data clean-up and dissolve." width="672" />
<p class="caption">(\#fig:dissolvedPGH)The Pisgah Hill Preserve as a single multipolygon feature following data clean-up and dissolve.</p>
</div>

Finally, there are two features associated with Pisgah Hill but are identified as being privately-owned. 
While it might be tempting to assume the 8-ha "Pisgah Hill Project" is actually part of the Pisgah Hill Preserve and has just been entered incorrectly into the PAD-US, without more local information, we cannot make this assumption and should leave the tract as it is. 
(We'll ignore the very tiny, 0 ha feature.)

The nature and number of necessary data cleaning steps will vary by landscape.
It is your responsibility to make an honest effort to identify and resolve suspicious elements in your data, but as we just saw, some inconsistencies must be left alone. 

### Summarize land ownership

Once the local PAD-US data have been cleaned up as well as possible, one can generate summary tables on land ownership. 
While the specific summaries to be generated depend on one's interest, here are a few basic ones that can be generated for any PAD-US data. 


``` r
# Update ownership types for clarity in the report
  padus_sf <- mutate(padus_sf, 
                       OwnerType = case_when(
    OwnerType == 'DIST' ~ 'Local government', 
    OwnerType == 'STAT' ~ 'State government', 
    OwnerType == 'PVT' ~ 'Private ownership', 
    OwnerType == 'UNK' ~ 'Unreported in PAD-US', 
    OwnerType == 'NGO' ~ 'Non-governmental organizations' )) 
# Total area of the whole landscape to calculate proportions
  aoi_ha <- as.numeric(st_area(aoi_sf) * 0.0001)
# Summarize as total area by ownership type
  padus_sf %>%
    tibble() %>%
    group_by(OwnerType) %>%
    summarize(`Total area (Ha)` = sum(Ha) ) %>%
    mutate(`% of landscape` = round((`Total area (Ha)` / aoi_ha)*100, 0) ) %>%
    arrange(desc(`Total area (Ha)`)) %>%
      knitr::kable( )
```



Table: (\#tab:type)Total land area owned by four classes of ownership around Unity Environmental University. Source: PAD-US

|OwnerType                      | Total area (Ha)| % of landscape|
|:------------------------------|---------------:|--------------:|
|State government               |           906.0|              9|
|Private ownership              |           897.7|              9|
|Local government               |           338.3|              3|
|Non-governmental organizations |           217.2|              2|
|Unreported in PAD-US           |            87.5|              1|

From this one can see that the state government of Maine is the largest landowner of protected areas in this landscape, with 9% of the landscape. 
A similar proportion of the landscape are protected areas identified as private ownership. 


``` r
# Summarize as total area by specific owner
  padus_sf %>%
    tibble() %>%
    group_by(Owner, OwnerType) %>%
    summarize(`Total area (Ha)` = sum(Ha)) %>%
    mutate(`% of landscape` = round((`Total area (Ha)` / aoi_ha)*100, 0) ) %>%
    arrange(desc(`Total area (Ha)`)) %>%
      knitr::kable( )
```



Table: (\#tab:owners)Total land area owned by the four entities identified in PAD-US around Unity Environmental University.

|Owner                           |OwnerType                      | Total area (Ha)| % of landscape|
|:-------------------------------|:------------------------------|---------------:|--------------:|
|Maine Bureau of Parks and Lands |State government               |           903.5|              9|
|Private                         |Private ownership              |           515.5|              5|
|PVT                             |Private ownership              |           382.2|              4|
|Maine Minor Civil Division      |Local government               |           338.3|              3|
|Royal River Conservation Trust  |Non-governmental organizations |           217.2|              2|
|UNK                             |Unreported in PAD-US           |            87.5|              1|
|University of Maine System      |State government               |             2.5|              0|

Grouping by Owner prior to summarization shows that most of that state land is assigned to the Maine Bureau of Parks and Lands. 
Because there is just one "owner" in the other classes, Table \@ref(tab:owners) doesn't look too different from Table \@ref(tab:type), although we know from Table \@ref(tab:LocalTracts) that the Name attribute adds information to the specifics of the land designated as Maine Minor Civil Divisions.

Let's look more specifically at the state lands. 
One might first be curious what the tract owned by the University of Maine System is: 


``` r
padus_sf %>%
  tibble() %>%
  filter(Owner == 'University of Maine System') %>%
  select(Name, Ha)
```

```
## # A tibble: 1 × 2
##   Name                              Ha
##   <chr>                          <dbl>
## 1 University of Maine Foundation   2.5
```

Unfortunately this doesn't provide much insight. 
One can use QGIS to investigate further---is this property identified in OpenStreetMaps? 
Is there anything obvious on the land there?
Yet again, we are limited in our ability to understand this component of the landscape remotely through the data available to us here; the 2.5 ha of land owned by the University of Maine Foundation in this AOI is a corner of a larger property to the south that appears to simply be forest (Fig. \@ref(fig:UMaineProperty)). 

Before moving on, don't forget to save the changes you made to your local PAD-US data:


``` r
st_write(padus_sf, './CourseProject.gpkg', 'padus', append = FALSE)
```

<div class="figure">
<img src="./figures/UMaineProperty.png" alt="According to PAD-US, a 2.5 ha corner (yellow triangle) on the edge of the AOI (horizontal purple line) is part of a larger forested tract owned by the University of Maine Foundation." width="68%" />
<p class="caption">(\#fig:UMaineProperty)According to PAD-US, a 2.5 ha corner (yellow triangle) on the edge of the AOI (horizontal purple line) is part of a larger forested tract owned by the University of Maine Foundation.</p>
</div>

## Fetch US Census Bureau data

Even natural areas-heavy landscapes can include urban areas (towns or cities) and these entities can be potential Interested and Affected Parties that ought to be considered. 
While it is possible your landscape does not have any urban areas to consider, it is worth taking a look. 
This script demonstrates how to query US Census Bureau data for your AOI. 

The *tigris* package @[walker2026] provides easy functions to import a variety of US Census Bureau geographical datasets---essentially the boundaries of administrative divisions relevant to the US Census---into your **R** environment.
We'll focus on three here: 


``` r
pacman::p_load(tigris)

  urban_areas()
  places()
  school_districts()
```

Two ways *tigris* functions can work include:

* Retrieve specific information for the AOI defined in a function
* Retrieve information for a specified state or county that can be cropped to an AOI

The `urban_areas` function takes the AOI, which must have the same CRS as *tigris*: 





``` r
aoi_sf2 <-
  aoi_sf %>%
  st_transform(4269)

ua_sf2 <- urban_areas(filter_by = aoi_sf2)
ua_sf2
```


```
## Simple feature collection with 0 features and 12 fields
## Bounding box:  xmin: NA ymin: NA xmax: NA ymax: NA
## Geodetic CRS:  NAD83
##  [1] UACE10     GEOID10    NAME10     NAMELSAD10 LSAD10     MTFCC10   
##  [7] UATYP10    FUNCSTAT10 ALAND10    AWATER10   INTPTLAT10 INTPTLON10
## [13] geom      
## <0 rows> (or 0-length row.names)
```

Unfortunately for the purpose of this demonstration, there are no features classified as "urban areas" by the US Census Bureau (basically, a population center $\geq$ 2,500 persons) in the landscape around Unity Environmental University. 
(You might recall from above a town called Pownal listed as owning some land in the PAD-US dataset; it does not appear here because it has a population under 2,500 and like other such small places, is (grouped into a broader Statistical Area)[https://en.wikipedia.org/wiki/Pownal%2C_Maine] for the purposes of the US Census).
You might also find this to be the case, and that is fine; you can simply report that no urban areas were identified. 

To press on with the demonstration, however, one can increase the extent of the AOI to try and capture peripheral urban areas: 


``` r
aoi10k_sf2 <-
  aoi_sf %>%
  st_buffer(10000) %>% # Add 10k (6 miles) to the existing AOI 
  st_transform(4269) # convert to CRS of tigris data

ua10k_sf2 <- urban_areas(filter_by = aoi10k_sf2)
ua10k_sf2 %>%
  select(NAME10)
```


```
## Simple feature collection with 2 features and 1 field
## Geometry type: MULTIPOLYGON
## Dimension:     XY
## Bounding box:  xmin: -70.54022 ymin: 43.41557 xmax: -70.04373 ymax: 44.15171
## Geodetic CRS:  NAD83
##         NAME10                           geom
## 1 Portland, ME MULTIPOLYGON (((-70.23499 4...
## 2 Lewiston, ME MULTIPOLYGON (((-70.16255 4...
```

The buffer reached out far enough to snag a bit of both Lewiston and Portland, Maine:


``` r
ggplot() + theme_void(14) +
  geom_sf(data = ua10k_sf2, fill = 'lightblue', color = 'darkblue') + 
  geom_sf(data = aoi_sf2, fill = NA, color = 'darkred') +
  geom_sf(data = aoi10k_sf2, fill = NA, color = 'darkgreen') +
  geom_sf_text(data = ua10k_sf2, aes(label = NAME10))
```

<div class="figure">
<img src="02-VectorData_files/figure-html/unnamed-chunk-21-1.png" alt="Original AOI in darkred, 10k buffered AOI in green, with two urban areas." width="672" />
<p class="caption">(\#fig:unnamed-chunk-21)Original AOI in darkred, 10k buffered AOI in green, with two urban areas.</p>
</div>

Again, it is OK to not have urban areas in your landscape. 
In fact, too much urban space is likely to make it less interesting from a landscape ecology standpoint. 
But we should make every effort we can to identify potential IAPs. 
Let's try one more *tigris* function, `places`, that isn't bound to the strict US Census Bureau definition of "urban areas". 

`places` follows the second protocol described above: It downloads a dataset for a given administrative unit---a state, or a county within a state, etc---and must be cropped to focus on the AOI. 
For the purposes of the example, we pull down the dataset for Maine:


``` r
me_pl <- places(state = 'ME') # ME for example only
places_sf2 <- 
  me_pl %>%
      st_crop(aoi_sf2)
places_sf2 %>%
  select(NAME)
```


```
## Simple feature collection with 1 feature and 1 field
## Geometry type: POLYGON
## Dimension:     XY
## Bounding box:  xmin: -70.32882 ymin: 43.86607 xmax: -70.3003 ymax: 43.90848
## Geodetic CRS:  NAD83
##   NAME                           geom
## 1 Gray POLYGON ((-70.32882 43.8714...
```

The `places` function managed to snag a tiny corner of a nearby town called Gray; which apparently has too small of a human population to qualify as proper urban area: 


``` r
ggplot() + theme_void(14) +
  geom_sf(data = places_sf2, fill = 'lightblue', color = 'darkblue') + 
  geom_sf(data = aoi_sf2, fill = NA, color = 'darkred', lwd =1)+
  geom_sf_text(data = places_sf2, aes(label = NAME)) +
  coord_sf(crs = 3857)
```

<div class="figure">
<img src="02-VectorData_files/figure-html/unnamed-chunk-24-1.png" alt="A tiny sliver of Gray, ME falls within the original AOI (red square), and could be a potential entity identified as an Interested or Affected Party in the landscape." width="672" />
<p class="caption">(\#fig:unnamed-chunk-24)A tiny sliver of Gray, ME falls within the original AOI (red square), and could be a potential entity identified as an Interested or Affected Party in the landscape.</p>
</div>

The last attempt at identifying IAP through US Census data is to query *tigris* for school districts. 
Almost every square bit of the US is assigned to a school district, and the rural landscape around Unity Environmental University is no exception: 


``` r
me_sc <- school_districts(state = 'ME') 
schools_sf2 <- 
  me_sc %>%
      st_crop(aoi_sf2)
schools_sf2
```


```
## Simple feature collection with 3 features and 1 field
## Geometry type: MULTIPOLYGON
## Dimension:     XY
## Bounding box:  xmin: -70.30236 ymin: 43.87323 xmax: -70.21242 ymax: 43.93805
## Geodetic CRS:  NAD83
##                                NAME                           geom
## 1 School Administrative District 15 MULTIPOLYGON (((-70.30236 4...
## 2 School Administrative District 51 MULTIPOLYGON (((-70.21242 4...
## 3           Regional School Unit 05 MULTIPOLYGON (((-70.21242 4...
```

Three different school districts---note, not necessary the actual school facilities---are found in the landscape around Unity Environmental University:


``` r
ggplot() + theme_void(14) +
  geom_sf(data = schools_sf2, fill = 'lightblue', color = 'darkblue') + 
  geom_sf(data = aoi_sf2, fill = NA, color = 'darkred', lwd =1)+
  geom_sf_text(data = schools_sf2 %>%
               # this little trick throws a line break into spaces
                 mutate(NAME = str_replace_all(NAME, ' ', '\n')), 
               aes(label = NAME)) +
  coord_sf(crs = 3857)
```

<div class="figure">
<img src="02-VectorData_files/figure-html/unnamed-chunk-27-1.png" alt="Three school districts within the original AOI (red square)." width="672" />
<p class="caption">(\#fig:unnamed-chunk-27)Three school districts within the original AOI (red square).</p>
</div>

