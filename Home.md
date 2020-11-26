# Welkom in de wiki van Frontend Applications!
Deze wiki omschrijft hoe ik bezig ben gegaan met react en d3. Ik beschrijf hier de progress, patterns en mijn code. De d3 code en vormgeving heb ik mijn [Frontend Data](https://github.com/Rickert41/frontend-data) repository geïmporteerd.

## Inhoud
* [#1 Starten met React](https://github.com/Rickert41/frontend-applications/wiki/%231-Starten-met-React)
* [#2 Components](https://github.com/Rickert41/frontend-applications/wiki/%232-Components)
* [#3 D3 naar react](https://github.com/Rickert41/frontend-applications/wiki/%233-D3-naar-react)
* [#4 Localstorage](https://github.com/Rickert41/frontend-applications/wiki/%234-Localstorage)
* [#5 Deploying](https://github.com/Rickert41/frontend-applications/wiki/%235-Deploying)
* [#6 Mijn ervaringen](https://github.com/Rickert41/frontend-applications/wiki/%236-Mijn-ervaringen)

## Bronnen
De bronnen die ik heb gebruikt voor dit project staan in het bestand [*SOURCES.MD*](https://github.com/Rickert41/frontend-applications/blob/main/sources.md). Bronnen die ik specifiek heb gebruikt voor het implementeren en gebruiken van react staan onder het kopje *"Sources used for building the framework"*.

# Research topic
Are parking garages in The Netherlands high enough for Hummers.

## Sub-topics
In which area's are more low parking garages?  
Are there many parking garages outside cities?  

## Required variables
* ID of parking space
* Location of parking garages
* Capacity and other garage information, for better visualisation
* Maximumheight of parking garage

All this data is from RDW datasets. For location of parking garages I use [GEO Parkeer Garages](https://opendata.rdw.nl/Parkeren/GEO-Parkeer-Garages/t5pc-eb34), and for capacity and maximumvehicleheight I use [Open Data Parkeren: SPECIFICATIES PARKEERGEBIED](https://opendata.rdw.nl/Parkeren/Open-Data-Parkeren-SPECIFICATIES-PARKEERGEBIED/b3us-f26s).

## Expectations
I think that lots of parking garages are perfectly compatible with most cars. But if you have a Hummer you might have a problem with a lot of garages.

### Sub-topic expectations
I think there are more low parking garages in older cities, because back then they might not have thought of taller vehicles. I also think there won't be many parking garages outside cities, because there is no need for them, and there is more space for regular parking lots.

# Concept
A map with all parking garages, with information about capacity and maximum vehicle heights. You can also filter the garages by filtering on your car height or car type, combined with a bar graph which contains the heights of parking garages, and the amount of these heights.
Map of the Netherlands    |    Bar graph of most common heights
:------------------------:|:------------------------|
![](https://github.com/Rickert41/frontend-applications/blob/main/utils/map.jpg)  |  ![](https://github.com/Rickert41/frontend-applications/blob/main/utils/bar.jpg)

## License
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)