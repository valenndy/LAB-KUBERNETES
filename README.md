# Kubernetes Demo: 4 Deployments + 4 Servicios

Este proyecto demuestra cómo desplegar **4 aplicaciones en Kubernetes** con diferentes tipos de servicios (ClusterIP, NodePort, LoadBalancer, Ingress) usando la terminal en **GitHub Codespaces**.

---

## 📌 Objetivos del proyecto
- Crear **4 Deployments** (cada uno con una imagen distinta de Docker Hub).
- Asociar a cada Deployment un **Service** de tipo diferente:
  - `ClusterIP`
  - `NodePort`
  - `LoadBalancer`
  - `Ingress`
- Probar la accesibilidad de cada aplicación desde el clúster y externamente.

---

## 🛠️ Entorno
- **Plataforma:** GitHub Codespaces  
- **Orquestador:** Kubernetes (kubectl configurado)  
- **Cluster local:** Basado en `minikube`/`kind` (LoadBalancer puede quedar en `<pending>` en local).  

---

## 🚀 Paso a paso

### 1️⃣ Verificar entorno
kubectl version --client
kubectl config current-context
kubectl get nodes -o wide

2️⃣ Crear los Deployments

Se usarán imágenes diferentes para cada aplicación:

`kubectl create deployment app-clusterip     --image=nginx:stable`
`kubectl create deployment app-loadbalancer  --image=httpd:2.4`
`kubectl create deployment app-nodeport      --image=k8s.gcr.io/echoserver:1.10`
`kubectl create deployment app-ingress       --image=nginxdemos/hello:latest`


Opcional: escalar réplicas

`kubectl scale deployment app-clusterip --replicas=2`
`kubectl scale deployment app-loadbalancer --replicas=2`
`kubectl scale deployment app-ingress --replicas=2`

3️⃣ Crear los Servicios

Cada deployment tendrá su propio Service.

ClusterIP
`kubectl expose deployment app-clusterip \
  --name=app-clusterip-svc --type=ClusterIP --port=80 --target-port=80`

LoadBalancer
`kubectl expose deployment app-loadbalancer \
  --name=app-loadbalancer-svc --type=LoadBalancer --port=80 --target-port=80`

NodePort
`kubectl expose deployment app-nodeport \
  --name=app-nodeport-svc --type=NodePort --port=80 --target-port=8080`

Service para Ingress
`kubectl expose deployment app-ingress \
  --name=app-ingress-svc --type=ClusterIP --port=80 --target-port=80`

4️⃣ Instalar Ingress Controller

Necesario para que el Ingress funcione. Se recomienda NGINX Ingress Controller:

`kubectl apply -f https://raw.githubusercontent.com/kubernetes/ingress-nginx/main/deploy/static/provider/cloud/deploy.yaml
kubectl get pods -n ingress-nginx`


En minikube: ejecutar en otra terminal minikube tunnel para que el LoadBalancer y el Ingress reciban IPs.

5️⃣ Crear el recurso Ingress

Archivo: app-ingress.yaml

apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: app-ingress-rule
  annotations:
    nginx.ingress.kubernetes.io/rewrite-target: /
spec:
  ingressClassName: nginx
  rules:
  - host: app-ingress.local
    http:
      paths:
      - path: /
        pathType: Prefix
        backend:
          service:
            name: app-ingress-svc
            port:
              number: 80


Aplicar:

kubectl apply -f app-ingress.yaml

✅ Verificación
Listar recursos
`kubectl get all`
`kubectl get svc`
`kubectl get ingress`

Probar cada servicio
ClusterIP
`kubectl port-forward svc/app-clusterip-svc 8081:80`
`curl http://127.0.0.1:8081/`

NodePort
`kubectl get svc app-nodeport-svc`
`# ejemplo: puerto asignado 30080`
`kubectl get nodes -o wide`
`curl http://<NODE_IP>:30080/`


En Minikube:

`curl http://$(minikube ip):$(kubectl get svc app-nodeport-svc -o jsonpath='{.spec.ports[0].nodePort}')`

LoadBalancer
`kubectl get svc app-loadbalancer-svc`


Si aparece EXTERNAL-IP:

`curl http://<EXTERNAL-IP>/`


Si está <pending> en local: usar port-forward

`kubectl port-forward svc/app-loadbalancer-svc 8083:80
curl http://127.0.0.1:8083/`

Ingress

Port-forward al controller:

`kubectl port-forward svc/ingress-nginx-controller 8080:80 -n ingress-nginx
curl -H "Host: app-ingress.local" http://127.0.0.1:8080/`
