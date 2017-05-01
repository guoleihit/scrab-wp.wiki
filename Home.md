GET /_cat/health?v
PUT /customer?pretty&pretty
GET /_cat/indices?v&pretty
PUT /customer/external/1?pretty&pretty
{
  "name": "John Doe"
}
GET /customer/external/1?pretty&pretty
PUT /nba/heat/1?pretty&pretty
{
  "name": "Lebron James",
  "number": 6
}
GET /nba/heat/1?&pretty
DELETE /nba
POST /customer/external?pretty&pretty
{
  "name": "Jane Doe"
}
GET /bank/_search?q=*&sort=account_number:asc&pretty
POST /customer/external/1/_update?pretty&pretty
{
  "script" : "ctx._source.age += 5"
}
POST /customer/external/_bulk?pretty&pretty
{"index":{"_id":"23"}}
{"name": "John Doe" }
{"index":{"_id":"5"}}
{"name": "Jane Doe" }
GET /bank/_search?pretty
{
  "query": { "match_all": {} },
  "sort": { "balance": { "order": "desc" } }
}
GET /bank/_search?pretty
{
  "query": { "match": { "account_number": 20 } }
}
GET /bank/_search?pretty
{
  "query": {
    "bool": {
      "must": [
        { "match": { "address": "mill" } },
        { "match": { "address": "lane" } }
      ]
    }
  }
}

GET /bank/_search?pretty
{
  "query": { "match": { "address": "mill lane" } }
}

GET /bank/_search?pretty
{
  "query": {
    "bool": {
      "should": [
        { "match": { "address": "mill" } },
        { "match": { "address": "lane" } }
      ]
    }
  }
}

GET /bank/_search?pretty
{
  "query": {
    "bool": {
      "must": [
        { "match": { "age": "40" } }
      ],
      "must_not": [
        { "match": { "state": "ID" } }
      ]
    }
  }
}
GET /bank/_search?pretty
{
  "query": {
    "bool": {
      "must": { "match_all": {} },
      "filter": {
        "range": {
          "balance": {
            "gte": 20000,
            "lte": 30000
          }
        }
      }
    }
  }
}

GET /bank/_search?pretty
{
  "size": 0,
  "aggs": {
    "group_by_state": {
      "terms": {
        "field": "state.keyword"
      }
    }
  }
}

GET /bank/_search?pretty
{
  "size": 0,
  "aggs": {
    "group_by_state": {
      "terms": {
        "field": "state.keyword"
      },
    "aggs": {
        "average_balance": {
          "avg": {
            "field": "balance"
          }
        }
      }
    }
  }
}

GET /bank/_search?pretty
{
  "size": 0,
  "aggs": {
    "group_by_state": {
      "terms": {
        "field": "state.keyword",
        "order": {
          "average_balance": "desc"
        }
      },
      "aggs": {
        "average_balance": {
          "avg": {
            "field": "balance"
          }
        }
      }
    }
  }
}



GET /bank/_search?pretty
{
  "size": 0,
  "aggs": {
    "group_by_age": {
      "range": {
        "field": "age",
        "ranges": [
          {
            "from": 20,
            "to": 30
          },
          {
            "from": 30,
            "to": 40
          },
          {
            "from": 40,
            "to": 50
          }
        ]
      },
      "aggs": {
        "group_by_gender": {
          "terms": {
            "field": "gender.keyword"
          },
          "aggs": {
            "average_balance": {
              "avg": {
                "field": "balance"
              }
            }
          }
        }
      }
    }
  }
}