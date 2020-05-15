We began to code the map. We had some difficulties in making the red circles show up to be the right sizes. This was especially true in the circles for Iran and Spain, which had a large number of deaths. To fix this, we had to adjust the circles for them by dividing those specific circles by two. This made the map a lot easier to read. In order to take this further, we have a few next steps. This is how we plan to do this:

1. Create Buttons for Different Maps

What we mean by this is to have different buttons display different maps that show different stats. For example, a  button that displays the map for recovered cases, a button that displays the map for deaths, and a button that displays the map for confirmed cases. This will be reinforced by the UI, for example, the button for the recovered cases, as well as the circles on the map that represent recovered cases will be green. This will hopefully drastically improve the UI. 

2. Map initial orientation

This is a fairly easy fix. The map is set to load up in a zoomed-in view of Toronto. However, this might be misleading, as it doesn't display the circles on the map, as well as that it doesn't give the user a good view of world progress in terms of Coronavirus cases/deaths/recoveries. To fix this, we will change the initial loading point to a zoomed-out view. 

3. Map searching

If there is enough time to implement this feature, it would be very cool to be able to search for a country name, and the map either displays its popup tag, or zooms in on that place. This would be accomplished with a sequential search, to search through the leaflet circle data, find the latitude and longitude, and use those values as the zoom-in point. 