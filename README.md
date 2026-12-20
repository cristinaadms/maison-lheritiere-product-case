# Maison L'Héritière: Projeto *Transmission*

> **Case de Product Management e Product Ownership** · Rebranding digital de uma maison francesa de acessórios femininos

![status](https://img.shields.io/badge/status-case%20de%20portf%C3%B3lio-8B5E3C) ![tipo](https://img.shields.io/badge/marca-fict%C3%ADcia-lightgrey) ![idioma](https://img.shields.io/badge/idioma-PT--BR-blue)

> **Aviso:** a Maison L'Héritière é uma **marca fictícia**. Pessoas, números, pesquisas e resultados foram criados para este estudo de caso. Qualquer semelhança com marcas reais é coincidência.

---

## Resumo do case em 30 segundos

A **Maison L'Héritière** é uma marca familiar de acessórios femininos fundada em **1962, em Lyon**: carrés de seda, bolsas de couro, cintos, luvas e bijuterias. Hoje ela é comandada pela neta da fundadora, a *héritière* que dá nome à casa.

A marca é respeitada, mas está **envelhecendo junto com a clientela**:

| Indicador (2025) | Valor |
|---|---|
| Faturamento | € 38 mi (**−4% a/a**) |
| Idade média da cliente | **54 anos** |
| Clientes entre 25 e 40 anos | **9%** da base |
| Tráfego mobile vs. receita mobile | **71%** do tráfego, só **38%** da receita |
| Conversão mobile vs. desktop | **0,9%** vs. **2,4%** |

A diretoria aprovou um **rebranding** com o novo posicionamento *« Ce qui se transmet »* (“O que se transmite”). Como **Product Manager / Product Owner** do programa digital ***Transmission***, minha missão foi:

> **Traduzir o rebranding em produto: atrair a nova geração sem perder as clientes que sustentam a marca há décadas.**

---

## O que este repositório demonstra

| Competência | Onde ver |
|---|---|
| Entendimento do negócio e definição do problema | [01 · Contexto e problema](docs/01-contexto-e-problema.md) |
| Product Discovery (entrevistas, personas, JTBD, Opportunity Solution Tree) | [02 · Discovery](docs/02-discovery.md) |
| Visão de produto, estratégia, North Star e OKRs | [03 · Visão e estratégia](docs/03-visao-e-estrategia.md) |
| Roadmap orientado a resultados (Now / Next / Later) | [04 · Roadmap](docs/04-roadmap.md) |
| Épicos, user stories, critérios de aceite (Gherkin) e priorização RICE | [05 · Backlog](docs/05-backlog.md) · [backlog.csv](backlog/backlog.csv) |
| Métricas, guardrails e experimentos | [06 · Métricas e experimentos](docs/06-metricas-e-experimentos.md) |
| Go-to-market, rollout gradual e gestão de mudança | [07 · Lançamento e rollout](docs/07-lancamento-e-rollout.md) |
| Gestão de riscos e registro de decisões | [08 · Riscos e decisões](docs/08-riscos-e-decisoes.md) |
| Stakeholders, RACI e rituais do time | [09 · Stakeholders e rituais](docs/09-stakeholders-e-rituais.md) |
| Resultados, aprendizados e o que eu faria diferente | [10 · Resultados e retrospectiva](docs/10-resultados-e-retrospectiva.md) |
| Templates de issue no GitHub | [.github/ISSUE_TEMPLATE](.github/ISSUE_TEMPLATE) |

---

## A estratégia em uma imagem

```mermaid
flowchart LR
    P["Problema<br/>Marca vista como 'da minha avó'<br/>+ mobile que não converte"] --> V["Visão<br/>Peças feitas para serem herdadas<br/>e reinventadas"]
    V --> B1["Aposta 1<br/>Experiência mobile<br/>com a nova identidade"]
    V --> B2["Aposta 2<br/>Personalização<br/>(monograma e bordado)"]
    V --> B3["Aposta 3<br/>Ma Malle<br/>baú digital das peças"]
    V --> B4["Aposta 4<br/>Héritage<br/>reparo e recompra"]
    B1 & B2 & B3 & B4 --> NS["North Star<br/>Clientes engajadas<br/>em 90 dias"]
```

## Estrutura do repositório

```
maison-lheritiere-product-case/
├── README.md
├── docs/
│   ├── 01-contexto-e-problema.md
│   ├── 02-discovery.md
│   ├── 03-visao-e-estrategia.md
│   ├── 04-roadmap.md
│   ├── 05-backlog.md
│   ├── 06-metricas-e-experimentos.md
│   ├── 07-lancamento-e-rollout.md
│   ├── 08-riscos-e-decisoes.md
│   ├── 09-stakeholders-e-rituais.md
│   └── 10-resultados-e-retrospectiva.md
├── backlog/
│   └── backlog.csv          ← importável no GitHub Projects / Jira
└── .github/
    └── ISSUE_TEMPLATE/
        ├── user_story.md
        └── experimento.md
```

## Como ler

- **Recrutador(a) com 2 minutos:** este README e o [10 · Resultados](docs/10-resultados-e-retrospectiva.md).
- **Head de Produto com 10 minutos:** acrescente [02 · Discovery](docs/02-discovery.md), [03 · Visão](docs/03-visao-e-estrategia.md) e [08 · Decisões](docs/08-riscos-e-decisoes.md).
- **Avaliação técnica de PO:** [05 · Backlog](docs/05-backlog.md) e o [backlog.csv](backlog/backlog.csv).

---

**Autora:** Cristina de Moura · Product Manager / Product Owner
