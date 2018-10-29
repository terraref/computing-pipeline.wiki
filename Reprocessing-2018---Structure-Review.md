### Review of current data structure on disk (i.e. Globus)
```
/ua-mac 
  /raw_data 
    /3DScannerRawDataTopTmp    DELETE (redundant to /scanner3DTop, only metadata files)
    /3DTest                    DELETE (minimal 2016 data, DELETE)
    /EnvironmentLogger
    /FLIR_TG167_handheld       UNKNOWN (data from June 2017)
    /SWIR
    /TestIn                    DELETE (a couple empty 2016 folders)
    /UAV
    /VNIR
    /co2Sensor
    /flirIrCamera
    /irrigation
    /lightning
    /ndviSensor
    /phenotractor
    /priSensor
    /ps2Top
    /scanner3DLowerOnEastSide
    /scanner3DLowerOnWestSide
    /scanner3DTop             KEEP (this is raw PNG data directly from MAC)
    /stereoEast
    /stereoTop
    /stereoWest
    /weather
  /Level_1
    /canopy_height            MOVE (Level_2 /laser3d_canopy_height)
    /envlog_netcdf            
    /fullfield                KEEP (consider moving rgb_canopycover CSVs into Level_2)
    /ir_geotiff
    /ir_meanTemp              MOVE (Level_2)
    /laser3d_heightmap        MOVE (Level_2)
    /laser3d_mergedlas
    /ps2_fluorescence         DELETE (currently empty)
    /ps2_png
    /rgb_geotiff
    /scanner3DTop             KEEP (this is Level_1 PLY data directly from MAC)
    /scanner3DTop_mergedlas   DELETE (deprecated format from old extractor, replaced by /laser3d_mergedlas)
    /soil_removal             KEEP (SWIR and VNIR subdirectories)
    /texture_analysis         MOVE (Level_2 /rbg_texture_analysis)
    /uav                      KEEP (rededge and sequoia subdirectories)
    /vnir_netcdf
    /vnir_soil_masks          MOVE (Level_2 already has some)
  /Level_2
    /vnir_soil_masks
```
https://github.com/terraref/reference-data/issues/235

Extractors in development & GitHub links:
https://docs.google.com/spreadsheets/d/1VnjcP1OAxY274tEo7yVAQGmr0tuf8uMXreMhP36PBeQ/edit#gid=0