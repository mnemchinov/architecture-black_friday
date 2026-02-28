# MongoDB Sharding + Replication + Redis Caching

## Запуск проекта

```bash
docker compose up -d
```

Дождитесь, пока все сервисы запустятся:

```bash
docker compose ps
```

## Инициализация

### 1. Инициализация Config Server Replica Set

```bash
docker compose exec configSrv mongosh --port 27017 --quiet --eval "rs.initiate({_id: 'config_server', configsvr: true, members: [{ _id: 0, host: 'configSrv:27017' }]})"
```

### 2. Инициализация Shard 1 Replica Set (3 реплики)

```bash
docker compose exec shard1 mongosh --port 27018 --quiet --eval "rs.initiate({_id: 'shard1', members: [{ _id: 0, host: 'shard1:27018' }, { _id: 1, host: 'shard1-2:27018' }, { _id: 2, host: 'shard1-3:27018' }]})"
```

### 3. Инициализация Shard 2 Replica Set (3 реплики)

```bash
docker compose exec shard2 mongosh --port 27019 --quiet --eval "rs.initiate({_id: 'shard2', members: [{ _id: 0, host: 'shard2:27019' }, { _id: 1, host: 'shard2-2:27019' }, { _id: 2, host: 'shard2-3:27019' }]})"
```

### 4. Подключение шардов и наполнение данными

```bash
docker compose exec mongos mongosh --port 27020 --quiet --eval "
sh.addShard('shard1/shard1:27018,shard1-2:27018,shard1-3:27018');
sh.addShard('shard2/shard2:27019,shard2-2:27019,shard2-3:27019');
sh.enableSharding('somedb');
sh.shardCollection('somedb.helloDoc', {name: 'hashed'});
db.getSiblingDB('somedb').helloDoc.insertMany(Array.from({length: 1000}, (_, i) => ({age: i, name: 'ly' + i})));
"
```

## Проверка

### Общее количество документов

```bash
curl http://localhost:8080/
```

### Количество реплик

```bash
docker compose exec shard1 mongosh --port 27018 --quiet --eval "rs.status().members.length"
docker compose exec shard2 mongosh --port 27019 --quiet --eval "rs.status().members.length"
```

### Тестирование кеширования

Кеширование работает для эндпоинта `/<collection_name>/users`. Сначала создайте коллекцию users:

```bash
docker compose exec mongos mongosh --port 27020 --quiet --eval "
use somedb;
db.users.insertMany(Array.from({length: 100}, (_, i) => ({name: 'user' + i, age: 20 + i})));
"
```

Первый запрос (без кеша):
```bash
time curl http://localhost:8080/somedb/users
```

Повторный запрос (с кешем, должен быть < 100мс):
```bash
time curl http://localhost:8080/somedb/users
```

Проверить статус кеша:
```bash
curl http://localhost:8080/ | jq .cache_enabled
```

## Структура сервисов

| Сервис | Порт | Описание |
|--------|------|----------|
| configSrv | 27017 | MongoDB Config Server |
| shard1 | 27018 | Shard 1 Primary |
| shard1-2 | 27028 | Shard 1 Replica 2 |
| shard1-3 | 27038 | Shard 1 Replica 3 |
| shard2 | 27019 | Shard 2 Primary |
| shard2-2 | 27029 | Shard 2 Replica 2 |
| shard2-3 | 27039 | Shard 2 Replica 3 |
| redis | 6379 | Redis Cache |
| mongos | 27020 | MongoDB Router |
| pymongo_api | 8080 | Приложение API |

## Остановка

```bash
docker compose down -v
```
