Базовый конфиг для мониторинга 1 сервера (все в одном)
grafana+victoria+nodeexporter


1. git clone
2. исправить пароль в секции в docker-compose.yml: - GF_SECURITY_ADMIN_PASSWORD=${GF_ADMIN_PASSWORD}
3. docker-compose up -d
4. Графана поднимается на сервере: 127.0.0.1:3000
5. Импортируем дашборд с nodeexporter (например: https://grafana.com/grafana/dashboards/1860-node-exporter-full/)
