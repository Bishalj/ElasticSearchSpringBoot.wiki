# Docker ElasticSearch Setup
Download the repo:[Elastic search repo](https://github.com/deviantony/docker-elk/blob/master/docker-compose.yml)

Then follow this steps:
1. cd docker-elk/
2. sudo pip install virtualenv
3. virtualenv venv
4. source venv/bin/activate
5. pip install docker-compose
6. docker-compose up -d

Elastic Search will be up on http://localhost:9200 & kibana will be up on http://localhost:5601
