## Install

- sudo sysctl -w vm.max_map_count=262144

- sudo docker network create es-stack-network

- sudo docker run -d --name elasticsearchdb --net es-stack-network -p 9200:9200 -p 9300:9300 -e "discovery.type=single-node" elasticsearch:6.8.13

- sudo docker run -d --name kibana-es-ui --net es-stack-network -e "ELASTICSEARCH_URL=http://elasticsearchdb:9200" -p 5601:5601 kibana:6.8.13

## Docker Related

- sudo docker ps -a
- sudo docker stop jupyter
- sudo docker container rm jupyter

## Check cluster health

curl http://localhost:9200/_cluster/health?pretty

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
https://markheath.net/post/exploring-elasticsearch-with-docker
