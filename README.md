# Prática de Kubernetes: Pods, ReplicaSets e Deployments

Este repositório reúne minhas anotações, manifestos e evidências de uma aula prática sobre os conceitos básicos do Kubernetes, rodando tudo localmente no Windows (WSL2) com Minikube e kubectl.

## Ambiente utilizado
- Cluster local: Minikube (nó `control-plane`, IP interno `192.168.49.2`)
- Versão do Kubernetes: `v1.37.0`
- Sistema operacional do nó: Debian GNU/Linux 12 (bookworm) / WSL2
- Container Runtime: `containerd://2.3.4`
- CLI: `kubectl` (com o alias `alias k=kubectl` para agilizar os comandos)

## Comandos de inspeção e Dashboard
Comecei validando o contexto ativo, subindo o dashboard do Minikube (`minikube dashboard`) e inspecionando os nós do cluster:

```bash
kubectl config current-context
minikube dashboard
kubectl get nodes -o wide
kubectl get pods
```

![Inspeção inicial do cluster e Minikube Dashboard](images/01-inspecao-minikube.png)

## O que fiz na prática

### 1. Pods
- Criei o arquivo `manifests/pod.yaml` usando a imagem `nginx:1.14` e subi com `kubectl apply -f manifests/pod.yaml`.
- Testei alterar a versão da imagem mantendo o mesmo nome no manifesto: em vez de criar um novo, o Kubernetes atualiza o mesmo Pod.
- Depois criei o `manifests/pod2.yaml` com a imagem `nginx:1.29` para rodar em paralelo.
- Para limpar os testes, usei `kubectl delete pod <nome>` (ou a forma curta `kubectl delete po <nome>`).

### 2. ReplicaSet (`frontend`)
- Subi um ReplicaSet com 3 réplicas e `matchLabels` (`manifests/replicaset.yaml`) e listei com `kubectl get rs`.
- No primeiro teste, com uma imagem indisponível, os Pods ficaram com status `ImagePullBackOff` e `ErrImagePull`. Após corrigir a imagem para `nginx` e recriar o recurso, os 3 Pods subiram normalmente (`Running`).
- Para validar a autorrecuperação na prática, deletei manualmente um dos Pods (`kubectl delete po frontend-8ch8t`). Ao consultar com `kubectl get po` logo em seguida, um novo Pod (`frontend-fjdk8`) já havia sido criado automaticamente para manter as 3 réplicas.

### 3. Deployment (`nginx-deployment`)
- Removi o ReplicaSet anterior e passei a gerenciar as instâncias via Deployment (`manifests/deployment.yaml`, com 3 réplicas e imagem `nginx:1.14.2`, porta `80/TCP`).
- Verifiquei a estratégia configurada de `RollingUpdate` (`25% max unavailable, 25% max surge`) e os eventos de escalonamento pelo `kubectl describe`:

```bash
kubectl apply -f manifests/deployment.yaml
kubectl get deployment -o wide
kubectl describe deployment nginx-deployment
```

![ReplicaSet e criação do Deployment](images/02-replicaset-e-deployment.png)

![Detalhes do nginx-deployment com kubectl describe](images/03-describe-deployment.png)

- Por fim, atualizei a imagem para `nginx:1.29.4` e reapliquei o manifesto para observar a substituição gradual dos Pods sem indisponibilidade.

## Próximos passos
- Reforçar minha base em Linux e Docker.
- Seguir praticando localmente no Minikube ou Kind antes de ir para serviços gerenciados na nuvem (como o EKS, onde é fácil gerar custo sem querer).
- Começar a estudar a arquitetura interna do cluster.
