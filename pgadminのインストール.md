```
docker pull dpage/pgadmin4
docker run --name pgadmin \
       -p 127.0.0.1:8080:80 \
       -v pgadmin:/var/lib/pgadmin \
       -e "PGADMIN_DEFAULT_EMAIL=test@docker.local" \
       -e "PGADMIN_DEFAULT_PASSWORD=test" \
       -d dpage/pgadmin4
```

```
http://127.0.0.1:8080/browser/
```