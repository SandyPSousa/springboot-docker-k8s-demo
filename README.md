# Spring Boot REST API - Itens (Docker + Kubernetes)

Aplicação simples em **Spring Boot** com 5 endpoints REST, empacotada em **Docker** e implantada no **Minikube (Kubernetes)**.

---

## Tecnologias

* Java 17
* Spring Boot 3.5.7
* Maven
* Docker
* Kubernetes / Minikube

---

##  Endpoints

| Método | Endpoint            | Descrição                            |
| ------ | ------------------- | ------------------------------------ |
| GET    | `/api/items`        | Lista todos os itens                 |
| GET    | `/api/items/{id}`   | Retorna um item por ID               |
| POST   | `/api/items`        | Cria um novo item                    |
| PUT    | `/api/items/{id}`   | Atualiza um item existente           |
| DELETE | `/api/items/{id}`   | Remove um item                       |
| GET    | `/api/items/health` | Retorna “OK” se o app estiver online |

---

## Docker

**Build da imagem:**

```bash
docker build -t springboot-app:1.0 .
```

**Executar localmente:**

```bash
docker run -d -p 8080:8080 springboot-app:1.0
```

**Testar:**

```
http://localhost:8080/api/items/health
```

---

## Kubernetes (Minikube)

**Carregar imagem e aplicar manifests:**

```bash
minikube image load springboot-app:1.0
kubectl apply -f k8s/app-deployment.yaml
kubectl apply -f k8s/app-service.yaml
```

**Acessar aplicação:**

```bash
minikube service springboot-service --url
```

---

---

