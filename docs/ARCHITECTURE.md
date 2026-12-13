# Arquitetura Técnica — bird

> **Versão:** `1.0.0` | **Stack Principal:** `Python + TypeScript`

## 1. Visão Topológica

```mermaid
flowchart TB
    USER["Usuário / Cliente / API"]
    subgraph CORE["bird (Python + TypeScript)"]
        _referencias["_referencias (94 arq.)"]
        backend["backend (40 arq.)"]
        Bird_login["Bird_login (78 arq.)"]
        fastapi_service["fastapi_service (10 arq.)"]
        frontend["frontend (111 arq.)"]
        gaia["gaia (4 arq.)"]
        heimdall["heimdall (15 arq.)"]
        iris["iris (20 arq.)"]
        logs["logs (1 arq.)"]
        mercurio["mercurio (5 arq.)"]
    end
    USER --> _referencias
    _referencias --> backend
    backend --> Bird_login
    Bird_login --> fastapi_service
    fastapi_service --> frontend
    frontend --> gaia
    gaia --> heimdall
    heimdall --> iris
    iris --> logs
    logs --> mercurio
    subgraph INFRA["Dados, Mensageria & IA"]
        PG["PostgreSQL / pgvector"]
        REDIS["Redis Cache / PubSub"]
        GEMINI["Google Gemini API"]
    end
    zios -.-> PG
    zios -.-> REDIS
    zios -.-> GEMINI
```

## 2. Responsabilidade dos Módulos

### `_referencias/`
- **Arquivos mapeados:** 94
- **Container próprio (Dockerfile):** Não
- **Propósito identificado:** Módulo `_referencias`

### `backend/`
- **Arquivos mapeados:** 40
- **Container próprio (Dockerfile):** Sim
- **Propósito identificado:** Módulo `backend`

### `Bird_login/`
- **Arquivos mapeados:** 78
- **Container próprio (Dockerfile):** Não
- **Propósito identificado:** Módulo `Bird_login`

### `docs/`
- **Arquivos mapeados:** 3
- **Container próprio (Dockerfile):** Não
- **Propósito identificado:** Módulo `docs`

### `fastapi_service/`
- **Arquivos mapeados:** 10
- **Container próprio (Dockerfile):** Não
- **Propósito identificado:** Módulo `fastapi_service`

### `frontend/`
- **Arquivos mapeados:** 111
- **Container próprio (Dockerfile):** Sim
- **Propósito identificado:** Welcome to your Lovable project

### `gaia/`
- **Arquivos mapeados:** 4
- **Container próprio (Dockerfile):** Não
- **Propósito identificado:** Post domain package.

### `heimdall/`
- **Arquivos mapeados:** 15
- **Container próprio (Dockerfile):** Não
- **Propósito identificado:** Heimdall: camada central de segurança para Lyv e projetos relacionados.

### `iris/`
- **Arquivos mapeados:** 20
- **Container próprio (Dockerfile):** Sim
- **Propósito identificado:** Módulo `iris`

### `logs/`
- **Arquivos mapeados:** 1
- **Container próprio (Dockerfile):** Não
- **Propósito identificado:** Módulo `logs`

### `mercurio/`
- **Arquivos mapeados:** 5
- **Container próprio (Dockerfile):** Sim
- **Propósito identificado:** 🛰️ Mercurio (Hub de Distribuição PentaIA)

### `scripts/`
- **Arquivos mapeados:** 1
- **Container próprio (Dockerfile):** Não
- **Propósito identificado:** Módulo `scripts`

### `services/`
- **Arquivos mapeados:** 1
- **Container próprio (Dockerfile):** Não
- **Propósito identificado:** Módulo `services`

### `tas/`
- **Arquivos mapeados:** 39
- **Container próprio (Dockerfile):** Sim
- **Propósito identificado:** TAS - Thalamus Accumbens SARA System

### `templates/`
- **Arquivos mapeados:** 71
- **Container próprio (Dockerfile):** Não
- **Propósito identificado:** Módulo `templates`

### `user_data/`
- **Arquivos mapeados:** 2
- **Container próprio (Dockerfile):** Não
- **Propósito identificado:** Módulo `user_data`

### `utils/`
- **Arquivos mapeados:** 2
- **Container próprio (Dockerfile):** Não
- **Propósito identificado:** Módulo `utils`

### `zios/`
- **Arquivos mapeados:** 50
- **Container próprio (Dockerfile):** Sim
- **Propósito identificado:** ZIOS - Proactive Intelligence

## 3. Superfícies de Integração

- **Rotas HTTP mapeadas:** 6
- **Subcomandos CLI mapeados:** 0
- **Variáveis de ambiente detectadas:** 3

*Mantido pelo Agente CLIO (`Pantheon IO · penta-spec-cli`).*
