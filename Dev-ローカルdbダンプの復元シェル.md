個人用に作ったものなので、使いづらいし、各個人書き換え必須な部分がありますが、共有しておきます。  
後ほど時間があったら各個人使いやすいように書き直しておきます。

以下を `restore_db_dump.sh` とでも名前つけて実行すれば、ローカルのdocker環境のDBに設置したダンプが入れ込まれます。

```
#!/bin/bash
DEVOPS_DOCKER_PATH=/Users/hirozumimiyasaka/work/acca/devops_docker/
ALPEN_DB_DUMP=alpen.dump # DEVOPS_DOCKER_PATH上に指定のファイル名で置いておくこと
EDWIN_DB_DUMP=edwin.dump # DEVOPS_DOCKER_PATH上に指定のファイル名で置いておくこと
DB_SERVER_DUMP_PATH=/

# 確認事項
# 各クライアントのだんぷが設置されていること
# DB接続中でないこと

echo 'move devops_docker'
cd ${DEVOPS_DOCKER_PATH}

echo 'copy db dump to DB server'
docker cp ${ALPEN_DB_DUMP} devops_docker_db_1:${DB_SERVER_DUMP_PATH}
docker cp ${EDWIN_DB_DUMP} devops_docker_db_1:${DB_SERVER_DUMP_PATH}

# 過去の問題から一応alpenから実施
echo 'recreate alpen db'
docker-compose exec db psql alis alis -c "drop database alpen;"
docker-compose exec db psql alis alis -c "create database alpen;"

echo 'restore alpen db'
docker-compose exec db sh -c "psql alpen alis < ${DB_SERVER_DUMP_PATH}${ALPEN_DB_DUMP}"

echo 'recreate edwin db'
docker-compose exec db psql alis alis -c "drop database edwin;"
docker-compose exec db psql alis alis -c "create database edwin;"

echo 'restore edwin db'
docker-compose exec db sh -c "psql edwin alis < ${DB_SERVER_DUMP_PATH}${EDWIN_DB_DUMP}"

echo 'run migration'
make migrate-alpen
make migrate-edwin
```
