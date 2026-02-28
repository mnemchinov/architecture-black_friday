# Architecture Project - Black Friday Scalability

Проектная работа 4 спринта курса по архитектуре. Масштабирование MongoDB для онлайн-магазина "Мобильный мир".

## Директории

| Директория | Описание |
|------------|----------|
| `task1/` | Схемы архитектуры (draw.io) |
| `mongo-sharding/` | Задание 2: Шардирование |
| `mongo-sharding-repl/` | Задание 3: Шардирование + Репликация |
| `sharding-repl-cache/` | Задание 4: Шардирование + Репликация + Redis |

## Запуск финального проекта (sharding-repl-cache)

```bash
cd sharding-repl-cache
docker compose up -d
```

### Инициализация

```bash
# Config Server
docker compose exec configSrv mongosh --port 27017 --quiet --eval "rs.initiate({_id: 'config_server', configsvr: true, members: [{ _id: 0, host: 'configSrv:27017' }]})"

# Shard 1
docker compose exec shard1 mongosh --port 27018 --quiet --eval "rs.initiate({_id: 'shard1', members: [{ _id: 0, host: 'shard1:27018' }, { _id: 1, host: 'shard1-2:27018' }, { _id: 2, host: 'shard1-3:27018' }]})"

# Shard 2
docker compose exec shard2 mongosh --port 27019 --quiet --eval "rs.initiate({_id: 'shard2', members: [{ _id: 0, host: 'shard2:27019' }, { _id: 1, host: 'shard2-2:27019' }, { _id: 2, host: 'shard2-3:27019' }]})"

# Настройка шардов и данных
docker compose exec mongos mongosh --port 27020 --quiet --eval "
sh.addShard('shard1/shard1:27018,shard1-2:27018,shard1-3:27018');
sh.addShard('shard2/shard2:27019,shard2-2:27019,shard2-3:27019');
sh.enableSharding('somedb');
sh.shardCollection('somedb.helloDoc', {name: 'hashed'});
db.getSiblingDB('somedb').helloDoc.insertMany(Array.from({length: 1000}, (_, i) => ({age: i, name: 'ly' + i})));
"
```

### Проверка

```bash
# Приложение доступно на http://localhost:8080
curl http://localhost:8080/

# Проверка кеширования
# Создать коллекцию users
docker compose exec mongos mongosh --port 27020 --quiet --eval "
use somedb;
db.users.insertMany(Array.from({length: 100}, (_, i) => ({name: 'user' + i, age: 20 + i})));
"

# Первый запрос (медленный)
time curl http://localhost:8080/somedb/users

# Второй запрос (с кешем, <100ms)
time curl http://localhost:8080/somedb/users
```

## Требования

- ✅ Docker образ приложения: `kazhem/pymongo_api:1.0.0`
- ✅ Шардирование: 2 шарда
- ✅ Репликация: 3 реплики на шард
- ✅ Кеширование: Redis
- ✅ Документов в базе: ≥ 1000

## Схемы

Итоговые схемы находятся в `task1/schema_final.drawio`
