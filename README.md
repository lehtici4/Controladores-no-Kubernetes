# Controladores no Kubernetes

Práticas de Kubernetes da disciplina de DevSecOps (PUCPR, 2026). São duas atividades seguidas: primeiro um Pod solto exposto por um Service, depois o mesmo tipo de aplicação gerenciada por um Deployment, pra ver na prática o que o controlador faz por você.

```
pod-e-service/   formativa de 30/04 - Pod + Service NodePort
deployment/      aula de 06/05 - Deployment, escala e rolling update
```

## 30/04 - Pod + Service

Um pod do nginx com o label `integrante: leticia-vieira-leite` e um Service NodePort que encontra o pod por esse label.

```bash
kubectl apply -f pod-e-service/
kubectl describe pod pod-30-04
kubectl describe service svc-30-04
# http://<ip-do-nó>:30001
```

Na entrega original eu tinha colocado `containerPort: 8080` no pod, mas o nginx escuta na 80. Funcionava mesmo assim porque o `containerPort` é só informativo e o `targetPort` do Service já apontava pra 80. Deixei os dois iguais pra não confundir.

O problema de um pod assim é que, se ele morrer, ninguém sobe outro no lugar. É isso que a aula seguinte resolve.

## 06/05 - Deployment

```bash
# 1. instanciar e descrever
kubectl apply -f deployment/deploy.yaml
kubectl describe deploy meu-deploy

# expor com NodePort
kubectl apply -f deployment/service.yaml
# http://<ip-do-nó>:30080

# 3. escalar
kubectl scale deploy meu-deploy --replicas=10
kubectl get pods -l app=web-custom
kubectl scale deploy meu-deploy --replicas=5

# 4. atualizar a imagem
kubectl set image deploy/meu-deploy web=hrchlhck/web-custom:1.1
kubectl rollout status deploy/meu-deploy
```

### Por que a página muda quando atualizo o navegador? (2.3)

O Service não manda tudo pro mesmo pod. Ele tem 5 pods iguais atrás dele (todos com `app: web-custom`) e distribui as conexões entre eles. Cada atualização pode cair num pod diferente, e a página mostra qual pod respondeu. A aplicação é a mesma, quem responde é que muda.

### Qual estratégia de atualização foi usada? (4.3)

`RollingUpdate`, definida no `strategy` do YAML. Quando a imagem muda pra `1.1`, o Deployment cria um ReplicaSet novo e vai trocando os pods aos poucos:

- `maxSurge: 1` deixa existir no máximo 1 pod a mais que o número de réplicas durante a troca;
- `maxUnavailable: 1` deixa no máximo 1 pod fora do ar por vez;
- `minReadySeconds: 10` faz cada pod novo ficar 10 s pronto antes de contar como disponível.

Resultado: a aplicação não sai do ar durante a atualização, e por alguns segundos você pode ver a versão antiga e a nova ao mesmo tempo dependendo do pod que responde. O ReplicaSet antigo fica guardado (até 5, por causa do `revisionHistoryLimit`), então dá pra voltar com `kubectl rollout undo deploy/meu-deploy`.
