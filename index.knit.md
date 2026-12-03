---
title: "Wildfire Exposure Assessment For Algerian Barbary Macaques (*Macaca sylvanus*)"
format: 
  html:
    toc: true
    toc-title: Contents 
    toc-expand: TRUE
    toc-location: right
    theme: solar
    code-fold: true
    code-summary: "Show Code"
    toggle: true 
author: Louiza Mohamed-Cherif 
subtitle: "A spatial assessment of Barbary Macaque habitat overlap with 2026 wildfires in Northeastern Algeria"
date: today
date-format: long
---

# Introduction

The Barbary Macaque (*Macaca sylvanus*)  is North Africa’s only primate and has been classified as endangered by the [IUCN Red list](https://www.iucnredlist.org/search?query=Macaca%20sylvanus&searchType=species) as of 2008. The species occupies a small and heavily fragmented range within forested regions of Morocco and Algeria, along with a small introduced population on Rock of Gibraltar. It faces critical threats from deforestation, urbanization, agriculture, and human disturbances driven primarily by tourism.


::: {.cell layout-align="center"}
::: {.cell-output-display}
![Barbary Macaques pictured in the Chiffa Gorge in Blida, Algeria. Photo: Louiza Mohamed-Cherif](data/monkey.png){fig-align='center' width=328}
:::
:::


Algeria holds nearly 25% of the Barbary Macaque’s global population, however there is a crucial need for new reviews as a comprehensive census of the existing populations within the country does not exist ([Boumenir et al ., 2025](https://pmc.ncbi.nlm.nih.gov/articles/PMC12248802/#B1-animals-15-01860)) Even more pressing, recent dry seasons driven by climate change have worsened regional wild fires, which overlap significantly with what remains of Algerian macaque habitat.


::: {.cell layout-align="center"}
::: {.cell-output-display}
![A wildfire across a forested mountain in Northeast Algeria. Photo: Hafid Derradji/Facebook via Morocco World News ](data/fire_image.jpeg){fig-align='center' width=339}
:::
:::


In the summer of 2026 [nearly 160 wildfires broke out within a 24 hour period](https://reliefweb.int/report/algeria/dza-fire-07-2026-algeria-wildfires-july-2026-2026-07-22), stretching along the coastline of Algeria. These fires were felt across the north-eastern, central, and western portions of the country, with the highest intensity occurring in the north-east. The rapid scale and severity of these fires within such a short time frame signifies an urgent need to asses their impact on vulnerable wildlife habitat.

This study aims to map the spatial intersection of 2026 wildfire damage with known macaque habitat. Wildfire damages intersect with protected areas will also be evaluated, to determine whether existing conservation frameworks are effectively safeguarding the Barbary Macaque.

# Methods

1.  The area of interest was first defined as a region of approximately 14,779.77km^2^, surrounding the forested coastline of northeast Algeria. The AOI contains about 839.98km^2^ of protected land; It encompasses nearly the entirety of Algerian macaque habitat, however excludes a singular small patch located in Blida (a few miles southwest of Algiers, falling outside the region of highest fire concentration).

2.  Relevant data sets pertaining to land cover class, burned area, species range, known protected land, and occurrence data was cleaned and cropped to a bounding box within the AOI.

3.  Suitable habitat range was defined as areas where tree-cover intersects with known habitat range polygons. This represented a total area of about 648km^2^ within the AOI.

4.  The overlapping area between defined suitable habitat and burned area polygons was calculated using st_intersection(), the total square km of habitat exposed to fire was then calculated using st_area().

5.  Intersect with burned and area was calculated for protected areas.

6.  Known species occurrence points were used to validate selected macaque habitat, and evaluated against burned area.


::: {.cell}

:::


# Data:


::: {.cell}

:::


## 1. ESA World Cover For Tree Cover Data

[ESA WorldCover](https://esa-worldcover.org/en) provides global land cover products for 2020 - 2021 at a 10 meter resolution. For the purpose of this study, the 2021 data set was masked to tree cover.


::: {.cell}

```{.r .cell-code}
#1 Download ESA landcover to desired extent
lancov_extent <- get_esa_wc(bbox = boundbox_poly, year = 2021, datatype = "landcover", mask = TRUE, quiet = TRUE )
#plot(lancov_extent) #Ensure that lancov_extent was created. This will create a blank rectangle. 
# 1.2 isolate tree cover data: numeric code "10" 
tree_cover <- ifel(lancov_extent == 10, lancov_extent, NA) # 1.3 treats all other data as NA 
levels(tree_cover) <- data.frame(id = 10, cover = "Tree Cover") # 1.4 renames legend to "tree_cover" 
#2. Plotting a visual using ggplot 
ggplot() + geom_spatraster(data = tree_cover) + 
  scale_fill_manual( 
    name = "Land Cover", 
    values = c("Tree Cover" = "forestgreen"),
               na.value = "transparent", 
               na.translate = FALSE ) + 
  theme_minimal() + 
  labs( title = "Tree Cover in Northeast Algeria") 
```

::: {.cell-output-display}
![](index_files/figure-html/download_landcover-1.png){width=672}
:::
:::


## 2. Species Occurrence Points

Occurence records for *M.sylvanus* were collected from the [Global Biodiversity Information Facility](https://www.gbif.org/taxon/3WWP8) (Gbif) and filtered to 2024-2026.


::: {.cell}

```{.r .cell-code}
#2. Download species point data at desired extent 
bounding_box <- st_as_text(boundbox_poly) # 2.1 translates polygon to text  
occ_data <- occ_search(scientificName = "Macaca sylvanus", hasCoordinate = TRUE, geometry = bounding_box, year = "2024, 2026" ) # 2.2 pulls occurence data with coord info within bounding box and sets it to recent years. 
occ_df <- occ_data$data # 2.3 extract cleaned observation records 
occ_sf <- st_as_sf(occ_df, 
                   coords = c("decimalLongitude", "decimalLatitude"), 
                   crs = 4326, 
                   remove = FALSE) # 2.4 convert occurence data to an sf object 

# == 2.5 run a test plot to see if points fall in desired study area == # 
ggplot() + geom_spatraster(data = tree_cover) + 
  scale_fill_manual( 
    values = c("Tree Cover" = "forestgreen"),
    name = "Land Cover", 
               na.value = "transparent", 
               na.translate = FALSE ) + 
  geom_sf(data = occ_sf, 
         aes(color = "Macaca sylvanus"), 
         size = 0.5, 
         alpha = 0.85) + 
  scale_color_manual( name = "Occurrence Points ", 
                      values = c("Macaca sylvanus" = "orange"))+ 
 labs( title = "M.Sylvanus Ocurrences in Northeast Algeria ", 
       subitle = "GBIF Records: 2024 - 2026") +
  theme_minimal()
```

::: {.cell-output-display}
![](index_files/figure-html/download_occ_pt-1.png){width=672}
:::
:::


## 3. Species Range Map

Geographic range polygons for *M.sylvanus* were obtained from the International Union For the Conservation of Nature (IUCN) Red List of Threatened Species (Version 2026-1).


::: {.cell}

```{.r .cell-code}
#3. Download IUCN redlist species bounds at desired extent 
IUCN_range <- st_read("data/MacacaSylHab_range/T12561A50043570.gpkg") # 3.1 read in range data 
macaque_range <- st_transform(IUCN_range, crs = 4326) |> st_crop(boundbox_poly) # 3.2 crop to study area 

# == 3.3 run a test plot to ensure study area covers range == # 
ggplot() + geom_spatraster(data = tree_cover) + 
  scale_fill_manual( 
    name = "Land Cover", 
    values = c("Tree Cover" = "forestgreen"),
               na.value = "transparent", 
               na.translate = FALSE ) + 
  geom_sf (data = macaque_range, 
              aes(color = "Macaque Range" ), 
           fill = NA, 
           linewidth = .4) + 
  scale_color_manual (values = c("Macaque Range" = "red")) + 
  labs( title = "IUCN Defined M.Sylvanus Range ") + 
  theme_minimal()
```

::: {.cell-output-display}
![](index_files/figure-html/download_sp_range-1.png){width=672}
:::
:::


## 4. Burned Area Data

Burned area data was obtained from [VIIRS/NPP Burned Area Monthly L4 Global 500m SIN Grid V002](https://www.earthdata.nasa.gov/data/catalog/lpcloud-vnp64a1-002), from 1 June 2026 to 31 October 2026 (Date range stretched to include the entire summer fire season).


::: {.cell}

```{.r .cell-code}
#4. Download burned area dataset at desired extent 
#The "Burned area" folder contains five files, they will need to be combined into a single sf for ploting. 
burn_files <- list.files("data/Burned_area", full.names = TRUE) 
# 4.1 extract unique dates from burn_files ; MODIS date tags begin with A and follow the 4 digit year, 3 day date format ({7}), [0-9] matches any digit from 0 - 9 -> the complete extraction code is  "A[0-9]{7}"
dates <- unique(str_extract(basename(burn_files), "A[0-9]{7}"))
#4.2 Load each file as a raster using map(), subds "1" contains burn files
burn_rasters <- map(burn_files, function(file) {
  rast(file, subds = 1)
})
burn_mosaic <- reduce(burn_rasters, mosaic) # 4.3 combine rasters using reduce
# 4.4 remove any none-fire pixels 
m <- matrix(c(-Inf, 0, NA), nrow = 1) # 4.4.1 define a classification matrix, range from  -infinity to 0 as NA (e.g. missing data)
burn_class <- classify(burn_mosaic, m) # 4.4.2 check "m" with rule set by matrix 
# 4.5 convert to sf for plotting 
burned_sf <- as.polygons(burn_class, dissolve = TRUE) |>   
  st_as_sf() |>   
  st_transform(st_crs(boundbox_poly)) |>  
  st_make_valid() |>   
  st_intersection(boundbox_poly)

##== 4.6 run a test plot == ## 
ggplot() + geom_spatraster(data = tree_cover) + 
  scale_fill_manual( 
    name = "Land Cover", 
    values = c("Tree Cover" = "forestgreen"),
               na.value = "transparent", 
               na.translate = FALSE ) + 
  geom_sf (data = burned_sf, 
              aes(color = "Burned Area" ), 
           ) + 
  scale_color_manual (values = c("Burned Area" = "red")) + 
  labs( title = "Burned Areas in Northeast Algeria",
        subtitle = "1 June 2026 to 31 October 2026 ") + 
  theme_minimal()
```

::: {.cell-output-display}
![](index_files/figure-html/unnamed-chunk-5-1.png){width=672}
:::
:::


## 5. Protected Areas

Protected area polygons were obtained from the [World Database on Protected and Conserved Areas](https://www.protectedplanet.net/en/data/wdpca?tab=WDPCA)(WDPA) (2026).


::: {.cell}

```{.r .cell-code}
#5. Download protected area dataset at desired extent 
gdb_file <- "data/WDPA_gdp/WDPA_WDOECM_Nov2026_Public_DZA.gdb"
# 5.1 Note to self:used st_layers(gdb_file) to read what the folder contains 
protected_areas_sf <- st_read(gdb_file, layer = "WDPA_WDOECM_poly_Nov2026_DZA") # 5.2 convert WDPA polygon to sf
protected_areas <- st_intersection(protected_areas_sf, boundbox_poly) # 5.2 crop to bounding box 

## == 5.3 run a test plot == ##
ggplot() + geom_spatraster(data = tree_cover) + 
  scale_fill_manual( 
    name = "Land Cover", 
    values = c("Tree Cover" = "forestgreen"),
               na.value = "transparent", 
               na.translate = FALSE ) + 
  geom_sf (data = protected_areas, 
              aes(color = "Protected Areas" ), 
           fill = "gold"
          
           ) + 
  scale_color_manual (values = c("Protected Areas" = "black")) + 
  labs( title = "Protected Areas in Northeast Algeria"
        ) + 
  theme_minimal()
```

::: {.cell-output-display}
![](index_files/figure-html/download_protected_areas-1.png){width=672}
:::
:::


# Data Processing & Analysis

## 1. Creating a suitable habitat raster

Barbary macaques are a semi-arboreal primarily herbivorous species that inhabit high elevation mixed broad leaf woodland and conifer forests ([Boumenir et. al, 2025](https://pmc.ncbi.nlm.nih.gov/articles/PMC12248802/#B1-animals-15-01860)), including such species as the Atlas cedar (*Cedrus atlantica)*, and pure holm oak (*Quercus ilex* ). Arboreal cover is critical in ensuring a year-round consistent forage; during winter months when surface water is scarce, macaques are known to strip and consume cedar bark for hydration [(van Lavieren & Wich, 2009)](https://www.researchgate.net/publication/231977417_Decline_of_the_Endangered_Barbary_macaque_Macaca_sylvanus_in_the_cedar_forest_of_the_Middle_Atlas_Mountains_Morocco). Wildfires severely alter canopy structure, depleting vital food, water, and sheltering resources. For the purpose of this study, suitable habitat is thus defined as the spatial overlap between existing tree cover and extant geographic range (as defined by IUCN).


::: {.cell}

```{.r .cell-code}
#1. Create assumed suitable macaque habitat 
macaque_habitat_raster <- mask(tree_cover, vect(macaque_range)) 
#2. Convert habitat raster to a sf to calculate area 
habitat_sf <- macaque_habitat_raster |> 
  as.polygons() |> 
  st_as_sf()
hab_area <- st_transform(habitat_sf, crs = 32631) |> st_area()
#Macaque Habitat covers an area of 648879725 square meters or 648~ km^2 

#Plot suitable habitat 
ggplot() +
  geom_sf(data = habitat_sf, fill = "forestgreen", color = NA) +
  theme_minimal() +
  labs(title = "Suitable Macaque Habitat")
```

::: {.cell-output-display}
![](index_files/figure-html/unnamed-chunk-6-1.png){width=672}
:::
:::


## 2. Calculating total habitat burned

To measure how much suitable macaque habitat was directly affected by the 2026 fire season, burned area polygons were combined into a single layer and intersected with the previously defined suitable habitat. The resulting overlap was converted to square kilometers to quantify total burned habitat.


::: {.cell}

```{.r .cell-code}
burned_sf <- st_make_valid(burned_sf) |> st_transform(crs = 32631)
habitat_sf <- st_make_valid(habitat_sf) |> st_transform(crs = 32631)
#2. Calculate the overlap of burned area and macaque habitat 
burned_hab_union <- st_union(burned_sf) # 2.1 running union ensures burned area is one combined total 
burned_hab_union <- st_make_valid(burned_hab_union)
# 2.2 intersect burned area with habitat 
burned_hab <- st_intersection(burned_hab_union, habitat_sf)
# 2.2.1 - this can be checked by running plot(burned_hab)
# 2.3 calculate total area burned 
burned_area <- burned_hab |> 
  st_as_sf() |>  # 2.3.1 convert burned_hab back into an sf before passing to st_area 
  mutate(burned_area = st_area(x)) # 2.4 "x" notates the geometry column in burned_hab, st_area is used to calculate the total area of the intersection - this can then passed into the percent calculation - burned_area is approx. 40.5km2 

# 2.5 find percent habitat burned 
percent_burned <- (as.numeric(burned_area$burned_area)/as.numeric(hab_area))*100 
```
:::


## 3. Calculating protected areas burned

Protected habitats in natural environments serve as a primary safeguard against habitat loss and human disturbance, however reserve boundaries can not stop wildfires. To evaluate how well existing protected areas buffered against 2026 wildfire impact, protected area polygons were intersected with suitable habitat and burned zones.

Three calculations were then conducted for burned protected area: Total burned protected area overall, percentage of protected macaque habitat burned , and percentage out of overall burned area intersect with macaque habitat that occurred within reserves.


::: {.cell}

```{.r .cell-code}
#3. Find intersect of protected areas and habitat 
# 3.1 follow same steps as when calculating total habitat burned 
protected_areas <- st_make_valid(protected_areas) |> st_transform(32631)
protected_union <- st_union(protected_areas) 
protected_union <- st_make_valid(protected_union) # 3.1.2 combine protected area and run st_make_valid so that r does not run into processing issues later on 
protected_hab <- st_intersection(protected_union, habitat_sf)
# 3.2 check that everything plots correctly 
#plot(st_geometry(protected_hab))
# 3.3 intersect burned habitat with protected habitat 
burned_protected_hab <- st_intersection(protected_union, burned_hab) 
burned_protected_area <- burned_protected_hab |> 
  st_as_sf() |> 
  mutate(burned_protected_area = st_area(x)) 

# 3.4 find percent of habitat that falls in protected area 
protected_hab_area <- protected_hab |> 
  st_as_sf() |> 
  mutate(protected_hab_area = st_area(x)) # 3.4.1 find area covered by protected habitat 
percent_hab_protected <- (as.numeric(protected_hab_area$protected_hab_area))/ as.numeric(hab_area)*100 
percent_hab_protected
# 3.4.2 percent_hab_protected -- about 36.21% of habitat falls in protected areas 

# 3.5 find percent of TOTAL macaque habitat that is both burned and protected 
#Out of all macaque forest, how much was burned in protected land? 
percent_total_hab_burned_protected <- (as.numeric(burned_protected_area$burned_protected_area))/ as.numeric(sum(hab_area))*100
#percent_total_hab_burned_protected -- 3.5.1 protected land accounts for about 4.0% of total burned habitat. 

# 3.6 find percent of PROTECTED macaque habitat that was burned 
#Within protected areas, how much habitat was burned? 
percent_burned_protected <- as.numeric(burned_protected_area$burned_protected_area/protected_hab_area$protected_hab_area)*100
#percent_burned_protected  3.6.1  percent_burned_protected --> Out of protected habitat, 11.06% intersects burned land! 

# 3.7 11.06% is pretty bad,  Lets find out the percent of protected areas in total that intersect burned area: 
burned_protected_all <- st_intersection(protected_union, burned_hab_union)
burned_protected_area_all <- burned_protected_all |> 
  st_as_sf() |>
  mutate(burned_protected_area_all = st_area(x))

protected_areas_all <- protected_union |> 
  st_as_sf() |>
  mutate(protected_areas_all = st_area(x)) 

  
percent_of_all_protected_burned <- (as.numeric(burned_protected_area_all$burned_protected_area_all) / as.numeric(protected_areas_all$protected_areas_all)) * 100


# 3.7.1 percent_of_all_protected_burned -- 4.67% of protected area was burned
```
:::


## 4. Adding species occurrence points

Range maps and land cover data can only serve as proxies for species occurrence, while empirical ground truth records can be used to validate habitat polygon selection, and to further assess potential exposure to disturbance. For this purpose, 132 known Barbary Macaque records from GBIF were intersected with both suitable habitat polygons and burned area polygons. Occurrence records were evaluated for how many fell within previously defined suitable habitat polygons, and their intersect with burned area.


::: {.cell}

```{.r .cell-code}
#1. Project occurrences to studys CRS (meters)
occ_project <- occ_sf |> 
  st_make_valid() |> 
  st_transform(crs = 32631) 


#2. Check which points intersect with habitat polygons 
#names(habitat_sf) habitat_sf contains two columns; geometry, and cover. Cover contains attribute data and will be used to preform the join 
points_within <- st_join(occ_project, habitat_sf, join = st_within) |> 
  mutate(inside = !is.na(cover) )  

#3. Calculate the omission rate: occurance points outside of suitable habitat/total occurance points 
total_points <- nrow(occ_project) #Find total_points - there are 317 occurence points total 

inside_points <- sum(points_within$inside)# Find total points within habitat --> 87 points fall inside suitable habitat 

#with point counts this small, it is easy to do the math by hand, though R can also do it for us: 
inside_points_per <- (inside_points/total_points)*100 #27.44% 
outside_points <- total_points - inside_points  #230 outside points 
omission_rate <- (outside_points/total_points)*100 #72.55% 

#About 24% of points fall within the studies defined macaque habitat 

#4.Test exposure to burned areas directly on known occurence points 
#percentage intersected with burned area: Total 
occ_burned <- st_intersects(occ_project, burned_hab_union)
burned_point_count <- sum(lengths(occ_burned) > 0 )
burned_points_per <- (burned_point_count / nrow(occ_project)) * 100
#burned_points_per -- The good news: only 8 occurence points intersected with burned polygons, this is about 2.52% of total burned points! The bad news is...well, see in discussion... 
```
:::


# Results

::: {#map .text-center}
### 1. Maps and Tables


::: {.cell layout-align="center"}

```{.r .cell-code}
#1.final map with each layer
tree_cover_sf <- tree_cover |>  
  as.polygons() |>  
  st_as_sf() # 1.1 set tree_cover raster to sf for plotting 

map_map <- ggplot() + 
  geom_sf (data = tree_cover_sf, 
           aes(fill = "Tree Cover"), 
           color = "transparent",
           alpha = 0.5)+ #1st layer: overall tree cover with 50% opacity 
  
  geom_sf(data = habitat_sf, 
          aes(fill = "Suitable Macaque Habitat"), 
          color = "transparent",
          alpha = 0.7)+ #2nd layer: Macaque habitat range  
 
   geom_sf(data = protected_areas, 
           aes(fill = "Protected Areas"), 
           color = "orange",
           alpha = 0.6)+ #3rd layer: protected area 
 
   geom_sf_pattern(data = burned_sf, 
                  aes(fill = "Burned Areas"), 
                  pattern = "stripe", 
                  pattern_color = "red", 
                  pattern_fill = "red", 
                  color = "darkred",
                  linewidth = 0.1, 
                  pattern_spacing = 0.02, 
                  pattern_size = .05
                  )+ #4th layer: burned areas, using geompattern to plot this layer as red "stripes"
  geom_sf(data = occ_sf,
          aes(fill = "Occurrence Points"),
          shape = 21,
          color = "black",
          size = 0.3,
          stroke = 0.3,
          alpha = 0.9) +
scale_fill_manual(name = "Legend", 
                  breaks = c(
                    "Tree Cover", 
                    "Suitable Macaque Habitat", 
                    "Protected Areas",
                    "Burned Areas", 
                    "Occurence Points"), #Define what four layers are being plotted for legend 
  
  values = c(
    "Tree Cover" = "forestgreen", 
    "Suitable Macaque Habitat" = "darkgreen", 
    "Protected Areas" = "gold", 
    "Burned Areas" = "transparent", 
    "Occurence Points" = "darkorange"
  ))+  #set fill colors for each layer 
  
  labs( title = "Summer 2026 Fire Impact On Barbary Macaque Habitat", 
        subtitle = "M.sylvanus Range In The Northeast Coastline of Algeria", 
         x = "Longitude",
         y = "Latitude") +  #add title and axis lables 
  
  theme_minimal() +
  theme(
    legend.position = "bottom",
    legend.title.position = "top",
    legend.title = element_text(hjust = 0.5, face = "bold")
  ) #add a legend 

map_map
```

::: {.cell-output-display}
![](index_files/figure-html/unnamed-chunk-10-1.png){fig-align='center' width=672}
:::
:::

:::

:::{layout = "\[42,42\]"}

<div>

### 2. Burned Habitat


::: {.cell}

```{.r .cell-code}
# 1. Convert area calculations from m^2 to km^2
total_hab_km <- sum(as.numeric(hab_area)) / 1e6
burned_hab_km <- sum(as.numeric(burned_area$burned_area)) / 1e6
protected_hab_km2 <- sum(as.numeric(protected_hab_area$protected_hab_area)) / 1e6
burned_protected_area_km2 <- sum(as.numeric(burned_protected_area$burned_protected_area)) / 1e6

# 1.1 find total unprotected habitat by subtracting protected from total 
unprotected_hab_km2 <- total_hab_km - protected_hab_km2
burned_unprotected_km2 <- burned_hab_km - burned_protected_area_km2 # 1.1.2 find burned unprotected 
percent_burned_unprotected <- (burned_unprotected_km2 / unprotected_hab_km2) * 100 # 1.1.3 percent unprotected habitat burned 

#2. Create a data.frame to store calculations for the final table
result_summary <- data.frame( Category = c(
    "Total Habitat",
    "Habitat within Protected Areas",
    "Habitat Outside Protected Areas" ), # 1.2.3 define row lables 
    
    Total_Area_km2= c(total_hab_km, 
                      protected_hab_km2, 
                      unprotected_hab_km2), 
    Burned_Area_Km2 = c(burned_hab_km, 
                        burned_protected_area_km2, 
                        burned_unprotected_km2), 
    Percent_Burned_land = c(percent_burned, 
                            percent_burned_protected, 
                            percent_burned_unprotected)) #here they are listed in order of desired appearnce- this is more important for structering the table later on 

#2. 
# 1. Reshape area columns to plot both graphs 
area_long <- result_summary |>
  pivot_longer(
    cols = c(Total_Area_km2, Burned_Area_Km2),
    names_to = "type",
    values_to = "area_km2")

# 2. Bar plot of total vs. burned area
plot_totals <- ggplot(area_long, aes(x = Category, y = area_km2, fill = type)) +
  geom_col(position = "dodge") + theme_minimal() + 
  labs( title = "Habitat Totals vs. Burned Area",
    x = NULL,
    y = "Area (km2)") + 
   theme(axis.text.x = element_text(angle = 25, hjust = 1))

# 3. Bar plot of percent burned
plot_percents <- ggplot(result_summary, aes(x = Category, y = Percent_Burned_land)) +
  geom_col(fill = "darkred") +
  geom_text(aes(label = paste0(round(Percent_Burned_land,1),"%")), 
vjust = -0.4) + 
  labs(
    x = "Habitat Type",
    y = "Burned Area (%)",
    title = "Percent Burned Area Within Macaque Habitat") +
  theme_minimal() +
  theme(axis.text.x = element_text(angle = 25, hjust = 1))

## Plot both bar graphs side by side: 

plot_totals + plot_percents + plot_layout(widths = c(1.15, 1))
```

::: {.cell-output-display}
![](index_files/figure-html/unnamed-chunk-11-1.png){width=672}
:::
:::


### 2. Table


::: {.cell tbl-cap='Summer 2026 Fire Impact On Barbary Macaque (Macaca sylvanus) Habitat In Northeast Algeria' tbl-align='center'}

```{.r .cell-code}
# 1.2 Adjust names in previous data frame for table 
result_summary2 <- data.frame( Category = c(
    "Total Suitable Macaque Habitat",
    "Macaque Habitat Within Protected Areas",
    "Macaque Habitat Outside Protected Areas" ),  
    
    Total_Area_km2= c(total_hab_km, 
                      protected_hab_km2, 
                      unprotected_hab_km2), 
    Burned_Area_Km2 = c(burned_hab_km, 
                        burned_protected_area_km2, 
                        burned_unprotected_km2), 
    Percent_Burned_land = c(percent_burned, 
                            percent_burned_protected, 
                            percent_burned_unprotected)) 

# 1.3 render table 
result_summary2 |> knitr::kable(
  digits = 2,
  col.names = c("Habitat Type",
    "Total Area (Km2)",
    "Burned Area (Km2)",
    "Burned Area Percent"))
```

::: {.cell-output-display}


|Habitat Type                            | Total Area (Km2)| Burned Area (Km2)| Burned Area Percent|
|:---------------------------------------|----------------:|-----------------:|-------------------:|
|Total Suitable Macaque Habitat          |           648.89|             40.48|                6.24|
|Macaque Habitat Within Protected Areas  |           235.29|             26.04|               11.07|
|Macaque Habitat Outside Protected Areas |           413.60|             14.44|                3.49|


:::
:::


</div>

<div>

### 3. Occurrence Points


::: {.cell}

```{.r .cell-code}
# 1. Some additional calculations need to be made into objects: 
unburned_point_count <- total_points - burned_point_count
unburned_points_per <- 100 - burned_points_per
inside_points_per <- (inside_points / total_points) * 100

#2. Create data frame- same convention as previous table
occ_summary <- data.frame( Category = c(
  "Total Occurence Points", 
  "Within Suitable Habitat", 
  "Outside Suitable Habitat", 
  "Burned Occurrence Points", 
  "Unburned Occurences"),
  Points = c(total_points,
             inside_points,
             outside_points, 
             burned_point_count, 
             unburned_point_count),
  Percent = c(100,
    inside_points_per,
    omission_rate,
    burned_points_per,
    unburned_points_per))

#2. Bar plot for occurrence counts (excluding row of totals)
occ_plot_df <- subset(occ_summary, Category != "Total Occurrence Points")
# 1.1 adjust occ_plot_df so graph plots in same order as table 
occ_plot_df$Category <- factor(occ_plot_df$Category, levels = occ_plot_df$Category)

ggplot(occ_plot_df, aes(x = Category, y = Points)) +
  geom_col(fill = "gold", width = 0.45) +
  geom_text(aes(label = paste0(Points, " (", round(Percent, 1), "%)")),
    vjust = -0.4,
    size = 3.3) +
  labs(x = "Type",
    y = "Points",
    title = "Macaca sylvanus Occurrence Points") +
  theme_minimal() +
  theme(axis.text.x = element_text(angle = 25, hjust = 1))
```

::: {.cell-output-display}
![](index_files/figure-html/unnamed-chunk-13-1.png){width=672}
:::
:::


### 4. Table


::: {.cell tbl-cap='Summer 2026 Fire Overlap With Barbary Macaque (Macaca sylvanus) Occurence Points in Northeast Algeria'}

```{.r .cell-code}
library(tidyverse)
#create summary table 
occ_summary |>
  knitr::kable(
    digits = 2,
    col.names = c("Category", "Points", "Percent (%)")
  )
```

::: {.cell-output-display}


|Category                 | Points| Percent (%)|
|:------------------------|------:|-----------:|
|Total Occurence Points   |    317|      100.00|
|Within Suitable Habitat  |     87|       27.44|
|Outside Suitable Habitat |    230|       72.56|
|Burned Occurrence Points |      8|        2.52|
|Unburned Occurences      |    309|       97.48|


:::
:::


</div>

:::

# Discussion

Evaluating 2026 wildfire impact on the basis of spatial habitat area provides the most dramatic picture of potential impacts. Across the study area, 40.48 km2 (6.24% of total) of total suitable habitat intersected with burned areas. Additionally, 11.07% of the intersect of habitat and burned areas occurred within protected areas, compared to 3.49% outside of protected boundaries. This suggests that a meaningful portion of protected forest cover habitat experienced fire exposure in the 2026 fire season.

In contrast, occurrence points showed a far smaller intersect, with only 8 occurrence points falling within burned areas- about 2.52% of total occurrence points collected. However it is important to note that occurrence points in this scenario face key limitations when used to validate this study, namely that points were heavily clustered, minimizing effective sample size across the larger landscape. Heavily skewed point count can potentially create a misleading impression that macaques were largely unaffected by wildfires.

Occurrence data collection is highly influenced by observer and macaque behavioral bias. Barbary Macaques are frequently drawn to populated areas and roadsides, where they have learned to seek food from tourists.


::: {.cell layout-align="center"}
::: {.cell-output-display}
![Barbary Macaque in close interaction with a person. Photo: Louiza Mohamed-Cherif](images/iMonkey2.png.webp){fig-align='center'}
:::
:::


Surveying local knowledge of macaque behavior further reinforces the disconnect between observed occurrences and defined range; In times of extreme heat, macaques are known to retreat higher up into the mountains, taking refuge beneath denser forest cover at higher elevations where they are far more elusive and difficult to detect.

Observation counts are likely disproportionately skewed towards where human and macaque interactions occur, which may explain why occurrence points were so disproportionately distributed largely outside of the defined range (roughly 72.56% of points outside of range).

# Limitations

Results of this study can not serve as a direct representation of reality, in particular due to three major limitations:

1.  The VIIRS/NPP Burned Area Monthly L4 Global dataset provides burned area data at a 500 meter resolution, while ESA WorldCover products are at a 10 meter resolution. Projecting the affects of burned area on finer resolution land cover products risks over generalizing effects of fire on the study area.

2.  The burned area data set does not provide burn intensity, as such, Intersect with burned area serves as only a surface level representation of potential overlap between macaque habitat and wildfire impacts

3.  Occurrence data was heavily skewed due to citizen science reporting. Macaque range has yet to be properly sampled in the study region, IUCN red list range polygons are built on an outdated understanding of the species.

# Conclusion

Though it is difficult to assess with absolute certainty the exact scale of impact the 2026 wildfire season had on Barbary Macaque habitat in Northeast Algeria, the results obtained through this study reveal wildfire overlap with protected land, densely vegetated landscapes, and macaque range.

For a species with a significantly small, and fragmented population, this amount of potential habitat disturbance should be of concern. Results in this study can serve as a baseline towards more in depth research, in particular towards prompting future re-assessments of Algerian macaque range, in order to better understand the magnitude of effects habitat disturbance have on the remaining populations.

**Papers**

Boumenir, M., Brotcorne, F., Hornick, J.-L., Iguer-Ouada, M., & Moula, N. (2025). The conservation status of the Barbary macaque (*macaca sylvanus*) in Algeria: Population estimates and human impacts. Retrieved from https://pmc.ncbi.nlm.nih.gov/articles/PMC12248802/ 

van Lavieren, E., & Wich, S. A. (2009). Decline of the endangered Barbary Macaque *Macaca sylvanus* in the Cedar Forest of the Middle Atlas Mountains, Morocco. *Oryx*, *44*(1), 133–138. doi:10.1017/s0030605309990172 

**Useful coding references**

1.  [Loading MODIS data in R](https://tech.popdata.org/dhs-research-hub/posts/2024-08-01-ndvi-data/)
2.  [Using patterns when plotting in ggplot2](https://albert-rapp.de/posts/ggplot2-tips/25_maps_patterns/25_maps_patterns)
3.  [Creating a table from data frame](https://www.geeksforgeeks.org/r-language/create-table-from-dataframe-in-r/)
4.  [Point in Polygon with SF](https://mattherman.info/blog/point-in-poly/)

