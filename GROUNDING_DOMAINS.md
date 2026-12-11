<!-- GROUNDING_DOMAINS.md | Vitalia Kit v0.0.1 | 11-12-2026 18:27(GMT-04:00) -->
**GROUNDING_DOMAINS.md | Vitalia Kit v0.0.1 | 11-12-2026 18:27(GMT-04:00)**

# 🛡️ Domínios de Grounding (P03)

![Total](https://img.shields.io/badge/Domínios-17-blue?style=flat-square) ![Global](https://img.shields.io/badge/Global-8-green?style=flat-square) ![Overlays](https://img.shields.io/badge/Overlays-8-informational?style=flat-square) ![Local](https://img.shields.io/badge/Local%2FProjeto-1-yellowgreen?style=flat-square) ![Rejeitados](https://img.shields.io/badge/Rejeitados-0-lightgrey?style=flat-square)

[Voltar ao Painel da Sessão](./README.md)

## 🌍 Domínios Globais (`global`)

| ID | Nome | Trigger | Descrição |
| :--- | :--- | :---: | :--- |
| `security_practices` | Segurança de Aplicação & OWASP | `blocking` | Padrões OWASP API Security e OWASP Top 10 for LLM Applications 2025. |
| `software_architecture` | Engenharia de Software & Contratos | `warning` | Padrões OpenAPI 3.0, RFCs HTTP e proveniência W3C PROV-O. |
| `design_patterns` | Padrões de Projeto & Refatoração | `warning` | Catálogo de design patterns GoF e práticas de refatoração de código. |
| `general_web` | Web Geral & Pesquisas Abertas | `info` | Citações e referências web coletadas pelo researcher pendentes de promoção a domínio oficial. |
| `arxiv.org` | arXiv Preprints & Technical Papers | `info` | Repositório científico e preprints de engenharia de IA e roteamento semântico. |
| `www.anthropic.com` | Anthropic Engineering Research | `info` | Publicações técnicas oficiais da Anthropic sobre arquitetura de agentes eficazes. |
| `shields.io` | Shields.io Badges Docs | `info` | Documentação oficial da sintaxe de badges estáticos e dinâmicos Shields.io. |
| `python_docs` | Documentacao Oficial Python & Bibliotecas (ReadTheDocs) | `info` | Documentacao oficial PyMuPDF validada via P03 |

## 🧩 Overlays de Domínio (`domain_overlay`)

| ID | Nome | Gate | Princípios | Trigger | Descrição |
| :--- | :--- | :---: | :--- | :---: | :--- |
| `clinical_safety` | Segurança Clínica, Safety Gate e Transbordo HITL | `health` | `P00, P09, P14` | `blocking` | Detecção determinística de risco clínico e salvaguarda HITL tripla (P09/P14). |
| `regulations_compliance` | Regulações, Privacidade & EU AI Act | `health` | `P07, P09, P17` | `blocking` | LGPD (Lei 13.709/2018), HIPAA e EU AI Act (Art. 12 e 14). |
| `python_packages` | Ecossistema Python & Pacotes Core | `python` | `—` | `blocking` | Compatibilidade Python 3.11+ e pacotes oficiais via PyPI. |
| `provedores_de_ia` | Documentação Estruturada de Provedores de IA (/llms.txt) | `ai_providers` | `—` | `blocking` | Especificação llms.txt v2 e APIs oficiais de provedores de IA. |
| `web_frameworks` | Web Frameworks (Django & Next.js) | `web` | `—` | `blocking` | Documentação oficial de frameworks web Django e Next.js. |
| `javascript_ecosystem` | Ecossistema JavaScript, TypeScript & React | `javascript` | `—` | `blocking` | Documentação oficial React e TypeScript. |
| `devops_ci` | DevOps, CI/CD & Containers | `devops` | `—` | `blocking` | GitHub Actions e Docker Compose padrões oficiais. |
| `cloud_services` | Serviços em Nuvem & Infraestrutura | `cloud` | `—` | `blocking` | Google Cloud Platform e provedores cloud documentação oficial. |

## 📁 Domínios Locais (`local`)

| ID | Nome | Trigger | Descrição |
| :--- | :--- | :---: | :--- |
| `municipal_legislation` | Legislacao Municipal de Cuiaba (CMC) | `info` | Portal oficial da Camara Municipal de Cuiaba validado via P03 para o concurso CMC Cargo 201 |

<details>
<summary><strong>🔗 Fontes Autoritativas por Domínio</strong></summary>

- **`security_practices`** (global):
  - https://genai.owasp.org/llmrisk/llm082025-vector-and-embedding-weaknesses/ (normative_standard)
  - https://owasp.org/API-Security/ (normative_standard)
- **`software_architecture`** (global):
  - https://www.rfc-editor.org/rfc/rfc9110.txt (normative_standard)
  - https://www.w3.org/TR/prov-o/ (normative_standard)
- **`design_patterns`** (global):
  - https://refactoring.guru/design-patterns (community_reference)
  - https://martinfowler.com/ (community_reference)
- **`clinical_safety`** (domain_overlay):
  - https://www.who.int/publications (normative_standard)
- **`regulations_compliance`** (domain_overlay):
  - https://www.planalto.gov.br/ccivil_03/_ato2015-2018/2018/lei/l13709.htm (normative_standard)
- **`python_packages`** (domain_overlay):
  - https://pypi.org (official_vendor)
- **`provedores_de_ia`** (domain_overlay):
  - https://llmstxt.org/ (official_vendor)
  - https://aistudio.google.com/ (official_vendor)
  - https://platform.claude.com/ (official_vendor)
  - https://developers.openai.com/ (official_vendor)
  - https://huggingface.co/docs (official_vendor)
  - https://docs.langchain.com/ (official_vendor)
- **`web_frameworks`** (domain_overlay):
  - https://docs.djangoproject.com/en/stable/ (official_vendor)
  - https://nextjs.org/docs (official_vendor)
  - https://fastapi.tiangolo.com/ (official_vendor)
  - https://vuejs.org/ (official_vendor)
- **`javascript_ecosystem`** (domain_overlay):
  - https://react.dev/ (official_vendor)
  - https://www.typescriptlang.org/docs/ (official_vendor)
  - https://nodejs.org/docs/latest/api/ (official_vendor)
  - https://docs.npmjs.com/ (official_vendor)
- **`devops_ci`** (domain_overlay):
  - https://docs.github.com/en/actions (official_vendor)
  - https://docs.docker.com/compose/ (official_vendor)
  - https://developer.hashicorp.com/terraform/docs (official_vendor)
- **`cloud_services`** (domain_overlay):
  - https://cloud.google.com/docs (official_vendor)
  - https://docs.aws.amazon.com/ (official_vendor)
  - https://learn.microsoft.com/en-us/azure/ (official_vendor)
- **`arxiv.org`** (global):
  - https://arxiv.org/abs/2603.04444 (peer_reviewed)
  - https://arxiv.org/abs/2605.05828 (peer_reviewed)
  - https://arxiv.org/abs/2507.13081 (peer_reviewed)
  - https://arxiv.org/abs/2601.14798 (peer_reviewed)
  - https://arxiv.org/abs/2503.16874 (peer_reviewed)
  - https://arxiv.org/abs/2606.24060 (peer_reviewed)
  - https://arxiv.org/abs/2503.18813 (peer_reviewed)
- **`www.anthropic.com`** (global):
  - https://www.anthropic.com/research/building-effective-agents (official_vendor)
- **`shields.io`** (global):
  - https://shields.io/badges/static-badge (official_vendor)
- **`municipal_legislation`** (local):
  - https://legislativo.camaracuiaba.mt.gov.br/Arquivo/Documents/legislacao/html/O11990.html (official_vendor)
  - https://legislativo.camaracuiaba.mt.gov.br/Arquivo/Documents/legislacao/html/R82016.html (official_vendor)
  - https://legislativo.camaracuiaba.mt.gov.br/Arquivo/Documents/legislacao/html/C932003.html (official_vendor)
- **`python_docs`** (global):
  - https://pymupdf.readthedocs.io/en/latest/recipes-text.html (official_vendor)

</details>

*Projeção gerada em 11-12-2026 18:27(GMT-04:00) — Vitalia Kit v0.0.1*
