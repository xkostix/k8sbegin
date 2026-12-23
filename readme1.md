```apt install -y snapd
snap install snapd
snap install microk8s --classic
mkdir -p ~/.kube
microk8s status --wait-ready```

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