# Wikidata

Wikidata is a free, open, central storage repository for linked data. Linked data is structured in a way that it consists of triples in form of: subject, predicate, object

On Wikidata these are named as: item ,property, value
To identify an item, a prefix Q followed should followed by a number and this combination should be unique. For example, Q20000227 refers to name Ceyda.

To describe items, Wikidata has statements which consist of a certain property and a certain value. To identify a property, a prefix P should be followed by a number. For example, P106 means "occupation".


In order to make a search on Wikidata, you need to make a query from it's query page by using SPARQL: https://query.wikidata.org/


SPARQL is the standard query language and protocol for Linked Open Data on the web or for RDF triplestores. You can find SPARQL tutorial [here](https://m.wikidata.org/wiki/Wikidata:SPARQL_tutorial#Our_first_query) and examples [here](https://www.wikidata.org/wiki/Wikidata:SPARQL_query_service/queries/examples).

    #title: Number of humans in Wikidata
    SELECT (COUNT(*) AS ?count)
    WHERE {
      ?item wdt:P31 wd:Q5 .
    }


You can also use [Wikibase API endpoint](https://www.mediawiki.org/wiki/Wikibase/API) to make requests.
You can use `action`, `sites`, `titles`, `props`, `languages`, `format`, `parameters` to do a basic search like:

`https://www.wikidata.org/w/api.php?action=wbgetentities&sites=enwiki&titles=Ceyda&props=descriptions&languages=en&format=json`

All the query parameters and their meanings for this endpoint are explained [here](https://www.wikidata.org/w/api.php).

References:
- [Wikidata Introduction](https://m.wikidata.org/wiki/Wikidata:Introduction)
- [Wikibase API](https://www.mediawiki.org/wiki/Wikibase/API)
- [Wikidata Sparql Query Tutorial](https://www.youtube.com/watch?v=1jHoUkj_mKw)