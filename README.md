<!-- README.md | Vitalia Kit v0.0.1 | 06-12-2026 11:05(GMT-04:00) -->
**README.md | Vitalia Kit v0.0.1 | 06-12-2026 11:05(GMT-04:00)**

# 🧠 Painel de Contexto — test_concurso

![Status](https://img.shields.io/badge/Status-Ativo-green?style=flat-square)
![Semáforo](https://img.shields.io/badge/Sem%C3%A1foro-Sincronizado-green?style=flat-square)
![Modo](https://img.shields.io/badge/Modo-dual--repo-blue?style=flat-square)
![Sync](https://img.shields.io/badge/Sync-06--12--2026%2011%3A05%3A16%28GMT--04%3A00%29-informational?style=flat-square)
![Grounding](https://img.shields.io/badge/Grounding-OK-green?style=flat-square)

> **Vitalia Kit v0.0.1 — Ledger de Memória Persistente e Orquestração Multi-Máquina.**  
> Este repositório armazena o histórico distribuído, decisões arquiteturais, aprendizados consolidados e projeções de grounding das sessões de trabalho do Vitalia Kit.

---

## 📡 Topologia de Shards & Sincronização

<div align="center">

```mermaid
flowchart TD
    HUB["test_concurso (Session Ledger)"]
    SHARD_1["servido — Concepcao, especificacao SDD e implementacao compl"]
    HUB --> SHARD_1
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
    <tr><td><code>servido</code> (72a556ad)</td><td>Concepcao, especificacao SDD e implementacao completa da feature 001-sprint-cmc201 (Frontend MVP + Skills Vitalia Kit + Pipeline RAG pgvector 768d com Ollama + README)</td><td align="center"><code>session-end</code></td><td align="center">completed</td><td>06-12-2026 11:05:16(GMT-04:00)</td><td>Configurar .env local, baixar embeddinggemma no Ollama, aplicar scripts/init_db.sql no PostgreSQL e ingerir o Lote 1 (Legislacao Municipal de Cuiaba) para iniciar os estudos do Dia 01 em 07/12/2026.</td></tr>
  </tbody>
</table>

---

## 🎯 Sessão Ativa em Destaque

- **Máquina:** `servido` (`72a556ad`)
- **Shard ID:** `72a556ad_06122026110516_e56a86`
- **Tarefa:** Concepcao, especificacao SDD e implementacao completa da feature 001-sprint-cmc201 (Frontend MVP + Skills Vitalia Kit + Pipeline RAG pgvector 768d com Ollama + README)
- **Status:** `completed` | **Último Sync:** `06-12-2026 11:05:16(GMT-04:00)`
- **Próximo Passo (P0):** Configurar .env local, baixar embeddinggemma no Ollama, aplicar scripts/init_db.sql no PostgreSQL e ingerir o Lote 1 (Legislacao Municipal de Cuiaba) para iniciar os estudos do Dia 01 em 07/12/2026.

---

## 📚 Histórico, Decisões, Aprendizados & Guard Rails

<details>
<summary><strong>🔍 Clique para expandir o Histórico Completo de Sessões</strong></summary>

<br/>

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
</details>

<details>
<summary><strong>💡 Clique para expandir os Aprendizados Consolidados</strong></summary>

<br/>

| Máquina (ID) | Categoria | Aprendizado | Racional |
| :--- | :---: | :--- | :--- |
| `72a556ad` | `PROJETO` | Usar embeddinggemma (768d nativas, 2K tokens) no Ollama atende VECTOR(768) em portugues sem mistura de dimensoes. | Verificacao P03 na biblioteca oficial do Ollama (GROUNDING_AUDIT.md). |
| `72a556ad` | `PROJETO` | Exigir fontes_originais[] e fonte_url validados em seed_dia_XX.json garante conferencia direta da veracidade juridica na UI. | Requisito FR-010 evita conteudo sem lastro oficial. |
| `72a556ad` | `KIT` | Verificar paridade byte a byte entre data/seed_dia_01.json e frontend/public/data/seed_dia_01.json no converge evita dessincronizacao. | Detectado e corrigido durante o /vitalia-converge. |
</details>

<details>
<summary><strong>🛡️ Clique para expandir os Guard Rails de Grounding e Domínios</strong></summary>

<br/>

| Projeção | Status | Domínios Projetados | Pendentes de Curadoria HITL |
| :--- | :---: | :--- | :---: |
| [GROUNDING_DOMAINS.md](./GROUNDING_DOMAINS.md) | Ativo | `security_practices`, `software_architecture`, `design_patterns`, `general_web`, `clinical_safety`, `regulations_compliance`, `python_packages`, `provedores_de_ia`, `web_frameworks`, `javascript_ecosystem`, `devops_ci`, `cloud_services` (+3) | `0` pendentes |

</details>

<details>
<summary><strong>🗄️ Clique para expandir o Resumo Numérico da Camada 3 (`data_storage`)</strong></summary>

<br/>

| Categoria | Itens Registrados |
| :--- | :---: |
| `context` | 15 |
| `handoffs` | 3 |
| `diagnostics` | 1 |
| `research` | 1 |
| `backups` | 0 |
| `telemetry` | 0 |
| `grounding_decisions` | 0 |
</details>

---

<sub>Painel gerado automaticamente pelo motor de contexto do Vitalia Kit (<code>vitalia_context_engine.py --action consolidate</code>).</sub>

