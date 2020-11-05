# WIGOS Stations Identifiers operational implementation

The purpose of this wiki is to clarify the requirements for the implementation of WIGOS Stations Identifiers in the data exchange and to discuss suitable solutions for the implementation and monitoring of WSIs. 
The operational implementation of WSI is a complex operation affecting a significant number of systems and activities across WIS, WIGOS, GDPFS, and Members' operations. 

## 1. General requirements
According to the [Manual on WIGOS](https://library.wmo.int/doc_num.php?explnum_id=10145) **WMO observing stations and platforms shall be uniquely identified by a WIGOS station identifier**. This includes also WWW/GOS data that since July 2016 are uniquely identified by WSI and not anymore by the WMO block/station number. At the same time all the content of Vol. A as of 1st July 2016 was loaded in [OSCAR/surface](https://oscar.wmo.int/surface/#/) and WSI was assigned to all the stations by the Secretariat according to the guidance provided in the [Guide on WIGOS](https://library.wmo.int/doc_num.php?explnum_id=10040).

**WIGOS operational implementation requirement**

_**To provide users the ability to publish metadata of a WIGOS station on OSCAR/surface and to exchange data on WIS. The data of a station exchanged on WIS shall be linked with the record of the same station on OSCAR/surface to enable the required monitoring capabilities currently implemented in [wdqms.wmo.int](https://wdqms.wmo.int).**_

## 2. Activities

The following activities need to be addressed for the WSI implementation with a focus on resolving the issues across the systems that each activity is impacting.

### 2.1. Procedure to assign WSI to new stations
There is a large degree of freedom for the Members to decide the schema of WSI. Therefore clear procedures are needed for the Members to be able to assign WSI to new stations. In this respect, each Member shall develop a WSI national schema complying with the [Manual on WIGOS](https://library.wmo.int/doc_num.php?explnum_id=10145) and following the guidance in the [Guide on WIGOS](https://library.wmo.int/doc_num.php?explnum_id=10040).

Issues.

### 2.2. Encoding BUFR/CREX messages with WSI
Encoding of BUFR/CREX messages have to follow the guidance provided in the circular letter “Reporting of WIGOS Station identifier in BUFR/CREX messages” (37992/2017/OBS/WIS/DRMM/DRC/WIGOS/ID) Members are required to encode messages following those guidance, the B/C regulations and the BUFR/CREX regulations in the Manual on Codes Vol. I.2. GISCs have the role of facilitating the adoption of WSI by supporting National Centers (NCs) in their area of responsibility in the encoding of WSI.

### 2.3. Adaptation of GTS message switching software
GTS message switching software operated by NCs, RTHs and GISCs has to be able to operate with a mixture of messages having and not having the WSI. Guidance on how to compose bulletins from mixed WSI and non-WSI messages has to be provided. The GTS message switching software in all the WIS Centres has to be adapted in compliance with the guidance that will be provided.  

Issues.


### 2.4. Adaptation of users’ and NWP software and systems
The ecosystem of users’ software designed to work with the Traditional Station Identifier (TSI) requires significant adaptations to be able to make use of the WSI schema. The transition from TSI to WSI is made gradual by the requirement to have the WSI in addition to the TSI in the BUFR messages. The presence of both TSI and WSI in the data allows legacy systems to work using the TSI without any need of changes. Similar considerations apply to NWP software and systems. 
The following milestones are proposed to complete the transition. Implementation of “Exchange WSI BUFR on GTS” (C. below) is conditional (to a large extent) to the implementation of “Software to process WSI” (D. below) due to the risk of losing data, that currently being shared internationally if the majority of NWP Centres are not ready to use BUFR with WSI.

Issues.

