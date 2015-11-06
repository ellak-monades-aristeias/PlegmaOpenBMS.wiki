Binding source code:
https://github.com/ellak-monades-aristeias/PlegmaOpenBMS/tree/master_extra_binders/bundles/binding/org.openhab.binding.sunnywebbox


This is the config required:
sunnywebbox:URL1=whatever.selfip.com:10090
sunnywebbox:URL2=whatever.selfip.com:10090
sunnywebbox:refresh=960000


and this is an example of some items definition:

Number Espace_141_Current_Power "Espace_141 Current Power [%.0f W]" (SunnyWebBox,Espace_141) {sunnywebbox="SENS0700:30191,GriPwr,URL1"}

Number Espace_141_Day_Energy "Espace_141 Day energy [%.1f kWh]" (SunnyWebBox,Espace_141,Espace_overview) {sunnywebbox="SENS0700:30191,GriEgyTdy,URL1"}

Number Espace_141_Total_Energy "Espace_141 Total energy [%.1f kWh]" (SunnyWebBox,Espace_141) {sunnywebbox="SENS0700:30191,GriEgyTot,URL1"}

Number Espace_141_SolarTemp1 "Espace_141 Module temperature [%.1f C]" <temperature> (SunnyWebBox, Espace_141) {sunnywebbox="SENS0700:30191,TmpMdul C"}

Number Espace_141_AmbientTemp1 "Espace_141 Ambient temperature [%.1f C]" <temperature> (SunnyWebBox, Espace_141) {sunnywebbox="SENS0700:30191,TmpAmb C"}

Number Espace_141_SolarWind1 "Espace_141 Wind speed [%.1f m/s]" <wind> (SunnyWebBox, Espace_141) {sunnywebbox="SENS0700:30191,WindVel m/s"}


And this is their API with all the possible values:
http://files.sma.de/dl/4253/SWebBoxRPC-eng-BUS112713.pdf
