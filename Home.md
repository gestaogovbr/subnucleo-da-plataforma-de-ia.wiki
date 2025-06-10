# 🗂️ Wiki da Rede Colaborativa – Subnúcleo da **Plataforma de IA do Governo Federal**

Bem‑vindo(a) à **Wiki da Rede Colaborativa do Subnúcleo da Plataforma de IA do Governo Federal**. Este espaço reúne diretrizes, referências técnicas e processos colaborativos que sustentam a concepção e o futuro funcionamento da Plataforma de IA — ainda em fase de discussão e validação — sob coordenação da **Secretaria de Governo Digital (SGD/MGI)** e alinhamento com o **Núcleo de IA do Governo Federal**.

> **Objetivo da Wiki:** Documentar, de forma viva e iterativa, o conhecimento produzido pela comunidade, garantindo acessibilidade, transparência e reuso dos ativos de inteligência artificial no Governo Federal.

> **Status:** *Plataforma de IA em fase de planejamento.* Este conteúdo é preliminar e sujeito a revisões.

---

## 📑 Índice Rápido

1. [Visão Geral](#visão-geral)
2. [Estrutura Proposta](#estrutura-proposta)
3. [Onboarding de Colaboradores](#onboarding-de-colaboradores)
4. [Fluxo de Trabalho](#fluxo-de-trabalho)
5. [Padrões de Arquitetura](#padrões-de-arquitetura)
6. [Governança & Conformidade](#governança--conformidade)
7. [Trilha de Capacitação](#trilha-de-capacitação)
8. [FAQ](#faq)
9. [Contatos](#contatos)

---

## Visão Geral

A **Plataforma de IA do Governo Federal** pretende **democratizar o desenvolvimento, a implantação e o monitoramento de IA** na Administração Pública Federal. A proposta contempla um conjunto integrado de serviços — da infraestrutura de treinamento à governança de modelos — para acelerar o ciclo de vida de soluções de IA de forma segura, ética e centrada no cidadão.

Recursos‑chave (planejados):

* **Ambiente MLOps** em nuvem híbrida (Azure/GovCloud)
* **Repositório de Modelos/Componentes** reutilizáveis
* **APIs de Acesso** a LLMs e modelos de visão/compreensão
* **Portal de Governança** com métricas, auditoria e guias de IA Responsável

---

## Estrutura Proposta

| Camada                           | Descrição                                                                                    | Tecnologias‑chave (sugeridas)                           |
| -------------------------------- | -------------------------------------------------------------------------------------------- | ------------------------------------------------------- |
| **Dados**                        | Acesso a repositórios governamentais via IND‑MGI, catálogos de metadados e políticas de LGPD | Azure Data Lake, Postgres, IND‑MGI APIs                 |
| **Modelagem**                    | Treinamento, fine‑tuning e avaliação de modelos                                              | Azure ML, Databricks, Hugging Face, PyTorch, TensorFlow |
| **Serviços de IA**               | Exposição de modelos via REST/GraphQL; microsserviços de inferência escalável                | Azure Kubernetes Service (AKS), ONNX Runtime, FastAPI   |
| **Governança & Observabilidade** | Rastreabilidade, gestão de riscos, auditoria e dashboards                                    | MLflow, Evidently, Prometheus, Grafana                  |

> *Observação:* Tecnologias sujeitas a validação e contratação.

---

## Onboarding de Colaboradores

1. **Solicitar acesso** aos repositórios da Plataforma de IA (GitLab/GitHub) via formulário interno.
2. **Configurar credenciais** para ambientes de desenvolvimento (VPN GovCloud, Azure DevOps).
3. **Ler o [Código de Conduta](./Codigo-de-Conduta.md)** e assinar o Termo de Contribuição.
4. **Executar o *setup* local**:

   ```bash
   make setup  # Instala dependências de python, pre‑commit e linters
   ```
5. Submeter sua primeira *Issue* de apresentação.

> *Dica:* Participe da **Daily Stand‑up** (Teams, 9 h BRT) para alinhar tarefas.

---

## Fluxo de Trabalho (Proposto)

```mermaid
graph TD
  A[Issue Aberta] --> B(Branch Feature/<ID Issue>)
  B --> C(Código & Testes)
  C --> D(Pull Request)
  D -->|Revisão 2 pares| E(Aprovação)
  E --> F(Merge na Develop)
  F --> G(CI/CD – Build & Deploy)
  G --> H(Release em Ambiente Piloto)
```

* **Padronização de Commits**: Conventional Commits (`feat`, `fix`, `docs`, etc.)
* **CI/CD**: GitHub Actions + Azure Pipelines com checagens de segurança (OWASP) e *unit tests*.
* **Versionamento**: GitFlow simplificado (`main`, `develop`, `feature/*`, `hotfix/*`).

---

## Padrões de Arquitetura (Em Discussão)

* **MLOps**: Pipelines declarativos (YAML) com MLflow e Terraform.
* **RAG (Retrieval‑Augmented Generation)**: PostgreSQL + pgvector, Azure Search; orquestração via LangChain.
* **LLM Fine‑Tuning**: LoRA/QLoRA em GPUs A100 (GovCloud) seguindo checklists de *bias & fairness*.
* **Segurança**: Zero‑Trust, criptografia, GovBr SSO.

> Consulte **[Arquitetura Detalhada](./Arquitetura-Detalhada.md)** para versões atualizadas.

---

## Governança & Conformidade

| Aspecto                 | Referencial                  | Ferramenta                | Frequência (proposta) |
| ----------------------- | ---------------------------- | ------------------------- | --------------------- |
| LGPD & Privacidade      | **Encarregado de Dados MGI** | Privacy Impact Assessment | Semestral             |
| Ética & IA Responsável  | **Guia MGI**                 | Checklist IA Responsável  | A cada release        |
| Segurança da Informação | **Norma ISSO 27001**         | Pentest & SAST            | Trimestral            |
| Acessibilidade          | **eMAG 3.0**                 | Pa11y, Wave               | Contínua              |

---

## Trilha de Capacitação

1. **Fundamentos de IA no Setor Público** – Curso EAD MGI
2. **MLOps Gov** – Workshop presencial + laboratório
3. **Uso de LLMs com RAG** – Hands‑on (Hugging Face + LangChain)
4. **Boas Práticas de Segurança** – Trilha autoinstrucional
5. **IA Responsável & Ética** – Seminário interativo

> Confira o calendário completo em **[Eventos](./Eventos.md)**.

---

## FAQ

| Pergunta                        | Resposta curta                                                       |
| ------------------------------- | -------------------------------------------------------------------- |
| Como solicitar recursos de GPU? | Abra uma Issue `infra` e mencione `@ops-team`.                       |
| Onde encontro exemplos de RAG?  | Veja o repositório `examples/rag/` (em construção).                  |
| Posso usar dados sensíveis?     | Somente se aprovados pelo Encarregado de Dados e de acordo com LGPD. |

---

## Contatos

* **Coordenação Subnúcleo da Plataforma de IA** – [ia-plataforma@mgi.gov.br](mailto:ia-plataforma@mgi.gov.br)
* **Suporte Técnico** – [suporte-ia@gov.br](mailto:suporte-ia@gov.br)
* **Canal Teams** – `Rede Colaborativa Plataforma de IA`

---

> \*Esta wiki é mantida coletivamente. Contribuições são bem‑vindas enquanto a Plataforma de IA é const
