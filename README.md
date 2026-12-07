# Deploy de Aplicação Fullstack em Kubernetes (Kind)

## Integrantes da Equipe
- [Seu Nome Completo]
- [Nome do Integrante 2 (se houver)]

## Objetivo
Realizar o deploy completo de uma aplicação fullstack (**React + Flask + PostgreSQL**) em um cluster Kubernetes local (`kind`), garantindo alta disponibilidade, separação de ambientes via namespaces, configuração desacoplada com ConfigMap e Secrets, persistência de dados em volume dedicado e exposição externa via NGINX Ingress Controller.

## Arquitetura
A aplicação é dividida em dois namespaces isolados dentro do cluster:

- **Namespace `database`:** executa o PostgreSQL em um `StatefulSet`, exposto internamente por um `Service` (`ClusterIP`), com credenciais injetadas via `Secret` e dados persistidos em um `PersistentVolumeClaim` (`postgres-pvc`).
- **Namespace `app`:**
  - **Backend (Flask):** `Deployment` com 2 réplicas, `readinessProbe`/`livenessProbe`, `Service` (`ClusterIP`), variáveis de configuração via `ConfigMap` e credenciais via `Secret`. Conecta-se ao banco via DNS interno (`postgres-service.database.svc.cluster.local`).
  - **Frontend (React):** `Deployment` com 2 réplicas, `readinessProbe`/`livenessProbe` e `Service` (`ClusterIP`), compilado com `VITE_API_URL=` vazio para consumir a API pelo mesmo domínio do Ingress.
- **NGINX Ingress Controller:** recebe o tráfego externo na porta `80` e roteia `/` para o `frontend-service` e `/api` para o `backend-service`.

### Imagens no Docker Hub
- **Frontend:** `https://hub.docker.com/r/<seu-usuario>/projeto01-frontend`
- **Backend:** `https://hub.docker.com/r/<seu-usuario>/projeto01-backend`

## Pré-requisitos
- Docker
- `kind`
- `kubectl`

## Como Executar o Deploy

### 1. Criar o cluster `kind`

```bash
kind create cluster --name projeto-k8s --config kind-config.yaml
```

### 2. Instalar o NGINX Ingress Controller

```
kubectl apply -f [https://raw.githubusercontent.com/kubernetes/ingress-nginx/main/deploy/static/provider/kind/deploy.yaml](https://raw.githubusercontent.com/kubernetes/ingress-nginx/main/deploy/static/provider/kind/deploy.yaml)

kubectl wait --namespace ingress-nginx \
  --for=condition=ready pod \
  --selector=app.kubernetes.io/component=controller \
  --timeout=90s
```

### 3. Aplicar os manifestos da aplicação

```
kubectl apply -f namespace.yaml
kubectl apply -f database/
kubectl apply -f backend/
kubectl apply -f frontend/ 
kubectl apply -f ingress/
```

### 4. Verificar status dos recursos

```
kubectl get pods,pvc,svc -n database
kubectl get pods,svc,ingress -n app
```

## Acesso à Aplicação
Sob status de `Running` dos Pods:
- **Frontend:** `http://localhost`
- **Backend:** `http://localhost/api/mensagens`

## Teste de Persistência
Para validar que os dados sobrevivem a reinícios:

```
kubectl delete pod postgres-0 -n database
kubectl get pods -n database -w
```
Sob status de `Running` do pod:

```
curl http://localhost/api/mensagens
```


