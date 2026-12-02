# Домашнее задание к занятию «Как работает сеть в K8s»

## Цель задания

Настроить сетевые политики доступа к Pod в Kubernetes с использованием сетевого плагина Calico.

## Чеклист готовности к домашнему заданию

Для выполнения задания использовался ранее развёрнутый кластер MicroK8s.

| Компонент | Значение |
|---|---|
| Операционная система | Ubuntu 22.04.5 LTS |
| Гипервизор | Oracle VirtualBox |
| Kubernetes | MicroK8s v1.35.6 |
| Container Runtime | containerd 2.1.6 |
| Сетевой плагин | Calico |
| Количество нод | 1 |
| Имя ноды | user-desktop |
| IP-адрес ноды | 10.0.2.15 |

Проверка состояния кластера и сетевого плагина:

```
kubectl get nodes -o wide
kubectl get pods -n kube-system -o wide | grep calico
kubectl get daemonset -n kube-system
```

Нода находится в состоянии Ready. Компоненты calico-node и calico-kube-controllers находятся в состоянии Running.

<img width="973" height="136" alt="image" src="https://github.com/user-attachments/assets/f2d2ac9d-b5ab-4212-a899-bd570dac4eec" />

---

## Задание 1. Создать сетевую политику или несколько политик для обеспечения доступа

### 1. Создать deployment'ы приложений frontend, backend и cache и соответствующие сервисы

Созданы три Deployment:

- frontend;
- backend;
- cache.

Каждый Deployment содержит одну реплику приложения.

Использованные манифесты:

- [frontend-deployment.yaml](frontend-deployment.yaml)
- [backend-deployment.yaml](backend-deployment.yaml)
- [cache-deployment.yaml](cache-deployment.yaml)

Применение манифестов:

```
kubectl apply -f frontend-deployment.yaml \
              -f backend-deployment.yaml \
              -f cache-deployment.yaml
```

Проверка:

```
kubectl get deployments -n app
kubectl get pods -n app -o wide
```

Результат:

| Deployment | READY | STATUS | Pod IP |
|---|---|---|---|
| frontend | 1/1 | Running | 10.1.167.242 |
| backend | 1/1 | Running | 10.1.167.235 |
| cache | 1/1 | Running | 10.1.167.244 |

<img width="915" height="199" alt="image" src="https://github.com/user-attachments/assets/9971655b-db87-4e4b-b300-fcefa8f16b56" />

Для каждого приложения создан отдельный Service типа ClusterIP, предоставляющий доступ по порту TCP 80.

Манифесты Service:

- [frontend-service.yaml](frontend-service.yaml)
- [backend-service.yaml](backend-service.yaml)
- [cache-service.yaml](cache-service.yaml)

Применение:

```
kubectl apply -f frontend-service.yaml \
              -f backend-service.yaml \
              -f cache-service.yaml
```

Проверка:

```
kubectl get svc -n app
kubectl get endpointslices -n app
```

Результат:

| Service | Тип | ClusterIP | Порт |
|---|---|---|---|
| frontend | ClusterIP | 10.152.183.177 | 80/TCP |
| backend | ClusterIP | 10.152.183.106 | 80/TCP |
| cache | ClusterIP | 10.152.183.232 | 80/TCP |

<img width="497" height="151" alt="image" src="https://github.com/user-attachments/assets/97675552-3f36-40a6-9170-fe36ec0162dc" />

**Результат:** созданы три Deployment и три соответствующих Service. Все приложения успешно запущены.

---

### 2. В качестве образа использовать network-multitool

Для всех трёх приложений использован контейнерный образ:

```
image: wbitt/network-multitool:latest
```

Данный образ содержит сетевые инструменты, необходимые для выполнения задания, в том числе curl и nslookup, а также HTTP-сервер.

Во всех Deployment настроен контейнерный порт 80:

```
ports:
  - containerPort: 80
```

**Результат:** приложения frontend, backend и cache используют образ network-multitool.

---

### 3. Разместить поды в namespace App

Создано отдельное пространство имён app.

Имя указано в нижнем регистре в соответствии с требованиями Kubernetes к именованию namespace.

Манифест [namespace.yaml](namespace.yaml):

```
apiVersion: v1
kind: Namespace
metadata:
  name: app
```

Применение:

```
kubectl apply -f namespace.yaml
```

Во всех манифестах Deployment, Service и NetworkPolicy указано:

```
namespace: app
```

Проверка:

```
kubectl get namespace app
kubectl get pods -n app -o wide
```

**Результат:** все три приложения размещены в отдельном namespace app. Ресурсы предыдущих домашних заданий не затронуты.

---

### 4. Создать политики, чтобы обеспечить доступ frontend → backend → cache. Другие виды подключений должны быть запрещены

#### Проверка доступности до применения сетевых политик

До создания NetworkPolicy выполнены HTTP-запросы между всеми приложениями.

```
for SRC in frontend backend cache; do
    for DST in frontend backend cache; do
        if [ "$SRC" != "$DST" ]; then
            echo "=== $SRC -> $DST ==="
            kubectl exec -n app deployment/$SRC -- \
                curl -sS -o /dev/null \
                -w 'HTTP status: %{http_code}\n' \
                --max-time 5 http://$DST
        fi
    done
done
```

Результат:

| Источник | Назначение | HTTP status |
|---|---|---|
| frontend | backend | 200 |
| frontend | cache | 200 |
| backend | frontend | 200 |
| backend | cache | 200 |
| cache | frontend | 200 |
| cache | backend | 200 |

До применения сетевых политик все приложения могли свободно взаимодействовать между собой.

<img width="506" height="344" alt="image" src="https://github.com/user-attachments/assets/f89b1e36-2574-459e-bc88-feea33396de3" />

#### Создание сетевых политик

Для ограничения сетевого взаимодействия создано шесть объектов NetworkPolicy.

| NetworkPolicy | Назначение |
|---|---|
| default-deny-all | Запрет входящего и исходящего трафика по умолчанию |
| allow-dns | Разрешение DNS-запросов к CoreDNS |
| allow-frontend-egress | Разрешение исходящего трафика frontend к backend |
| allow-backend-ingress | Разрешение входящего трафика backend от frontend |
| allow-backend-egress | Разрешение исходящего трафика backend к cache |
| allow-cache-ingress | Разрешение входящего трафика cache от backend |

Для хранения сетевых политик использованы четыре YAML-манифеста:

- [default-deny-all.yaml](default-deny-all.yaml)
- [allow-dns.yaml](allow-dns.yaml)
- [allow-frontend-to-backend.yaml](allow-frontend-to-backend.yaml)
- [allow-backend-to-cache.yaml](allow-backend-to-cache.yaml)

Политика default-deny-all применяется ко всем Pod пространства имён app и ограничивает оба направления трафика: Ingress и Egress.

Для необходимых соединений созданы отдельные разрешающие правила.

Разрешённые подключения между приложениями:

```
Namespace: app

frontend ---------> backend ---------> cache
           TCP 80             TCP 80
```

Для обеспечения работы кластерного DNS дополнительно разрешены запросы к CoreDNS в namespace kube-system по портам UDP 53 и TCP 53.

Остальные проверяемые подключения между приложениями запрещены.

Перед применением манифестов выполнена серверная проверка синтаксиса:

```
kubectl apply --dry-run=server \
  -f default-deny-all.yaml \
  -f allow-dns.yaml \
  -f allow-frontend-to-backend.yaml \
  -f allow-backend-to-cache.yaml
```

Ошибки при проверке отсутствовали.

Применение сетевых политик:

```
kubectl apply \
  -f default-deny-all.yaml \
  -f allow-dns.yaml \
  -f allow-frontend-to-backend.yaml \
  -f allow-backend-to-cache.yaml
```

Проверка:

```
kubectl get networkpolicy -n app
```

Результат:

```
NAME                    POD-SELECTOR
allow-backend-egress    app=backend
allow-backend-ingress   app=backend
allow-cache-ingress     app=cache
allow-dns               <none>
allow-frontend-egress   app=frontend
default-deny-all        <none>
```

<img width="465" height="118" alt="image" src="https://github.com/user-attachments/assets/893a49ff-0321-49e4-b6ce-7bd622db344b" />

**Результат:** создано шесть сетевых политик, обеспечивающих необходимую схему взаимодействия приложений.

---

### 5. Продемонстрировать, что трафик разрешён и запрещён

#### 5.1. Проверка DNS

После применения сетевых политик проверена возможность разрешения внутренних DNS-имён Kubernetes.

```
kubectl exec -n app deployment/frontend -- \
  nslookup backend.app.svc.cluster.local.
```

```
kubectl exec -n app deployment/backend -- \
  nslookup cache.app.svc.cluster.local.
```

Результат:

| DNS-имя | IP-адрес |
|---|---|
| backend.app.svc.cluster.local | 10.152.183.106 |
| cache.app.svc.cluster.local | 10.152.183.232 |

DNS-сервер кластера: 10.152.183.10.

Внутренние доменные имена успешно разрешаются.

<img width="549" height="296" alt="image" src="https://github.com/user-attachments/assets/3f882948-d2ee-4747-a3c1-85b81fc47289" />

#### 5.2. Проверка доступности приложений через Service

Повторно выполнены HTTP-запросы между всеми тремя приложениями.

```
for SRC in frontend backend cache; do
    for DST in frontend backend cache; do
        if [ "$SRC" != "$DST" ]; then
            echo "=== $SRC -> $DST ==="

            kubectl exec -n app deployment/$SRC -- \
                curl -sS -o /dev/null \
                -w 'HTTP status: %{http_code}\n' \
                --max-time 5 http://$DST

            echo
        fi
    done
done
```

Результаты:

```
=== frontend -> backend ===
HTTP status: 200

=== frontend -> cache ===
HTTP status: 000
Connection timed out

=== backend -> frontend ===
HTTP status: 000
Connection timed out

=== backend -> cache ===
HTTP status: 200

=== cache -> frontend ===
HTTP status: 000
Connection timed out

=== cache -> backend ===
HTTP status: 000
Connection timed out
```

Приведён сокращённый вывод выполненных команд.

Код HTTP 200 подтверждает доступность приложения.

Значение 000, отображаемое curl, и код завершения 28 свидетельствуют о том, что HTTP-ответ не был получен из-за истечения времени ожидания соединения.

Матрица доступности:

| Источник / Назначение | frontend | backend | cache |
|---|---|---|---|
| frontend | — | Разрешено | Запрещено |
| backend | Запрещено | — | Разрешено |
| cache | Запрещено | Запрещено | — |

<img width="512" height="558" alt="image" src="https://github.com/user-attachments/assets/51660cb8-21d6-44c4-b617-4c6689931116" />

Все проверенные направления соответствуют условиям задания.

#### 5.3. Проверка доступа по прямым IP-адресам Pod

Дополнительно проверено применение сетевых ограничений при обращении непосредственно к IP-адресам Pod, без использования Service.

```
for SRC in frontend backend cache; do
    for DST in frontend backend cache; do
        if [ "$SRC" != "$DST" ]; then
            IP=$(kubectl get pod -n app -l app=$DST \
                -o jsonpath='{.items[0].status.podIP}')

            echo "=== $SRC -> $DST ($IP) ==="

            kubectl exec -n app deployment/$SRC -- \
                curl -sS -o /dev/null \
                -w 'HTTP status: %{http_code}\n' \
                --max-time 5 http://$IP

            echo
        fi
    done
done
```

Результат:

| Источник | Назначение | Pod IP | HTTP status |
|---|---|---|---|
| frontend | backend | 10.1.167.235 | 200 |
| frontend | cache | 10.1.167.244 | 000 |
| backend | frontend | 10.1.167.242 | 000 |
| backend | cache | 10.1.167.244 | 200 |
| cache | frontend | 10.1.167.242 | 000 |
| cache | backend | 10.1.167.235 | 000 |

<img width="500" height="630" alt="image" src="https://github.com/user-attachments/assets/bca483d2-50fd-4635-9dcb-e31982f57c06" />

Результаты подтверждают, что сетевые политики действуют и при непосредственном обращении к IP-адресам Pod.

#### 5.4. Проверка доступа из другого namespace

Для дополнительной проверки изоляции создан временный namespace network-test.

```
kubectl create namespace network-test
```

В нём запущен тестовый Pod:

```
kubectl run external-test \
  -n network-test \
  --image=wbitt/network-multitool:latest \
  --image-pull-policy=IfNotPresent \
  --restart=Never
```

После перехода Pod в состояние Ready выполнены HTTP-запросы к приложениям из namespace app:

```
for DST in frontend backend cache; do
    echo "=== network-test -> app/$DST ==="

    kubectl exec -n network-test external-test -- \
        curl -sS -o /dev/null \
        -w 'HTTP status: %{http_code}\n' \
        --max-time 5 http://$DST.app.svc.cluster.local

    echo
done
```

Результаты:

| Источник | Назначение | HTTP status | Результат |
|---|---|---|---|
| external-test | frontend | 000 | Запрещено |
| external-test | backend | 000 | Запрещено |
| external-test | cache | 000 | Запрещено |

Все три подключения завершились тайм-аутом.

<img width="813" height="424" alt="image" src="https://github.com/user-attachments/assets/8aac01a2-f08e-4765-9265-976dd1c1e248" />

После завершения проверки временный namespace удалён:

```
kubectl delete namespace network-test
```

**Результат:** подтверждена работоспособность сетевых политик при обращении через Service, напрямую по IP-адресам Pod и из другого namespace.
