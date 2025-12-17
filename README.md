# PoC Kong Ingress Controller com Gateway API

> TL;DR: Esta PoC demonstra como expor uma aplicação HTTP no Kubernetes usando Kong Gateway + Kong Ingress Controller integrados ao Gateway API, de forma declarativa e alinhada ao modelo moderno de roteamento L4/L7 do Kubernetes.

Antes de iniciar a POC, irei explicar os dois principais componentes que iremos utilizar **Kong Ingress Controller** e **Gateway API**.

### Gateway API

<p align="center"><img src="img/logo-text-horizontal.png" width="300" alt="Kong logo" /></p>

**Gateway API** é um projeto oficial do Kubernetes voltado para roteamento de tráfego nas camadas 4 (TCP/UDP) e 7 (HTTP/HTTPS) dentro do Kubernetes. Ele representa a próxima geração das APIs de Ingress, Balanceamento de Carga e Service Mesh no Kubernetes. Desde o início, foi projetado para ser genérico, expressivo e orientado a papéis (role-oriented).

Em vez de um único recurso Ingress, o Gateway API introduz recursos como GatewayClass, Gateway e HTTPRoute/GRPCRoute/TCPRoute, permitindo separar responsabilidades entre times de plataforma, rede e aplicação.

Ele permite que diferentes implementações (como Kong, Envoy, GKE Gateway, etc.) usem a mesma especificação, padronizando como o tráfego entra e é roteado dentro do cluster, facilitando portabilidade e interoperabilidade entre provedores.

<p align="center"><img src="img/httproute-basic-example.svg" width="4500" alt="Kong logo" /></p>
Exemplo alto nível do funcionamento do Gateway API


### Kong Ingress Controller (KIC)

<p align="center"><img src="img/kong.png" width="300" alt="Kong logo" /></p>

O Kong Ingress Controller (KIC) é o controlador oficial do Kong para Kubernetes, responsável por "traduzir" recursos declarativos do cluster — como GatewayClass, Gateway e HTTPRoute do Gateway API — em configuração prática do Kong Gateway, garantindo que o tráfego HTTP/TCP/UDP seja roteado conforme definido no YAML do Kubernetes.​

O KIC observa continuamente o API Server do Kubernetes e reconcilia o estado desejado dos objetos com a configuração real do Kong Gateway, criando, atualizando ou removendo rotas, upstreams e plugins automaticamente, sem intervenção manual.​

Para usar o Gateway API, basta definir uma GatewayClass apontando para o controlador do KIC (com o nome konghq.com/kic-gateway-controller), criar um Gateway com listeners (ex: HTTP na porta 80) e HTTPRoutes que referenciem serviços de backend; o KIC então gera e aplica toda a configuração no Kong, permitindo um fluxo de tráfego totalmente declarativo e integrado ao Kubernetes.

### Arquitetura lógica
Para uma melhor compreensão do funcionamento, segue a arquitetura lógica que será realizada aqui na POC.

![](img/diagram-poc.drawio.svg)

Fluxo da requisição:

- O cliente envia uma requisição para rota-green.localhost na porta 80/443, que chega ao Service kong-proxy (LoadBalancer/NodePort) na borda do cluster.
- O Service kong-proxy encaminha o tráfego para o Pod do Kong, onde o container kong-proxy (data plane) aplica a configuração que o KIC gerou a partir dos objetos Gateway API (GatewayClass, Gateway, HTTPRoute).
- Com base no HTTPRoute rota-green-route, o kong-proxy roteia a requisição para o Service rota-green-svc, que por sua vez entrega a requisição para um dos Pods do Deployment rota-green, respondendo de volta ao cliente pelo mesmo caminho inverso.


### POC
Provisionando os componentes necessários

1. Criar os CRDs do Gateway API no cluster Kubernetes

```bash
kubectl apply -f https://github.com/kubernetes-sigs/gateway-api/releases/download/v1.4.1/standard-install.yaml
```

Preparando o Gateway API para o KIC.
2. Crie `GatewayClass` referenciando o Kong.

```yaml
---
apiVersion: gateway.networking.k8s.io/v1
kind: GatewayClass
metadata:
  name: kong
  annotations:
    konghq.com/gatewayclass-unmanaged: 'true'
spec:
  controllerName: konghq.com/kic-gateway-controller
```

3. Crie `Gateway` referenciando o `gatewayClassName` criado anteriormente.

```yaml
---
apiVersion: gateway.networking.k8s.io/v1
kind: Gateway
metadata:
  name: kong
spec:
  gatewayClassName: kong
  listeners:
  - name: proxy
    port: 80
    protocol: HTTP
    allowedRoutes:
      namespaces:
        from: All
```

4. Instale o Kong Ingress Controller no cluster Kubernetes utilizando `Helm`

```
helm repo add kong https://charts.konghq.com
helm repo update
helm install kong kong/kong --namespace kong --create-namespace --set ingressController.enabled=true --set gateway.enabled=true
```

Checando os componêntes criados:

```shell
kubectl get all -n kong
NAME                             READY   STATUS    RESTARTS   AGE
pod/kong-kong-7767555786-rgmmb   2/2     Running   0          3h44m

NAME                                   TYPE           CLUSTER-IP      EXTERNAL-IP   PORT(S)                         AGE
service/kong-kong-manager              NodePort       10.98.234.46    <none>        8002:32557/TCP,8445:31281/TCP   3h44m
service/kong-kong-metrics              ClusterIP      10.106.185.6    <none>        10255/TCP,10254/TCP             3h44m
service/kong-kong-proxy                LoadBalancer   10.108.248.87   localhost     80:32720/TCP,443:32168/TCP      3h44m
service/kong-kong-validation-webhook   ClusterIP      10.96.208.47    <none>        443/TCP                         3h44m

NAME                        READY   UP-TO-DATE   AVAILABLE   AGE
deployment.apps/kong-kong   1/1     1            1           3h44m

NAME                                   DESIRED   CURRENT   READY   AGE
replicaset.apps/kong-kong-7767555786   1         1         1       3h44m
```

#### Entendendo cada recurso criado:

- **pod/kong-kong-7767555786-rgmmb:** Pod que executa o Kong Gateway (proxy) e o Kong Ingress Controller no namespace kong, processando tráfego e configuração.
- **service/kong-kong-manager:** Service NodePort que expõe a interface de administração e a API de Admin do Kong (portas 8002/8445) para operadores acessarem o gateway.
- **service/kong-kong-metrics:** Service ClusterIP interno usado para expor endpoints de métricas e health do Kong/KIC para ferramentas de observabilidade.
- **service/kong-kong-proxy:** Service LoadBalancer que expõe externamente o proxy do Kong nas portas 80/443, recebendo o tráfego de clientes e encaminhando para os pods.
- **service/kong-kong-validation-webhook:** Service ClusterIP que atende o webhook de validação usado pelo controlador para validar recursos/CRDs relacionados ao Kong antes de serem aplicados.
- **deployment.apps/kong-kong:** Deployment que gerencia a versão e o número de réplicas dos pods do Kong, garantindo que haja sempre pelo menos uma instância saudável.
- **replicaset.apps/kong-kong-7767555786:** ReplicaSet criado pelo Deployment para manter a quantidade desejada de pods kong-kong em execução no cluster.

5. Após a criação do KIC, crie a rota no HTTPRoute para a aplicação `route-green` quando a requisição tiver origem da url http://rota-green.localhost, ele irá rotear para o micro serviço `rota-green`, neste manifesto também será criado o `Service`, `Deployment`, e `namespace` necessários para a aplicação.

```yaml
---
apiVersion: gateway.networking.k8s.io/v1
kind: HTTPRoute
metadata:
  name: rota-blue-route
  namespace: rota-blue
spec:
  hostnames:
  - rota-blue.localhost
  parentRefs:
  - name: kong
    namespace: kong
  rules:
  - matches:
    - path:
        type: PathPrefix
        value: /
    backendRefs:
    - name: rota-blue-svc
      port: 8080
---
apiVersion: v1
kind: Service
metadata:
  name: rota-blue-svc
  namespace: rota-blue
spec:
  selector:
    app: rota-blue
  ports:
  - protocol: TCP
    port: 8080
    targetPort: 80
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: rota-blue-deployment
  namespace: rota-blue
spec:
  replicas: 2
  selector:
    matchLabels:
      app: rota-blue
  template:
    metadata:
      labels:
        app: rota-blue
    spec:
      containers:
      - name: rota-blue-container
        image: gersontpc/rota-blue:v1.0.0
        resources:
          requests:
            memory: "64Mi"
            cpu: "250m"
          limits:
            memory: "128Mi"
            cpu: "500m"
        ports:
        - containerPort: 80
---
apiVersion: v1
kind: Namespace
metadata:
  name: rota-blue
---
```

Execute o comando para aplicar o manifesto:

```bash
kubectl apply -f manifests/rota-green.yaml
```
6. Repita o mesmo processo para criar os recursos da aplicação blue

```bash
kubectl apply -f manifests/rota-blue.yaml
```

7. Para validar o funcionamento acesse o browser e digite a rota http://rota-blue.localhost

![](img/rota-blue.png)

Sucesso! requisição roteada para a aplicação `rota-blue`! 😀

8. Agora acesse a rota http://rota-green.localhost

![](img/rota-green.png)

Sucesso! requisição roteada para a aplicação `rota-green`! 😃


## Conclusão

A PoC teve como objetivo validar, na prática, como expor aplicações HTTP em Kubernetes usando Kong Gateway + Kong Ingress Controller integrados ao Gateway API de forma totalmente declarativa. Ela demonstra que é possível padronizar o roteamento L4/L7 usando recursos nativos do Kubernetes (GatewayClass, Gateway, HTTPRoute), evitando configurações manuais acopladas ao proxy e facilitando a colaboração entre times de plataforma e produto. Além disso, mostra como um único gateway pode orquestrar múltiplas rotas e aplicações (rota-blue, rota-green) com simplicidade operacional, observabilidade nativa e caminho claro para evoluir o mesmo modelo em ambientes de produção mais complexos.

### Próximos passos de evolução da POC
- Utilizar o AWS Load Balancer Controller + Target Group Binding para integrar com ALB/NLB.

## Referências:

- [Gateway API](https://gateway-api.sigs.k8s.io/)
- [Kong Ingress Controller](https://github.com/Kong/kubernetes-ingress-controller)
- [Kong KIC Charts](https://github.com/Kong/charts)
