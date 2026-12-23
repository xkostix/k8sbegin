# Домашнее задание к занятию "`Kubernetes. Причины появления. Команда kubectl`" - `Милованов Константин`
[Домашнее задание](https://github.com/netology-code/kuber-homeworks_1.1_03.25/blob/main/README.md)


## Задание 1. Установка MicroK8S

1. Установить MicroK8S на локальную машину или на удалённую виртуальную машину.
2. Установить dashboard.
3. Сгенерировать сертификат для подключения к внешнему ip-адресу.

---

## Задание 2. Установка и настройка локального kubectl

1. Установить на локальную машину kubectl.
2. Настроить локально подключение к кластеру.
3. Подключиться к дашборду с помощью port-forward.

Файл README.md должен содержать скриншоты вывода команд kubectl get nodes и скриншот дашборда.
---

## Решение

вывод команд kubectl get nodes:

![Screen Script log](./img/22_get_nodes.jpg)

![Screen Script log](./img/221_get_nodes.jpg)

скриншот дашборда:

![Screen Script](./img/23_dashboard.jpg)

---

## Использованные команды (также в readme1.md):

```
apt install -y snapd
snap install snapd
snap install microk8s --classic
mkdir -p ~/.kube
microk8s status --wait-ready
```

Плагин dashboard:

`microk8s enable dashboard`

`microk8s kubectl get pods -n kubernetes-dashboard`

`microk8s kubectl get svc -n kubernetes-dashboard`

`nano /var/snap/microk8s/current/certs/csr.conf.template`

 Найти секцию [ alt_names ]. В ней должен быть IP-адрес ВМ.
 Если секция уже содержит другие DNS и IP, не удалять их — просто добавить новый IP с очередным номером.

 Обновить сертификаты 

`microk8s refresh-certs --cert front-proxy-client.crt`

`microk8s refresh-certs --cert server.crt`

Проверить ip в сертификате:

`openssl x509 -in /var/snap/microk8s/current/certs/server.crt -noout -text | grep -A2 "Subject Alternative Name"`

kubeconfig с настройками подключения и сертификатами:

`microk8s config`

Сохранить его в файл для использования в kubectl или переноса на другой ПК:

`microk8s config > ~/.kube/config`

Установка kubectl:

`curl -LO "https://dl.k8s.io/release/$(curl -L -s https://dl.k8s.io/release/stable.txt)/bin/linux/amd64/kubectl"`

или
`curl -LO "https://dl.k8s.io/release/v1.36.0/bin/linux/amd64/kubectl"`
`chmod +x kubectl`
`install -o root -g root -m 0755 kubectl /usr/local/bin/kubectl`

Проверить подключение к кластеру:

`kubectl cluster-info`

`kubectl get nodes`

Проброс порта для подключения (0.0.0.0 с любого адреса):

`kubectl -n kubernetes-dashboard port-forward --address 0.0.0.0 svc/kubernetes-dashboard-kong-proxy 8443:443`

Взять токен для входа в Dashboard (команда из установки плагина):

`microk8s kubectl describe secret -n kube-system microk8s-dashboard-token`

Или сгенерировать токен:

`microk8s kubectl create token default`