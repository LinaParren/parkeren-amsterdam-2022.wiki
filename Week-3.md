### Adding polygons
With my map loaded using Leaflet, I needed to make zones based on the data. I wrote a piece of code with which I addressed coordinates in one array. It worked and the coordinates were selected on the map. However, the data had much more arrays with coordinates and also arrays inside other arrays. It was much more than I could possibly make polygons for with the code I was using now. So, I had to have a different approach. I needed to loop over all the arrays to address all the coordinates. Unfortunately, I didn't succeed with this. 

<br>

### Adding color to a polygon
Each zone has its own specific color. That way, someone can click on a zone and have an overview of all the coordinates in that zone because they all have the same color. <br>
I added color to the map by using code that coloured the coordinates from a specific variable (each variable had an array of coordinates). That way the color didn't cover the complete zone but only the addressed coordinates. However, I needed a function which addresses all coordinates for a specific zone and then add color to all those coordinates. Since my code wasn't working correctly as it wasn't selecting all the coordinates, adding color to the map also wasn't happening how it should be. However, adding color to a variable worked and it was a start. 
