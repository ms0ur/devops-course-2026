# Monitoring

Практическая работа №14 по дисциплине «Инструменты девопс».

## Компоненты

- Prometheus — сбор и хранение метрик.
- Grafana — визуализация метрик.
- Node Exporter — сбор метрик операционной системы.
- cAdvisor — сбор метрик Docker-контейнеров.
- monitoring-demo — учебный контейнер для нагрузочного эксперимента.

## Запуск

Из каталога monitoring выполнить:

`sudo docker compose config -q`

`sudo docker compose up -d`

`sudo docker compose ps`

Prometheus доступен на порту 9090, Grafana — на порту 3000. Все интерфейсы мониторинга привязаны к loopback виртуальной машины. Для удалённого доступа используется SSH-туннель.

Дашборд Grafana находится в файле dashboard.json.

## Остановка

`sudo docker compose down`

Именованные тома сохраняют данные Prometheus и Grafana после остановки и пересоздания контейнеров.
