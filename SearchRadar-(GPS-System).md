Search Radar: 
A system that measures the distance until your object.
You set an invisible waypoint on the map with a Trigger, and the radar will show you the distance from it. 

This script is intended for everyone that wants to make players search for the destinations, instead of just marking them on the map.
Simple as...

`TriggerEvent("TopSearchRadar:client:toggleMeter", vector3(10.01,20.01,1.01))`

to show rmeter with the spot set, 
or...

`TriggerEvent("TopSearchRadar:client:updMeter",  vector3(10.01,20.01,1.01)) `

to update the info of a moving target

![tebex_radar](https://dunb17ur4ymx4.cloudfront.net/wysiwyg/1025755/24675922ef154a3ac0a40832da741da7fedd1631.PNG)

The command "rmeter", will show\hide rmeter with the predefined coords, set in the config.lua file.
rmeter will hide after a few seconds, once the target has been found.


