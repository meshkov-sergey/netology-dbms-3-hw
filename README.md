# Домашнее задание к занятию «ELK»
**Выполнил:** Мешков Сергей

---

## Файлы проекта

- [elk/elasticsearch/docker-compose.yml](elk/elasticsearch/docker-compose.yml) - основной docker-compose файл
- [elk/logstash/pipeline/logstash.conf](elk/logstash/pipeline/logstash.conf) - конфигурация Logstash
- [elk/filebeat/filebeat.yml](elk/filebeat/filebeat.yml) - конфигурация Filebeat


## Задание 1. Elasticsearch

**Установите и запустите Elasticsearch, после чего поменяйте параметр cluster_name на случайный.**

**Выполнение:**
```bash
cd ~/projects/netology-hw/netology-dbms-3-hw/elk
export RANDOM_CLUSTER_NAME=$(date +%s)
docker-compose up -d elasticsearch
curl -X GET 'localhost:9200/_cluster/health?pretty'
```

**Скриншот:**
![Elasticsearch проверка кластера](img/elasticsearch-cluster-health.png)

---

## Задание 2. Kibana

**Установите и запустите Kibana. Приведите скриншот интерфейса Kibana на странице http://localhost:5601/app/dev_tools#/console, где будет выполнен запрос GET /_cluster/health?pretty.**

**Выполнение:**
```bash
docker-compose up -d kibana
```

**Скриншот Kibana Dev Tools:**
![Kibana Dev Tools](img/kibana-dev-tools.png)

---

## Задание 3. Logstash

**Установите и запустите Logstash и Nginx. С помощью Logstash отправьте access-лог Nginx в Elasticsearch. Приведите скриншот интерфейса Kibana, на котором видны логи Nginx.**

**Выполнение:**
```bash
# Генерация тестового трафика
for i in {1..30}; do
  curl -s "http://localhost/logstash-test-$i" > /dev/null
  sleep 0.2
done

# Запуск Logstash
docker-compose up -d logstash
```

**Проверка индексов**
curl -X GET "localhost:9200/_cat/indices?v" | grep nginx-logs-logstash
![Logstash indices](img/logstash-indices.png)


**Скриншот Kibana с логами от Logstash:**
![Kibana с логами от Logstash](img/kibana-logs-logstash.png)

---

## Задание 4. Filebeat

**Установите и запустите Filebeat. Переключите поставку логов Nginx с Logstash на Filebeat. Приведите скриншот интерфейса Kibana, на котором видны логи Nginx, которые были отправлены через Filebeat.**

**Выполнение:**
```bash
# Остановка Logstash, запуск Filebeat
docker-compose stop logstash
docker-compose up -d filebeat
sleep 30

# Генерация нового трафика
for i in {1..20}; do
  curl -s "http://localhost/filebeat-test-$i" > /dev/null
  sleep 0.3
done
```
**Скриншот Kibana с логами от Filebeat:**
![Kibana с логами от Filebeat](img/kibana-logs-filebeat.png)

---
