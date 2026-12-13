# bird

> *Integrante do ecossistema **MultiVerso IO · IO Santos Group** — documentação técnica mantida pelo **Agente CLIO** (`Pantheon IO · penta-spec-cli`).*

<div align="center">

**Projeto de software bird estruturado e documentado automaticamente pelo Agente CLIO.**

![Version](https://img.shields.io/badge/version-1.0.0-4f46e5)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?logo=css3&logoColor=white)
![Django](https://img.shields.io/badge/Django-092E20?logo=django&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-Compose-2496ED?logo=docker&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white)
![Gemini](https://img.shields.io/badge/Google_GenAI-Gemini_2.5-4285F4?logo=google&logoColor=white)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-ES2023-F7DF1E?logo=javascript&logoColor=black)
![Node.js](https://img.shields.io/badge/Node.js-20+-339933?logo=node.js&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white)
![Pydantic](https://img.shields.io/badge/Pydantic-v2-E92063?logo=pydantic&logoColor=white)
![Pytest](https://img.shields.io/badge/Pytest-Tested-0A9EDC?logo=pytest&logoColor=white)
![Python](https://img.shields.io/badge/Python-3.11+-3776AB?logo=python&logoColor=white)
![React](https://img.shields.io/badge/React-18+-61DAFB?logo=react&logoColor=black)
![Redis](https://img.shields.io/badge/Redis-DC382D?logo=redis&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-06B6D4?logo=tailwindcss&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-5+-3178C6?logo=typescript&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-646CFF?logo=vite&logoColor=white)
![CLIO](https://img.shields.io/badge/CLIO_Docs-Pantheon_IO-059669)

</div>

---

## 📖 Sumário

- [Visão Geral](#-visão-geral)
- [Arquitetura & Fluxo](#-arquitetura--fluxo)
- [Stack & Tecnologias Reais](#-stack--tecnologias-reais)
- [Estrutura de Pastas](#-estrutura-de-pastas)
- [Endpoints HTTP Detectados](#-endpoints-http-detectados)
- [Variáveis de Ambiente](#-variáveis-de-ambiente)
- [Documentação Completa (`docs/`)](#-documentação-completa-docs)
- [Como Executar Localmente](#-como-executar-localmente)
- [Testes & Qualidade](#-testes--qualidade)

---

## 🌟 Visão Geral

Projeto de software bird estruturado e documentado automaticamente pelo Agente CLIO.

| Dimensão | Estado Mapeado no Repositório |
| :--- | :--- |
| **Stack Principal** | `Python + TypeScript` |
| **Versão** | `1.0.0` |
| **Base de Código** | `496` arquivo(s)-fonte · `13` arquivo(s) de teste |
| **Containerização** | Docker Compose + Dockerfiles disponíveis |
| **Endpoints / Scripts** | `6` rota(s) HTTP · `0` script(s) · `0` comando(s) CLI |

---

## 🏗️ Arquitetura & Fluxo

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

---

## 🛠️ Stack & Tecnologias Reais

| Categoria / Tecnologia | Status no Repositório |
| :--- | :--- |
| **CSS3** | Detectado nos manifestos e código-fonte real |
| **Django** | Detectado nos manifestos e código-fonte real |
| **Docker** | Detectado nos manifestos e código-fonte real |
| **FastAPI** | Detectado nos manifestos e código-fonte real |
| **Google GenAI** | Detectado nos manifestos e código-fonte real |
| **HTML5** | Detectado nos manifestos e código-fonte real |
| **JavaScript** | Detectado nos manifestos e código-fonte real |
| **Node.js** | Detectado nos manifestos e código-fonte real |
| **PostgreSQL** | Detectado nos manifestos e código-fonte real |
| **Pydantic** | Detectado nos manifestos e código-fonte real |
| **Pytest** | Detectado nos manifestos e código-fonte real |
| **Python** | Detectado nos manifestos e código-fonte real |
| **React** | Detectado nos manifestos e código-fonte real |
| **Redis** | Detectado nos manifestos e código-fonte real |
| **Tailwind CSS** | Detectado nos manifestos e código-fonte real |
| **TypeScript** | Detectado nos manifestos e código-fonte real |
| **Vite** | Detectado nos manifestos e código-fonte real |

---

## 📁 Estrutura de Pastas

| Módulo | Caminho | Arquivos | Docker | Papel Identificado |
| :--- | :--- | :---: | :---: | :--- |
| **_referencias** | `_referencias/` | 94 | Não | Módulo `_referencias` |
| **backend** | `backend/` | 40 | Sim | Módulo `backend` |
| **Bird_login** | `Bird_login/` | 78 | Não | Módulo `Bird_login` |
| **docs** | `docs/` | 3 | Não | Módulo `docs` |
| **fastapi_service** | `fastapi_service/` | 10 | Não | Módulo `fastapi_service` |
| **frontend** | `frontend/` | 111 | Sim | Welcome to your Lovable project |
| **gaia** | `gaia/` | 4 | Não | Post domain package. |
| **heimdall** | `heimdall/` | 15 | Não | Heimdall: camada central de segurança para Lyv e projetos relacionados. |
| **iris** | `iris/` | 20 | Sim | Módulo `iris` |
| **logs** | `logs/` | 1 | Não | Módulo `logs` |
| **mercurio** | `mercurio/` | 5 | Sim | 🛰️ Mercurio (Hub de Distribuição PentaIA) |
| **scripts** | `scripts/` | 1 | Não | Módulo `scripts` |
| **services** | `services/` | 1 | Não | Módulo `services` |
| **tas** | `tas/` | 39 | Sim | TAS - Thalamus Accumbens SARA System |
| **templates** | `templates/` | 71 | Não | Módulo `templates` |
| **user_data** | `user_data/` | 2 | Não | Módulo `user_data` |
| **utils** | `utils/` | 2 | Não | Módulo `utils` |
| **zios** | `zios/` | 50 | Sim | ZIOS - Proactive Intelligence |

```text
bird/
├── _referencias/
│   └── birdsong/
├── backend/
│   ├── core/
│   ├── logs/
│   ├── lyv/
│   ├── media/
│   ├── .env
│   ├── db.sqlite3
│   ├── Dockerfile
│   ├── manage.py
│   ├── requirements.txt
│   └── seed.py
├── backups/
│   └── 2026-02-07/
├── Bird_login/
│   └── app/
├── bird_tas/
│   └── requirements.txt
├── bird_zios/
│   └── requirements.txt
├── capturas/
│   ├── img_chat_10.jpg
│   ├── img_chat_11.jpg
│   ├── img_chat_12.jpg
│   ├── img_chat_13.jpg
│   ├── img_chat_14.jpg
│   ├── img_chat_15.jpg
│   ├── img_chat_16.jpg
│   ├── img_chat_17.jpg
│   ├── img_chat_18.jpg
│   ├── img_chat_19.jpg
│   ├── img_chat_20.jpg
│   ├── img_chat_21.jpg
│   ├── img_chat_22.jpg
│   ├── img_chat_23.jpg
│   ├── img_chat_24.jpg
│   ├── img_chat_25.jpg
│   ├── img_chat_26.jpg
│   ├── img_chat_27.jpg
│   ├── img_chat_28.jpg
│   ├── img_chat_7.jpg
│   ├── img_chat_8.jpg
│   ├── img_chat_9.jpg
│   ├── img_e4a21ab6.jpg
│   ├── img_e511ff34.jpg
│   ├── img_f7153e10.jpg
│   ├── lyv_img_chat_10.jpg
│   ├── lyv_img_chat_11.jpg
│   ├── lyv_img_chat_12.jpg
│   ├── lyv_img_chat_16.jpg
│   ├── lyv_img_chat_24.jpg
│   ├── med_0024bf.jpg
│   ├── med_004e44.jpg
│   ├── med_00835a.jpg
│   ├── med_00ad51.jpg
│   ├── med_00be56.jpg
│   ├── med_0128a5.jpg
│   ├── med_019726.jpg
│   ├── med_01f87d.jpg
│   └── ...
└── ...
```

---

## 🔌 Endpoints HTTP Detectados

| Método | Rota | Arquivo |
| :---: | :--- | :--- |
| `GET` | `/` | `a.py` |
| `GET` | `/health` | `a.py` |
| `GET` | `/api/v1/recommend/trends` | `a.py` |
| `GET` | `/api/v1/feed/personalized` | `a.py` |
| `GET` | `/v1/proactive/heimdall/check` | `a.py` |
| `GET` | `/api/v1/zios/status` | `a.py` |

---

## 🔐 Variáveis de Ambiente

Configure estas variáveis em um arquivo `.env` local (nunca versione segredos no Git):

```env
HOST=
PORT=
RELOAD=
```

---

## 📚 Documentação Completa (`docs/`)

| Guia | Descrição |
| :--- | :--- |
| [**docs/ARCHITECTURE.md**](docs/ARCHITECTURE.md) | Topologia do sistema, diagrama Mermaid, responsabilidades dos módulos e superfícies de integração. |
| [**docs/CONTRIBUTING.md**](docs/CONTRIBUTING.md) | Fluxo de contribuição, padrões de commit e checklist de validação Zero-Trust. |

---

## 💻 Como Executar Localmente

### Python

```bash
# 1. Crie e ative o ambiente virtual
python -m venv .venv
# Windows PowerShell: .venv\Scripts\Activate.ps1 | Linux/macOS: source .venv/bin/activate

# 2. Instale as dependências
pip install -r requirements.txt  # ou pip install -e .
```

### Node.js / Frontend

```bash
npm install
npm run dev
```

### Com Docker Compose

```bash
cp .env.example .env
docker compose up --build
```

---

## ✅ Testes & Qualidade

```bash
python -m pytest -v
penta-spec doctor -p .
```

---

<div align="center">
Desenvolvido por <b>IO Santos Group / MultiVerso IO</b> · Documentado pelo <b>Agente CLIO (Pantheon IO)</b> em 2026-12-13 23:16 UTC
</div>
