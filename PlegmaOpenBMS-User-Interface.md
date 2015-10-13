​​This is an addon user interface, for OpenHAB with additional features focused towards energy monitoring/managment, as described in the PlegmaOpenBMS.

Features include:
* HTML5 responsive user interface based on Angular JS, Bootstrap and Highcharts
* compatible with openhab rest api
*   atmosphere is utilized for single value items
*   secure login via user/pass login
*   angular templates used for ui widgets
*   zoomable line/bar/stacked bar charts with calendar selection
*   pies and quages
*   multiple sitemaps

![](https://raw.githubusercontent.com/wiki/ellak-monades-aristeias/PlegmaOpenBMS/1.png)
![](https://raw.githubusercontent.com/wiki/ellak-monades-aristeias/PlegmaOpenBMS/2.png)
![](https://raw.githubusercontent.com/wiki/ellak-monades-aristeias/PlegmaOpenBMS/3.png)
![](https://raw.githubusercontent.com/wiki/ellak-monades-aristeias/PlegmaOpenBMS/4.png)
![](https://raw.githubusercontent.com/wiki/ellak-monades-aristeias/PlegmaOpenBMS/5.png)
![](https://raw.githubusercontent.com/wiki/ellak-monades-aristeias/PlegmaOpenBMS/7.png)

**Security:**
User authentication is based on users.cfg (standrard openhab approach)
https://github.com/ellak-monades-aristeias/PlegmaOpenBMS/blob/Plegma_1.5.1/distribution/openhabhome/configurations/users.cfg


​​However, we have made some modifications to rest io service, so that we can have a public login and all the rest secure accessible after login.
https://github.com/ellak-monades-aristeias/PlegmaOpenBMS/tree/Plegma_1.5.1/bundles/io/org.openhab.io.rest.login

**Configuration:**
​UI structure and items are all dynamic based on sitemap/items rest service​ (however our navigation hirerachy is ignoring groups, and follows nested items only)
​
We require additonal context in the sitemap, however we stay backwards compatible with original openhab sitemap, (e.g. Chart metadata are stored the "service" element)
https://github.com/ellak-monades-aristeias/PlegmaOpenBMS/blob/Plegma_1.5.1/distribution/openhabhome/configurations/sitemaps/demo.sitemap

for example:​ ​​​Chart label="Energy" item=HEM_E1 period=d service="range=last_week|now,charttype=barcharts,stacked=true,args=deltahour,items=HEM_E1|HEM_E2|HEM_E3"

* **Range** is the default from-to display and can be: "last_day|now" , "start_day|now", "last_week|now", "last_month|now", "last_month|now"

* **charttype** can be "highcharts" for line chart, "barchart" "pie" or 'gauge". If barchart, it can be stacked and delta is by default day, but can be set to "deltahour"

* **item** is used for picking up units (and needs to be unique in the tree-level, due to a small bug, so I iterate through them)

* **items** is used for the data to display, and it supports multiple seperated by "|"

We support icons, and colors in single items eg: Text item=Energy_used_today icon="flash" valuecolor=["Azure"]

​One can easily add custom content in any level, by adding an html file, in the customcontent folder, and giving the same name to a text label in the sitemap

e.g. in solar sitemap
Text label="Map" icon="road" {​ ​Text​ ​}
is loading the map.html file, which contains an openstreetmap / leaf page with some markers loading values directly from the rest service
https://github.com/ellak-monades-aristeias/PlegmaOpenBMS/tree/Plegma_1.5.1/distribution/openhabhome/webapps/canvas/templates/customcontent

Currently PlegmaOpenBMS UI requires two bundles: the custom authentication​ ​bundle​, and the​ ​psql persistance​ ​​for serving the charts. 