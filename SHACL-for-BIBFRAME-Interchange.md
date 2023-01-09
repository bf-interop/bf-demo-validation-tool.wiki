The W3C Shapes Constraint Language, or [SHACL](https://www.w3.org/TR/shacl/), is an RDF-based language for validating RDF graphs. Called "shape graphs", the SHACL graph defines the structure of a incoming data graph (for the purposes of the PCC Data Exchange app, the data graph is based on the [BIBFRAME](http://bibframe.org/) and related ontologies) and any constraints related to the data contained in the graph.


## A BIBFRAME SHACL Title Graph

From Sinopia Development 

```@prefix bf: <http://id.loc.gov/ontologies/bibframe/> .
@prefix rdfs: <http://www.w3.org/2000/01/rdf-schema#> . 
@prefix sh: <http://www.w3.org/ns/shacl#> . 
@prefix sinopia: <http://sinopia.io/vocabulary/> . 
@prefix xsd: <http://www.w3.org/2001/XMLSchema#> . 

<https://api.development.sinopia.io/resource/6ce22a43-fbf7-4f4f-af68-7dd45ca694ed> a sh:NodeShape ;
    sh:targetClass bf:Title .
    rdfs:label "BIBFRAME SHACL TitleShape"@en ;
    sinopia:hasResourceTemplate "pcc:interchange:NodeShape" ;
    sh:nodeKind sh:BlankNodeOrIRI ;
    sh:property [ a sh:PropertyShape ;
            sh:datatype xsd:string ;
            sh:maxCount 1 ;
            sh:minCount 1 ;
            sh:path bf:mainTitle ],
        [ a sh:PropertyShape ;
            sh:datatype xsd:string ;
            sh:path bf:subtitle ] ;
    
```

1. Triple that defines the URI as a SHACL NodeShape 
```<https://api.development.sinopia.io/resource/6ce22a43-fbf7-4f4f-af68-7dd45ca694ed> a sh:NodeShape```

1. Triple that specifies that this shape graph targets or is applied to a bf:Title resource
```sh:targetClass bf:Title```

1. Triple that defines that a bf:Title can either be an IRI or a BlankNode ```sh:nodeKind sh:BlankNodeOrIRI ;``

1. Defines two properties (or predicates) of a bf:Title resource: *bf:mainTitle* and *bf:subtitle*
    1. The *bf:mainTitle* property has three constraints  
       1. Must be present (sh:minCount 1)
       1. Cannot be more than 1 (sh:maxCount 1)
       1. Object must be a literal
    1. The *bf:subtitle* has only one constraint, that the object must be a literal value.

## Example BIBFRAME Title Resources (Graphs)
