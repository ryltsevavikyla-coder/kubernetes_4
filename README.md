# Домашнее задание к занятию «Настройка приложений и управление доступом в Kubernetes»

## Задание 1. Работа с ConfigMaps

### Манифесты
- [configmap-web.yaml](https://github.com/ryltsevavikyla-coder/kubernetes_4/blob/main/configmap-web.yaml)
- [deployment.yaml](https://github.com/ryltsevavikyla-coder/kubernetes_4/blob/main/deployment.yaml)



### Скриншоты


![configmap](https://github.com/ryltsevavikyla-coder/kubernetes_4/blob/main/Screenshot%202026-11-28%20171342.png)

---

## Задание 2. Настройка HTTPS с Secrets

### Манифесты

- [ingress-tls.yaml](https://github.com/ryltsevavikyla-coder/kubernetes_4/blob/main/ingress-tls.yaml)
- [service-web.yaml](https://github.com/ryltsevavikyla-coder/kubernetes_4/blob/main/service-web.yaml)

### Скриншоты
![configmap](https://github.com/ryltsevavikyla-coder/kubernetes_4/blob/main/Screenshot%202026-11-28%20172242.png)



## Задание 3. Настройка RBAC

### Манифесты
- [role-pod-reader.yaml](https://github.com/ryltsevavikyla-coder/kubernetes_4/blob/main/role-pod-reader.yaml)
- [rolebinding-developer.yaml](https://github.com/ryltsevavikyla-coder/kubernetes_4/blob/main/rolebinding-developer.yaml)

### Команды генерации сертификата
```bash
openssl genrsa -out developer.key 2048
openssl req -new -key developer.key -out developer.csr -subj "/CN=developer"
openssl x509 -req -in developer.csr -CA ca.crt -CAkey ca.key -CAcreateserial -out developer.crt -days 365
```

### Скриншоты

![configmap](https://github.com/ryltsevavikyla-coder/kubernetes_4/blob/main/Screenshot%202026-11-28%20172716.png)
