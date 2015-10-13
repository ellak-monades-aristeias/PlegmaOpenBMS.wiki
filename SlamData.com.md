There is a quick and dirty way to get a visual user interface an the data comming from PlegmaBMS local instances to SiteWhere. You can install SLAMDATA and work directly on the MongoDB almost without writing any code! This way one could easily view/analyse the data, and create a dashboard mashup with slamdata charts and reports.

![](https://media.licdn.com/media/p/6/005/088/002/039b9f8.png)
[SlamData](http://slamdata.com/) Visual Analytics for NoSQL

SlamData is an open source solution that makes it easy for people to see and understand modern NoSQL data, without relocation or transformation. With connectors to MongoDB and other sources of NoSQL data, SlamData employs the industry's most advanced pushdown technology to keep data processing and analytics close to the data. SlamData's high-level, cloud-deployable interface allows anyone to explore, refine and aggregate complex NoSQL data, and to build beautiful reports and visualizations that can be embedded in any web page, mobile app or web app.

Following their getting started instructions, http://slamdata.com/documentation you need to download their easy installer. In our case for ubuntu just execute:

	chmod +x slamdata_unix_<version>.sh
	./slamdata_unix_<version>.sh

and after answering a few easy questings, slamdata is up and running! On first look, there is nothing spectacular.

![](https://raw.githubusercontent.com/wiki/ellak-monades-aristeias/PlegmaOpenBMS/slamdata1.png)

However, if you mount to your mongodb like this

![](https://raw.githubusercontent.com/wiki/ellak-monades-aristeias/PlegmaOpenBMS/slamdata2.png)

you can see the Plegma OpenBMS data

http://your-server-ip:20223/slamdata/notebook.html#/sitewhere/tenant-default/

![](https://raw.githubusercontent.com/wiki/ellak-monades-aristeias/PlegmaOpenBMS/slamdata3.png)

Ok so what ? well, now it's really simple to query them (way more simple than http://robomongo.org/ other mongodb GUI) because you can use a dead-simple SQL like syntax.
http://slamdata.com/support/cheatsheet.pdf

	SELECT * FROM "/sitewhere/tenant-default/events" where eventType = 'Measurements' and "measurements.name" = 'Temperature_Setpoint'
	
![](https://raw.githubusercontent.com/wiki/ellak-monades-aristeias/PlegmaOpenBMS/slamdata4.png)

and with two clicks you can get a chart.
http://slamdata.com/documentation/front-end-manual/#visualization

![](https://raw.githubusercontent.com/wiki/ellak-monades-aristeias/PlegmaOpenBMS/slamdata5.png)

which can be embeded in any HTML dashboard among with reports, forms etc. (more details at the SlamData front end manual)
