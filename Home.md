Welcome to the superset4sparql wiki!

# Gallery

## Submit a SPARQL query and show the results in SQL Lab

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

### With Superset




