The W3C Shapes Constraint Language, or [SHACL](https://www.w3.org/TR/shacl/), is an RDF-based language for validating RDF graphs. Called "shape graphs", the SHACL graph defines the structure of a incoming data graph (for the purposes of the PCC Data Exchange app, the data graph is based on the [BIBFRAME](http://bibframe.org/) and related ontologies) and any constraints related to the data contained in the graph.


## A BIBFRAME SHACL Title Graph

From Sinopia Development 

```
@prefix bf: <http://id.loc.gov/ontologies/bibframe/> .
@prefix rdfs: <http://www.w3.org/2000/01/rdf-schema#> . 
@prefix sh: <http://www.w3.org/ns/shacl#> . 
@prefix sinopia: <http://sinopia.io/vocabulary/> . 
@prefix xsd: <http://www.w3.org/2001/XMLSchema#> . 

<https://api.development.sinopia.io/resource/6ce22a43-fbf7-4f4f-af68-7dd45ca694ed> a sh:NodeShape ;
    sh:targetClass bf:Title ;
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
            sh:path bf:subtitle ] .
    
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

## Example Validation of BIBFRAME Title Resources (Graphs)

First, we will import the necessary RDF libraries and helper namespaces into the App's REPL
```python
import rdflib
import pyshacl
from data import BF, SHACL
```

Second we will use the BIBFRAME Title SHACL graph from Sinopia's Development Environment from above and load into the `title_shacl` shape graph
using the `init_shacl_graph` helper function:

```python
title_shacl = init_shacl_graph(["https://api.development.sinopia.io/resource/6ce22a43-fbf7-4f4f-af68-7dd45ca694ed"])
```

Third, we will create a very simple bf:Title Graph with one triple to validate

```python
title_graph = rdflib.Graph()
title_bnode = rdflib.BNode()
title_graph.add((title_bnode, rdflib.RDF.type, BF.Title))
len(title_graph)
```

### First Validation 
By specifying that the the title_bnode is an instance of `bf:Title`, we can now validate our title_graph with our title_shacl shape graph. Using the pyshacl validate function, we store the results of running the validation into three variables, `conforms`, `result_graph`, and `result_text` and finally check the value of the conforms boolean variable.

```python
conforms, result_graph, result_text = pyshacl.validate(title_graph, shacl_graph=title_shacl)
conforms
```
The title_graph failed to validate with the title_shacl shape graph. We can print the `results_text` variable to see the details:

```python
print(result_text)
```
```
Validation Report
Conforms: False
Results (1):
Constraint Violation in MinCountConstraintComponent (http://www.w3.org/ns/shacl#MinCountConstraintComponent):
	Severity: sh:Violation
	Source Shape: [ rdf:type sh:PropertyShape ; sh:datatype xsd:string ; sh:maxCount Literal("1", datatype=xsd:integer) ; sh:minCount Literal("1", datatype=xsd:integer) ; sh:path bf:mainTitle ]
	Focus Node: [ rdf:type <http://id.loc.gov/ontologies/bibframe/Title> ]
	Result Path: bf:mainTitle
	Message: Less than 1 values on [ rdf:type <http://id.loc.gov/ontologies/bibframe/Title> ]->bf:mainTitle
```
Our validation failed because we are missing a `bf:mainTitle` as specified as a property in the title_shacl sh:property list. 

### Second Validation
We will now add a `bf:mainTitle` to our title_graph and re-run the validation.

```python
title_graph.add((title_bnode, BF.mainTitle, rdflib.Literal("A Simple Title")))
conforms, result_graph, results_text = pyshacl.validate(title_graph, shacl_graph=title_shacl)
conforms
```
**SUCCESS!!** Our title_graph passes validation!

### Third Validation
Now, we will add a bf:subtitle and run the validation again

```python
title_graph.add((title_bnode, BF.subtitle, rdflib.URIRef("http://example.edu/2345676")))
conforms, result_graph, results_text = pyshacl.validate(title_graph, shacl_graph=title_shacl)
conforms
```
Uh oh, our graph failed to validate with the title_shacl when we added the bf:subtitle. Any guesses?

Let us look at the results graph by serializing it as turtle:
```python
print(result_graph.serialize(format='turtle'))
```

```
@prefix bf: <http://id.loc.gov/ontologies/bibframe/> .
@prefix sh: <http://www.w3.org/ns/shacl#> .
@prefix xsd: <http://www.w3.org/2001/XMLSchema#> .

[] a sh:ValidationReport ;
    sh:conforms false ;
    sh:result [ a sh:ValidationResult ;
            sh:focusNode [ a bf:Title ;
                    bf:mainTitle "A simple title" ;
                    bf:subtitle <http://example.edu/234545> ] ;
            sh:resultMessage "Value is not Literal with datatype xsd:string" ;
            sh:resultPath bf:subtitle ;
            sh:resultSeverity sh:Violation ;
            sh:sourceConstraintComponent sh:DatatypeConstraintComponent ;
            sh:sourceShape [ a sh:PropertyShape ;
                    sh:datatype xsd:string ;
                    sh:path bf:subtitle ] ;
            sh:value <http://example.edu/234545> ] .
```

Our title_graph failed validation because the bf:subtitle object was a URI instead of a Literal value.

### Fourth Validation
Let us fix our title_graph so it passes validation while still having a bf:subtitle:

```python
title_graph.remove((title_bnode, BF.subtitle, rdflib.URIRef("http://example.edu/2345676")))
title_graph.add((title_bnode, BF.subtitle, rdflib.Literal("an understatement")))
conforms, result_graph, results_text = pyshacl.validate(title_graph, shacl_graph=title_shacl)
conforms
```