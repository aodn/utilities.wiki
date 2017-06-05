As part of this [task](https://github.com/aodn/backlog/issues/627) RC layer alerts were excluded from Nagios. Please follow the instruction below to verify that the layer is performing well.



## WMS Check

Replace **_$namespace_** and **_$layer_** and execute the following command.

curl -w %{time_total} -o /dev/null -s "http://geoserver-rc.aodn.org.au/geoserver/$namespace/wms?LAYERS=$namespace:$layer&SERVICE=WMS&FORMAT=image/png&VERSION=1.1.1&REQUEST=GetMap&BBOX=110,-50,160,-3&WIDTH=1&HEIGHT=1" | cut -d. -f1

Output | Layer Status
------------ | -------------
Output < 5 | Layer performing well
5 <= Output < 10 | Warning
10 <= Output | Critical


#### Example:
curl -w %{time_total} -o /dev/null -s "http://geoserver-rc.aodn.org.au/geoserver/aodn/wms?LAYERS=aodn:coastal_watch_locations&SERVICE=WMS&FORMAT=image/png&VERSION=1.1.1&REQUEST=GetMap&BBOX=110,-50,160,-3&WIDTH=1&HEIGHT=1" | cut -d. -f1




## WFS Check

Replace **_$namespace_** and **_$layer_** and execute the following command.

curl -w %{time_total} -o /dev/null -s "http://geoserver-rc.aodn.org.au/geoserver/$namespace/wfs?typeName=$namespace:$layer&SERVICE=WFS&version=1.0.0&request=GetFeature&maxFeatures=1&outputFormat=csv" | cut -d. -f1

#### Example:
curl -w %{time_total} -o /dev/null -s "http://geoserver-rc.aodn.org.au/geoserver/aodn/wfs?typeName=aodn:coastal_watch_locations&SERVICE=WFS&version=1.0.0&request=GetFeature&maxFeatures=1&outputFormat=csv" | cut -d. -f1


Output | Layer Status
------------ | -------------
Output < 5 | Layer performing well
5 <= Output < 10 | Warning
10 <= Output | Critical