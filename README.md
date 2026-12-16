# Jucker-and-Raupach-2027-gif-animations
Animations of composite evolution of atmospheric variables during hail-prone periods. Each filename has the structure `{case}_{region}_{season}.gif`, where the `case` is either `hail` for detection via hail proxy, or `radar` for detection via radar MESH.

`all_regions_seasons.gif` combines all individual files into one synchronised animation.

The gifs step through daily lags, starting at -4 to +4, where 0 denotes the most hail-prone day.

Variables shown are:
- 2-metre temperature (`tas`): red/blue shading
- hail proxy: viridis shading
- surface pressure (`slp`): black (low) / white (high) contours
- CAPE: green contours
- CIN: pink contours
- 850hPa winds: white arrows
- 250hPa potential vorticity: orange/purple contours: in the Northern Hemisphere, orange is cyclonic, while in the Southern Hemisphere, purple is cyclonic
- 300hPa wave activity flux: gold arrows
