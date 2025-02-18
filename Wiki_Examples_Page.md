# My First Example
* This is a query that shows the occupation of people who were born in 2000-01-01 at the midnight.
```sql
SELECT ?PersonALabel ?occupationLabel WHERE {
    ?PersonA wdt:P569 "2000-01-01T00:00:00Z"^^xsd:dateTime.
    ?PersonA wdt:P106 ?occupation.
     SERVICE wikibase:label {
       bd:serviceParam wikibase:language "en" .
     }
} LIMIT 10
```
