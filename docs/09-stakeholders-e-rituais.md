# 09 · Stakeholders e rituais

[← Voltar ao README](../README.md)

## Mapa de stakeholders

```mermaid
quadrantChart
    title Poder x Interesse
    x-axis Baixo interesse --> Alto interesse
    y-axis Baixo poder --> Alto poder
    quadrant-1 Gerenciar de perto
    quadrant-2 Manter satisfeito
    quadrant-3 Monitorar
    quadrant-4 Manter informado
    CEO: [0.9, 0.95]
    Marketing: [0.85, 0.75]
    Financeiro: [0.35, 0.8]
    Operações e Ateliê: [0.7, 0.6]
    Gerentes de loja: [0.8, 0.4]
    CRM: [0.75, 0.45]
    Jurídico e DPO: [0.3, 0.55]
    Agência de branding: [0.6, 0.25]
```

## Matriz RACI

> **R** = Responsável · **A** = Aprovador · **C** = Consultado · **I** = Informado

| Atividade | PM/PO | Designer | Tech Lead | Marketing | CEO | Operações | Lojas |
|---|---|---|---|---|---|---|---|
| Visão e OKRs do produto | **R** | C | C | C | **A** | I | I |
| Priorização do backlog | **A/R** | C | C | C | I | C | I |
| Design system *Atelier* | C | **R** | C | **A** | I | – | – |
| Arquitetura e integrações | C | – | **A/R** | – | I | C | – |
| Data de lançamento | C | I | C | **R** | **A** | C | I |
| Comunicação às clientes fiéis | C | C | – | **R** | **A** | – | C |
| Capacidade do ateliê (personalização) | C | – | – | I | I | **A/R** | – |
| Treinamento das lojas | **R** | C | – | C | I | I | **A** |

## Rituais do squad (sprints de 2 semanas)

| Ritual | Frequência | Duração | Objetivo |
|---|---|---|---|
| Planning | Início da sprint | 2 h | Definir a meta da sprint e o compromisso com o backlog |
| Daily | Diária | 15 min | Sincronização e impedimentos |
| Refinamento | Semanal | 1 h | Preparar histórias com a DoR |
| Review | Fim da sprint | 1 h | Demonstrar para os stakeholders, incluindo gerentes de loja |
| Retrospectiva | Fim da sprint | 1 h | Melhoria contínua do time |
| Discovery semanal | Semanal | 1 h | Entrevistas, testes e revisão da Opportunity Solution Tree (discovery contínuo) |

## Rituais com o negócio

| Ritual | Frequência | Participantes | Pauta |
|---|---|---|---|
| Revisão de produto | Mensal | CEO, diretoria e PM | Progresso dos OKRs, decisões pendentes, roadmap |
| Comitê de marca | Quinzenal | Marketing, Designer e PM | Coerência entre campanha e experiência digital |
| Voz da loja | Mensal | 3 gerentes de loja (rodízio) e PM | Feedback do balcão e dores das vendedoras |
| Painel de métricas | Semanal (assíncrono) | Todos | North Star, guardrails e experimentos |

[← Anterior](08-riscos-e-decisoes.md) · [Próximo: 10 · Resultados e retrospectiva →](10-resultados-e-retrospectiva.md)
