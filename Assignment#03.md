1. packages 다운로드

![image](https://user-images.githubusercontent.com/112940299/191283395-ac2d8d09-67a7-4da4-8ef9-8249bd172092.png)


2. shp파일 불러오기

![shp파일 불러오기](https://user-images.githubusercontent.com/112940299/191283528-07fd1906-0a66-4a5a-8934-d8ebe8aaf337.png)


3. summary, plot 명령어 사용해보기

![shp파일 불러오기](https://user-images.githubusercontent.com/112940299/191283638-9273bf1b-6ab6-4c0f-a845-e4b374f47772.png)


4. shp파일 외각선만 보기

![shp파일 외각선만 보기](https://user-images.githubusercontent.com/112940299/191283857-b8c97ab3-184f-4202-b0fc-2c8ea40ba130.png)


5. mycsv에 fly-tipping-borough.csv 불러오기

![mycsv불러오기 및  사용](https://user-images.githubusercontent.com/112940299/191284284-f0f7d68e-e1e8-4dde-8ad1-1f86cf4c54e3.png)


6. merge 명령어 사용

![merge 명령어 사용](https://user-images.githubusercontent.com/112940299/191284370-d9c2fbd7-f732-40cd-a9f7-bf8f73dd349b.png)

7. 완성(tmap함수 package이용, 결과도출)

![완성](https://user-images.githubusercontent.com/112940299/191284428-5914bde7-1624-49da-ba50-d97cf396bb77.png)



***
사용 script

***


library(sf)
# change this to your file path!!!
shape = st_read("C:/GIS/wk3/statistical-gis-boundaries-london/ESRI/London_Borough_Excluding_MHW.shp")

summary(shape)

plot(shape)

library(tmap)


library(tidyverse)
#this needs to be your file path again
mycsv = read.csv("C:/GIS/wk3/fly-tipping-borough.csv",fileEncoding = "euc-kr", skip = 1)

mycsv

shape = shape%>%
  merge(.,
        mycsv,
        by.x="GSS_CODE", 
        by.y="행.레이블")

shape%>%
  head(., n=10) #10개 보기

library(tmap)

tmap_mode("plot")
# change the fill to your column name if different

shape %>%
  qtm(.,fill = "총합계")



