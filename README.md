# AIM: 
Build cartographic visualization for multiple datasets involving various countries of the world; 
states and districts in India etc 

# PROCEDURE: 
## STEP 1:  
Collect Datasets 
Gather the datasets containing geographical information for countries, states, or districts. Make sure these 
datasets include the necessary attributes for mapping (e.g., country/state/district names, codes, and 
relevant data). 

## STEP 2: 
Install Required Libraries: 

## STEP 3: 
Load Geographic Data: 
pip install geopandas matplotlib 
Use Geopandas to load the geographic data for countries, states, or districts. Make sure to match the 
geographical data with your datasets based on the common attributes. 

## STEP 4: 

Merge Datasets: 
Merge your datasets with the geographic data based on common attributes. This step is crucial for linking 
your data to the corresponding geographic regions. 

## STEP 5: 
Create Cartographic Visualizations: 
Use Matplotlib to create cartographic visualizations. You can create separate plots for different datasets 
or overlay them on a single map. 

## STEP 6: 
Customize and Enhance: 
Customize your visualizations based on your needs. You can add legends, labels, titles, and other 
elements to enhance the interpretability of your maps. 

## STEP 7: 
Save and Share: 
Save your visualizations as image files or interactive plots if needed. You can then share these 
visualizations with others. 

# PROGRAM: 
```python
import pandas as pd 
import geopandas as gpd 
import shapely 

# needs 'descartes' 
import matplotlib.pyplot as plt 
df = pd.DataFrame({'city': ['Berlin', 'Paris', 'Munich'], 
                   'latitude': [52.518611111111, 48.856666666667, 48.137222222222], 
                   'longitude': [13.408333333333, 2.3516666666667, 11.575555555556]}) 
gdf = gpd.GeoDataFrame(df.drop(['latitude', 'longitude'], axis=1), 
                       crs={'init': 'epsg:4326'}, 
                       geometry=[shapely.geometry.Point(xy) 
                                 for xy in zip(df.longitude, df.latitude)]) 
print(gdf) 
world = gpd.read_file(gpd.datasets.get_path('naturalearth_lowres')) 
base = world.plot(color='white', edgecolor='black') 
gdf.plot(ax=base, marker='o', color='red', markersize=5) 
plt.show() 
 ```

# OUTPUT:

<img width="456" height="521" alt="image" src="https://github.com/user-attachments/assets/666d7429-9ac4-45a4-9da6-1de4327ae04f" />

# RESULT:
Build cartographic visualization for multiple datasets involving various countries of the world; 
has been visualized successfully.
