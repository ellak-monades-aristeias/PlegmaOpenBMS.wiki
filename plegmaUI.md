​​user authentication is based on users.cfg (standrard openhab approach)
https://github.com/PlegmaLabs/openhab/blob/Plegma_1.5.1/distribution/openhabhome/configurations/users.cfg

​​However, we have made some modifications to rest io service, so that we can have a public login and all the rest secure accessible after login.
https://github.com/PlegmaLabs/openhab/tree/Plegma_1.5.1/bundles/io/org.openhab.io.rest.login

If people are interested in this UI, I guess we need to discuss how to merge it with openhab.
Currently our UI requires two bundles to​ fully​ ​work: our  custom authentication​ ​bundle​, and our​ ​psql persistance​ ​persistance​ ​for serving the charts

In terms of configuration:
​-​everything is dynamic based on sitemap/items rest service​ (however our navigation hirerachy is ignoring groups, and follows nested items only)
​-​we had to add some context to the sitemap, however stay backwards compatible with original openhab sitemap, hence we storing everything in the "service" element
https://github.com/PlegmaLabs/openhab/blob/Plegma_1.5.1/distribution/openhabhome/configurations/sitemaps/demo.sitemap

for example:​ ​​​Chart label="Energy" item=HEM_E1 period=d service="range=last_week|now,charttype=barcharts,stacked=true,args=deltahour,items=HEM_E1|HEM_E2|HEM_E3"

Range is the default from-to display and can be: "last_day|now" , "start_day|now", "last_week|now", "last_month|now", "last_month|now"
charttype can be "highcharts" for line chart, "barchart" "pie" or 'gauge". If barchart, it can be stacked and delta is by default day, but can be set to "deltahour"
item is used for picking up units (and needs to be unique in the tree-level, due to a small bug, so I iterate through them)
items is used for the data to display, and it supports multiple seperated by "|"

- we support icons, and colors in single items eg: Text item=Energy_used_today icon="flash" valuecolor=["Azure"]

​- one can easily add custom content in any level, by adding an html file, in the customcontent folder, and giving the same name to a text label in the sitemap
e.g. in solar sitemap
Text label="Map" icon="road" {​ ​Text​ ​}
is loading the map.html file, which contains an openstreetmap / leaf page with some markers loading values directly from the rest service
https://github.com/PlegmaLabs/openhab/tree/Plegma_1.5.1/distribution/openhabhome/webapps/canvas/templates/customcontent