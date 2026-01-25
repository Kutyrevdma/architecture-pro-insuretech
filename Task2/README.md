# Task2: Динамическое масштабирование контейнеров

## Описание задания

Задание направлено на настройку динамического масштабирования приложения в Kubernetes для:
- Автоматического увеличения реплик при росте нагрузки
- Экономии ресурсов в периоды низкой нагрузки
- Обеспечения стабильной работы при пиковых нагрузках


### Нагрузочное тестирование

Для генерации нагрузки использовался Locust с файлом `locustfile.py`:

```python
from locust import HttpUser, between, task

class WebsiteUser(HttpUser):
    wait_time = between(1, 5)

    @task
    def index(self):
        self.client.get("/")
```

**Параметры тестирования**:
- Количество пользователей: 800
- Spawn rate: 80 пользователей/сек

## Вывод:

- При генерации нагрузки через Locust (800 пользователей, ramp-up 40 users/sec) средняя утилизация памяти превысила 80% (наблюдалось 87–90%), после чего HPA выполнил масштабирование Deployment с 1 до 2 реплик. 
---

## Часть 2: HPA по RPS с Prometheus

### Описание решения

Реализовано динамическое масштабирование на основе внешней метрики — количества запросов в секунду (RPS) на один под. Для этого использованы:
- **Prometheus** — сбор метрик из приложения
- **Prometheus Adapter** — предоставление custom метрик в Kubernetes Metrics API
- **HPA** — масштабирование на основе custom метрики `http_requests_per_second`


## Команды для воспроизведения

### Часть 1

```bash
# Запуск Minikube и активация metrics-server
minikube start --memory=4096 --cpus=2
minikube addons enable metrics-server

# Применение манифестов
kubectl apply -f deployment.yaml
kubectl apply -f service.yaml
kubectl apply -f hpa-memory.yaml

# Получение URL для тестирования
minikube service scaletestapp --url

# Запуск нагрузочного тестирования
locust  # http://localhost:8089
```


### Часть 2

```bash
# Удаление старого HPA
kubectl delete hpa scaletestapp-hpa-memory

# Установка Prometheus
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm repo update
helm install prometheus prometheus-community/kube-prometheus-stack \
  --set prometheus.prometheusSpec.serviceMonitorSelectorNilUsesHelmValues=false \
  --set prometheus.service.type=NodePort \
  --set grafana.enabled=false \
  --set alertmanager.enabled=false

# Применение ServiceMonitor
kubectl apply -f servicemonitor.yaml

# Установка Prometheus Adapter
helm install prometheus-adapter prometheus-community/prometheus-adapter \
  -f prometheus-adapter-values.yaml

# Применение HPA по RPS
kubectl apply -f hpa-rps.yaml


