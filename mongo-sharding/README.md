# MongoDB Sharding Setup

## Запуск проекта

```bash
docker compose up -d
```

Дождитесь, пока все сервисы запустятся и станут здоровыми:

```bash
docker compose ps
```

## Инициализация шардирования

После запуска необходимо инициализировать шардирование в MongoDB. Выполните следующие команды:

### 1. Инициализация Config Server Replica Set

```bash
docker compose exec -T configSrv mongosh --port 27017 --quiet <<EOF
rs.initiate({
  _id: "config_server",
  configsvr: true,
  members: [
    { _id: 0, host: "configSrv:27017" }
  ]
})
EOF
```

### 2. Инициализация Shard 1

```bash
docker compose exec -T shard1 mongosh --port 27018 --quiet <<EOF
rs.initiate({
  _id: "shard1",
  members: [
    { _id: 0, host: "shard1:27018" }
  ]
})
EOF
```

### 3. Инициализация Shard 2

```bash
docker compose exec -T shard2 mongosh --port 27019 --quiet <<EOF
rs.initiate({
  _id: "shard2",
  members: [
    { _id: 0, host: "shard2:27019" }
  ]
})
EOF
```

### 4. Подключение шардов к роутеру и настройка БД

```bash
docker compose exec -T mongos mongosh --port 27020 --quiet <<EOF
// Добавить шарды
sh.addShard("shard1/shard1:27018");
sh.addShard("shard2/shard2:27019");

// Включить шардирование для БД
sh.enableSharding("somedb");

// Шардировать коллекцию по полю name (hashed)
sh.shardCollection("somedb.helloDoc", { "name": "hashed" })

// Создать и наполнить коллекцию данными
use somedb

for(var i = 0; i < 1000; i++) {
  db.helloDoc.insert({age: i, name: "ly" + i})
}

// Проверить общее количество документов
db.helloDoc.countDocuments()
EOF
```

## Проверка

### Общее количество документов в БД

```bash
docker compose exec -T mongos mongosh --port 27020 --quiet <<EOF
use somedb
db.helloDoc.countDocuments()
EOF
```

Ожидаемый результат: ≥ 1000

### Количество документов на каждом шарде

**Shard 1:**

```bash
docker compose exec -T shard1 mongosh --port 27018 --quiet <<EOF
use somedb
db.helloDoc.countDocuments()
EOF
```

**Shard 2:**

```bash
docker compose exec -T shard2 mongosh --port 27019 --quiet <<EOF
use somedb
db.helloDoc.countDocuments()
EOF
```

Документы должны быть распределены между шардами (примерно по 500 каждый).

### Проверка приложения

Приложение доступно по адресу: http://localhost:8080

```bash
curl http://localhost:8080/
```

## Структура сервисов

| Сервис | Порт | Описание |
|--------|------|----------|
| configSrv | 27017 | MongoDB Config Server |
| shard1 | 27018 | Shard 1 |
| shard2 | 27019 | Shard 2 |
| mongos | 27020 | MongoDB Router |
| pymongo_api | 8080 | Приложение API |

## Остановка

```bash
docker compose down -v
```
