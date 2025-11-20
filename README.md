# Kubernetes Nginx Load Balancing Cluster

Проект демонстрирует развертывание Kubernetes кластера с балансировкой нагрузки на базе Nginx, включая тестирование под высокой нагрузкой и автоматическое масштабирование.

## 🏗️ Архитектура

- **Kubernetes Cluster** (Minikube/Docker Desktop)
- **Nginx** как веб-сервер приложений
- **Horizontal Pod Autoscaler** для автоматического масштабирования
- **Metrics Server** для мониторинга метрик
- **Load Testing** с использованием hey/ab

## 📁 Структура проекта

\\\
k8s-nginx-cluster/
├── manifests/           # Kubernetes манифесты
├── scripts/            # Скрипты развертывания и тестирования
├── monitoring/         # Конфигурации мониторинга
├── docs/              # Документация
└── .github/workflows/ # GitHub Actions
\\\

## 🚀 Быстрый старт

### Предварительные требования

- Windows 10/11 с WSL2 или Docker Desktop
- PowerShell
- Kubernetes (Minikube или Docker Desktop Kubernetes)

### Установка

1. Клонируйте репозиторий:
\\\ash
git clone https://github.com/your-username/k8s-nginx-cluster.git
cd k8s-nginx-cluster
\\\

2. Запустите автоматическую установку:
\\\powershell
.\scripts\setup-cluster.ps1
\\\

3. Запустите нагрузочное тестирование:
\\\powershell
.\scripts\load-test.ps1
\\\

## 📊 Мониторинг

Для мониторинга в реальном времени:
\\\powershell
.\scripts\monitor.ps1
\\\

## 🔧 Ручная установка

### Развертывание приложения
\\\powershell
kubectl apply -f manifests/
\\\

### Проверка состояния
\\\powershell
kubectl get all -l app=nginx
kubectl get hpa
\\\

## 📈 Результаты тестирования

После запуска нагрузочного тестирования генерируются отчеты:
- Анализ автоматического масштабирования
- Метрики использования ресурсов
- Графики распределения нагрузки

## 🛠️ Технологии

- Kubernetes
- Nginx
- Horizontal Pod Autoscaler
- Metrics Server
- PowerShell
- hey (load testing tool)

## 📄 Лицензия

MIT License

## 🤝 Вклад

Приветствуются pull requests и issues!
