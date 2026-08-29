# Deploy Kubernetes DIO — Docker + GCP

Projeto desenvolvido para o desafio da DIO de criação de um pipeline de deploy com **Docker**, **Kubernetes** e **Google Cloud Platform (GCP)**.

## Objetivo

Automatizar o fluxo:

```text
Código-fonte
   ↓
Cloud Build
   ↓
Docker Build
   ↓
Artifact Registry
   ↓
Google Kubernetes Engine (GKE)
   ↓
Deployment + Service LoadBalancer
```

## Tecnologias

- HTML, CSS e JavaScript
- Nginx
- Docker
- Kubernetes
- Google Artifact Registry
- Google Kubernetes Engine (GKE)
- Google Cloud Build

## Estrutura

```text
Deploy-Kubernetes-DIO/
├── app/
│   ├── Dockerfile
│   ├── index.html
│   ├── style.css
│   └── script.js
├── k8s/
│   ├── deployment.yaml
│   └── service.yaml
├── cloudbuild.yaml
├── .dockerignore
├── .gitignore
└── README.md
```

## Executar localmente

Crie a imagem:

```bash
docker build -t dio-kubernetes-app ./app
```

Execute o container:

```bash
docker run -d --name dio-kubernetes-app -p 8080:80 dio-kubernetes-app
```

Acesse:

```text
http://localhost:8080
```

## Kubernetes

Para um teste manual, aplique os manifests:

```bash
kubectl apply -f k8s/
```

Verifique:

```bash
kubectl get deployments
kubectl get pods
kubectl get services
```

O serviço `dio-web-service` é do tipo `LoadBalancer`, permitindo que o provedor de nuvem disponibilize um IP externo.

## Pipeline no Google Cloud Build

O arquivo `cloudbuild.yaml` executa automaticamente:

1. build da imagem Docker;
2. envio da imagem para o Artifact Registry;
3. aplicação dos manifests no GKE;
4. atualização do Deployment para a nova imagem;
5. acompanhamento do rollout.

### Substituições utilizadas

- `_REGION`: região do Artifact Registry;
- `_REPOSITORY`: repositório do Artifact Registry;
- `_CLUSTER`: nome do cluster GKE;
- `_ZONE`: zona do cluster.

Exemplo:

```bash
gcloud builds submit \
  --config cloudbuild.yaml \
  --substitutions=_REGION=us-central1,_REPOSITORY=dio-images,_CLUSTER=dio-cluster,_ZONE=us-central1-a
```

## Recursos necessários no GCP

Antes do deploy, é necessário possuir:

- um projeto no Google Cloud;
- um repositório no Artifact Registry;
- um cluster GKE;
- Cloud Build API habilitada;
- Kubernetes Engine API habilitada;
- permissões adequadas para a conta de serviço do Cloud Build.

## Referência

Projeto criado a partir da proposta do desafio da DIO de deploy de aplicações em Kubernetes utilizando Docker e Google Cloud Platform.
