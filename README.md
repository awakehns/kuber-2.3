# Домашнее задание к занятию `«Конфигурация приложений»` - `Демин Герман`

## Задание 1

`nano multitool-deployment.yaml`

[multitool-deployment.yaml](multitool-deployment.yaml)

`nano multitool-configmap.yaml`

[deployment.yaml](deployment.yaml)

`nano multitool-service.yaml`

[multitool-service.yaml](multitool-service.yaml)

```
kubectl apply -f .

kubectl get pods

kubectl get services

kubectl get configmap

curl http://192.168.49.2:31144
```

![kube-1](/img/kube-1.png)



## Задание 2

`minikube addons enable ingress`

`nano nginx-deployment.yaml`

[nginx-deployment.yaml](nginx-deployment.yaml)

`nano nginx-configmap.yaml`

[nginx-configmap.yaml](nginx-configmap.yaml)

`nano nginx-service.yaml`

[nginx-service.yaml](nginx-service.yaml)

```
openssl req -x509 -nodes -days 365 \
  -newkey rsa:2048 \
  -keyout tls.key \
  -out tls.crt \
  -subj "/CN=nginx.local"
```

```
kubectl create secret tls nginx-tls \
  --key tls.key \
  --cert tls.crt
```

`kubectl get secrets`

`nano nginx-ingress.yaml`

[nginx-ingress.yaml](nginx-ingress.yaml)

`kubectl apply -f .`

`minikube ip`

`sudo nano /etc/hosts`

Добавляю
`192.168.49.2 nginx.local`

`kubectl get ingress`

![kube-2](/img/kube-2.png)
