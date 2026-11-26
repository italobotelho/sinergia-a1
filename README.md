# SinergIA — Agente 1 (Recepção de Atestados + API CID)

Repositório standalone do **Agente 1 (`a1_recepcao`)**, responsável pela recepção, OCR, extração estruturada por LLM, validação documental, fluxo de entrega física e validação de códigos **CID-10 / CID-11** com integração à **WHO ICD API** (container local `whoicd/icd-api` + fallback externo `id.who.int`).

## Estrutura do Projeto

- `src/sinergia/agentes/a1_recepcao/` — Código-fonte do Agente 1:
  - `api.py` — API FastAPI
  - `servico.py` — Orquestração das 4 ações (`a1.conversar`, `a1.processar_documento`, `a1.confirmar`, `a1.registrar_baixa_fisica`)
  - `ocr.py` / `extrator_llm.py` / `validador.py` — Pipeline de leitura e validação de atestados
  - `cliente_cid_who.py` — Cliente WHO ICD-11 / CID-10 (container local + API externa)
  - `repositorio.py` — Repositórios em memória e PostgreSQL
  - `seed_cid10.py` / `seed_cid11.py` — Scripts de geração/carga de seeds CID
  - `painel/` — Painel de homologação e diagnóstico em Streamlit
  - `cli_demo.py` — Simulador interativo via terminal
- `tests/a1_recepcao/` — Suíte de testes unitários, de conformidade, WHO ICD API e painel Streamlit
- `db/schema/` e `db/seeds/` — DDL inicial, migrações do A1 (`003`, `004`) e seeds (UFs, CID-10, CID-11)
- `.storage/atestados/` — Amostras sintéticas e gabarito oficial para testes e homologação
- `docs/` — Plano de desenvolvimento do A1, contrato `A0 <-> A1`, relatórios e diagramas

## Pré-requisitos e Setup

1. Crie e ative um ambiente virtual Python (`>=3.12`) e instale as dependências:

```powershell
python -m venv .venv
.venv\Scripts\Activate.ps1
pip install -e ".[dev]"
```

2. Configure as variáveis de ambiente a partir do template:

```powershell
Copy-Item .env.example .env
```

Preencha `GROQ_API_KEY` (e, caso utilize a WHO ICD API externa, `WHO_ICD_CLIENT_ID` e `WHO_ICD_CLIENT_SECRET`).

## Banco de Dados e WHO ICD API Local

1. Suba o PostgreSQL e o container local da WHO ICD API:

```powershell
docker compose up -d
```

2. Aplique os schemas e seeds na ordem:
   - `db/schema/001_schema_inicial.sql`
   - `db/schema/003_alinhar_afastamento_guia_v07.sql`
   - `db/schema/004_adicionar_nome_doenca_cid.sql`
   - `db/seeds/001_seed_a1.sql`
   - `db/seeds/002_seed_ufs_brasil.sql`
   - `db/seeds/003_seed_cid11_pt.sql`
   - `db/seeds/004_seed_cid10_pt.sql`

## Execução

- **API FastAPI:**
  ```powershell
  uvicorn sinergia.agentes.a1_recepcao.api:app --reload
  ```
- **Painel Streamlit:**
  ```powershell
  streamlit run src/sinergia/agentes/a1_recepcao/painel/app.py
  ```
- **Simulador CLI:**
  ```powershell
  python -m sinergia.agentes.a1_recepcao.cli_demo
  ```
- **Testes:**
  ```powershell
  pytest tests/a1_recepcao
  ```
