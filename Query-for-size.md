# Introduction

For LLMs4EU WP2's dashboard the was question was raised how to get access to the details on size per dataset in a CLARIN repository.

# Solution via VLO API

Flattening of data in the VLO ingestion and mapping process restricts the usefulness of the information that can effectively be collected from the API. Example snippet:

```json
{
   "...",

   "size": [
       "22290", "3273369"
   ],
   "sizeUnit": [
       "entries", "multiWordUnits"
   ]

   "..."
}
```

The exact information, structuring and vocabularies used may differ strongly from centre to centre.

Full examples of what the API **could** provide without major adaptations to the software components themselves can be found at https://github.com/clarin-eric/llms4eu-doc/wiki/VLO-API-response-mockups-including-size-information

# Solution via DSpace API
Example query to select all items with the metadata field local.lds.export  and the value yes :

```
https://dspace.clarin-dev.eu/repository/server/api/discover/search/objects?dsoType=item&query=local.lds.export:yes
````

To get a json array with all search hits: jq '._embedded.searchResult._embedded.objects'
For each search hit you can find all metadata under: ._embedded.indexableObject.metadata

So a jq command to get the fields id, name and local.size.info from all search hits would then be: 

```
jq '._embedded.searchResult._embedded.objects[] | ._embedded.indexableObject | {"id": .id, "name": .name, "size": .metadata["local.size.info"]}'
```


Combined with the curl call you get:

```
curl https://dspace.clarin-dev.eu/repository/server/api/discover/search/objects\?dsoType\=item\&query\=local.lds.export:yes | jq '._embedded.searchResult._embedded.objects[] | ._embedded.indexableObject | {"id": .id, "name": .name, "size": .metadata["local.size.info"]}'
```

For now this is only working for our test repository (dspace.clarin-dev.eu) because we added this local.lds.export field to the dSpace metadata schema.

Example for the UFAL repo (not filtered on local.lds.export)

```
curl https://lindat.mff.cuni.cz/repository/server/api/discover/search/objects\?dsoType\=item | jq '._embedded.searchResult._embedded.objects[] | ._embedded.indexableObject | {"id": .id, "name": .name, "size": .metadata["local.size.info"]}'
```

## Relevant CLARIN-DSpace repositories (in the LLMS4EU context)

* [LINDAT-CLARIAH/CZ](https://lindat.mff.cuni.cz/repository/home)
  * API: https://lindat.mff.cuni.cz/repository/server/api
  * OAI-PMH: https://lindat.mff.cuni.cz/repository/server/oai/request?verb=ListIdentifiers&metadataPrefix=oai_dc
* [CLARIN-PL](https://clarin-pl.eu/dspace/home): 
  * API: https://clarin-pl.eu/dspace/server/api
  * OAI-PMH: https://clarin-pl.eu/dspace/server/oai/request?verb=ListIdentifiers&metadataPrefix=oai_dc
* [ILC4CLARIN](https://dspace-clarin-it.ilc.cnr.it/home)
  * API: https://dspace-clarin-it.ilc.cnr.it/server/api
  * OAI-PMH: https://dspace-clarin-it.ilc.cnr.it/server/oai/request?verb=ListIdentifiers&metadataPrefix=oai_dc
* [CLARIN-HR](https://repository.clarin.hr/home)
  * API: https://repository.clarin.hr/server/api
  * OAI-PMH: https://repository.clarin.hr/server/oai/request?verb=ListIdentifiers&metadataPrefix=oai_dc
* [CLARIN.SI](https://www.clarin.si/repository/xmlui/)
  * API (still on v5): https://www.clarin.si/repository/rest
  * OAI-PMH: https://www.clarin.si/repository/oai/request?verb=ListIdentifiers&metadataPrefix=oai_dc