@prefix rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#> .
@prefix rdfs: <http://www.w3.org/2000/01/rdf-schema#> .
@prefix skos: <http://www.w3.org/2004/02/skos/core#> .
@prefix skosxl: <http://www.w3.org/2008/05/skos-xl#> .
@prefix owl: <http://www.w3.org/2002/07/owl#> .
@prefix dc: <http://purl.org/dc/elements/1.1/> .
@prefix dcterms: <http://purl.org/dc/terms/> .
@prefix xsd: <http://www.w3.org/2001/XMLSchema#> .
@prefix tags: <http://www.holygoat.co.uk/owl/redwood/0.1/tags/> .
@prefix cycAnnot: <http://sw.cyc.com/CycAnnotations_v1#> .
@prefix foaf: <http://xmlns.com/foaf/0.1/> .
@prefix csw: <http://semantic-web.at/ontologies/csw.owl#> .
@prefix dbpedia: <http://dbpedia.org/resource/> .
@prefix freebase: <http://rdf.freebase.com/ns/> .
@prefix opencyc: <http://sw.opencyc.org/concept/> .
@prefix cyc: <http://sw.cyc.com/concept/> .
@prefix ctag: <http://commontag.org/ns#> .
# RDF data export created by PoolParty.
# This file contains a hierarchical subtree of a SKOS thesaurus.
# Export date: Tue Feb 15 17:24:17 CET 2022
<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/0> csw:hierarchyRoot "true"^^xsd:boolean;
csw:hierarchyRootType skos:ConceptScheme;
a skos:ConceptScheme;
dcterms:creator <http://resource.semantic-web.at/user/Bookclub>;
dcterms:title "Bookclub_Taxonomy"@en;
dcterms:created "2022-01-29T16:25:05.981Z"^^xsd:dateTime;
skos:hasTopConcept <https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/1> .
<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/1> a skos:Concept;
dcterms:creator <http://resource.semantic-web.at/user/Bookclub>;
dcterms:created "2022-01-29T16:25:50.746Z"^^xsd:dateTime;
skos:prefLabel "Foundational"@en;
skos:topConceptOf <https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/0>;
skos:narrower <https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/11>,<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/12>,<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/13>,<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/14>,<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/15>,<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/16>,<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/17> .
<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/15> a skos:Concept;
dcterms:creator <http://resource.semantic-web.at/user/Bookclub>;
dcterms:created "2022-01-29T16:28:07.221Z"^^xsd:dateTime;
skos:prefLabel "Description logic"@en .
<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/14> a skos:Concept;
dcterms:creator <http://resource.semantic-web.at/user/Bookclub>;
dcterms:created "2022-01-29T16:28:00.172Z"^^xsd:dateTime;
skos:prefLabel "Predicate logic"@en;
dcterms:contributor <http://resource.semantic-web.at/user/Bookclub>;
dcterms:modified "2022-02-01T21:47:34.435Z"^^xsd:dateTime .
<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/17> a skos:Concept;
dcterms:creator <http://resource.semantic-web.at/user/Bookclub>;
dcterms:created "2022-01-29T16:28:20.345Z"^^xsd:dateTime;
skos:prefLabel "Set theory"@en;
dcterms:contributor <http://resource.semantic-web.at/user/Bookclub>;
dcterms:modified "2022-01-30T04:09:21.912Z"^^xsd:dateTime;
skos:scopeNote "Simplified from \"Introduction to Set Theory\" by gclatworthy"@en;
skos:altLabel "Introduction to set theory"@en .
<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/16> a skos:Concept;
dcterms:creator <http://resource.semantic-web.at/user/Bookclub>;
dcterms:created "2022-01-29T16:28:11.885Z"^^xsd:dateTime;
skos:prefLabel "Rules"@en .
<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/11> a skos:Concept;
dcterms:creator <http://resource.semantic-web.at/user/Bookclub>;
dcterms:created "2022-01-29T16:27:32.496Z"^^xsd:dateTime;
skos:prefLabel "Introduction to logic"@en;
dcterms:contributor <http://resource.semantic-web.at/user/Bookclub>;
dcterms:modified "2022-01-29T16:41:58.505Z"^^xsd:dateTime .
<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/13> a skos:Concept;
dcterms:creator <http://resource.semantic-web.at/user/Bookclub>;
dcterms:created "2022-01-29T16:27:53.336Z"^^xsd:dateTime;
skos:prefLabel "Datalog"@en .
<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/12> a skos:Concept;
dcterms:creator <http://resource.semantic-web.at/user/Bookclub>;
dcterms:created "2022-01-29T16:27:44.812Z"^^xsd:dateTime;
skos:prefLabel "Propositional logic"@en;
dcterms:contributor <http://resource.semantic-web.at/user/Bookclub>;
dcterms:modified "2022-01-30T04:08:06.590Z"^^xsd:dateTime .
<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/0> skos:hasTopConcept <https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/2> .
<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/2> a skos:Concept;
dcterms:creator <http://resource.semantic-web.at/user/Bookclub>;
dcterms:created "2022-01-29T16:26:00.421Z"^^xsd:dateTime;
skos:prefLabel "History and context"@en;
skos:topConceptOf <https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/0> .
<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/0> skos:hasTopConcept <https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/3> .
<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/3> a skos:Concept;
dcterms:creator <http://resource.semantic-web.at/user/Bookclub>;
dcterms:created "2022-01-29T16:26:07.794Z"^^xsd:dateTime;
skos:prefLabel "Markup languages"@en;
skos:topConceptOf <https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/0>;
skos:narrower <https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/18>,<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/19>,<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/20>,<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/21> .
<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/19> a skos:Concept;
dcterms:creator <http://resource.semantic-web.at/user/Bookclub>;
dcterms:created "2022-01-29T16:29:19.152Z"^^xsd:dateTime;
skos:prefLabel "RDFS"@en;
skos:narrower <https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/74>,<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/105>;
dcterms:contributor <http://resource.semantic-web.at/user/Bookclub>;
dcterms:modified "2022-02-11T21:20:23.428Z"^^xsd:dateTime;
skos:altLabel "RDF Schema"@en .
<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/105> a skos:Concept;
dcterms:creator <http://resource.semantic-web.at/user/Bookclub>;
dcterms:created "2022-02-08T03:49:31.175Z"^^xsd:dateTime;
skos:prefLabel "Range"@en;
dcterms:contributor <http://resource.semantic-web.at/user/Bookclub>;
dcterms:modified "2022-02-11T21:21:40.620Z"^^xsd:dateTime;
skos:scopeNote "From KGC ontology group"@en;
skos:definition "rdfs:domain and rdfs:range--Description of a property that determines class membership of individuals related by that property.--Semantic Web for the Working Ontologist, 3rd edition"@en .
<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/74> a skos:Concept;
dcterms:creator <http://resource.semantic-web.at/user/Bookclub>;
dcterms:created "2022-02-08T03:43:53.938Z"^^xsd:dateTime;
skos:prefLabel "Domain"@en;
dcterms:contributor <http://resource.semantic-web.at/user/Bookclub>;
dcterms:modified "2022-02-11T21:21:25.012Z"^^xsd:dateTime;
skos:scopeNote "From KGC ontology group"@en;
skos:definition "rdfs:domain and rdfs:range--Description of a property that determines class membership of individuals related by that property.--Semantic Web for the Working Ontologist, 3rd edition"@en .
<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/18> a skos:Concept;
dcterms:creator <http://resource.semantic-web.at/user/Bookclub>;
dcterms:created "2022-01-29T16:29:12.791Z"^^xsd:dateTime;
skos:prefLabel "RDF"@en;
skos:narrower <https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/54>,<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/60>,<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/81>,<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/134>;
dcterms:contributor <http://resource.semantic-web.at/user/Bookclub>;
dcterms:modified "2022-02-11T21:27:04.471Z"^^xsd:dateTime;
skos:altLabel "Resource Description Framework"@en;
skos:definition "This distributes data on the Web.--Semantic Web for the Working Ontologist, 3rd edition"@en .
<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/134> a skos:Concept;
dcterms:creator <http://resource.semantic-web.at/user/Bookclub>;
dcterms:created "2022-02-08T04:12:51.982Z"^^xsd:dateTime;
skos:prefLabel "RDF class"@en;
skos:narrower <https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/126>;
dcterms:contributor <http://resource.semantic-web.at/user/Bookclub>;
dcterms:modified "2022-02-08T17:19:59.803Z"^^xsd:dateTime;
skos:scopeNote "Added by Glenn Clatworthy"@en .
<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/126> a skos:Concept;
dcterms:creator <http://resource.semantic-web.at/user/Bookclub>;
dcterms:created "2022-02-08T04:03:34.265Z"^^xsd:dateTime;
skos:prefLabel "RDF Subclass"@en;
dcterms:contributor <http://resource.semantic-web.at/user/Bookclub>;
dcterms:modified "2022-02-08T17:15:51.238Z"^^xsd:dateTime;
skos:scopeNote "From KGC ontology group"@en .
<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/60> a skos:Concept;
dcterms:creator <http://resource.semantic-web.at/user/Bookclub>;
dcterms:created "2022-02-01T21:47:05.917Z"^^xsd:dateTime;
skos:prefLabel "Triple"@en;
skos:narrower <https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/61>,<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/62>,<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/63>;
dcterms:contributor <http://resource.semantic-web.at/user/Bookclub>;
dcterms:modified "2022-02-11T20:58:33.959Z"^^xsd:dateTime;
skos:definition "The fundamental data structure of RDF. A triple is made up of a subject, predicate, and object.--Semantic Web for the Working Ontologist, 3rd edition"@en .
<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/62> a skos:Concept;
dcterms:creator <http://resource.semantic-web.at/user/Bookclub>;
dcterms:created "2022-02-01T21:47:44.102Z"^^xsd:dateTime;
skos:prefLabel "Predicate"@en;
dcterms:contributor <http://resource.semantic-web.at/user/Bookclub>;
dcterms:modified "2022-02-11T20:58:23.859Z"^^xsd:dateTime .
<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/61> a skos:Concept;
dcterms:creator <http://resource.semantic-web.at/user/Bookclub>;
dcterms:created "2022-02-01T21:47:18.987Z"^^xsd:dateTime;
skos:prefLabel "Subject"@en;
dcterms:contributor <http://resource.semantic-web.at/user/Bookclub>;
dcterms:modified "2022-02-11T20:57:55.418Z"^^xsd:dateTime .
<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/63> a skos:Concept;
dcterms:creator <http://resource.semantic-web.at/user/Bookclub>;
dcterms:created "2022-02-01T21:47:52.208Z"^^xsd:dateTime;
skos:prefLabel "Object"@en;
dcterms:contributor <http://resource.semantic-web.at/user/Bookclub>;
dcterms:modified "2022-02-11T20:58:36.434Z"^^xsd:dateTime .
<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/81> a skos:Concept;
dcterms:creator <http://resource.semantic-web.at/user/Bookclub>;
dcterms:created "2022-02-08T03:44:54.352Z"^^xsd:dateTime;
skos:prefLabel "Graph"@en;
dcterms:contributor <http://resource.semantic-web.at/user/Bookclub>;
dcterms:modified "2022-02-11T21:00:32.075Z"^^xsd:dateTime;
skos:scopeNote "From KGC ontology group"@en;
skos:definition "A nodes-and-links structural view of RDF data.--Semantic Web for the Working Ontologist, 3rd edition"@en .
<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/54> a skos:Concept;
dcterms:creator <http://resource.semantic-web.at/user/Bookclub>;
dcterms:created "2022-01-30T04:12:55.886Z"^^xsd:dateTime;
skos:prefLabel "RDF property"@en;
skos:narrower <https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/106>;
dcterms:contributor <http://resource.semantic-web.at/user/Bookclub>;
dcterms:modified "2022-02-11T21:43:41.011Z"^^xsd:dateTime;
skos:scopeNote "Added by gclatworthy"@en;
skos:related <https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/116> .
<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/106> a skos:Concept;
dcterms:creator <http://resource.semantic-web.at/user/Bookclub>;
dcterms:created "2022-02-08T03:49:46.751Z"^^xsd:dateTime;
skos:prefLabel "rdf:type"@en;
dcterms:contributor <http://resource.semantic-web.at/user/Bookclub>;
dcterms:modified "2022-02-11T21:43:56.954Z"^^xsd:dateTime;
skos:scopeNote "From KGC ontology group"@en .
<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/21> a skos:Concept;
dcterms:creator <http://resource.semantic-web.at/user/Bookclub>;
dcterms:created "2022-01-29T16:29:33.195Z"^^xsd:dateTime;
skos:prefLabel "RDF Star"@en .
<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/20> a skos:Concept;
dcterms:creator <http://resource.semantic-web.at/user/Bookclub>;
dcterms:created "2022-01-29T16:29:26.523Z"^^xsd:dateTime;
skos:prefLabel "RDF Serializations"@en;
skos:narrower <https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/44>,<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/45>,<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/46>,<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/53>;
dcterms:contributor <http://resource.semantic-web.at/user/Bookclub>;
dcterms:modified "2022-01-29T16:36:34.481Z"^^xsd:dateTime .
<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/44> a skos:Concept;
dcterms:creator <http://resource.semantic-web.at/user/Bookclub>;
dcterms:created "2022-01-29T16:45:16.994Z"^^xsd:dateTime;
skos:prefLabel "N3"@en;
dcterms:contributor <http://resource.semantic-web.at/user/Bookclub>;
dcterms:modified "2022-01-30T04:04:37.591Z"^^xsd:dateTime;
skos:scopeNote "Added by gclatworthy"@en .
<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/46> a skos:Concept;
dcterms:creator <http://resource.semantic-web.at/user/Bookclub>;
dcterms:created "2022-01-29T16:45:31.753Z"^^xsd:dateTime;
skos:prefLabel "RDF-XML"@en;
dcterms:contributor <http://resource.semantic-web.at/user/Bookclub>;
dcterms:modified "2022-01-30T04:04:50.178Z"^^xsd:dateTime;
skos:scopeNote "Added by gclatworthy"@en .
<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/45> a skos:Concept;
dcterms:creator <http://resource.semantic-web.at/user/Bookclub>;
dcterms:created "2022-01-29T16:45:23.595Z"^^xsd:dateTime;
skos:prefLabel "Turtle"@en;
dcterms:contributor <http://resource.semantic-web.at/user/Bookclub>;
dcterms:modified "2022-01-30T04:05:12.141Z"^^xsd:dateTime;
skos:scopeNote "Added by gclatworthy"@en .
<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/53> a skos:Concept;
dcterms:creator <http://resource.semantic-web.at/user/Bookclub>;
dcterms:created "2022-01-30T04:02:56.052Z"^^xsd:dateTime;
skos:prefLabel "JSON-LD"@en;
dcterms:contributor <http://resource.semantic-web.at/user/Bookclub>;
dcterms:modified "2022-01-30T04:04:21.892Z"^^xsd:dateTime;
skos:scopeNote "Added by gclatworthy"@en .
<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/0> skos:hasTopConcept <https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/4> .
<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/4> a skos:Concept;
dcterms:creator <http://resource.semantic-web.at/user/Bookclub>;
dcterms:created "2022-01-29T16:26:13.011Z"^^xsd:dateTime;
skos:prefLabel "Methods"@en;
skos:topConceptOf <https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/0>;
skos:narrower <https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/22>,<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/23>,<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/24>,<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/25>,<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/26>,<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/27>,<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/28>,<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/29> .
<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/29> a skos:Concept;
dcterms:creator <http://resource.semantic-web.at/user/Bookclub>;
dcterms:created "2022-01-29T16:31:48.238Z"^^xsd:dateTime;
skos:prefLabel "Nanopublications"@en .
<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/26> a skos:Concept;
dcterms:creator <http://resource.semantic-web.at/user/Bookclub>;
dcterms:created "2022-01-29T16:31:15.523Z"^^xsd:dateTime;
skos:prefLabel "Upper ontologies"@en;
dcterms:contributor <http://resource.semantic-web.at/user/Bookclub>;
dcterms:modified "2022-01-29T16:33:30.645Z"^^xsd:dateTime;
skos:scopeNote "Introduction to upper ontologies"@en .
<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/25> a skos:Concept;
dcterms:creator <http://resource.semantic-web.at/user/Bookclub>;
dcterms:created "2022-01-29T16:31:06.038Z"^^xsd:dateTime;
skos:prefLabel "Documentation practices"@en;
dcterms:contributor <http://resource.semantic-web.at/user/Bookclub>;
dcterms:modified "2022-01-29T16:39:38.702Z"^^xsd:dateTime .
<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/28> a skos:Concept;
dcterms:creator <http://resource.semantic-web.at/user/Bookclub>;
dcterms:created "2022-01-29T16:31:38.916Z"^^xsd:dateTime;
skos:prefLabel "Property graphs"@en .
<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/27> a skos:Concept;
dcterms:creator <http://resource.semantic-web.at/user/Bookclub>;
dcterms:created "2022-01-29T16:31:31.733Z"^^xsd:dateTime;
skos:prefLabel "Modular ontologies"@en .
<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/22> a skos:Concept;
dcterms:creator <http://resource.semantic-web.at/user/Bookclub>;
dcterms:created "2022-01-29T16:30:35.771Z"^^xsd:dateTime;
skos:prefLabel "Open vs. closed world assumption"@en .
<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/24> a skos:Concept;
dcterms:creator <http://resource.semantic-web.at/user/Bookclub>;
dcterms:created "2022-01-29T16:30:53.674Z"^^xsd:dateTime;
skos:prefLabel "Knowledge engineering"@en;
dcterms:contributor <http://resource.semantic-web.at/user/Bookclub>;
dcterms:modified "2022-01-29T16:33:10.537Z"^^xsd:dateTime;
skos:scopeNote "Introduction to knowledge engineering"@en .
<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/23> a skos:Concept;
dcterms:creator <http://resource.semantic-web.at/user/Bookclub>;
dcterms:created "2022-01-29T16:30:44.328Z"^^xsd:dateTime;
skos:prefLabel "Deployment"@en;
dcterms:contributor <http://resource.semantic-web.at/user/Bookclub>;
dcterms:modified "2022-01-29T16:40:33.249Z"^^xsd:dateTime;
skos:scopeNote "Deploying a knowledge graph"@en .
<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/0> skos:hasTopConcept <https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/5> .
<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/5> a skos:Concept;
dcterms:creator <http://resource.semantic-web.at/user/Bookclub>;
dcterms:created "2022-01-29T16:26:20.594Z"^^xsd:dateTime;
skos:prefLabel "Query languages"@en;
skos:topConceptOf <https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/0>;
skos:narrower <https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/30>,<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/31>;
dcterms:contributor <http://resource.semantic-web.at/user/Bookclub>;
dcterms:modified "2022-02-11T21:32:41.709Z"^^xsd:dateTime .
<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/31> a skos:Concept;
dcterms:creator <http://resource.semantic-web.at/user/Bookclub>;
dcterms:created "2022-01-29T16:34:57.136Z"^^xsd:dateTime;
skos:prefLabel "GraphGL"@en .
<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/30> a skos:Concept;
dcterms:creator <http://resource.semantic-web.at/user/Bookclub>;
dcterms:created "2022-01-29T16:34:49.422Z"^^xsd:dateTime;
skos:prefLabel "SPARQL"@en;
skos:narrower <https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/70>,<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/146>;
dcterms:contributor <http://resource.semantic-web.at/user/Bookclub>;
dcterms:modified "2022-02-08T04:06:03.697Z"^^xsd:dateTime .
<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/146> a skos:Concept;
dcterms:creator <http://resource.semantic-web.at/user/Bookclub>;
dcterms:created "2022-02-11T21:33:29.590Z"^^xsd:dateTime;
skos:prefLabel "Select query"@en;
dcterms:contributor <http://resource.semantic-web.at/user/Bookclub>;
dcterms:modified "2022-02-11T21:34:10.361Z"^^xsd:dateTime;
skos:scopeNote "Added by Glenn Clatworthy"@en .
<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/70> a skos:Concept;
dcterms:creator <http://resource.semantic-web.at/user/Bookclub>;
dcterms:created "2022-02-08T03:43:26.315Z"^^xsd:dateTime;
skos:prefLabel "Construct query"@en;
dcterms:contributor <http://resource.semantic-web.at/user/Bookclub>;
dcterms:modified "2022-02-11T21:33:15.063Z"^^xsd:dateTime;
skos:scopeNote "From KGC ontology group"@en .
<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/0> skos:hasTopConcept <https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/6> .
<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/6> a skos:Concept;
dcterms:creator <http://resource.semantic-web.at/user/Bookclub>;
dcterms:created "2022-01-29T16:26:27.803Z"^^xsd:dateTime;
skos:prefLabel "Resources"@en;
skos:topConceptOf <https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/0>;
skos:narrower <https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/32>,<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/33>,<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/34>;
dcterms:contributor <http://resource.semantic-web.at/user/Bookclub>;
dcterms:modified "2022-02-08T04:15:34.082Z"^^xsd:dateTime .
<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/33> a skos:Concept;
dcterms:creator <http://resource.semantic-web.at/user/Bookclub>;
dcterms:created "2022-01-29T16:35:38.202Z"^^xsd:dateTime;
skos:prefLabel "SOSA-SSN"@en;
dcterms:contributor <http://resource.semantic-web.at/user/Bookclub>;
dcterms:modified "2022-01-29T16:37:53.788Z"^^xsd:dateTime .
<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/32> a skos:Concept;
dcterms:creator <http://resource.semantic-web.at/user/Bookclub>;
dcterms:created "2022-01-29T16:35:29.701Z"^^xsd:dateTime;
skos:prefLabel "Schema.org"@en .
<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/34> a skos:Concept;
dcterms:creator <http://resource.semantic-web.at/user/Bookclub>;
dcterms:created "2022-01-29T16:35:45.606Z"^^xsd:dateTime;
skos:prefLabel "PROV-O"@en;
dcterms:contributor <http://resource.semantic-web.at/user/Bookclub>;
dcterms:modified "2022-01-29T16:37:59.752Z"^^xsd:dateTime .
<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/0> skos:hasTopConcept <https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/7> .
<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/7> a skos:Concept;
dcterms:creator <http://resource.semantic-web.at/user/Bookclub>;
dcterms:created "2022-01-29T16:26:34.508Z"^^xsd:dateTime;
skos:prefLabel "Standards"@en;
skos:topConceptOf <https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/0>;
skos:narrower <https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/18>,<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/19>,<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/20>,<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/30>,<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/33>,<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/34>,<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/35>,<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/36>,<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/37>,<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/75>,<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/79>,<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/80>,<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/107>,<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/123>;
dcterms:contributor <http://resource.semantic-web.at/user/Bookclub>;
dcterms:modified "2022-02-08T17:13:39.650Z"^^xsd:dateTime .
<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/80> a skos:Concept;
dcterms:creator <http://resource.semantic-web.at/user/Bookclub>;
dcterms:created "2022-02-08T03:44:45.310Z"^^xsd:dateTime;
skos:prefLabel "FOAF"@en;
dcterms:contributor <http://resource.semantic-web.at/user/Bookclub>;
dcterms:modified "2022-02-11T17:06:27.052Z"^^xsd:dateTime;
skos:scopeNote "From ontology group"@en .
<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/123> a skos:Concept;
dcterms:creator <http://resource.semantic-web.at/user/Bookclub>;
dcterms:created "2022-02-08T04:01:27.749Z"^^xsd:dateTime;
skos:prefLabel "SKOS"@en;
dcterms:contributor <http://resource.semantic-web.at/user/Bookclub>;
dcterms:modified "2022-02-11T21:47:50.757Z"^^xsd:dateTime;
skos:scopeNote "From KGC ontology group"@en;
skos:altLabel "Simple Knowledge Organization System"@en;
skos:definition "SKOS (the Simple Knowledge Organization System) is a World Wide Web Consortium (W3C) Recommendation [...] that provides a means for representing knowledge organization systems (including controlled vocabularies thesauri, taxonomies, and folksonomies) in a distributed and linkable way.--Semantic Web for the Working Ontologist, 3rd edition."@en .
<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/37> a skos:Concept;
dcterms:creator <http://resource.semantic-web.at/user/Bookclub>;
dcterms:created "2022-01-29T16:37:43.266Z"^^xsd:dateTime;
skos:prefLabel "SHACL"@en .
<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/36> a skos:Concept;
dcterms:creator <http://resource.semantic-web.at/user/Bookclub>;
dcterms:created "2022-01-29T16:37:09.418Z"^^xsd:dateTime;
skos:prefLabel "OWL"@en;
skos:narrower <https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/55>,<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/56>,<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/73>,<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/90>,<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/108>,<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/135>,<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/136>;
dcterms:contributor <http://resource.semantic-web.at/user/Bookclub>;
dcterms:modified "2022-02-11T21:17:35.757Z"^^xsd:dateTime;
skos:scopeNote "Added by gclatworthy"@en;
skos:altLabel "Web Ontology Language"@en .
<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/90> a skos:Concept;
dcterms:creator <http://resource.semantic-web.at/user/Bookclub>;
dcterms:created "2022-02-08T03:46:11.952Z"^^xsd:dateTime;
skos:prefLabel "Manchester syntax"@en;
dcterms:contributor <http://resource.semantic-web.at/user/Bookclub>;
dcterms:modified "2022-02-11T21:16:03.068Z"^^xsd:dateTime;
skos:scopeNote "From KGC ontology group"@en .
<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/135> a skos:Concept;
dcterms:creator <http://resource.semantic-web.at/user/Bookclub>;
dcterms:created "2022-02-08T16:45:03.719Z"^^xsd:dateTime;
skos:prefLabel "OWL property"@en;
skos:narrower <https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/111>,<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/116>;
dcterms:contributor <http://resource.semantic-web.at/user/Bookclub>;
dcterms:modified "2022-02-11T21:30:20.005Z"^^xsd:dateTime .
<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/111> a skos:Concept;
dcterms:creator <http://resource.semantic-web.at/user/Bookclub>;
dcterms:created "2022-02-08T03:53:01.277Z"^^xsd:dateTime;
skos:prefLabel "Symmetric and asymmetric properties"@en;
skos:narrower <https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/119>,<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/120>;
dcterms:contributor <http://resource.semantic-web.at/user/Bookclub>;
dcterms:modified "2022-02-11T21:30:22.719Z"^^xsd:dateTime;
skos:scopeNote "From KGC ontology group"@en .
<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/120> a skos:Concept;
dcterms:creator <http://resource.semantic-web.at/user/Bookclub>;
dcterms:created "2022-02-08T04:00:06.649Z"^^xsd:dateTime;
skos:prefLabel "Asymmetric property"@en .
<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/119> a skos:Concept;
dcterms:creator <http://resource.semantic-web.at/user/Bookclub>;
dcterms:created "2022-02-08T03:59:43.544Z"^^xsd:dateTime;
skos:prefLabel "Symmetric property"@en .
<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/116> a skos:Concept;
dcterms:creator <http://resource.semantic-web.at/user/Bookclub>;
dcterms:created "2022-02-08T03:56:03.715Z"^^xsd:dateTime;
skos:prefLabel "OWL property types"@en;
skos:narrower <https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/66>,<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/99>,<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/100>,<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/101>,<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/117>,<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/118>,<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/133>;
dcterms:contributor <http://resource.semantic-web.at/user/Bookclub>;
dcterms:modified "2022-02-08T17:13:00.303Z"^^xsd:dateTime;
skos:scopeNote "From KGC ontology group"@en;
skos:related <https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/54> .
<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/100> a skos:Concept;
dcterms:creator <http://resource.semantic-web.at/user/Bookclub>;
dcterms:created "2022-02-08T03:48:15.767Z"^^xsd:dateTime;
skos:prefLabel "Functional property"@en;
dcterms:contributor <http://resource.semantic-web.at/user/Bookclub>;
dcterms:modified "2022-02-11T21:24:47.541Z"^^xsd:dateTime;
skos:scopeNote "From KGC ontology group"@en .
<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/133> a skos:Concept;
dcterms:creator <http://resource.semantic-web.at/user/Bookclub>;
dcterms:created "2022-02-08T04:08:27.764Z"^^xsd:dateTime;
skos:prefLabel "Object property"@en;
dcterms:contributor <http://resource.semantic-web.at/user/Bookclub>;
dcterms:modified "2022-02-08T04:09:28.127Z"^^xsd:dateTime .
<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/101> a skos:Concept;
dcterms:creator <http://resource.semantic-web.at/user/Bookclub>;
dcterms:created "2022-02-08T03:48:27.771Z"^^xsd:dateTime;
skos:prefLabel "Inverse functional property"@en;
dcterms:contributor <http://resource.semantic-web.at/user/Bookclub>;
dcterms:modified "2022-02-11T21:25:25.548Z"^^xsd:dateTime;
skos:scopeNote "From KGC ontology group"@en .
<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/66> a skos:Concept;
dcterms:creator <http://resource.semantic-web.at/user/Bookclub>;
dcterms:created "2022-02-08T03:42:53.778Z"^^xsd:dateTime;
skos:prefLabel "Anonymous property"@en;
dcterms:contributor <http://resource.semantic-web.at/user/Bookclub>;
dcterms:modified "2022-02-08T04:10:25.681Z"^^xsd:dateTime .
<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/99> a skos:Concept;
dcterms:creator <http://resource.semantic-web.at/user/Bookclub>;
dcterms:created "2022-02-08T03:48:07.672Z"^^xsd:dateTime;
skos:prefLabel "Inverse property"@en;
dcterms:contributor <http://resource.semantic-web.at/user/Bookclub>;
dcterms:modified "2022-02-08T04:10:38.374Z"^^xsd:dateTime .
<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/117> a skos:Concept;
dcterms:creator <http://resource.semantic-web.at/user/Bookclub>;
dcterms:created "2022-02-08T03:58:32.615Z"^^xsd:dateTime;
skos:prefLabel "Data property"@en .
<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/118> a skos:Concept;
dcterms:creator <http://resource.semantic-web.at/user/Bookclub>;
dcterms:created "2022-02-08T03:59:16.395Z"^^xsd:dateTime;
skos:prefLabel "Annotation property"@en .
<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/136> a skos:Concept;
dcterms:creator <http://resource.semantic-web.at/user/Bookclub>;
dcterms:created "2022-02-08T17:14:30.828Z"^^xsd:dateTime;
skos:prefLabel "OWL class"@en;
skos:narrower <https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/126>;
dcterms:contributor <http://resource.semantic-web.at/user/Bookclub>;
dcterms:modified "2022-02-08T17:20:07.924Z"^^xsd:dateTime;
skos:scopeNote "Added by Glenn Clatworthy"@en .
<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/55> a skos:Concept;
dcterms:creator <http://resource.semantic-web.at/user/Bookclub>;
dcterms:created "2022-01-30T04:17:24.189Z"^^xsd:dateTime;
skos:prefLabel "OWL 1"@en;
skos:narrower <https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/57>,<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/58>,<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/59>;
dcterms:contributor <http://resource.semantic-web.at/user/Bookclub>;
dcterms:modified "2022-01-30T04:18:22.309Z"^^xsd:dateTime;
skos:scopeNote "Added by gclatworthy"@en;
skos:related <https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/56> .
<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/59> a skos:Concept;
dcterms:creator <http://resource.semantic-web.at/user/Bookclub>;
dcterms:created "2022-01-30T04:19:27.118Z"^^xsd:dateTime;
skos:prefLabel "OWL Full"@en;
dcterms:contributor <http://resource.semantic-web.at/user/Bookclub>;
dcterms:modified "2022-01-30T04:19:58.779Z"^^xsd:dateTime;
skos:scopeNote "Added by gclatworthy"@en .
<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/58> a skos:Concept;
dcterms:creator <http://resource.semantic-web.at/user/Bookclub>;
dcterms:created "2022-01-30T04:19:17.969Z"^^xsd:dateTime;
skos:prefLabel "OWL DL"@en;
dcterms:contributor <http://resource.semantic-web.at/user/Bookclub>;
dcterms:modified "2022-01-30T04:19:52.154Z"^^xsd:dateTime;
skos:scopeNote "Added by gclatworthy"@en .
<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/57> a skos:Concept;
dcterms:creator <http://resource.semantic-web.at/user/Bookclub>;
dcterms:created "2022-01-30T04:19:11.430Z"^^xsd:dateTime;
skos:prefLabel "OWL Lite"@en;
dcterms:contributor <http://resource.semantic-web.at/user/Bookclub>;
dcterms:modified "2022-01-30T04:20:04.875Z"^^xsd:dateTime;
skos:scopeNote "Added by gclatworthy"@en .
<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/108> a skos:Concept;
dcterms:creator <http://resource.semantic-web.at/user/Bookclub>;
dcterms:created "2022-02-08T03:51:20.747Z"^^xsd:dateTime;
skos:prefLabel "OWL restrictions"@en;
skos:narrower <https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/110>,<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/138>;
dcterms:contributor <http://resource.semantic-web.at/user/Bookclub>;
dcterms:modified "2022-02-08T17:19:17.561Z"^^xsd:dateTime;
skos:scopeNote "From KGC ontology group"@en .
<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/110> a skos:Concept;
dcterms:creator <http://resource.semantic-web.at/user/Bookclub>;
dcterms:created "2022-02-08T03:51:50.088Z"^^xsd:dateTime;
skos:prefLabel "Property restriction"@en;
dcterms:contributor <http://resource.semantic-web.at/user/Bookclub>;
dcterms:modified "2022-02-11T21:29:07.071Z"^^xsd:dateTime .
<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/138> a skos:Concept;
dcterms:creator <http://resource.semantic-web.at/user/Bookclub>;
dcterms:created "2022-02-08T17:18:55.092Z"^^xsd:dateTime;
skos:prefLabel "Class restriction"@en;
dcterms:contributor <http://resource.semantic-web.at/user/Bookclub>;
dcterms:modified "2022-02-08T17:19:04.265Z"^^xsd:dateTime;
skos:scopeNote "From ontology group"@en .
<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/56> a skos:Concept;
dcterms:creator <http://resource.semantic-web.at/user/Bookclub>;
dcterms:created "2022-01-30T04:17:47.171Z"^^xsd:dateTime;
skos:prefLabel "OWL 2"@en;
dcterms:contributor <http://resource.semantic-web.at/user/Bookclub>;
dcterms:modified "2022-01-30T04:20:12.192Z"^^xsd:dateTime;
skos:scopeNote "Added by gclatworthy"@en;
skos:related <https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/55> .
<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/73> a skos:Concept;
dcterms:creator <http://resource.semantic-web.at/user/Bookclub>;
dcterms:created "2022-02-08T03:43:48.292Z"^^xsd:dateTime;
skos:prefLabel "Disjoint"@en;
dcterms:contributor <http://resource.semantic-web.at/user/Bookclub>;
dcterms:modified "2022-02-11T21:17:38.396Z"^^xsd:dateTime;
skos:scopeNote "From KGC ontology group"@en .
<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/35> a skos:Concept;
dcterms:creator <http://resource.semantic-web.at/user/Bookclub>;
dcterms:created "2022-01-29T16:37:00.377Z"^^xsd:dateTime;
skos:prefLabel "SWRL"@en .
<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/79> a skos:Concept;
dcterms:creator <http://resource.semantic-web.at/user/Bookclub>;
dcterms:created "2022-02-08T03:44:39.690Z"^^xsd:dateTime;
skos:prefLabel "FIBO"@en;
dcterms:contributor <http://resource.semantic-web.at/user/Bookclub>;
dcterms:modified "2022-02-09T19:10:13.121Z"^^xsd:dateTime;
skos:scopeNote "From ontology group"@en .
<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/75> a skos:Concept;
dcterms:creator <http://resource.semantic-web.at/user/Bookclub>;
dcterms:created "2022-02-08T03:44:01.772Z"^^xsd:dateTime;
skos:prefLabel "Dublin Core"@en;
dcterms:contributor <http://resource.semantic-web.at/user/Bookclub>;
dcterms:modified "2022-02-11T21:22:19.917Z"^^xsd:dateTime;
skos:scopeNote "From KGC ontology group"@en .
<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/107> a skos:Concept;
dcterms:creator <http://resource.semantic-web.at/user/Bookclub>;
dcterms:created "2022-02-08T03:50:00.538Z"^^xsd:dateTime;
skos:prefLabel "RDFS Plus"@en;
dcterms:contributor <http://resource.semantic-web.at/user/Bookclub>;
dcterms:modified "2022-02-08T17:13:42.620Z"^^xsd:dateTime;
skos:scopeNote "From KGC ontology group"@en .
<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/0> skos:hasTopConcept <https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/8> .
<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/8> a skos:Concept;
dcterms:creator <http://resource.semantic-web.at/user/Bookclub>;
dcterms:created "2022-01-29T16:26:39.601Z"^^xsd:dateTime;
skos:prefLabel "Surveys"@en;
skos:topConceptOf <https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/0>;
skos:narrower <https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/25>,<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/38>,<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/39>,<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/40>;
dcterms:contributor <http://resource.semantic-web.at/user/Bookclub>;
dcterms:modified "2022-01-29T16:38:46.294Z"^^xsd:dateTime .
<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/39> a skos:Concept;
dcterms:creator <http://resource.semantic-web.at/user/Bookclub>;
dcterms:created "2022-01-29T16:39:13.111Z"^^xsd:dateTime;
skos:prefLabel "Modeling tools"@en;
skos:narrower <https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/41>,<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/42>,<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/43>;
dcterms:contributor <http://resource.semantic-web.at/user/Bookclub>;
dcterms:modified "2022-02-08T03:54:35.840Z"^^xsd:dateTime .
<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/43> a skos:Concept;
dcterms:creator <http://resource.semantic-web.at/user/Bookclub>;
dcterms:created "2022-01-29T16:44:00.334Z"^^xsd:dateTime;
skos:prefLabel "PoolParty"@en;
dcterms:contributor <http://resource.semantic-web.at/user/Bookclub>;
dcterms:modified "2022-01-30T04:05:42.467Z"^^xsd:dateTime;
skos:scopeNote "Added by gclatworthy"@en .
<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/42> a skos:Concept;
dcterms:creator <http://resource.semantic-web.at/user/Bookclub>;
dcterms:created "2022-01-29T16:43:51.270Z"^^xsd:dateTime;
skos:prefLabel "TopBraid Composer"@en;
dcterms:contributor <http://resource.semantic-web.at/user/Bookclub>;
dcterms:modified "2022-01-30T04:05:58.411Z"^^xsd:dateTime;
skos:scopeNote "Added by gclatworthy"@en .
<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/41> a skos:Concept;
dcterms:creator <http://resource.semantic-web.at/user/Bookclub>;
dcterms:created "2022-01-29T16:40:06.535Z"^^xsd:dateTime;
skos:prefLabel "Protege"@en;
dcterms:contributor <http://resource.semantic-web.at/user/Bookclub>;
dcterms:modified "2022-02-11T21:37:35.577Z"^^xsd:dateTime .
<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/38> a skos:Concept;
dcterms:creator <http://resource.semantic-web.at/user/Bookclub>;
dcterms:created "2022-01-29T16:39:03.702Z"^^xsd:dateTime;
skos:prefLabel "Visualization tools"@en;
dcterms:contributor <http://resource.semantic-web.at/user/Bookclub>;
dcterms:modified "2022-01-29T16:41:22.170Z"^^xsd:dateTime .
<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/40> a skos:Concept;
dcterms:creator <http://resource.semantic-web.at/user/Bookclub>;
dcterms:created "2022-01-29T16:39:20.763Z"^^xsd:dateTime;
skos:prefLabel "Triplestore examples"@en;
skos:narrower <https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/47>,<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/48>,<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/49>,<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/50>,<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/51>,<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/52>;
dcterms:contributor <http://resource.semantic-web.at/user/Bookclub>;
dcterms:modified "2022-02-11T21:40:26.686Z"^^xsd:dateTime .
<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/48> a skos:Concept;
dcterms:creator <http://resource.semantic-web.at/user/Bookclub>;
dcterms:created "2022-01-29T16:48:24.416Z"^^xsd:dateTime;
skos:prefLabel "AllegoGraph"@en;
dcterms:contributor <http://resource.semantic-web.at/user/Bookclub>;
dcterms:modified "2022-01-30T04:06:23.626Z"^^xsd:dateTime;
skos:scopeNote "Added by gclatworthy"@en .
<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/47> a skos:Concept;
dcterms:creator <http://resource.semantic-web.at/user/Bookclub>;
dcterms:created "2022-01-29T16:48:15.367Z"^^xsd:dateTime;
skos:prefLabel "GraphDB"@en;
dcterms:contributor <http://resource.semantic-web.at/user/Bookclub>;
dcterms:modified "2022-01-30T04:06:53.979Z"^^xsd:dateTime;
skos:scopeNote "Added by gclatworthy"@en .
<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/49> a skos:Concept;
dcterms:creator <http://resource.semantic-web.at/user/Bookclub>;
dcterms:created "2022-01-29T16:48:39.428Z"^^xsd:dateTime;
skos:prefLabel "Apache Jena"@en;
dcterms:contributor <http://resource.semantic-web.at/user/Bookclub>;
dcterms:modified "2022-01-30T04:06:43.450Z"^^xsd:dateTime;
skos:scopeNote "Added by gclatworthy"@en .
<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/51> a skos:Concept;
dcterms:creator <http://resource.semantic-web.at/user/Bookclub>;
dcterms:created "2022-01-29T16:49:02.098Z"^^xsd:dateTime;
skos:prefLabel "OpenLink Virtuoso"@en;
dcterms:contributor <http://resource.semantic-web.at/user/Bookclub>;
dcterms:modified "2022-01-30T04:07:04.371Z"^^xsd:dateTime;
skos:scopeNote "Added by gclatworthy"@en .
<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/50> a skos:Concept;
dcterms:creator <http://resource.semantic-web.at/user/Bookclub>;
dcterms:created "2022-01-29T16:48:46.922Z"^^xsd:dateTime;
skos:prefLabel "AnzoGraph"@en;
dcterms:contributor <http://resource.semantic-web.at/user/Bookclub>;
dcterms:modified "2022-01-30T04:06:32.931Z"^^xsd:dateTime;
skos:scopeNote "Added by gclatworthy"@en .
<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/52> a skos:Concept;
dcterms:creator <http://resource.semantic-web.at/user/Bookclub>;
dcterms:created "2022-01-29T16:49:22.233Z"^^xsd:dateTime;
skos:prefLabel "Stardog"@en;
dcterms:contributor <http://resource.semantic-web.at/user/Bookclub>;
dcterms:modified "2022-01-30T04:07:13.721Z"^^xsd:dateTime;
skos:scopeNote "Added by gclatworthy"@en .
<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/0> skos:hasTopConcept <https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/9> .
<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/9> a skos:Concept;
dcterms:creator <http://resource.semantic-web.at/user/Bookclub>;
dcterms:created "2022-01-29T16:26:50.209Z"^^xsd:dateTime;
skos:prefLabel "Technologies"@en;
skos:topConceptOf <https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/0>;
skos:narrower <https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/23>,<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/38>,<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/39>,<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/131>;
dcterms:contributor <http://resource.semantic-web.at/user/Bookclub>;
dcterms:modified "2022-02-11T21:40:26.686Z"^^xsd:dateTime .
<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/131> a skos:Concept;
dcterms:creator <http://resource.semantic-web.at/user/Bookclub>;
dcterms:created "2022-02-08T04:04:52.977Z"^^xsd:dateTime;
skos:prefLabel "Triplestore"@en;
skos:narrower <https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/40>;
dcterms:contributor <http://resource.semantic-web.at/user/Bookclub>;
dcterms:modified "2022-02-11T21:40:06.152Z"^^xsd:dateTime;
skos:scopeNote "From KGC ontology group"@en .
<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/0> skos:hasTopConcept <https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/10> .
<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/10> a skos:Concept;
dcterms:creator <http://resource.semantic-web.at/user/Bookclub>;
dcterms:created "2022-01-29T16:26:58.007Z"^^xsd:dateTime;
skos:prefLabel "Visualization"@en;
skos:topConceptOf <https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/0>;
skos:narrower <https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/38>;
dcterms:contributor <http://resource.semantic-web.at/user/Bookclub>;
dcterms:modified "2022-01-29T16:41:22.170Z"^^xsd:dateTime .
<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/0> skos:hasTopConcept <https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/64> .
<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/64> a skos:Concept;
dcterms:creator <http://resource.semantic-web.at/user/Bookclub>;
dcterms:created "2022-02-08T03:41:32.545Z"^^xsd:dateTime;
skos:prefLabel "From ontology group"@en;
skos:topConceptOf <https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/0>;
skos:narrower <https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/65>,<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/67>,<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/68>,<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/72>,<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/76>,<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/77>,<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/83>,<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/87>,<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/91>,<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/93>,<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/94>,<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/97>,<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/121>,<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/124>,<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/125>,<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/127>,<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/129>,<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/130>,<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/132>;
dcterms:contributor <http://resource.semantic-web.at/user/Bookclub>;
dcterms:modified "2022-02-11T21:44:37.316Z"^^xsd:dateTime .
<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/91> a skos:Concept;
dcterms:creator <http://resource.semantic-web.at/user/Bookclub>;
dcterms:created "2022-02-08T03:46:19.134Z"^^xsd:dateTime;
skos:prefLabel "Cardinality"@en .
<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/93> a skos:Concept;
dcterms:creator <http://resource.semantic-web.at/user/Bookclub>;
dcterms:created "2022-02-08T03:46:47.219Z"^^xsd:dateTime;
skos:prefLabel "N-ary relations"@en .
<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/124> a skos:Concept;
dcterms:creator <http://resource.semantic-web.at/user/Bookclub>;
dcterms:created "2022-02-08T04:03:17.456Z"^^xsd:dateTime;
skos:prefLabel "someValuesFrom"@en .
<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/125> a skos:Concept;
dcterms:creator <http://resource.semantic-web.at/user/Bookclub>;
dcterms:created "2022-02-08T04:03:27.412Z"^^xsd:dateTime;
skos:prefLabel "Statement"@en .
<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/130> a skos:Concept;
dcterms:creator <http://resource.semantic-web.at/user/Bookclub>;
dcterms:created "2022-02-08T04:04:45.530Z"^^xsd:dateTime;
skos:prefLabel "Transitivity"@en .
<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/121> a skos:Concept;
dcterms:creator <http://resource.semantic-web.at/user/Bookclub>;
dcterms:created "2022-02-08T04:00:39.144Z"^^xsd:dateTime;
skos:prefLabel "Schema"@en .
<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/132> a skos:Concept;
dcterms:creator <http://resource.semantic-web.at/user/Bookclub>;
dcterms:created "2022-02-08T04:05:11.838Z"^^xsd:dateTime;
skos:prefLabel "Union"@en .
<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/77> a skos:Concept;
dcterms:creator <http://resource.semantic-web.at/user/Bookclub>;
dcterms:created "2022-02-08T03:44:14.872Z"^^xsd:dateTime;
skos:prefLabel "Expressions"@en;
skos:narrower <https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/112>,<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/113> .
<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/112> a skos:Concept;
dcterms:creator <http://resource.semantic-web.at/user/Bookclub>;
dcterms:created "2022-02-08T03:54:00.646Z"^^xsd:dateTime;
skos:prefLabel "Arithmetic expressions"@en .
<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/113> a skos:Concept;
dcterms:creator <http://resource.semantic-web.at/user/Bookclub>;
dcterms:created "2022-02-08T03:54:10.471Z"^^xsd:dateTime;
skos:prefLabel "Boolean expressions"@en .
<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/65> a skos:Concept;
dcterms:creator <http://resource.semantic-web.at/user/Bookclub>;
dcterms:created "2022-02-08T03:42:22.307Z"^^xsd:dateTime;
skos:prefLabel "Anonymous class"@en .
<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/76> a skos:Concept;
dcterms:creator <http://resource.semantic-web.at/user/Bookclub>;
dcterms:created "2022-02-08T03:44:07.693Z"^^xsd:dateTime;
skos:prefLabel "Equivalence"@en .
<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/87> a skos:Concept;
dcterms:creator <http://resource.semantic-web.at/user/Bookclub>;
dcterms:created "2022-02-08T03:45:46.773Z"^^xsd:dateTime;
skos:prefLabel "Intersection"@en .
<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/68> a skos:Concept;
dcterms:creator <http://resource.semantic-web.at/user/Bookclub>;
dcterms:created "2022-02-08T03:43:06.872Z"^^xsd:dateTime;
skos:prefLabel "Blank nodes"@en .
<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/67> a skos:Concept;
dcterms:creator <http://resource.semantic-web.at/user/Bookclub>;
dcterms:created "2022-02-08T03:43:00.638Z"^^xsd:dateTime;
skos:prefLabel "Axiom"@en .
<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/72> a skos:Concept;
dcterms:creator <http://resource.semantic-web.at/user/Bookclub>;
dcterms:created "2022-02-08T03:43:42.023Z"^^xsd:dateTime;
skos:prefLabel "Datatype"@en .
<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/83> a skos:Concept;
dcterms:creator <http://resource.semantic-web.at/user/Bookclub>;
dcterms:created "2022-02-08T03:45:15.341Z"^^xsd:dateTime;
skos:prefLabel "hasValue"@en .
<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/94> a skos:Concept;
dcterms:creator <http://resource.semantic-web.at/user/Bookclub>;
dcterms:created "2022-02-08T03:46:56.361Z"^^xsd:dateTime;
skos:prefLabel "Namespaces"@en .
<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/127> a skos:Concept;
dcterms:creator <http://resource.semantic-web.at/user/Bookclub>;
dcterms:created "2022-02-08T04:03:58.869Z"^^xsd:dateTime;
skos:prefLabel "Subproperty"@en;
skos:narrower <https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/54>;
dcterms:contributor <http://resource.semantic-web.at/user/Bookclub>;
dcterms:modified "2022-02-08T16:43:27.821Z"^^xsd:dateTime .
<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/97> a skos:Concept;
dcterms:creator <http://resource.semantic-web.at/user/Bookclub>;
dcterms:created "2022-02-08T03:47:36.891Z"^^xsd:dateTime;
skos:prefLabel "Open Graph Protocol"@en .
<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/129> a skos:Concept;
dcterms:creator <http://resource.semantic-web.at/user/Bookclub>;
dcterms:created "2022-02-08T04:04:37.813Z"^^xsd:dateTime;
skos:prefLabel "Transitive property"@en .
<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/0> skos:hasTopConcept <https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/137> .
<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/137> a skos:Concept;
dcterms:creator <http://resource.semantic-web.at/user/Bookclub>;
dcterms:created "2022-02-08T17:16:51.854Z"^^xsd:dateTime;
skos:prefLabel "Basic concepts"@en;
skos:topConceptOf <https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/0>;
skos:narrower <https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/18>,<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/69>,<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/86>,<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/88>,<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/89>,<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/92>,<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/96>,<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/98>,<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/104>,<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/128>,<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/144>;
dcterms:contributor <http://resource.semantic-web.at/user/Bookclub>;
dcterms:modified "2022-02-11T21:42:56.604Z"^^xsd:dateTime;
skos:scopeNote "Added by Glenn Clatworthy"@en .
<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/144> a skos:Concept;
dcterms:creator <http://resource.semantic-web.at/user/Bookclub>;
dcterms:created "2022-02-11T21:11:53.378Z"^^xsd:dateTime;
skos:prefLabel "World Wide Web"@en;
skos:narrower <https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/84>,<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/85>,<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/122>;
dcterms:contributor <http://resource.semantic-web.at/user/Bookclub>;
dcterms:modified "2022-02-11T21:35:59.043Z"^^xsd:dateTime;
skos:scopeNote "Added by Glenn Clatworthy"@en;
skos:definition "The World Wide Web (WWW), commonly known as the Web, is an information system where documents and other web resources are identified by Uniform Resource Locators (URLs, such as https://example.com/), which may be interlinked by hyperlinks, and are accessible over the Internet.[1][2] The resources of the Web are transferred via the Hypertext Transfer Protocol (HTTP), may be accessed by users by a software application called a web browser, and are published by a software application called a web server. The World Wide Web is built on top of the Internet, which pre-dated the Web by over two decades.--Wikipedia"@en .
<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/122> a skos:Concept;
dcterms:creator <http://resource.semantic-web.at/user/Bookclub>;
dcterms:created "2022-02-08T04:00:55.747Z"^^xsd:dateTime;
skos:prefLabel "Semantic web"@en;
dcterms:contributor <http://resource.semantic-web.at/user/Bookclub>;
dcterms:modified "2022-02-11T21:36:07.735Z"^^xsd:dateTime;
skos:scopeNote "From KGC ontology group"@en .
<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/84> a skos:Concept;
dcterms:creator <http://resource.semantic-web.at/user/Bookclub>;
dcterms:created "2022-02-08T03:45:22.663Z"^^xsd:dateTime;
skos:prefLabel "HTTP"@en;
skos:narrower <https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/82>;
dcterms:contributor <http://resource.semantic-web.at/user/Bookclub>;
dcterms:modified "2022-02-11T21:16:37.319Z"^^xsd:dateTime;
skos:scopeNote "From KGC ontology group"@en;
skos:definition "The Hypertext Transfer Protocol (HTTP) is an application layer protocol in the Internet protocol suite model for distributed, collaborative, hypermedia information systems.[2] HTTP is the foundation of data communication for the World Wide Web, where hypertext documents include hyperlinks to other resources that the user can easily access, for example by a mouse click or by tapping the screen in a web browser.--From Wikipedia"@en .
<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/82> a skos:Concept;
dcterms:creator <http://resource.semantic-web.at/user/Bookclub>;
dcterms:created "2022-02-08T03:45:08.543Z"^^xsd:dateTime;
skos:prefLabel "Hash-slash"@en;
dcterms:contributor <http://resource.semantic-web.at/user/Bookclub>;
dcterms:modified "2022-02-11T21:16:50.269Z"^^xsd:dateTime;
skos:scopeNote "From KGC ontology group"@en .
<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/85> a skos:Concept;
dcterms:creator <http://resource.semantic-web.at/user/Bookclub>;
dcterms:created "2022-02-08T03:45:31.947Z"^^xsd:dateTime;
skos:prefLabel "Identifier"@en;
skos:narrower <https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/142>,<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/143>;
dcterms:contributor <http://resource.semantic-web.at/user/Bookclub>;
dcterms:modified "2022-02-11T21:14:01.101Z"^^xsd:dateTime;
skos:scopeNote "From KGC ontology group"@en .
<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/142> a skos:Concept;
dcterms:creator <http://resource.semantic-web.at/user/Bookclub>;
dcterms:created "2022-02-11T21:08:31.637Z"^^xsd:dateTime;
skos:prefLabel "URL"@en;
dcterms:contributor <http://resource.semantic-web.at/user/Bookclub>;
dcterms:modified "2022-02-11T21:11:10.628Z"^^xsd:dateTime;
skos:scopeNote "Added by Glenn Clatworthy"@en;
skos:altLabel "Uniform Resources Locator"@en .
<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/143> a skos:Concept;
dcterms:creator <http://resource.semantic-web.at/user/Bookclub>;
dcterms:created "2022-02-11T21:08:38.005Z"^^xsd:dateTime;
skos:prefLabel "URI"@en;
dcterms:contributor <http://resource.semantic-web.at/user/Bookclub>;
dcterms:modified "2022-02-11T21:11:22.401Z"^^xsd:dateTime;
skos:scopeNote "Added by Glenn Clatworthy"@en;
skos:altLabel "Uniform Resource Indentifier"@en .
<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/92> a skos:Concept;
dcterms:creator <http://resource.semantic-web.at/user/Bookclub>;
dcterms:created "2022-02-08T03:46:38.283Z"^^xsd:dateTime;
skos:prefLabel "Modeling"@en;
skos:narrower <https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/39>,<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/140>;
dcterms:contributor <http://resource.semantic-web.at/user/Bookclub>;
dcterms:modified "2022-02-11T21:41:29.225Z"^^xsd:dateTime;
skos:scopeNote "From KGC ontology group"@en .
<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/140> a skos:Concept;
dcterms:creator <http://resource.semantic-web.at/user/Bookclub>;
dcterms:created "2022-02-11T20:00:14.584Z"^^xsd:dateTime;
skos:prefLabel "Modeling concepts"@en;
skos:narrower <https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/78>,<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/139>,<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/141>;
dcterms:contributor <http://resource.semantic-web.at/user/Bookclub>;
dcterms:modified "2022-02-11T20:01:25.221Z"^^xsd:dateTime;
skos:scopeNote "Added by Glenn Clatworthy"@en .
<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/141> a skos:Concept;
dcterms:creator <http://resource.semantic-web.at/user/Bookclub>;
dcterms:created "2022-02-11T20:01:50.300Z"^^xsd:dateTime;
skos:prefLabel "Commonality and variability"@en;
dcterms:contributor <http://resource.semantic-web.at/user/Bookclub>;
dcterms:modified "2022-02-11T20:03:30.669Z"^^xsd:dateTime;
skos:scopeNote "Added by Glenn Clatworthy"@en;
skos:definition "When describing a set of things, some of them will have some things in common (commonality), and some will have important differences (variability). Managing commonality and variability is a fundamental aspect of modeling in general, and of Semantic Web models in particular. --Semantic Web for the Working Ontologist, 3rd edition."@en .
<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/78> a skos:Concept;
dcterms:creator <http://resource.semantic-web.at/user/Bookclub>;
dcterms:created "2022-02-08T03:44:27.672Z"^^xsd:dateTime;
skos:prefLabel "Expressivity"@en;
dcterms:contributor <http://resource.semantic-web.at/user/Bookclub>;
dcterms:modified "2022-02-11T20:01:05.463Z"^^xsd:dateTime;
skos:scopeNote "From KGC ontology group"@en;
skos:definition "The ability of a modeling language to describe certain aspects of the world. More expressive modeling language can express a wider variety of statements about the model. Modeling languages of the Semantic Web--RDF, RDFS, and OWL--differ in their levels of expressivity. -- Semantic Web for the Working Ontologist, 3rd edition"@en .
<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/139> a skos:Concept;
dcterms:creator <http://resource.semantic-web.at/user/Bookclub>;
dcterms:created "2022-02-11T19:57:54.595Z"^^xsd:dateTime;
skos:prefLabel "Formality/informality"@en;
dcterms:contributor <http://resource.semantic-web.at/user/Bookclub>;
dcterms:modified "2022-02-11T20:02:10.386Z"^^xsd:dateTime;
skos:scopeNote "Added by Glenn Clatworthy"@en;
skos:definition "The degree to which the meaning of a modeling language is given independent of the particular speaker or audience.--Semantic Web for the Working Ontologist, 3rd edition"@en .
<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/69> a skos:Concept;
dcterms:creator <http://resource.semantic-web.at/user/Bookclub>;
dcterms:created "2022-02-08T03:43:14.075Z"^^xsd:dateTime;
skos:prefLabel "Class"@en;
skos:narrower <https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/134>,<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/136>;
dcterms:contributor <http://resource.semantic-web.at/user/Bookclub>;
dcterms:modified "2022-02-08T17:20:07.924Z"^^xsd:dateTime;
skos:scopeNote "From ontology group"@en .
<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/88> a skos:Concept;
dcterms:creator <http://resource.semantic-web.at/user/Bookclub>;
dcterms:created "2022-02-08T03:45:56.609Z"^^xsd:dateTime;
skos:prefLabel "Knowledge graph"@en;
dcterms:contributor <http://resource.semantic-web.at/user/Bookclub>;
dcterms:modified "2022-02-11T21:26:03.383Z"^^xsd:dateTime;
skos:scopeNote "From KGC ontology group"@en .
<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/98> a skos:Concept;
dcterms:creator <http://resource.semantic-web.at/user/Bookclub>;
dcterms:created "2022-02-08T03:47:51.124Z"^^xsd:dateTime;
skos:prefLabel "Property"@en;
skos:narrower <https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/127>;
dcterms:contributor <http://resource.semantic-web.at/user/Bookclub>;
dcterms:modified "2022-02-11T21:29:07.071Z"^^xsd:dateTime;
skos:scopeNote "From KGC ontology group"@en .
<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/89> a skos:Concept;
dcterms:creator <http://resource.semantic-web.at/user/Bookclub>;
dcterms:created "2022-02-08T03:46:03.037Z"^^xsd:dateTime;
skos:prefLabel "Linked data"@en;
dcterms:contributor <http://resource.semantic-web.at/user/Bookclub>;
dcterms:modified "2022-02-11T21:26:26.784Z"^^xsd:dateTime;
skos:scopeNote "From KGC ontology group"@en .
<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/104> a skos:Concept;
dcterms:creator <http://resource.semantic-web.at/user/Bookclub>;
dcterms:created "2022-02-08T03:49:23.855Z"^^xsd:dateTime;
skos:prefLabel "Query"@en;
skos:narrower <https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/5>;
dcterms:contributor <http://resource.semantic-web.at/user/Bookclub>;
dcterms:modified "2022-02-11T21:32:41.709Z"^^xsd:dateTime;
skos:scopeNote "From KGC ontology group"@en .
<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/86> a skos:Concept;
dcterms:creator <http://resource.semantic-web.at/user/Bookclub>;
dcterms:created "2022-02-08T03:45:39.504Z"^^xsd:dateTime;
skos:prefLabel "Inference"@en;
dcterms:contributor <http://resource.semantic-web.at/user/Bookclub>;
dcterms:modified "2022-02-11T21:31:45.912Z"^^xsd:dateTime;
skos:scopeNote "From KGC ontology group"@en .
<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/128> a skos:Concept;
dcterms:creator <http://resource.semantic-web.at/user/Bookclub>;
dcterms:created "2022-02-08T04:04:12.494Z"^^xsd:dateTime;
skos:prefLabel "Taxonomy"@en;
skos:narrower <https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/123>;
dcterms:contributor <http://resource.semantic-web.at/user/Bookclub>;
dcterms:modified "2022-02-11T21:43:12.666Z"^^xsd:dateTime;
skos:scopeNote "From KGC ontology group"@en .
<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/96> a skos:Concept;
dcterms:creator <http://resource.semantic-web.at/user/Bookclub>;
dcterms:created "2022-02-08T03:47:22.742Z"^^xsd:dateTime;
skos:prefLabel "Ontology"@en;
dcterms:contributor <http://resource.semantic-web.at/user/Bookclub>;
dcterms:modified "2022-02-11T21:31:13.030Z"^^xsd:dateTime;
skos:scopeNote "From KGC ontology group"@en .
<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/42> skos:broader <https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/39> .
<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/72> skos:broader <https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/64> .
<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/25> skos:broader <https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/4> .
<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/30> skos:broader <https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/7> .
<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/108> skos:broader <https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/36> .
<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/53> skos:broader <https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/20> .
<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/38> skos:broader <https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/8> .
<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/18> skos:broader <https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/7> .
<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/33> skos:broader <https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/6> .
<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/126> skos:broader <https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/136> .
<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/54> skos:broader <https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/127> .
<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/12> skos:broader <https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/1> .
<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/20> skos:broader <https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/3> .
<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/140> skos:broader <https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/92> .
<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/78> skos:broader <https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/140> .
<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/89> skos:broader <https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/137> .
<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/62> skos:broader <https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/60> .
<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/92> skos:broader <https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/137> .
<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/23> skos:broader <https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/9> .
<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/69> skos:broader <https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/137> .
<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/90> skos:broader <https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/36> .
<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/141> skos:broader <https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/140> .
<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/77> skos:broader <https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/64> .
<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/125> skos:broader <https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/64> .
<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/19> skos:broader <https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/3> .
<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/38> skos:broader <https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/9> .
<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/52> skos:broader <https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/40> .
<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/133> skos:broader <https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/116> .
<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/99> skos:broader <https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/116> .
<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/35> skos:broader <https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/7> .
<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/132> skos:broader <https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/64> .
<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/17> skos:broader <https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/1> .
<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/59> skos:broader <https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/55> .
<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/85> skos:broader <https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/144> .
<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/80> skos:broader <https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/7> .
<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/22> skos:broader <https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/4> .
<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/86> skos:broader <https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/137> .
<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/128> skos:broader <https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/137> .
<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/138> skos:broader <https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/108> .
<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/142> skos:broader <https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/85> .
<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/68> skos:broader <https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/64> .
<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/93> skos:broader <https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/64> .
<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/105> skos:broader <https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/19> .
<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/30> skos:broader <https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/5> .
<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/51> skos:broader <https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/40> .
<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/39> skos:broader <https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/92> .
<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/58> skos:broader <https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/55> .
<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/129> skos:broader <https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/64> .
<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/87> skos:broader <https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/64> .
<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/38> skos:broader <https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/10> .
<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/14> skos:broader <https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/1> .
<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/113> skos:broader <https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/77> .
<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/136> skos:broader <https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/69> .
<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/27> skos:broader <https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/4> .
<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/135> skos:broader <https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/36> .
<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/24> skos:broader <https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/4> .
<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/146> skos:broader <https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/30> .
<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/66> skos:broader <https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/116> .
<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/48> skos:broader <https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/40> .
<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/122> skos:broader <https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/144> .
<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/98> skos:broader <https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/137> .
<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/39> skos:broader <https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/8> .
<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/127> skos:broader <https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/64> .
<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/32> skos:broader <https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/6> .
<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/110> skos:broader <https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/108> .
<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/37> skos:broader <https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/7> .
<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/100> skos:broader <https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/116> .
<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/79> skos:broader <https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/7> .
<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/130> skos:broader <https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/64> .
<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/11> skos:broader <https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/1> .
<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/107> skos:broader <https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/7> .
<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/65> skos:broader <https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/64> .
<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/44> skos:broader <https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/20> .
<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/74> skos:broader <https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/19> .
<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/61> skos:broader <https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/60> .
<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/18> skos:broader <https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/137> .
<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/47> skos:broader <https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/40> .
<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/116> skos:broader <https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/135> .
<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/76> skos:broader <https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/64> .
<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/91> skos:broader <https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/64> .
<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/39> skos:broader <https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/9> .
<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/124> skos:broader <https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/64> .
<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/18> skos:broader <https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/3> .
<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/60> skos:broader <https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/18> .
<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/70> skos:broader <https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/30> .
<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/34> skos:broader <https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/7> .
<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/117> skos:broader <https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/116> .
<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/16> skos:broader <https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/1> .
<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/106> skos:broader <https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/54> .
<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/131> skos:broader <https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/9> .
<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/104> skos:broader <https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/137> .
<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/84> skos:broader <https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/144> .
<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/20> skos:broader <https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/7> .
<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/25> skos:broader <https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/8> .
<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/40> skos:broader <https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/8> .
<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/29> skos:broader <https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/4> .
<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/134> skos:broader <https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/69> .
<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/26> skos:broader <https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/4> .
<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/41> skos:broader <https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/39> .
<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/143> skos:broader <https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/85> .
<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/46> skos:broader <https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/20> .
<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/134> skos:broader <https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/18> .
<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/119> skos:broader <https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/111> .
<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/67> skos:broader <https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/64> .
<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/94> skos:broader <https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/64> .
<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/121> skos:broader <https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/64> .
<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/111> skos:broader <https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/135> .
<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/96> skos:broader <https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/137> .
<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/127> skos:broader <https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/98> .
<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/5> skos:broader <https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/104> .
<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/19> skos:broader <https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/7> .
<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/34> skos:broader <https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/6> .
<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/63> skos:broader <https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/60> .
<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/56> skos:broader <https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/36> .
<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/54> skos:broader <https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/18> .
<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/13> skos:broader <https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/1> .
<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/21> skos:broader <https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/3> .
<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/112> skos:broader <https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/77> .
<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/73> skos:broader <https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/36> .
<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/136> skos:broader <https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/36> .
<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/123> skos:broader <https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/128> .
<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/97> skos:broader <https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/64> .
<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/45> skos:broader <https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/20> .
<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/49> skos:broader <https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/40> .
<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/120> skos:broader <https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/111> .
<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/81> skos:broader <https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/18> .
<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/36> skos:broader <https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/7> .
<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/55> skos:broader <https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/36> .
<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/126> skos:broader <https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/134> .
<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/101> skos:broader <https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/116> .
<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/83> skos:broader <https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/64> .
<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/23> skos:broader <https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/4> .
<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/144> skos:broader <https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/137> .
<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/43> skos:broader <https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/39> .
<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/75> skos:broader <https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/7> .
<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/123> skos:broader <https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/7> .
<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/31> skos:broader <https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/5> .
<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/139> skos:broader <https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/140> .
<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/33> skos:broader <https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/7> .
<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/118> skos:broader <https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/116> .
<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/50> skos:broader <https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/40> .
<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/40> skos:broader <https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/131> .
<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/15> skos:broader <https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/1> .
<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/57> skos:broader <https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/55> .
<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/82> skos:broader <https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/84> .
<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/28> skos:broader <https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/4> .
<https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/88> skos:broader <https://hedden-information.poolparty.biz/KGC_Bookclub_Glenn/137> .
