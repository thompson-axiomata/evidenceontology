# Evidence and Conclusion Ontology (ECO) at a glance

![Evidence and Conclusion Ontology (ECO) overview: Top level; Reused ontologies; Evidence](overview.svg)

Drawn from ECO in this repository. Counts include imported terms where the release contains them.

## What is inside

| Layer | Parts |
| --- | --- |
| Top level | Continuants (14), Occurrents (2) |
| Reused ontologies | Gene Ontology (560), OBI investigations (449), Information artifacts (IAO) (20), PATO qualities (14) |
| Evidence | Experimental evidence (1,840), Computational evidence (51), Similarity evidence (123), Inferential evidence (90), Combinatorial evidence (51), Documented statement (38), High throughput evidence (18), Assertion method (3) |

## Relationships on the map

- Experimental evidence → `used in` → Assertion method
- Experimental evidence → `is specified output of` → OBI investigations
- Experimental evidence → `is about` → Gene Ontology
- Similarity evidence → `used in` → Assertion method
- Inferential evidence → `used in` → Assertion method
- Combinatorial evidence → `used in` → Assertion method
- OBI investigations → `has specified output` → Information artifacts (IAO)
- Combinatorial evidence → `has part` → Experimental evidence

## Try a query

This lists the largest class families. It works in any SPARQL 1.1 tool.

```sparql
# The classes with the most direct subclasses: a quick way to see how an ontology is organized.
PREFIX skos: <http://www.w3.org/2004/02/skos/core#>
PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>
SELECT ?children (SAMPLE(STR(?l)) AS ?label) ?class WHERE {
  { SELECT ?class (COUNT(DISTINCT ?child) AS ?children) WHERE {
      ?child rdfs:subClassOf ?class FILTER(isIRI(?class) && isIRI(?child))
    } GROUP BY ?class ORDER BY DESC(?children) LIMIT 12 }
  OPTIONAL { ?class rdfs:label|skos:prefLabel ?l FILTER(LANG(?l) = "" || LANGMATCHES(LANG(?l), "en")) }
} GROUP BY ?class ?children ORDER BY DESC(?children) ?class
```

## Browse the graph

[`webvowl/`](webvowl/) holds a static [WebVOWL](https://github.com/VisualDataWeb/WebVOWL) graph of the main terms. It needs no server code. From the repository root:

```bash
python -m http.server -d docs/overview/webvowl 8000
```

Then open <http://localhost:8000>. It also works as it is on GitHub Pages. WebVOWL keeps its MIT license.
