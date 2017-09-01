# The Leipzig Data Project
Learn more about the Leipzig Data Project from our [Wordpress Web Site](http://leipzig-data.de) (in German).

There are several data sources and repos within the LeipzigData project
* This repo **RDFData** contains dumps of the publicly available data, organized in _RDF knowledge bases_ in turtle format. Note that most of the knowledge bases can be reused under the terms of the CC-Zero license, but some of them can be reused under more restrictive Open licenses (e.g., the OSM Database license) that pose share-alike conditions. The license conditions are formulated per knowledge base in the [cc ontology vocabulary](http://creativecommons.org/ns). http://aksw.org/Projects/OntoWiki.html
    * 2013-10-13: Merged all data into RDFData and erased a formerly separate repo **OSMData** for non CC-Zero licensed data.
* The repo **Tools** with tools developed for different tasks within the project.
* A [remote data store](http://leipzig-data.de/Data) based on the [Virtuoso Open Source Edition](http://virtuoso.openlinksw.com/dataspace/doc/dav/wiki/Main/) and [OntoWiki](http://aksw.org/Projects/OntoWiki.html) that complies to Linked Data standards
  * 2017-06-30: Due to permanent DOS attacks we switched off the OntoWiki instance. The Sparql endpoint is not affected. 
* A [Sparql endpoint](http://leipzig-data.de:8890/sparql) to explore the data
