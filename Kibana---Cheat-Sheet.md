### In case of Health Status = Yellow, to troubleshoot, use DevTools in Kibana:

To check Health:

`GET /_cluster/health`

To check shards assignment:

`GET /_cat/shards?h=index,shard,prirep,state,unassigned.reason`

In case of Unassigned Shars / Allocation Failed:

`POST /_cluster/reroute?retry_failed=true`


### Useful commands:

Create a copy of an existing index - adjust the number of slices/threads:

```
POST _reindex?slices=10&refresh&pretty
{
  "source": {
    "index": "source_index_name",
    "size": 10000
  },
  "dest": {
    "index": "destination_index_name"
  }
}
```


Update aliases:

```
POST /_aliases
{
    "actions" : [
        { "remove" : { "index" : "some_index", "alias" : "alternative_name" } },
        { "add" : { "index" : "some_index", "alias" : "alternative_name" } }
    ]
}
```

