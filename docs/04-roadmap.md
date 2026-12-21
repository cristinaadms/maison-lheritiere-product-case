# 04 · Roadmap

[← Voltar ao README](../README.md)

> Roadmap **orientado a resultados**: cada horizonte está ligado a um OKR, e não a uma lista de features com datas fixas. A única data fixa é o lançamento público do rebranding: **06/04/2027**.

## Now / Next / Later

| | **NOW** · T1 2027 | **NEXT** · T2 2027 | **LATER** · T3–T4 2027 |
|---|---|---|---|
| **Tema** | Fundação e lançamento | Diferenciação | Relação de longo prazo |
| **Resultado esperado** | Mobile converte; fiéis migram sem atrito (O1, O2) | Personalização vira hábito (O3) | Conexão entre canais e circularidade (O1, O3) |
| **Iniciativas** | Design system *Atelier* · Novo PDP e checkout mobile · Compra sem cadastro · Migração de contas · Pré-acesso VIP | Personalização (monograma e bordado) · Embalagem e mensagem de presente · Histórias *Ce qui se transmet* | Ma Malle (baú digital) · Perfil da cliente no tablet da loja · Reparo agendado online · Piloto de recompra Héritage (Lyon e Paris) |
| **Confiança** | 🟢 Alta | 🟡 Média | 🟠 Exploratória |

## Linha do tempo

```mermaid
---
config:
  theme: "base"
  themeVariables:
    fontFamily: "Georgia, serif"
    titleColor: "#A65A41"
    textColor: "#8A8A8A"
    gridColor: "#E6DCCF"
    sectionBkgColor: "#F6EEE4"
    altSectionBkgColor: "#FBF8F3"
    sectionBkgColor2: "#F6EEE4"
    taskBkgColor: "#C47A5F"
    taskBorderColor: "#A65A41"
    taskTextColor: "#FFFFFF"
    taskTextLightColor: "#FFFFFF"
    taskTextDarkColor: "#A8775C"
    taskTextOutsideColor: "#A8775C"
    doneTaskBkgColor: "#F1E6D8"
    doneTaskBorderColor: "#B9A48C"
    critBkgColor: "#7E3F2C"
    critBorderColor: "#7E3F2C"
  gantt:
    barHeight: 26
    barGap: 8
    topPadding: 60
    leftPadding: 150
    fontSize: 12
    sectionFontSize: 13
    numberSectionStyles: 2
---
gantt
    title Projeto Transmission · Roadmap 2026–2027
    dateFormat  YYYY-MM-DD
    axisFormat  %m/%y
    tickInterval 1month
    todayMarker off

    section Discovery
    Pesquisa e testes                 :done, d1, 2026-10-01, 2026-12-15

    section NOW · Fundação
    Design system                     :n1, 2027-01-04, 6w
    Produto e checkout                :n2, 2027-01-18, 8w
    Migração                          :n3, 2027-02-01, 6w
    VIP                               :n4, 2027-03-22, 2w
    Lançamento do rebranding          :milestone, crit, m1, 2027-04-06, 0d

    section NEXT · Diferenciação
    Monograma                         :x1, 2027-04-12, 8w
    Presentes                         :x3, 2027-05-10, 4w
    Bordado                           :x2, 2027-05-24, 6w

    section LATER · Relação
    Ma Malle                          :l1, 2027-07-05, 10w
    Perfil na loja                    :l2, 2027-08-16, 8w
    Reparo online                     :l3, 2027-09-13, 6w
    Piloto Héritage                   :l4, 2027-10-04, 10w
```

## Marcos e critérios de go / no-go

| Marco | Data | Critério para avançar | Decisão |
|---|---|---|---|
| **M0** Discovery concluído | 15/12/2026 | Hipóteses H1 e H2 validadas | Go |
| **M1** Beta fechado (colaboradoras e 200 clientes) | 08/03/2027 | 0 bugs críticos · LCP ≤ 3 s · checkout concluído por ≥ 90% no teste moderado | Pendente |
| **M2** Pré-acesso VIP | 22/03/2027 | Migração de contas ≥ 99,5% sem erro | Pendente |
| **M3** Lançamento público | 06/04/2027 | Checklist de go-live 100% ([ver rollout](07-lancamento-e-rollout.md)) | Pendente |
| **M4** Revisão de resultados do T2 | 30/06/2027 | Conversão mobile ≥ 1,3% · guardrails das fiéis respeitados | Pendente |

## Como o roadmap é atualizado

- **Mensalmente**, na revisão de produto com a diretoria, com base nos KRs.
- Itens em **Later** podem mudar de forma ou sair do roadmap conforme os aprendizados.
- Mudanças de escopo em **Now** exigem um trade-off explícito registrado no [log de decisões](08-riscos-e-decisoes.md).

[← Anterior](03-visao-e-estrategia.md) · [Próximo: 05 · Backlog →](05-backlog.md)
