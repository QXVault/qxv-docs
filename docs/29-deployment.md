# 29. Деплой

## 29.1. Локально

~~~powershell
./scripts/setup-dev.sh
./scripts/run-local-network.sh
~~~

Что поднимается:
- Нода 1: localhost:9944
- Нода 2: localhost:9945
- Нода 3: localhost:9946
- Policy-service: localhost:8080
- QRNG-oracle: localhost:8081
- Chat-backend: localhost:8082

Все сервисы — через docker-compose.local.yml.

## 29.2. Testnet

~~~powershell
./scripts/deploy-testnet.sh
~~~

Что делает:
- Terraform создаёт 15-20 нод на Hetzner / OVH (4 vCPU, 16 GB RAM, 500 GB SSD).
- Helm деплоит qxv-node, policy-service, qrng-oracle, chat-backend, fiat-gateway.
- Мониторинг: Grafana на https://grafana.testnet.qxv.network.

Требования к testnet:
- 15-20 валидаторов.
- Внешний аудит пройден.
- Bug bounty (30 дней).
- Публичный запуск.

## 29.3. Mainnet

Порядок:
1. Внешний аудит (смарт-контракты, zkVM, формалка).
2. Формальная верификация I1-I8 (полный прогон).
3. Bug bounty (минимум 30 дней без critical).
4. Mainnet deploy (50-100 нод).
5. IDO + листинг на DEX.

## 29.4. Инфраструктура (Terraform)

~~~hcl
resource "hcloud_server" "qxv_node" {
  count       = 20
  name        = "qxv-node-${count.index}"
  server_type = "cpx41"
  image       = "ubuntu-24.04"
  location    = element(["fsn1", "nbg1", "hel1"], count.index % 3)
  ssh_keys    = [var.ssh_key_id]
}
~~~

## 29.5. Kubernetes (Helm)

~~~yaml
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: qxv-node
spec:
  replicas: 20
  serviceName: qxv-node
  template:
    spec:
      containers:
        - name: qxv-node
          image: ghcr.io/qxvault/qxv-node:latest
          ports:
            - containerPort: 30333
            - containerPort: 9944
          volumeMounts:
            - name: chain-data
              mountPath: /data
~~~

## 29.6. Мониторинг

Grafana + Prometheus + Loki:
- Grafana: https://grafana.testnet.qxv.network.
- Prometheus: метрики нод, TPS, размер STARK, время верификации.
- Loki: логи всех сервисов.

Алерты:
- Нода offline > 5 мин.
- TPS падает > 50% от среднего.
- Размер STARK > 500 КБ.
- Время верификации > 100 мс.
- Concentration warning (> 45%).
- Policy quorum failed.

## 29.7. CI/CD (GitHub Actions)

~~~yaml
name: Release
on:
  push:
    tags: ['v*']

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - run: cargo build --release
      - run: docker build -t ghcr.io/qxvault/qxv-node:${{ github.ref_name }} .
      - run: docker push ghcr.io/qxvault/qxv-node:${{ github.ref_name }}
~~~

## 29.8. Секреты

- HashiCorp Vault (на старте — GitHub Secrets).
- Ключи партнёров (MoonPay, Transak, Wirex, Solaris) — только в Vault.
- PQC-ключи валидаторов — в HSM или Secure Enclave.
- Никаких секретов в коде или логах.

## 29.9. Инцидент-респонс

План:
1. Обнаружение (алерт).
2. Изоляция (остановка затронутых нод).
3. Анализ (логи, метрики).
4. Фикс (патч, хардфорк при необходимости).
5. Постмортем (публичный отчёт).
6. Bug bounty (если уязвимость была найдена).

Каналы связи:
- Telegram-канал для инцидентов.
- Email для партнёров.
- Публичный статус-борд.

## 29.10. Бэкапы

- Ежедневный бэкап chain-data.
- Ежедневный бэкап БД (policy-service, CEX, P2P, chat, fiat-gateway).
- Хранение: S3-совместимое хранилище, шифрование, ретенция 30 дней.
- Восстановление: тест раз в месяц.

## 29.11. Обновления

- Runtime-upgrade (Substrate) — без хардфорка.
- Версионирование: semver.
- Rollout: постепенный (canary), сначала 1-2 ноды, потом остальные.
- Откат: если > 10% нод не обновились за 1 час — приостановка.
