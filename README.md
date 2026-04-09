# hml-ms-tickets — OpenShift Pipeline Setup

Setup do projeto **hml-ms-tickets** no OpenShift com pipeline Tekton.

## Dados do Projeto

| Campo | Valor |
|---|---|
| Ambiente | `hml` |
| Artefato | `ms-tickets` |
| Projeto (namespace) | `hml-ms-tickets` |
| Repositório | `https://repositorio.equatorial.corp/equatorial/delfos/ms-tickets` |
| Cluster | `delfos-prd.9vuj.p2.openshiftapps.com` |

## Setup Rápido

```bash
# 1. Faça login no cluster
oc login https://api.delfos-prd.9vuj.p2.openshiftapps.com:6443

# 2. Execute o script de setup
chmod +x setup.sh
./setup.sh
```

## Setup Manual (passo a passo)

```bash
# Selecionar projeto
oc project hml-ms-tickets

# Aplicar permissões
oc apply -f manifests/role-binding.yaml -n hml-ms-tickets

# Criar secret Git
oc apply -f manifests/git-auth-secret.yaml -n hml-ms-tickets

# Linkar secret com pipeline
oc secrets link pipeline git-auth-secret-ms-tickets --for=pull,mount -n hml-ms-tickets

# Aplicar triggers (webhook)
oc apply -f manifests/trigger.yaml -n hml-ms-tickets

```

## Webhook (HML)

Configure o webhook no repositório Git:

| Campo | Valor |
|---|---|
| URL | `http://el-hml-ms-tickets.apps.delfos-prd.9vuj.p2.openshiftapps.com` |
| Evento | Push Events |
| Filtro | Regular Expression: `^homolog$` |
| SSL | ⚠️ **Desmarcar** verificação HTTPS/SSL |


## Arquivos

```
├── setup.sh                          # Script automatizado (todos os oc commands)
├── manifests/
│   ├── git-auth-secret.yaml          # Secret de autenticação Git para Tekton
│   ├── role-binding.yaml             # Permissão registry-editor para pipeline
│   ├── app-secrets.yaml              # Secrets da aplicação (variáveis de ambiente)
│   └── trigger.yaml                  # EventListener + TriggerTemplate (webhook)
└── README.md
```
