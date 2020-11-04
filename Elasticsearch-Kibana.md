### To troubleshoot elasticsearch, use DevTools in Kibana (or curl):

To check Health:

`GET /_cluster/health`

To check shards assignment:

`GET _cluster/allocation/explain?pretty`

`GET /_cat/shards?h=index,shard,prirep,state,unassigned.reason`

In case of Unassigned Shars / Allocation Failed:

`POST /_cluster/reroute?retry_failed=true`

To disable an re-enable shard allocation:

```json
PUT _cluster/settings
{
  "persistent": {
    "cluster.routing.allocation.enable": null
  }
}
```

```json
PUT _cluster/settings
{
  "persistent": {
    "cluster.routing.allocation.enable": "all"
  }
}
```

### Useful commands:

Create a copy of an existing index - adjust the number of slices/threads:

```json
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

In order to check ongoing reindex tasks:

`GET _tasks?detailed=true&actions=*reindex`

Cancel single task:

`POST _tasks/task_id/_cancel`

Cancel all reindex tasks:

`POST _tasks/_cancel?actions=*reindex`

Update aliases:

```json
POST /_aliases
{
    "actions" : [
        { "remove" : { "index" : "some_index", "alias" : "alternative_name" } },
        { "add" : { "index" : "some_index", "alias" : "alternative_name" } }
    ]
}
```

Delete documents where criteria:

```json
POST /some_index_name/_delete_by_query
{
  "query": {
    "match": {
	"advertiserCode": "advertiser"
    }
  }
}
```

```json
POST some_index_name/_delete_by_query
{
  "query":{
    "bool": {
      "filter": {
        "range": {
          "created_at": {
            "gte": "2020-10-02T00:00:00",
            "lte": "2020-10-03T00:00:00"                
          }
        }
      }
    }
  }
}
```

