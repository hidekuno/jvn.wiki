```
git clone https://github.com/hidekuno/jvn.git
cd jvn/docker/database/
docker build -t postgres:jvn .
cd ../../
docker-compose build
docker-compose up -d
cp jvn_dump.sql.gz a.sql.gz
gzip -d a.sql.gz
docker exec -it jvn_postgres_1 psql -U kunohi kunohi_db -c "\i /var/jvn/a.sql"
rm a.sql
```
