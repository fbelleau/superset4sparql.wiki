Welcome to the superset4sparql wiki!

# Gallery of implemented functionalities

## Submit a SPARQL query

Submit a SPARQL query and show the results using SQL Lab

```
SELECT ?a ?al ?j ?jl
WHERE {
    ?a <http://www.w3.org/2000/01/rdf-schema#label> ?al .
    ?a <http://bio2rdf.org/bibtex#xJournal> ?j .
    ?j <http://www.w3.org/2000/01/rdf-schema#label> ?jl .
    
    FILTER REGEX(?al, '.*hexokinase.*') .
}
```

### With QLever

<img width="900" alt="image" src="https://user-images.githubusercontent.com/995409/229845855-300aaf36-070f-4988-8fda-108dfec9fab0.png">

### With Superset

<img width="1427" alt="image" src="https://user-images.githubusercontent.com/995409/229846273-7e1f4980-76cb-4e06-b297-97369bf5aa3a.png">

## List rdf:type

Get the list of tables, the list of rdf:type in the RDF graph

```
SELECT DISTINCT ?t 
WHERE { 
    ?s a ?t .
}
```

### With QLever

<img width="873" alt="image" src="https://user-images.githubusercontent.com/995409/229847247-50967a48-5ba8-4bdd-a358-924593163824.png">

### With Superset

<img width="523" alt="image" src="https://user-images.githubusercontent.com/995409/229847414-9d202f01-4ffd-4846-9dbc-9e355706c1fa.png">


## Preview a rdf:type

Preview the schema of a rdf:type graph

```
SELECT ?s ?p ?o
WHERE { 
    ?s a ?t .
    ?s ?p ?o .

    FILTER(?t = <http://bio2rdf.org/bibtex#Journal>) .
}
LIMIT 1001
```

### With QLever

<img width="865" alt="image" src="https://user-images.githubusercontent.com/995409/229873062-e171508d-d58e-4c4d-bac2-e76af6924d63.png">


### With Superset

<img width="1433" alt="image" src="https://user-images.githubusercontent.com/995409/229871995-223506db-48f9-422d-a1c9-bef309e8651f.png">


## List predicates

List predicates of a rdf:type graph

```
SELECT DISTINCT ?p
WHERE { 
    ?s a ?t .
    ?s ?p ?o .

    FILTER(?t = <http://bio2rdf.org/bibtex#Article>) .
}
LIMIT 1001
```

### With QLever

<img width="865" alt="image" src="https://user-images.githubusercontent.com/995409/229876903-92b857f6-1435-4a5a-b4bb-101f83a27244.png">

### With Superset

<img width="413" alt="image" src="https://user-images.githubusercontent.com/995409/229877222-7bb7e671-d6fc-487a-a6f0-d4f13d0378b5.png">

