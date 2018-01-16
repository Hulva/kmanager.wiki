```
{
  "order": 0,
  "template": "chickling-kmanager-*",
  "settings": {
    "index": {
      "number_of_shards": "3",
      "number_of_replicas": "2"
    }
  },
  "mappings": {
    "Offset-TEST": {
      "properties": {
        "date": {
          "type": "date"
        },
        "owner": {
          "type": "text",
          "fields": {
            "keyword": {
              "ignore_above": 256,
              "type": "keyword"
            }
          }
        },
        "lag": {
          "type": "long"
        },
        "partition": {
          "type": "long"
        },
        "offset": {
          "type": "long"
        },
        "logSize": {
          "type": "long"
        },
        "modified": {
          "type": "long"
        },
        "topic": {
          "fielddata": true,
          "type": "text",
          "fields": {
            "keyword": {
              "ignore_above": 256,
              "type": "keyword"
            }
          }
        },
        "creation": {
          "type": "long"
        },
        "group": {
          "fielddata": true,
          "type": "text",
          "fields": {
            "keyword": {
              "ignore_above": 256,
              "type": "keyword"
            }
          }
        },
        "timestamp": {
          "type": "long"
        }
      }
    },
    "Jmx-Test": {
      "properties": {
        "date": {
          "type": "date"
        },
        "oneMinuteRate": {
          "type": "text",
          "fields": {
            "keyword": {
              "ignore_above": 256,
              "type": "keyword"
            }
          }
        },
        "fifteenMinuteRate": {
          "type": "text",
          "fields": {
            "keyword": {
              "ignore_above": 256,
              "type": "keyword"
            }
          }
        },
        "fiveMinuteRate": {
          "type": "text",
          "fields": {
            "keyword": {
              "ignore_above": 256,
              "type": "keyword"
            }
          }
        },
        "meanRate": {
          "type": "text",
          "fields": {
            "keyword": {
              "ignore_above": 256,
              "type": "keyword"
            }
          }
        },
        "metric": {
          "fielddata": true,
          "type": "text",
          "fields": {
            "keyword": {
              "ignore_above": 256,
              "type": "keyword"
            }
          }
        },
        "count": {
          "type": "long"
        },
        "broker": {
          "fielddata": true,
          "type": "text",
          "fields": {
            "keyword": {
              "ignore_above": 256,
              "type": "keyword"
            }
          }
        },
        "timestamp": {
          "type": "long"
        }
      }
    }
  },
  "aliases": {}
}
```