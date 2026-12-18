# Continuous Software Architecture Assessment Framework (CSAAF)

> Reference specification, operational catalogue, and evidence guide.

**Artifact:** CSAAF

**Author:** Manoel Valerio da Silveira Neto

**Affiliation:** Pontifical Catholic University of Paraná (PUCPR), Graduate Program in Informatics

**Year:** 2026

**Companion artifacts:** SMoSA (subway map) and CSAAS (software system)
Citation: Silveira Neto, M. V., Malucelli, A. and Reinehr, S. (2026). A Subway Map of Software Architecture: A Multivocal Review and Visual Framework. In Proceedings of the 28th International Conference on Enterprise Information Systems - Volume 2: ICEIS; ISBN 978-989-758-834-1; ISSN 2184-4992, SciTePress, pages 1431-1442. DOI: 10.5220/0014672700004018.

**License:** Creative Commons Attribution-ShareAlike 4.0 International - CC BY‑ND 4.0

## Abstract

The Continuous Software Architecture Assessment Framework (CSAAF) is a context-sensitive, evidence-based framework for repeated evaluation of the architectural state of software solutions. It organizes architectural knowledge through the ten lines and 82 stations of the Subway Map of Software Architecture (SMoSA), evaluates applicable stations with an ordinal 0--5 rubric, preserves justifications and observable evidence, supports weighted contextual profiles, and provides a controlled procedure for identifying signals that may require investigation as Architectural Technical Debt (ATD).

CSAAF does not define a universal maturity stage, a mandatory architecture, or a metric for overall software quality or ATD quantity. Its primary output is an architectural profile: station applicability, ordinal judgments, criteria, justifications, evidence, contextual weights, and longitudinal comparisons. Numerical aggregation is descriptive and secondary.

## Artifact boundary

The research chain is:

1. **SMoSA** organizes architectural concepts, practices, techniques, quality attributes, and evaluation methods into thematic lines and stations.
2. **CSAAF** turns relevant stations into assessment elements and produces a contextual evidence-based profile.
3. **CSAAS** is the supporting software that registers organizations, teams, systems, assessments, weights, responses, justifications, evidence, and comparisons.

The three artifacts remain conceptually distinct. CSAAS does not redefine CSAAF aggregation, and neither the framework nor the software is a certification scheme.

## Scope and intended use

CSAAF supports:

- repeated architecture diagnosis over the system life cycle;
- contextual selection of relevant architectural areas;
- structured assessment by an architect or a review team;
- traceability from a judgment to criteria and observable evidence;
- prioritization and communication of architectural risks and improvement opportunities;
- recording of confirmed ATD items and follow-up across assessment cycles;
- comparison of successive assessments when instrument versions, applicability, weights, and conditions are comparable.

CSAAF does not automatically infer ATD, quantify ATD, certify architecture, establish mandatory quality targets, or replace scenario-based methods such as ATAM.

## Conceptual model

An assessment instance is a tuple of:

- organization, team, and system;
- assessment date, cycle, and responsible assessor;
- SMoSA line and station version;
- station applicability;
- station level;
- justification;
- observable evidence;
- line and station weights;
- weight version;
- resulting line, system, and longitudinal records.

For each selected station, the default model defines:

1. one or more expected outcomes;
2. an evaluative assertion associated with each outcome;
3. an architectural result expected by the organization/context;
4. applicability criteria;
5. interpretation criteria;
6. examples of observable evidence;
7. a rubric level from 0 to 5;
8. a justification for the selected level;
9. the evidence actually used;
10. optional follow-up signals for possible ATD.

## Applicability

The presence of a station in SMoSA does not make the station mandatory. Applicability depends on:

- system domain and purpose;
- business objectives;
- quality priorities;
- constraints and risks;
- regulatory and organizational context;
- current system state and life-cycle phase.

An examiner should traverse all relevant lines and stations, mark genuinely applicable stations at levels 1--5, and mark examined, non-applicable stations at level 0.

### Important distinctions

| Value or concept | Meaning |
|---|---|
| Rubric 0 | The station was examined and is not applicable to the solution. |
| Rubric 1--5 | Ordered judgment of an applicable station. |
| Weight 0 | The line or station is excluded from aggregation. |
| Not assessed | The station has not yet been examined; this state is distinct from applicability 0. |
| Insufficient evidence | A judgment cannot be responsibly made from the available evidence. |
| Low level or adverse evidence | A signal requiring investigation, not automatically a confirmed ATD item. |

The reference CSAAS implementation initializes station responses to 0 and does not retain a separate pending state. Therefore, a 0 should be interpreted as not applicable only after the assessor has explicitly traversed and reviewed the station.

## Ordinal rubric

| Level | Reference label | Reference interpretation |
|---:|---|---|
| 0 | Not applicable | Examined and not applicable to the solution. |
| 1 | Initial | Initial or ad hoc implementation. |
| 2 | Basic | Defined process or practice, but inconsistent. |
| 3 | Intermediate | Established process or practice, partially consistent. |
| 4 | Advanced | Mature, consistent process or practice. |
| 5 | Excellence | Optimized and a reference within the assessment context. |

This rubric is ordinal and descriptive. It is not CMMI capacity, ISO/IEC 15504 compliance, an interval scale, a universal maturity model, or a percentage. Organizations may customize labels and interpretations in CSAAS as an Administrator, but comparable cycles should preserve semantics and criteria.

A level must be justified by the applicable interpretation criteria and by evidence used. The existence of an artifact alone does not prove a level; the artifact must be interpreted in relation to usage, consistency, currency, coverage, and the expected outcome.

## Weighted aggregation

Let `e_ls` be the level assigned to station `s` in line `l`, with `e_ls in {1,2,3,4,5}`. The rubric value 0 is excluded.

### Station result

```text
E_ls = e_ls
```

### Weighted line index

Let `S_l+` be the set of applicable stations in line `l`, and `p_ls` the contextual weight of station `s`.

```text
L_l = sum(p_ls * E_ls) / sum(p_ls)
      for s in S_l+
```

### Effective station weight

Let `p_l` be the line weight and `p_ls` be the station weight.

```text
p_ls* = p_l * p_ls
```

### System synthesis index

```text
A_sys = sum(p_l * p_ls * E_ls) / sum(p_l * p_ls)
        for l in L and s in S_l+
```

Default weighting gives equal participation to each considered line and equal participation to each considered station within a line. In explicit notation, the default is `100% / |L|` for each considered line and `100% / |S_l|` for each station in line `l`.

The line index is used as the value on one radar-chart axis. The line weight affects the system synthesis only; it must not be applied again to enlarge a line's radar radius.

### Interpretation rules

- The values 1--5 are ordered codes, not interval measurements.
- Differences such as 0.5 are not proportional units of improvement.
- The weighted indices are descriptive outputs for visualization and prioritization.
- The primary interpretation remains the station profile, justification, evidence, and applicability.
- No valid station produces an undefined result.
- Weights represent solution-context priorities, not empirically proven universal importance.
- Weight configurations and captured weights must be retained per assessment.
- Later weight changes must not replace historical assessment weights.
- A synthesis must report valid station count, excluded stations, and weights used.

## Assessment process

1. Define the organization, team, system, responsible assessor, date, and assessment cycle.
2. Review the applicable lines and stations.
3. Confirm the contextual line and station weights.
4. Create the assessment and associate it with a weight configuration/version.
5. For each applicable station:
   - review the expected outcome and assertion;
   - collect observable evidence;
   - assign 1--5;
   - record the justification and evidence.
6. Mark inapplicable stations as 0 only after explicit review.
7. Review missing evidence, pending stations, weights, and justifications.
8. Generate station, line, and system syntheses.
9. Interpret results together with the evidence and context.
10. Retain the assessment as a baseline for later cycles.

In organizational use, an individual assessor may complete the instrument, but collaborative review by architecture peers or technical leaders is recommended to reduce self-assessment bias. Original classifications and justifications should remain in the record, even when consensus is later achieved.

## Evidence and justification

An evidence record should identify:

- the source, artifact, repository, pipeline, dashboard, policy, decision record, or interview;
- the observed condition;
- the relation to the station outcome;
- the scope and time of observation;
- sufficiency and known limitations;
- the assessor and review status.

A valid justification should explain:

- why the station applies or does not apply;
- which interpretation criteria were satisfied;
- which evidence was used;
- what limitations or ambiguities remain;
- whether a follow-up or ATD investigation is needed.

Preserve conflicting or incomplete evidence. A single screenshot, document, or policy does not automatically prove that a practice is operational, consistent, or effective.

## Architectural Technical Debt (ATD) operationalization

CSAAF does not treat a low station level or adverse evidence as ATD automatically. It treats such information as a signal.

Investigate a signal through the following steps:

1. Identify the related architectural assertion and outcome.
2. Verify applicability and evidence sufficiency.
3. Identify the decision, condition, or compromise that created the signal.
4. Relate the condition to affected quality attributes, risks, or evolution constraints.
5. Identify current or future consequences, such as change-cost growth, operational risk, or limitation of maintainability.
6. Classify the signal as:
   - confirmed ATD item;
   - not characterized as ATD; or
   - insufficient evidence.
7. For confirmed ATD, record evidence, consequences, priority, owner, and treatment state.
8. Follow the item across later cycles until accepted, monitored, mitigated, or resolved.

Confirmation requires all of the following:

- an identifiable architectural decision or condition;
- observable evidence;
- an impact or risk affecting quality or evolution;
- a plausible current or future consequence.

ATD priority is separate from the station level. Consider impact, urgency, risk, expected cost, and solution context. There is no automatic mapping from level 1--5 to severity or priority.

## Contextual architectural profile

A contextual profile is the set of:

- applicable stations and levels 1--5;
- stations marked 0 because not applicable;
- not-yet-assessed stations;
- insufficient-evidence cases;
- justifications;
- evidence records;
- contextual weights;
- historical comparisons.

The profile is not a global quality score, a maturity certificate, or an ATD quantity.

### Longitudinal comparison

For comparisons over time:

- preserve the instrument and catalogue versions;
- preserve the applicability rules;
- preserve or explicitly document the weight versions;
- compare at least as much of station-level evidence as the aggregate;
- distinguish change, stability, and regression;
- record the context at each cycle.

Only a change with comparable evidence and rules can support a defensible conclusion of evolution or regression.

## Multiple assessors

When several assessors evaluate the same solution:

- preserve each original classification;
- preserve individual justifications and evidence interpretations;
- do not treat averaging as an automatic resolution of disagreement;
- review criteria and evidence directly;
- use peer review or consensus if appropriate;
- retain the original and final classifications.

CSAAF provides no universal rule for inter-rater agreement or consensus. Those properties require additional empirical validation.

## Companion system: CSAAS

CSAAS operationalizes CSAAF through:

- organization, team, and system management;
- SMoSA line and station management;
- architecture assessment creation;
- rubric, outcome, and evidence-example customization by Administrators;
- line and station weight configuration;
- station level, justification, and evidence recording;
- weighted line and system calculations;
- radar visualization and reports;
- comparison of assessments for the same system.

The reference implementation described in the doctoral thesis uses a web interface with React, TypeScript, Vite, and Tailwind CSS; a Node.js and Express API; SQL Server persistence; Docker packaging; and Kubernetes configuration. Authentication uses JWT and role-based access control.

The implementation has known scope and status constraints:

- the active implementation is documented through the thesis repository and screenshots, not as a software release in this repository;
- it does not perform automatic collection of system metrics;
- it does not execute architectural fitness functions automatically;
- PDF and spreadsheet export are not in the implemented scope described by the thesis;
- level 0 is initialized for every station and is not a separate pending state;
- weight versions are supported, but database and application validation details must be preserved;
- the framework, catalog, and software do not constitute certification or ATD effectiveness evidence.

## Empirical evaluation summarized

The framework and companion artifacts were demonstrated and evaluated with 19 experienced software architects in two cycles:

- Cycle 1: 10 participants (P1--P10);
- Cycle 2: 9 participants (P1--P19 numbering is pseudonymous; P11--P19 in the second cycle).

The instrument used:

- 42 closed items on a six-point agreement scale: 1--2 disagreement, 3--4 intermediate, 5--6 agreement;
- 22 open questions.

The study examined perceived usefulness, perceived ease of use, and behavioral intention for SMoSA, CSAAF, and CSAAS. Closed responses were analyzed through frequencies and grouped categories; the questionnaire scale was not confused with the CSAAF 0--5 station rubric.

The empirical study does not demonstrate:

- causal reduction of ATD;
- longitudinal effectiveness in real organizations;
- universal prediction of architectural quality;
- inter-rater reliability for the station rubric;
- a direct effect of the numerical index on project outcomes.

The reported evidence supports perceived adequacy, usability, understandability, trust, and adoption intention in the study context, subject to the stated limitations.

## Normative alignment

CSAAF aligns conceptually with the following standards but is not a formal compliance implementation:

| Reference | Conceptual contribution | CSAAF relation |
|---|---|---|
| ISO/IEC/IEEE 42010:2022 | Architecture descriptions, stakeholders, concerns, views, viewpoints, and correspondence | Context, concerns, representations, and evidence traceability |
| ISO/IEC/IEEE 42020:2019 | Architectural processes, including evaluation | Evaluation as an iterative architecture process |
| ISO/IEC/IEEE 42030:2019 | Objectives, criteria, approaches, and evaluation methods | Explicit outcomes, applicability, interpretation, evidence, and judgments |
| ISO/IEC 25010:2023 | Product quality model | Quality characteristics used as assessment references |
| ISO/IEC 25040 | Quality evaluation process | Guidance for specification, planning, execution, and recording |

CSAAF is a research artifact and has not undergone a formal standards conformity or certification process.

## Complete default outcome and evidence catalogue

The following catalogue contains the 82 stations distributed across ten thematic lines. It is a default reference: outcomes and evidence examples may be adapted by authorized organizational administrators while retaining comparable semantics across cycles.

The station names and framework terminology follow the international source terminology; outcome and evidence descriptions below reproduce the Portuguese thesis catalogue verbatim to preserve fidelity to the reviewed research artifact.

### L1 - Strategic Principles and Decisions (7 stations)

| Station | Expected outcome | Observable evidence example |
|---|---|---|
| API-First Design | API-First institucionalizado com governance, mock servers e portais. | API Gateway com dev portal, mocks automatizados, design review com equipe técnica/negócio. |
| Architectural Trade-offs | Decisões são monitoradas e adaptadas conforme feedback real. | Revisão de ADRs após operação, traceabilidade entre requisitos, decisões e métricas. |
| Domain-Driven Design (DDD) | Estratégias de domínio orientam decisões arquiteturais; domínio evolutivo e refatorado. | Refatorações frequentes baseadas em domínio, integrações contextuais claras e governadas. |
| Evolutionary Architecture | Arquitetura suportada por fitness functions automatizadas e validações contínuas. | Ferramentas como ArchUnit, fitness functions no CI/CD, feedback arquitetural automatizado. |
| Legacy Modernization & Integration | Arquitetura híbrida operando com governança entre legados e novos sistemas. | Orquestração entre sistemas, gateway de integração, indicadores de migração. |
| Separation of Concerns / High Cohesion & Low Coupling | Modularidade arquitetural maximizada com boundaries bem definidos. | Monitoramento via métricas estruturais (e.g., Afferent/Efferent Coupling), arquitetura hexagonal. |
| SOLID, DRY, KISS, YAGNI | Princípios aplicados de forma sistemática com coaching e revisões formais. | Training interno, guias de estilo validados por arquitetura, ferramentas como Sonar. |

### L2 - Quality Attributes and Techniques (11 stations)

| Station | Expected outcome | Observable evidence example |
|---|---|---|
| Availability | SLA formalizado, alta disponibilidade garantida por arquitetura redundante. | Cluster ativo-ativo, replicação, testes de falha automatizados, 99.9\%+ uptime documentado. |
| Disaster Recovery | DR automatizado, testado periodicamente, com RTO/RPO definidos. | Failover georredundante, recuperação automatizada testada em produção. |
| Load Balancing | Balanceamento global com geo-routing e failover ativo. | Distribuição por tipo de requisição, regiões, métricas em tempo real. |
| Maintainability | Arquitetura modular com documentação viva e métricas de manutenção. | Arquitetura baseada em contratos, testabilidade, rollback fácil, pipelines robustos. |
| Partitioning/Sharding | Particionamento inteligente com rebalanço automático e escalável. | Rebalanceamento dinâmico, elasticidade no armazenamento. |
| Performance | Arquitetura projetada para alta performance com autoescalonamento. | Perf dashboards, objetivos de latência, budget de performance incluído nas decisões arquiteturais. |
| Portability | Ambientes replicáveis com scripts e automação (ex: Docker, IaC). | Infraestrutura como código, execução multi-cloud, pipelines com deploy em múltiplos targets. |
| Redundancy & Failover | Redundância total com testes regulares de failover e DR drills. | Testes de falha automatizados, ambientes tolerantes a falhas, Chaos Monkey. |
| Scalability | Escalonamento dinâmico baseado em métricas com orquestração automatizada. | Escalabilidade sob demanda via eventos, serverless, testes de estresse automatizados. |
| Security | Arquitetura orientada por segurança com monitoramento contínuo e testes automatizados. | Threat modeling, security champion, políticas e testes de segurança automatizados em pipelines. |
| Usability | Experiência do usuário medida e otimizada com métricas e A/B testing. | Personas, jornadas mapeadas, design system validado e iterado continuamente. |

### L3 - Architectural Styles (11 stations)

| Station | Expected outcome | Observable evidence example |
|---|---|---|
| BFF | Múltiplos BFFs com lógica desacoplada e tratadores de segurança e contexto. | Esteira CI/CD separada, ownership do BFF no time de produto. |
| Clean Architecture | Camadas totalmente isoladas com injeção de dependência e testes unitários por camada. | Inversão completa de dependência, tests-only core, gateways substituíveis. |
| Event-Driven Architecture (EDA) | Arquitetura centrada em eventos com coreografia distribuída e monitoramento. | Core assíncrono, coreografia, CQRS com eventos, testes de resiliência. |
| Hexagonal | Arquitetura hexagonal madura com testes automatizados e plugabilidade total. | Substituição de adaptadores sem impacto, cobertura de testes por porta completa. |
| Layered | Isolamento rigoroso de responsabilidades com testes e contratos entre camadas. | Inversão de dependência, contratos bem definidos, injeção de dependência centralizada. |
| MACH | Arquitetura MACH completa com governança API-first e CI/CD multicanal. | Microserviços, APIs, cloud-native, headless CMS, deploy desacoplado. |
| Micro Frontend | Micro frontends com deploy e ciclo de vida totalmente independentes. | Design tokens compartilhados, CI/CD modular, ownership por domínio de produto. |
| Microservices | Microserviços maduros com observabilidade, deploy e escalabilidade autônomos. | Service mesh, BFFs, contratos fortes, versionamento e esteiras separadas. |
| Monolithic | Monólito modular bem definido, pronto para extração de serviços. | Mapas de dependências, ADRs sobre extração futura, automação de métricas de acoplamento. |
| Serverless | Arquitetura predominantemente serverless com monitoramento e CI/CD. | Funções desacopladas, observabilidade serverless, billing otimizado por função. |
| Service-Oriented Architecture (SOA) | SOA com governança formal e reuso de serviços através de catálogo. | Orquestração por BPM, contratos compostos, catalogação e gestão por domínio. |

### L4 - Architectural Patterns (9 stations)

| Station | Expected outcome | Observable evidence example |
|---|---|---|
| API Gateway | Plataforma de API Gateway com versionamento, rate-limiting e dev portal. | Kong, Ambassador, Azure API Management com métricas e plugins ativos. |
| Circuit Breaker | Gerenciamento completo de falhas com circuit breaker inteligente e alerta. | Auto tuning de limites, dashboards de saúde, fallback validado. |
| CQRS | CQRS com escalabilidade autônoma para leitura e escrita e integração com Event Sourcing. | Streams assíncronos, cache separado, métricas por canal. |
| Database per Service | Isolamento completo com mecanismos de replicação, sincronização e antifraude. | CDC, publish-subscribe, versionamento de dados e contratos. |
| Event Sourcing | Event store com versionamento, projeções e escalabilidade nativa. | Armazenamento otimizado, auditoria, versionamento de comandos. |
| MVC | Implementação de MVC com testes independentes e injeção de dependência. | Arquitetura plugável, injeção de dependências, mocks e testes isolados. |
| MVVM | MVVM aplicado com ferramentas reativas e arquitetura desacoplada. | Testes automatizados, separação completa de UI e lógica, uso extensivo de binding. |
| Proxy Pattern | Camada de proxies com roteamento dinâmico, métricas e adaptação de contexto. | Proxy configurável por contexto, logs centralizados. |
| Saga | Sagas coreografadas com monitoramento e compensações automáticas. | Monitoramento de fluxos, análise de impacto, tracing distribuído. |

### L5 - Cloud and Distributed Architecture (9 stations)

| Station | Expected outcome | Observable evidence example |
|---|---|---|
| Data Replication | Replicação inteligente com monitoramento e balanceamento de leitura/gravação. | Multi-region, replicação eventual, fallback automatizado. |
| Edge Computing | Arquitetura com computação distribuída, baixa latência e sincronização com cloud. | Inferência no edge, sincronização automática, gerenciamento remoto centralizado. |
| Eventual Consistency | Gerenciamento robusto de inconsistências com compensações automáticas e SLA. | Projeções, tolerância a desvio temporário, arquitetura baseada em eventos. |
| IaaS | Ambiente IaaS escalável, monitorado e gerenciado por infraestrutura como código. | Pipelines de infraestrutura, auto healing, dashboards e alertas centralizados. |
| Multicloud | Multicloud resiliente com orquestração e balanceamento inteligente. | Painel unificado, políticas replicadas, logs centralizados. |
| PaaS | Plataforma abstrata de execução desacoplada da infraestrutura subjacente. | Escalabilidade horizontal automática, logs e métricas embutidas. |
| Queuing Systems | Orquestração de mensagens com rastreamento, escalabilidade e alta disponibilidade. | Filas distribuídas, métricas de throughput, autoscaling de consumidores. |
| SaaS | Modelo de entrega SaaS completo, multi-tenant, com gestão de contratos e métricas. | Single Sign-On (SSO), RBAC, auditoria e monitoramento de uso. |
| Service Discovery | Service mesh com balanceamento, autenticação e observabilidade integrados. | Sidecars, service mesh, atualização automática de rotas. |

### L6 - Data Architecture (8 stations)

| Station | Expected outcome | Observable evidence example |
|---|---|---|
| Change Data Capture (CDC) | CDC com replicação em tempo real e rastreamento completo de alterações. | Streams baseados em logs, pipelines reativos, replicação de eventos com versionamento. |
| Data Governance | Governança ativa com auditoria, rastreabilidade e compliance regulatório. | Compliance com LGPD/GDPR, alertas, dashboards e auditoria ativa. |
| Data Lakes & Data Warehouses | Governança, versionamento e lineage integrados entre lake e warehouse. | Plataformas com lineage, autosserviço, contratos versionados. |
| Data Mesh | Governança federada com autodiscovery, catálogo e monitoramento. | Plataformas com lineage, autosserviço, contratos versionados. |
| Data Quality | Gestão contínua com SLAs de qualidade e dashboards em tempo real. | Compliance com LGPD/GDPR, alertas, dashboards e auditoria ativa. |
| ETL/ELT Processes | Arquitetura de dados moderna com integração entre fontes e destinos em tempo real. | KPIs de qualidade, feedback automático, painéis de score. |
| Lambda Architecture | Arquitetura lambda otimizada com tolerância a falhas e consistência eventual. | Delta Lake, Iceberg, metadados versionados, segurança embutida. |
| Real-Time Data Streaming | Processamento contínuo com garantias de entrega e baixa latência. | Streams dominantes, fallback para batch, integração com lakehouse. |

### L7 - Security Practices (6 stations)

| Station | Expected outcome | Observable evidence example |
|---|---|---|
| API Security Practices | OWASP API Top 10 mitigado com testes, automação e governança. | RBAC, logs de auditoria, métricas de login, alertas de falhas. |
| Container Security | Pipeline com validação contínua, base mínima e políticas de runtime. | WAF, DAST, SAST, análise de comportamento, detecção de anomalias. |
| OAuth & SSO Authentication | Autenticação federada com múltiplos provedores e autorização granular. | Ferramentas como IriusRisk, geração automática baseada em arquitetura. |
| Secure by Design | Segurança sistemática com automação de checagens e cultura difundida. | Pipelines CI/CD, validação por estágio, logs estruturados. |
| Threat Modeling | Processo contínuo de threat modeling com ferramentas e revisão colaborativa. | Políticas dinâmicas, autenticação contínua, least privilege. |
| Zero Trust Architecture | Zero Trust completo com políticas baseadas em identidade e contexto. | Pipelines com análise estática/dinâmica e fuzz testing automatizados. |

### L8 - Agile and DevOps Practices (7 stations)

| Station | Expected outcome | Observable evidence example |
|---|---|---|
| 12-Factor App | Arquitetura 12-Factor completa com governança e automação. | Feature flags, configs auditáveis, validação em runtime. |
| Architecture at Scale (SAFe, LeSS) | Governança leve com decisões distribuídas e runway arquitetural contínuo. | Port binding, dev/prod paridade, admin tasks como processos. |
| Configuration Management | Gestão robusta com validação automática, rollback e segurança. | Auto-remediação, SLIs, testes baseados em sinais de produção. |
| Continuous Delivery (CD) | Entrega contínua com testes, rollback e automação ponta a ponta. | Quality gates automatizados, SAST, SonarQube, métricas rastreadas. |
| Continuous Integration (CI) | Integração contínua com cobertura total, testes paralelos e integração em múltiplos ambientes. | Scan automático, policy-as-code, alertas e bloqueios preventivos. |
| Infrastructure as Code (IaC) | Provisionamento automatizado e seguro com revisão e testes contínuos. | Entregas frequentes sem downtime, uso de flags, testes pós-deploy. |
| Observability & Monitoring | Sistema observável com correlação de eventos, SLIs e SLOs definidos. | Policy as Code, PRs com validação, pipelines GitOps. |

### L9 - Modeling and Documentation (8 stations)

| Station | Expected outcome | Observable evidence example |
|---|---|---|
| ADRs (Architecture Decision Records) | ADRs revisadas periodicamente, versionadas e rastreáveis por requisito. | Diagramas gerados automaticamente via código (ex: Structurizr). |
| arc42 | arc42 evolutivo e vinculado a ferramentas, código e ciclo de vida. | Integração com EA tools, análise de impacto, rastreabilidade. |
| ArchiMate | ArchiMate integrado a repositório corporativo com governança de arquitetura. | Diagramas automáticos a partir de modelos, atualizados com o código. |
| C4 Diagrams | Diagramação completa e atualizada com integração ao processo de desenvolvimento. | OpenAPI versionado, métricas financeiras, autenticação federada. |
| Event Storming | Event Storming institucionalizado com documentação de contextos e integrações. | Stakeholders mapeados, documentação orientada por cenário. |
| Markdown with Mermaid | Markdown como fonte oficial viva da documentação técnica e arquitetural. | Atualizações regulares com impacto direto em design técnico. |
| UML | UML integrado ao ciclo de desenvolvimento e validado com stakeholders. | Ferramentas de ADR, links em PRs e documentação viva. |
| Viewpoints & Perspectives (4+1) | Visões e perspectivas integradas com validação de stakeholders e rastreabilidade. | Geração automatizada, links com código e decisões. |

### L10 - Measurement and Evaluation (6 stations)

| Station | Expected outcome | Observable evidence example |
|---|---|---|
| AHP | AHP institucionalizado com apoio a decisões estratégicas e de arquitetura técnica. | Repositório de resultados históricos e melhoria contínua. |
| ALMA | ALMA integrado a decisões evolutivas e métricas de manutenção organizacional. | Relatórios com recomendações e rastreamento de impacto. |
| Architectural Quality Evaluation | Medição contínua e integrada à evolução arquitetural e indicadores de negócio. | Ferramentas automatizadas e histórico de decisões. |
| ATAM | ATAM institucionalizado com análise de riscos, cenários e sensibilização dos stakeholders. | Preview automático em PR, integração com ferramentas como Docusaurus. |
| Quality Attribute Measurement | Avaliação automatizada e dashboards com SLIs/SLOs de atributos arquiteturais. | Avaliações quantitativas, dashboards e comparações históricas. |
| SAAM | SAAM como prática contínua para evolução e seleção arquitetural baseada em cenários. | Ciclos curtos de avaliação, feedback baseado em cenários. |

## Reproducibility package

For transparent reuse or Zenodo deposition, the package should preserve:

- this specification;
- the thesis source and PDF;
- the complete 82-station catalogue;
- the SMoSA source or snapshot;
- rubric versions and customization history;
- assessment data schemas and weight capture fields;
- anonymized empirical data and data dictionary;
- open and closed-question instruments;
- CSAAS architecture documentation and screenshots;
- limitations and unresolved validation items.

Do not publish identifiable organizations, participants, confidential evidence, credentials, or private architecture records.

## Citation

```bibtex
@doctoralthesis{silveira2026csaaf,
  author = {Silveira Neto, Manoel Valerio da},
  title = {Continuous Software Architecture Assessment},
  school = {Pontifical Catholic University of Parana},
  year = {2026}
}
```

## Suggested Zenodo metadata

- **Title:** Continuous Software Architecture Assessment Framework (CSAAF): Reference Specification and 82-Station Outcome/Evidence Catalogue
- **Author:** Manoel Valerio da Silveira Neto
- **Description:** English reference specification of CSAAF, including scope, applicability, ordinal rubric, weighted aggregation, evidence, ATD operationalization, assessment process, contextual profile, empirical evaluation status, and the complete SMoSA-derived catalogue.
- **Keywords:** software architecture; architecture assessment; continuous assessment; evidence-based assessment; architectural technical debt; SMoSA; CSAAF; CSAAS
- **License:** CC BY-SA 4.0
- **Language:** English
- **Resource type:** Documentation / research framework
- **Version:** 2026

## Limitations

- Content validity and practical clarity depend on continued expert review.
- The rubric is ordinal and should not be interpreted as a universal capacity scale.
- The weighted indices are descriptive and may be sensitive to configurational choices.
- The catalogue is contextual and may require adaptation.
- CSAAS 0 initialization requires a completed traversal to distinguish non-applicable stations safely.
- Inter-rater agreement was not estimated in the reported research.
- No causal evidence demonstrates ATD reduction or longitudinal effectiveness.
- CSAAS export, automated metric collection, and automatic fitness-function execution were not implemented in the studied scope.

