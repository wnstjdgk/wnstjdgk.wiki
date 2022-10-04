3.5.1.1 geopackage 다운로드

![1 geopackage 다운](https://user-images.githubusercontent.com/112940299/193811032-7580c1c9-0226-4150-815b-c694d703d604.png)


here패키지

![2 here패키지](https://user-images.githubusercontent.com/112940299/193811256-b323cf2e-f6af-4f37-9605-043a9941c509.png)


3.5.1.3 EPSG

![3 5 1 3 EPSG](https://user-images.githubusercontent.com/112940299/193811300-b1fcd448-0f94-49ae-bb29-72f233de5917.png)

3.5.1.4

![3 5 1 4](https://user-images.githubusercontent.com/112940299/193811356-166a4ef6-baed-45e8-b095-15e25a4e74ce.png)


3.5.2 오류 -> 원인이 버전문제라고 하나 다시 다운받아도 해결X, 어쩌다 해결

![3 5 2 3](https://user-images.githubusercontent.com/112940299/193811492-db138d59-943a-4020-9d85-b43a33a4af0f.png)



3.5.2
![3 5 2 1](https://user-images.githubusercontent.com/112940299/193811395-83a28a4b-95ea-4348-aed8-1d962a195733.png)

![3 5 2 2](https://user-images.githubusercontent.com/112940299/193811405-b1da579c-b112-4e01-b906-fcfa05b9f2b5.png)

![3 5 2 3](https://user-images.githubusercontent.com/112940299/193811422-8af3102f-6399-4407-bee8-2afdea2ac263.png)


3.5.3

![3 5 2 3](https://user-images.githubusercontent.com/112940299/193811582-ab3659aa-6c99-4cfd-bc97-64f1e27ee680.png)

3.5.4

![3 5 4](https://user-images.githubusercontent.com/112940299/193811613-96f6dfbc-b45e-4ea7-ba39-0df682db8cc7.png)

3.6.1

![3 5 4](https://user-images.githubusercontent.com/112940299/193811640-0ac555df-68b7-4d25-968d-a244032b7e76.png)


결과

![3 5 4](https://user-images.githubusercontent.com/112940299/193811664-1eff07f7-2bd7-461c-bb68-03eb6e89989f.png)




***

스크립트

library(sf)
library(here)
st_layers(here("C:/GIS/gadm36_AUS_gpkg", "gadm36_AUS.gpkg"))

library(sf)
Ausoutline <- st_read(here("C:/GIS/gadm36_AUS_gpkg", "gadm36_AUS.gpkg"), 
                      layer='gadm36_AUS_0')

print(Ausoutline)

Ausoutline <- Ausoutline %>%
  st_set_crs(., 4326)

#or more concisely
Ausoutline <- st_read(here("C:/GIS/gadm36_AUS_gpkg", "gadm36_AUS.gpkg"), 
                      layer='gadm36_AUS_0') %>% 
  st_set_crs(4326)

AusoutlinePROJECTED <- Ausoutline %>%
  st_transform(.,3112)

print(AusoutlinePROJECTED)

#From sf to sp
AusoutlineSP <- Ausoutline %>%
  as(., "Spatial")

#From sp to sf
AusoutlineSF <- AusoutlineSP %>%
  st_as_sf()


library(raster)
jan<-raster(here("C:/GIS/wk2", "wc2.1_5m_tavg_01.tif"))
# have a look at the raster layer jan
jan

plot(jan)

# set the proj 4 to a new object
newproj<-"+proj=moll +lon_0=0 +x_0=0 +y_0=0 +ellps=WGS84 +datum=WGS84 +units=m +no_defs"
# get the jan raster and give it the new proj4
pr1 <- jan %>%
  projectRaster(., crs=newproj)
plot(pr1)

pr1 <- pr1 %>%
  projectRaster(., crs="+init=epsg:4326")
plot(pr1)

# look in our folder, find the files that end with .tif and 
library(fs)
dir_info("C:/GIS/wk2") 

library(tidyverse)
listfiles<-dir_info("C:/GIS/wk2") %>%
  filter(str_detect(path, ".tif")) %>%
  dplyr::select(path)%>%
  pull()

#have a look at the file names 
listfiles

worldclimtemp <- listfiles %>%
  stack()

#have a look at the raster stack
worldclimtemp

# access the january layer
worldclimtemp[[1]]

month <- c("Jan", "Feb", "Mar", "Apr", "May", "Jun", 
           "Jul", "Aug", "Sep", "Oct", "Nov", "Dec")

names(worldclimtemp) <- month

worldclimtemp$Jan

site <- c("Brisbane", "Melbourne", "Perth", "Sydney", "Broome", "Darwin", "Orange", 
          "Bunbury", "Cairns", "Adelaide", "Gold Coast", "Canberra", "Newcastle", 
          "Wollongong", "Logan City" )
lon <- c(153.03, 144.96, 115.86, 151.21, 122.23, 130.84, 149.10, 115.64, 145.77, 
         138.6, 153.43, 149.13, 151.78, 150.89, 153.12)
lat <- c(-27.47, -37.91, -31.95, -33.87, 17.96, -12.46, -33.28, -33.33, -16.92, 
         -34.93, -28, -35.28, -32.93, -34.42, -27.64)
#Put all of this inforamtion into one list 
samples <- data.frame(site, lon, lat, row.names="site")
# Extract the data from the Rasterstack for all points 
AUcitytemp<- raster::extract(worldclimtemp, samples)

Aucitytemp2 <- AUcitytemp %>% 
  as_tibble()%>% 
  add_column(Site = site, .before = "Jan")



##이후 강경웅씨 참고
Perthtemp <- Aucitytemp2 %>%
  filter(site=="Perth")

Perthtemp <- Aucitytemp2[3,]
