## Install

- sudo sysctl -w vm.max_map_count=262144

- sudo docker network create es-stack-network

- docker run \
      --name elasticsearch \
      --net elastic \
      -p 9200:9200 \
      -e discovery.type=single-node \
      -e ES_JAVA_OPTS="-Xms1g -Xmx1g"\
      -e xpack.security.enabled=false \
      -it \
      docker.elastic.co/elasticsearch/elasticsearch:8.3.3

- sudo docker run \
    --name kibana \
    --net elastic \
    -p 5601:5601 \
    docker.elastic.co/kibana/kibana:8.3.3

## Check cluster health
curl http://localhost:9200/_cluster/health?pretty

## Kibana
http://localhost:5601/app/dev_tools#/console

## Docker Related

- sudo docker ps -a
- sudo docker stop jupyter
- sudo docker container rm jupyter

## Insert tweet

```
curl -XPOST localhost:9200/twitter/tweed/1 -H "Content-Type: application/json" -d '
{
"user": "nitin",
"message": "this is my first elasticsearch message",
"postDate": "2016-11-18T15:55:00"
}'
```
## Search tweet

```
curl -XGET localhost:9200/twitter/_search?q=message:elasticsearch
curl -XGET 'http://localhost:9200/gmail/email/_search?q=from:bda'
```

## Delete all tweets

```
curl -XDELETE 'http://localhost:9200/_all'
```

## Credits
https://levelup.gitconnected.com/how-to-run-elasticsearch-8-on-docker-for-local-development-401fd3fff829
https://markheath.net/post/exploring-elasticsearch-with-docker

## Examples

GET _search
{
  "query": {
    "match_all": {}
  }
}

DELETE emailindex/_doc/2iXtdIIBUd03SaOCW5DJ

POST emailindex/_doc/2SXpdIIBUd03SaOCupDN
{
  "@timestamp": "2099-11-15T13:12:00",
  "message": "GET /search HTTP/1.1 200 1070000",
  "user": {
    "id": "nitin"
  }
}

POST emailindex/_search
{
  "query": {
    "match_all": {}
  }
}
