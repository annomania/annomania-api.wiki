A short guide for setting up kong to use together with the annomania backend services.

## Setup Kong using Docker
1. Setup a postgres database
```
docker run -d --name kong-database \
              -p 5432:5432 \
              -e "POSTGRES_USER=kong" \
              -e "POSTGRES_DB=kong" \
              postgres:9.4
```

2. Setup kong
```
docker run -d --name kong \
              --link kong-database:kong-database \
              -e "KONG_DATABASE=postgres" \
              -e "KONG_PG_HOST=kong-database" \
              -p 8000:8000 \
              -p 8443:8443 \
              -p 8001:8001 \
              -p 7946:7946 \
              -p 7946:7946/udp \
              kong
```

Now check if Kong is running: ```curl http://localhost:8001```.

## Add the Annomania API to Kong
3. Add the backend
```
curl -i -X POST \
  --url http://localhost:8001/apis/ \
  --data 'name=annomania-api' \
  --data 'uris=/api' \
  --data 'upstream_url=http://api'
```

4. Add Swagger UI
```
curl -i -X POST \
  --url http://localhost:8001/apis/ \
  --data 'name=swaggerui' \
  --data 'uris=/' \
  --data 'upstream_url=http://swaggerui:8080'
```

## Enable the kong basic auth plugin and add a user
```
curl -X POST http://localhost:8001/apis/annomania-api/plugins \
    --data "name=basic-auth" \
    --data "config.hide_credentials=true"

curl -d "username=user1" http://localhost:8001/consumers/

curl -X POST http://localhost:8001/consumers/user1/basic-auth \
  --data "username=user1" \
  --data "password=123456"
```
