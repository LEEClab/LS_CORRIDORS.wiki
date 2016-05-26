# Preparing Inputs and Importing Maps into GRASS

LSCorridors need two raster maps as input files: a resistance surface map and a map of patches that will be connected (source-target map, or simply ST map). These maps may be prepared outside GRASS (using other GIS softwares, for example).

The former may be a result of a reclassification of a land use map using expert knowledge, a species distribution model output, or the result of the analysis of movement or gene flow for an organism, for instance. They can represent the difficulty of organisms to cross (or the mortality probability in) different habitats.

In the latter map, pixels of the same patch must be identified with a number without repetition. Although not necessary, another file that could be useful (and that may be imported into LSCorridors) is a list with the patches identification numbers (ID) that one wants to connect. Pixels not belonging to any patch must be assigned the NULL value.

The user may find two sets of resistance and ST maps in the [demonstration maps database](https://github.com/LEEClab/LS_CORRIDORS/tree/master/DB_demo) folder of the repository. For the first one, there is also a list of patches to be connected by corridors.

## Selecting resistance map

There are two ways to selected the resistance map before running simulations: 1) selecting it in a specific folder using the button `Resistance Map` and importing it using the button `IMPORT FILES`; 2) if you had already imported the map to the GRASS database (look [here](https://grass.osgeo.org/grass70/manuals/rasterintro.html) and [here](https://grass.osgeo.org/grass70/manuals/r.in.gdal.html) to learn how to do that]) you can select it in “Resistance” field. 

As an illustrative example, we will use the first option. Click in the `select files` button beside the “Resistance Map” and inside the folder [`DB_demo`](https://github.com/LEEClab/LS_CORRIDORS/tree/master/DB_demo) select the file `Resistance_map1.img`. In the LSCorridors display the selected map name will be shown.

!!!!!!!!!!!!!!!!
FIGURA MOSTRANDO ISSO

## Selecting habitat patches map

As well as for the resistance map, there are two ways of selecting habitat patch map: 1) selecting the raster file in a specific folder in `Source-Target Map` button and importing it using `IMPORT FILES` button; 2) if you had already imported the map to the GRASS database you can select it in the `ST` field. 

As an illustrative example, we will use the first option. Click in the `select files` button besides the `Source-Target Map` and selected the `ST_map1.img` inside the [`DB_demo`](https://github.com/LEEClab/LS_CORRIDORS/tree/master/DB_demo) folder. The selected map will also appear in the LSCorridors display.

!!!!!!!!!!!!!!!!
FIGURA MOSTRANDO ISSO
	After selected both maps click in “IMPORT” button 	(3 in figure LSCor): in the LSCorridors display it will appear the message “importing rasters…” (Figure import_map).