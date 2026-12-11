<!-- README.md | Vitalia Kit v0.0.1 | 11-12-2026 18:26(GMT-04:00) -->
**README.md | Vitalia Kit v0.0.1 | 11-12-2026 18:26(GMT-04:00)**

# 🧠 Painel de Contexto — test_concurso

![Status](https://img.shields.io/badge/Status-Ativo-green?style=flat-square)
![Semáforo](https://img.shields.io/badge/Sem%C3%A1foro-Sincronizado-green?style=flat-square)
![Modo](https://img.shields.io/badge/Modo-dual--repo-blue?style=flat-square)
![Sync](https://img.shields.io/badge/Sync-11--12--2026%2018%3A26%3A54%28GMT--04%3A00%29-informational?style=flat-square)
![Grounding](https://img.shields.io/badge/Grounding-OK-green?style=flat-square)

> **Vitalia Kit v0.0.1 — Ledger de Memória Persistente e Orquestração Multi-Máquina.**  
> Este repositório armazena o histórico distribuído, decisões arquiteturais, aprendizados consolidados e projeções de grounding das sessões de trabalho do Vitalia Kit.

---

## 📡 Topologia de Shards & Sincronização

<div align="center">

```mermaid
flowchart TD
    HUB["test_concurso (Session Ledger)"]
    SHARD_1["servido — Expansao completa do RAG Lote 2+ (23 normas/fichas"]
    HUB --> SHARD_1
    SHARD_2["servido — Pipeline unificado de coleta P03, extracao HTML/PD"]
    HUB --> SHARD_2
    SHARD_3["servido — Concepcao, especificacao SDD e implementacao compl"]
    HUB --> SHARD_3
```

</div>

---

## 🖥️ Máquinas e Status Atual

<table>
  <thead>
    <tr>
      <th align="left">Máquina / ID</th>
      <th align="left">Tarefa Atual</th>
      <th align="center">Ambiente</th>
      <th align="center">Status</th>
      <th align="left">Último Sync</th>
      <th align="left">Próximo Passo (P0)</th>
    </tr>
  </thead>
  <tbody>
    <tr><td><code>servido</code> (72a556ad)</td><td>Expansao completa do RAG Lote 2+ (23 normas/fichas, 2312 chunks), orquestrador generate_seed.py (Gemini 3.5 Flash Lite + fallback Ollama qwen2.5:3b), resiliencia no Frontend e geracao validada dos 12 dias (003-geracao-conteudo-lote2)</td><td align="center"><code>session-end</code></td><td align="center">completed</td><td>11-12-2026 18:26:54(GMT-04:00)</td><td>Executar estudos diarios dos Dias 02 a 12 no frontend (npm run dev) e revisar telemetria pos-prova com orquestrador-preditivo.</td></tr>
    <tr><td><code>servido</code> (72a556ad)</td><td>Pipeline unificado de coleta P03, extracao HTML/PDF, chunking por artigo, ingestao pgvector(768) do Lote 1, busca RRF (CLI + FastAPI local) e atualizacao do README (002-pipeline-ingestao-lote1)</td><td align="center"><code>session-end</code></td><td align="center">completed</td><td>08-12-2026 09:36:48(GMT-04:00)</td><td>Iniciar estudos do Dia 01/02 utilizando o RAG ja populado (rag_query_768.py / FastAPI 127.0.0.1:8000) e preparar o Lote 2 no manifesto unificado.</td></tr>
    <tr><td><code>servido</code> (72a556ad)</td><td>Concepcao, especificacao SDD e implementacao completa da feature 001-sprint-cmc201 (Frontend MVP + Skills Vitalia Kit + Pipeline RAG pgvector 768d com Ollama + README)</td><td align="center"><code>session-end</code></td><td align="center">completed</td><td>06-12-2026 11:05:16(GMT-04:00)</td><td>Configurar .env local, baixar embeddinggemma no Ollama, aplicar scripts/init_db.sql no PostgreSQL e ingerir o Lote 1 (Legislacao Municipal de Cuiaba) para iniciar os estudos do Dia 01 em 07/12/2026.</td></tr>
  </tbody>
</table>

---

## 🎯 Sessão Ativa em Destaque

- **Máquina:** `servido` (`72a556ad`)
- **Shard ID:** `72a556ad_11122026182654_f4a147`
- **Tarefa:** Expansao completa do RAG Lote 2+ (23 normas/fichas, 2312 chunks), orquestrador generate_seed.py (Gemini 3.5 Flash Lite + fallback Ollama qwen2.5:3b), resiliencia no Frontend e geracao validada dos 12 dias (003-geracao-conteudo-lote2)
- **Status:** `completed` | **Último Sync:** `11-12-2026 18:26:54(GMT-04:00)`
- **Próximo Passo (P0):** Executar estudos diarios dos Dias 02 a 12 no frontend (npm run dev) e revisar telemetria pos-prova com orquestrador-preditivo.

---

## 📚 Histórico, Decisões, Aprendizados & Guard Rails

<details>
<summary><strong>🔍 Clique para expandir o Histórico Completo de Sessões</strong></summary>

<br/>

- **`11-12-2026 18:26:54(GMT-04:00)`** — `servido` (`72a556ad_11122026182654_f4a147`): Expansao completa do RAG Lote 2+ (23 normas/fichas, 2312 chunks), orquestrador generate_seed.py (Gemini 3.5 Flash Lite + fallback Ollama qwen2.5:3b), resiliencia no Frontend e geracao validada dos 12 dias (003-geracao-conteudo-lote2) *(Próximo: Executar estudos diarios dos Dias 02 a 12 no frontend (npm run dev) e revisar telemetria pos-prova com orquestrador-preditivo.)*
- **`08-12-2026 09:36:48(GMT-04:00)`** — `servido` (`72a556ad_08122026093648_28320f`): Pipeline unificado de coleta P03, extracao HTML/PDF, chunking por artigo, ingestao pgvector(768) do Lote 1, busca RRF (CLI + FastAPI local) e atualizacao do README (002-pipeline-ingestao-lote1) *(Próximo: Iniciar estudos do Dia 01/02 utilizando o RAG ja populado (rag_query_768.py / FastAPI 127.0.0.1:8000) e preparar o Lote 2 no manifesto unificado.)*
- **`06-12-2026 11:05:16(GMT-04:00)`** — `servido` (`72a556ad_06122026110516_e56a86`): Concepcao, especificacao SDD e implementacao completa da feature 001-sprint-cmc201 (Frontend MVP + Skills Vitalia Kit + Pipeline RAG pgvector 768d com Ollama + README) *(Próximo: Configurar .env local, baixar embeddinggemma no Ollama, aplicar scripts/init_db.sql no PostgreSQL e ingerir o Lote 1 (Legislacao Municipal de Cuiaba) para iniciar os estudos do Dia 01 em 07/12/2026.)*
</details>

<details>
<summary><strong>⚖️ Clique para expandir as Decisões Arquiteturais Consolidadas</strong></summary>

<br/>

| Máquina (ID) | Decisão Arquitetural | Impacto / Racional |
| :--- | :--- | :--- |
| `72a556ad` | Entrega em 2 trilhas: Frontend React/TS offline-first sobre JSONs para 07/12 + pipeline RAG local PostgreSQL pgvector(768) e Ollama. | Garante inicio dos estudos na segunda-feira 07/12 sem bloquear pela ingestao completa das leis. |
| `72a556ad` | Tabela conhecimento_cmc201 com busca hibrida RRF (HNSW + TSVECTOR GIN em portugues), content_hash SHA-256 e source_url NOT NULL. | Combina busca semantica e literal (prazos/artigos), impede duplicatas e assegura rastreabilidade. |
| `72a556ad` | Unificacao das 4 skills do dominio em .agents/skills/ do Vitalia Kit. | Evita conflito com a arvore legada .agent/ e preserva governanca SDD/P03/P05. |
| `72a556ad` | Criar banco isolado concurso_cmc201 no container PostgreSQL existente (separado de ai-control_db) com colunas pagina_inicio e pagina_fim. | Isola dados do projeto mantendo reaproveitamento da infraestrutura local e rastreabilidade de pagina em PDFs. |
| `72a556ad` | Pipeline modular unificado (1A: fetch_legislacao.py -> ingest_legislacao.py --chunk-mode artigo) + busca dupla (2B: CLI rag_query_768.py + FastAPI 127.0.0.1:8000 sem autenticacao). | Permite auditoria intermediaria, reutilizacao do motor RRF e consulta local rapida com trecho verbatim e source_url. |
| `72a556ad` | Roteamento LLM via httpx (.env: LLM_PROVIDER/LLM_API_KEY/LLM_MODEL) usando gemini-3.5-flash-lite como primario, retry automatico em falhas transitorias e fallback automatico para Ollama local (qwen2.5:3b). | Atende P11 (agnóstico de hardware) sem adicionar SDKs pesados e garante continuidade mesmo sem internet ou quota. |
| `72a556ad` | Estender fetch_legislacao.py e ingest_legislacao.py com local_path e --chunk-mode markdown/auto para ingerir fichas de sintese de disciplinas nao-legais junto as normas oficiais em conhecimento_cmc201. | Mantem pipeline unico e rastreavel (source_url obrigatoria) cobrindo 100% do Edital 001/2026-CMC. |
</details>

<details>
<summary><strong>💡 Clique para expandir os Aprendizados Consolidados</strong></summary>

<br/>

| Máquina (ID) | Categoria | Aprendizado | Racional |
| :--- | :---: | :--- | :--- |
| `72a556ad` | `PROJETO` | Usar embeddinggemma (768d nativas, 2K tokens) no Ollama atende VECTOR(768) em portugues sem mistura de dimensoes. | Verificacao P03 na biblioteca oficial do Ollama (GROUNDING_AUDIT.md). |
| `72a556ad` | `PROJETO` | Exigir fontes_originais[] e fonte_url validados em seed_dia_XX.json garante conferencia direta da veracidade juridica na UI. | Requisito FR-010 evita conteudo sem lastro oficial. |
| `72a556ad` | `KIT` | Verificar paridade byte a byte entre data/seed_dia_01.json e frontend/public/data/seed_dia_01.json no converge evita dessincronizacao. | Detectado e corrigido durante o /vitalia-converge. |
| `72a556ad` | `PROJETO` | As 3 normas oficiais do Lote 1 na CMC estao em HTML consolidado; usar adaptadores HtmlExtractor (BeautifulSoup) e PdfExtractor (PyMuPDF com [[PAGE:N]]) em um unico pipeline evita duplicacao de fluxo e preserva paginacao para PDFs. | Verificacao P03 no portal legislativo.camaracuiaba.mt.gov.br (GROUNDING_AUDIT.md). |
| `72a556ad` | `PROJETO` | Importar pymupdf diretamente em vez de fitz elimina FutureWarning no Python 3.14. | Detectado na execucao da suíte pytest com PyMuPDF. |
| `72a556ad` | `KIT` | Evitar tokens --, [[...]] e : dentro de labels Mermaid garante renderizacao correta em visualizadores Markdown (P16). | Corrigido em README.md e plan.md apos falha de renderizacao no modo visualizacao. |
| `72a556ad` | `PROJETO` | Portais MTE (NR-01/05/06/17) bloqueiam HEAD com 403 mas respondem 200 em GET com User-Agent de navegador; DIBRATE CONARQ expoe PDF em @@download/file; IBGE Cidades (Cloudflare 403) e www4.planalto.gov.br (reset) exigem fontes locais em docs_sintese/. | Auditoria P03 empirica via vitalia-researcher evitou falhas em lote no fetch_legislacao.py. |
| `72a556ad` | `PROJETO` | gemini-2.5-flash foi depreciado em 01/12/2026 (roteado para gemini-3.5-flash-lite); em GPU de 6GB VRAM com embeddinggemma (622MB), qwen2.5:3b (1.9GB) cabe com folga (~3.48GB livres) ao contrario de qwen2.5:7b (4.7GB). | Auditoria P03 nos docs oficiais Google AI e Ollama library garantiu estabilidade e aderencia ao schema JSON. |
| `72a556ad` | `PROJETO` | Incluir o esquema JSON completo e tamanho minimo de texto no prompt + retry automatico para JSONDecodeError e HTTP 429/503 evita textos curtos e falhas transitorias em lotes grandes. | Detectado e corrigido durante a geracao real dos Dias 02 a 12 via generate_seed.py. |
</details>

<details>
<summary><strong>🛡️ Clique para expandir os Guard Rails de Grounding e Domínios</strong></summary>

<br/>

| Projeção | Status | Domínios Projetados | Pendentes de Curadoria HITL |
| :--- | :---: | :--- | :---: |
| [GROUNDING_DOMAINS.md](./GROUNDING_DOMAINS.md) | Ativo | `security_practices`, `software_architecture`, `design_patterns`, `general_web`, `clinical_safety`, `regulations_compliance`, `python_packages`, `provedores_de_ia`, `web_frameworks`, `javascript_ecosystem`, `devops_ci`, `cloud_services` (+5) | `0` pendentes |

</details>

<details>
<summary><strong>🗄️ Clique para expandir o Resumo Numérico da Camada 3 (`data_storage`)</strong></summary>

<br/>

| Categoria | Itens Registrados |
| :--- | :---: |
| `context` | 16 |
| `handoffs` | 9 |
| `diagnostics` | 1 |
| `research` | 2 |
| `backups` | 0 |
| `telemetry` | 0 |
| `grounding_decisions` | 2 |
</details>

---

<sub>Painel gerado automaticamente pelo motor de contexto do Vitalia Kit (<code>vitalia_context_engine.py --action consolidate</code>).</sub>

