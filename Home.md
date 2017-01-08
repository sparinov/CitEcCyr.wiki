#AIMS AND A CONCEPT

##1. ABOUT THE PROJECT

The CitEcCyr project has to run: a) a public service to process available research papers to build/update open citation linkages dataset; and b) a pilot version of open scholarly infrastructure, which has following more or less innovative/original features for a field of the citation data processing:

1) Open distributed architecture. We provide a concept, open source software and an initial core infrastructure for interoperable systems, which are processing citation linkages from research papers.

Two nodes of this infrastructure - CitEc and CitEcCyr - are distributed by a specialisation on processing papers in specific languages (Romano-Germanic and Russian languages). Other languages (Chinese, Japanese, Arabic, etc.) can be added by the same way. Other types of specialisation also can exist among nodes of this infrastructure.

2) Transparency. We will allow publishers, authors and readers of papers to see for each paper how their citation linkages are created by our system and to trace why some papers' references are not processed/counted as citation linkages.

3) Better presentation of citation linkages. We will count a number of mentions for each reference in a paper and present these as semantic linkages. We will store the "text coordinates" of each reference mention and its left/right context in a paper. Readers of papers will see each mention as an open annotation object directing to the cited paper with ability to make comments on it or to enrich this citation by linking with a text fragment from the cited paper, etc.

4) Enrichment. We will provide tools for authors of papers to enter additional data to correct errors while processing citations from their papers. We will provide a tool for authors to enrich their citation linkages, e.g. by qualitative characteristics of their motivation for citing papers of other authors, etc.

5) Public control. Readers of papers will see how authors used enrichment facilities to increase their number of citations.
Public will be able to react on wrong authors behaviour.

##2. BACKGROUND

As a background we are using already available data and services provided by RePEc (http://repec.org/, collecting papers metadata), CitEc (http://citec.repec.org/, creating citation linkages dataset for papers from RePEc and its visualisation), RePEc Author Service (https://authors.repec.org/, authors credentials and relations with their papers) and some services at Sociorepec (https://sociorepec.org/) and Socionet (https://socionet.ru/).

CitEcCyr system is using the CitEc architecture as a prototype and also some its software modules. However, CitEc cannot process papers in Russian language. 

##3. COMMON RESEARCH INFORMATION SPACE

Common research information space (ComRIS) is defined as: 

А) collections (series) of public research papers metadata, having common or compatible model of ID and common metadata format;  

Б) public services allow all, whose papers are satisfied ComRIS requirements, freely include them into ComRIS, and also to browse ComRIS content and take neede data for its processing and building new data and/or services. 
RePEc and Socionet model to collect metadata works as ComRIS. So below we understand ComRIS as research papers data and services provided by RePEc and Socionet. 

It means the CitEcCyr system is configured to work with RePEc model of papers’ ID (Socionet uses the same model) and with its format of metadata called ReDIF.

CitEcCyr system creates citation relationships by processing Russian language research papers from common research information space provided by RePEc and Socionet infrastructures.

##4. HOW THE SYSTEM SHOULD WORK


![Data flow diagram](https://github.com/sparinov/CitEcCyr/blob/master/CitEcCyr-flow-diagram-JMB-2016.png)

A diagram of main stages of data processing and related workflows of the CitEcCyr system presented on Fig. 1.

The CitEcCyr system (column «B» at Fig. 1) is interacting with the CitEc system (column «C» at Fig. 1) and also with some number of services of common research information space (column «A» at Fig.1). 

Description of workflow stages presented at Fig. 1 and related project tasks are listed at the next section as Table 1.

![Figure 1.](https://github.com/sparinov/CitEcCyr/blob/master/CitEcCyr-diagram-eng.png)
