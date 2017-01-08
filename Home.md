1	AIMS AND A CONCEPT

CitEcCyr system creates citation relationships by processing Russian language research papers from common research information space provided by RePEc and Socionet infrastructures.

As a background we are using already available data and services provided by RePEc (http://repec.org/, collecting papers metadata), CitEc (http://citec.repec.org/, creating citation linkages dataset for papers from RePEc and its visualisation), RePEc Author Service (https://authors.repec.org/, authors credentials and relations with their papers) and some services at Sociorepec (https://sociorepec.org/) and Socionet (https://socionet.ru/).

CitEcCyr system is using the CitEc architecture as a prototype and also some its software modules. However, CitEc cannot process papers in Russian language. 

Common research information space (ComRIS) is defined as: 

А) collections (series) of public research papers metadata, having common or compatible model of ID and common metadata format;  

Б) public services allow all, whose papers are satisfied ComRIS requirements, freely include them into ComRIS, and also to browse ComRIS content and take neede data for its processing and building new data and/or services. 
RePEc and Socionet model to collect metadata works as ComRIS. So below we understand ComRIS as research papers data and services provided by RePEc and Socionet. 

It means the CitEcCyr system is configured to work with RePEc model of papers’ ID (Socionet uses the same model) and with its format of metadata called ReDIF.

2	DIAGRAM OF THE SYSTEM WORKFLOW AND INTERACTIONS WITH EXTERNAL SYSTEMS

![Data flow diagram](https://github.com/sparinov/CitEcCyr/blob/master/CitEcCyr-flow-diagram-JMB-2016.png)

A diagram of main stages of data processing and related workflows of the CitEcCyr system presented on Fig. 1.

The CitEcCyr system (column «B» at Fig. 1) is interacting with the CitEc system (column «C» at Fig. 1) and also with some number of services of common research information space (column «A» at Fig.1). 

Description of workflow stages presented at Fig. 1 and related project tasks are listed at the next section as Table 1.

![Figure 1.](https://github.com/sparinov/CitEcCyr/blob/master/CitEcCyr-diagram-eng.png)
