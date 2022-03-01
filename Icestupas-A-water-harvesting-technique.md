Welcome to the TurningTheTelescopeOntoTheEarth wiki!

# What is Icetower
Icetowers are invented by as an alternative method to conserve water for utilization for productive activities namely agriculture, in the spring season(April to May) when there is not enough water to irrigate agricultural fields.. Designed by Dr.Sonam Wangchuk, inorder to address the water scarcity problem in Ladakh(Cold desert). This technique is modified version of artificial glaciers by Chewang Norphel, the "Iceman of Ladakh".

During winter nights, the water streams that have active flow even in winter season(Dec-March),
are channeled to a downstream location and allowed to be sprayed vertically upward into the open sky and fall back on to the 
skeleton of seabuck thorn branches.
Due to subzero temperatures and increased surface area of micron sized droplets, the droplets start to freeze as they deposit
on the branches. This structure gives a conical frozen ice structure that grows in size as more and more water is sprayed.
In the daytime, due to the low surface area and lesser sunlit area, the conical structure sustains very less loss of water 
in the form of melt, compared to flat surface of frozen ice of same volume.
![Icestupa](http://icestupa.org/files/2015-03/img_4576.jpg)
![Icestupa for irrigating plants](http://icestupa.org/files/2015-03/1426868109_plantation.jpg)
Ref: icestupa.org



# Climate
The climate in Ladakh is Cold desert type(BWk as per Köppen climate classification) , usually feature hot (or warm in a few instances), 
dry summers, though summers are not typically as hot as hot desert climates. Unlike hot desert climates, cold desert climates 
tend to feature cold, dry winters. Unlike hot desert climates, cold desert climates tend to feature cold, dry winters. Snow tends to be rare in regions with this climate.

![Cold Desert Region on World Map](https://github.com/sai3993/TurningTheTelescopeOntoTheEarth/blob/main/Koppen-Geiger_Map_BWk.png)
# Source of water
The major sources of water in the valleys of Ladakh are glacier melt and spring water, which get channelized into the streams or nallas, 
which later join the Indus River.

# Methodology to find the location for icestupas/icetowers
Currently a manual field survey is done after getting a preliminary information from google earth 3D visualization.

## Factors for suitability (based on interaction with SECMOL team) 
The water stream should have flowspeed more than 1 feet/sec in winter months.

The distance between the water stream inlet and the icetower outlet should be less than 500m.

The head between the inlet and outlet must be more than 100m.

The slope is optimal for the icetower structure to stand vertically and maintain the near regular conical shape

# Challenges
1. There are risk of water in the pipeline getting frozen when the flow speed is less.
Inorder to reduce the freezing of water flow inside the pipe, the pipeline is placed at about 4 feet below 
the soil, below the frost line of soil, where the temperature is above zero even in the night time. Pipeline used has diameter of about 18cm
![Water freezing inside the pipeline](http://icestupa.org/files/2015-02/the_happiness_was_shortlived_next_day_the_whole_pipeline_froze_and_got_blocked_to_the_rescue_came_all_the_students_from_secmol_campus_and_took_out_the_pipes_to_heat_in_the_sun.jpg)
Ref: icestupa.org
2.  Finding a stream/nalla with consistent water flow in winter nights.

3. The icetower should be located between an elevation of 3000 to 4500m AMSL. Desirable to be nearer to human settlements (human settlements in Ladakh are seen upto about 4000m AMSL with most population at around 3300m to 3500m AMSL). And freezing is efficient at higher elevations due to temperature lapse rate relationship with elevation.

# Turning to the Geospatial Solution to ease the challenges
## Limitations of Google Earth
Google earth can provide information about the head between two points only on manual query but cannot
provide set of all locations that have i) required head difference, ii) slope range, iii) elevation range and
iv) pipeline length 
## QGIS python based solution with geospatial inputs such as Elevation model and Land-use&Land-cover
Aim of the project is to create a QGIS python based solution to create a tool with following benefits:
i) Provide suitable inlet and outlet locations for icetower construction,
ii) Identify temperature suitable region which is suitable for icetower to sustain throughout the winter.
iii) Estimate the volume potential of each suitable icetower site, based on inlet-outlet head, air temperature and solar radiation conditions.
This enables identification of locations that can be benefitted by icetower construction, taking into account a larger geographic area.
The limitations of Google Earth are overcome by using customized python program and geospatial inputs.

Till now objective (i) has been achieved i.e., Automation for providing suitable inlet and outlet locations for icetower construction

Output of GIS tool 

1.for optimal icetower location in Phuktsey
![GIS tool for optimal icetower location in Phuktsey](https://github.com/sai3993/TurningTheTelescopeOntoTheEarth/blob/main/Shara_optimalicestupas_overview.JPG)

2. for optimal icetower location in Phey
![GIS tool for optimal icetower location in Phey](https://github.com/sai3993/TurningTheTelescopeOntoTheEarth/blob/main/Phyang_optimalicestupas_overview.JPG)

## Site visit photos
1.Icetower at Phuktsey(Shara)
![1.Icetower at Phuktsey](https://github.com/sai3993/TurningTheTelescopeOntoTheEarth/blob/main/DSC04670.JPG)

2.Small waterpool at the inlet or head location of icetower at Phuktsey(Shara)
![2.Small waterpool at the inlet or head location of icetower](https://github.com/sai3993/TurningTheTelescopeOntoTheEarth/blob/main/photo1_fdc_TriBhuvan_FdcBhuvanTGW_LinearPlantation_Line_cf5d0af3a08b907_8_6_2_19_10_2019.jpg)

3. SECMOL team_and_myself(left)
![3. SECMOL team_and_myself](https://github.com/sai3993/TurningTheTelescopeOntoTheEarth/blob/main/SECMOL_team_and_me.PNG)








