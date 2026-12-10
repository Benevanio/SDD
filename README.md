# SDD — Dashboard de Concessionárias

Painel somente leitura sobre o banco de dados PostgreSQL de uma rede de concessionárias, construído em Python + Streamlit com Spec-Driven Development (SDD).

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=for-the-badge&logo=streamlit&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
![SQLAlchemy](https://img.shields.io/badge/SQLAlchemy-336791?style=for-the-badge&logo=sqlalchemy&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)
![Plotly](https://img.shields.io/badge/Plotly-3F4F75?style=for-the-badge&logo=plotly&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![Pytest](https://img.shields.io/badge/Pytest-0A9EDC?style=for-the-badge&logo=pytest&logoColor=white)

> O painel **nunca escreve no banco**: todas as consultas são somente leitura, com filtro de período obrigatório nas consultas sobre vendas. Não há autenticação nesta versão — é uma ferramenta de uso interno.

## Status do projeto

As 3 specs estão implementadas:

- [x] **`01-acesso-dados`** — camada de conexão e consultas somente leitura (fundação das demais).
- [x] **`02-dashboard-executivo`** — visão executiva de vendas para o CEO.
- [x] **`03-analise-comercial`** — ferramenta operacional para o time comercial.

## Funcionalidades

### Dashboard Executivo (`pages/1_Dashboard_Executivo.py`)

- Faturamento total, quantidade vendida e ticket médio no período selecionado.
- Evolução diária (faturamento ou quantidade).
- Comparação entre concessionárias (todas, mesmo sem vendas no período) e por estado.
- Projeção simples de fechamento do mês (run-rate) quando o período selecionado é o mês corrente.

### Análise Comercial (`pages/2_Analise_Comercial.py`)

- Ranking de vendedores por faturamento/quantidade, filtrável por concessionária.
- Modelos de veículo mais vendidos.
- Desconto médio por vendedor (`veiculos.valor - vendas.valor_pago`, incluindo vendas acima da tabela).
- Comparação comercial entre todas as concessionárias.

**Fora de escopo:** taxa de conversão de funil e veículos parados no pátio — o banco não tem tabela de leads/visitas nem de estoque.

## Tecnologias

- **Interface:** Streamlit (multipage), Plotly e Altair para os gráficos.
- **Dados:** Python, SQLAlchemy + `psycopg2`, Pandas, PostgreSQL.
- **Qualidade:** Pytest, Ruff (`ruff.toml`).
- **Infra:** Docker e Docker Compose.
- **Método:** Spec-Driven Development com Claude Code — cada spec tem `requirements.md`, `design.md` e `tasks.md` em `specs/`.

## Pré-requisitos

- Python 3.11+
- Acesso de rede ao PostgreSQL da rede de concessionárias (usuário **somente leitura**)
- Docker e Docker Compose (apenas para rodar via contêiner)

## Como rodar

### Opção 1 — Local

```bash
pip install -r requirements.txt
```

Crie um arquivo `.env` na raiz do projeto com as credenciais do banco (nunca commitar este arquivo — já está no `.gitignore`):

```env
DB_HOST=...
DB_PORT=5432
DB_NAME=...
DB_USER=...
DB_PASSWORD=...
```

> Alternativa: usar `st.secrets` (arquivo `.streamlit/secrets.toml`) com as mesmas chaves — `src/database.py` tenta `st.secrets` primeiro e usa as variáveis de ambiente como fallback.

```bash
streamlit run app.py
```

Abre em `http://localhost:8501`. A navegação entre **Dashboard Executivo** e **Análise Comercial** aparece na barra lateral.

### Opção 2 — Docker

O `docker-compose.yml` sobe apenas o dashboard (porta `8501`), lendo as credenciais do arquivo `.env`:

```bash
docker compose up --build
```

### Rodar os testes

```bash
pytest tests/
```

Os testes cobrem: bloqueio de qualquer SQL de escrita, presença de filtro de período em toda consulta que toca `vendas`, e a fórmula de projeção (run-rate).

## Regras técnicas

Este projeto segue regras não-negociáveis definidas em [`CLAUDE.md`](CLAUDE.md):

- Acesso **somente leitura** ao banco.
- Credenciais fora do código-fonte.
- Filtro de período sempre na query SQL.
- Cache (`st.cache_data`) com TTL de ~1 min para agregações simples e 15 min para consultas com múltiplos joins.
- Sem autenticação nesta versão (uso interno).

## Estrutura

```text
app.py                          # Home / teste de conexão com o banco
pages/                          # Páginas do dashboard (multipage Streamlit)
  1_Dashboard_Executivo.py
  2_Analise_Comercial.py
src/
  database.py                   # Engine SQLAlchemy + psycopg2, guarda de somente-leitura
  queries.py                    # Consultas agregadas parametrizadas por período
  projecao.py                   # Cálculo de run-rate (função pura)
  formatacao.py                 # Formatação de moeda (pt-BR)
tests/                          # Testes automatizados (pytest)
specs/<pasta>/                  # requirements.md, design.md, tasks.md por spec
docs/diagrama-banco-dados.png   # Diagrama do banco de dados
Dockerfile
docker-compose.yml
requirements.txt
CLAUDE.md                       # Regras técnicas não-negociáveis do projeto
prompts.md                      # Prompts prontos para implementar cada spec
```

## Como implementar ou revisar uma spec

Abra o Claude Code na raiz do projeto e use os prompts de [`prompts.md`](prompts.md), um por spec, na ordem numérica (`specs/01-acesso-dados`, `specs/02-dashboard-executivo`, `specs/03-analise-comercial`).

## Como contribuir

1. Faça um fork do repositório.
2. Crie uma branch para a sua mudança (`git checkout -b minha-mudanca`).
3. Faça commit das alterações (`git commit -m "Descreva a mudança"`).
4. Envie para o seu fork (`git push origin minha-mudanca`) e abra um Pull Request.

Antes de contribuir, leia [`CLAUDE.md`](CLAUDE.md) — as regras de somente-leitura e filtro de período não são negociáveis — e rode `pytest tests/` para garantir que nada quebrou.

## Licença

Este repositório não tem arquivo de licença. Se quiser permitir reuso do código, adicione uma licença (por exemplo, MIT) ao repositório.

## Autor

- [Benevanio Santos](https://github.com/Benevanio)
