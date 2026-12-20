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
gantt
    title Projeto Transmission · 2027
    dateFormat  YYYY-MM-DD
    axisFormat  %b

    section Discovery
    Discovery e experimentos H1–H4      :done,    d1, 2026-10-01, 2026-12-15

    section NOW · Fundação
    Design system Atelier               :active,  n1, 2027-01-04, 6w
    PDP e checkout mobile               :         n2, 2027-01-18, 8w
    Migração de contas                  :         n3, 2027-02-01, 6w
    Pré-acesso VIP (fiéis)              :         n4, 2027-03-22, 2w
    Lançamento público do rebranding    :milestone, m1, 2027-04-06, 0d

    section NEXT · Diferenciação
    Personalização MVP (monograma)      :         x1, 2027-04-12, 8w
    Bordado em carrés                   :         x2, 2027-05-24, 6w
    Presente e mensagem                 :         x3, 2027-05-10, 4w

    section LATER · Relação
    Ma Malle (baú digital)              :         l1, 2027-07-05, 10w
    Perfil da cliente na loja           :         l2, 2027-08-16, 8w
    Reparo agendado online              :         l3, 2027-09-13, 6w
    Piloto Héritage (recompra)          :         l4, 2027-10-04, 10w
```

## Marcos e critérios de go / no-go

| Marco | Data | Critério para avançar |
|---|---|---|
| **M0** Discovery concluído | 15/12/2026 | Hipóteses H1 e H2 validadas ✅ |
| **M1** Beta fechado (colaboradoras e 200 clientes) | 08/03/2027 | 0 bugs críticos · LCP ≤ 3 s · checkout concluído por ≥ 90% no teste moderado |
| **M2** Pré-acesso VIP | 22/03/2027 | Migração de contas ≥ 99,5% sem erro |
| **M3** Lançamento público | 06/04/2027 | Checklist de go-live 100% ([ver rollout](07-lancamento-e-rollout.md)) |
| **M4** Revisão de resultados do T2 | 30/06/2027 | Conversão mobile ≥ 1,3% · guardrails das fiéis respeitados |

## Como o roadmap é atualizado

- **Mensalmente**, na revisão de produto com a diretoria, com base nos KRs.
- Itens em **Later** podem mudar de forma ou sair do roadmap conforme os aprendizados.
- Mudanças de escopo em **Now** exigem um trade-off explícito registrado no [log de decisões](08-riscos-e-decisoes.md).

[← Anterior](03-visao-e-estrategia.md) · [Próximo: 05 · Backlog →](05-backlog.md)
