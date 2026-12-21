# 05 · Backlog do produto

[← Voltar ao README](../README.md)

> O backlog completo está em [`backlog/backlog.csv`](../backlog/backlog.csv), pronto para importar no Jira.

## Épicos

| ID | Épico | Aposta | OKR | Horizonte |
|---|---|---|---|---|
| **E1** | Design system *Atelier* | Atelier mobile | O2 | Now |
| **E2** | Página de produto mobile | Atelier mobile | O2 | Now |
| **E3** | Checkout em 3 etapas | Atelier mobile | O2 | Now |
| **E4** | Migração e reconhecimento das clientes fiéis | Ma Malle | O1 | Now |
| **E5** | Personalização | Personalização | O3 | Next |
| **E6** | Experiência de presente | Personalização | O1, O3 | Next |
| **E7** | Ma Malle: baú digital | Ma Malle | O1, O3 | Later |
| **E8** | Héritage: reparo e recompra | Héritage | O3 | Later |

## Priorização: RICE

> **RICE = (Alcance × Impacto × Confiança) ÷ Esforço**
>
> · Alcance: clientes impactadas por trimestre · Impacto: 0,25 a 3 · Confiança: 50% a 100% · Esforço: pessoas-semana

| Iniciativa | Alcance | Impacto | Confiança | Esforço | **RICE** | Decisão |
|---|---|---|---|---|---|---|
| Compra sem cadastro | 60.000 | 2 | 100% | 4 | **30.000** | Now |
| PDP leve (performance) | 90.000 | 1 | 80% | 6 | **12.000** | Now |
| Checkout em 3 etapas | 60.000 | 2 | 80% | 10 | **9.600** | Now |
| Migração de contas com histórico | 28.000 | 2 | 100% | 6 | **9.333** | Now (obrigatória para o lançamento) |
| Monograma em couro | 15.000 | 3 | 80% | 8 | **4.500** | Next |
| Mensagem e embalagem de presente | 12.000 | 1 | 80% | 3 | **3.200** | Next |
| Bordado em carrés | 10.000 | 2 | 50% | 8 | **1.250** | Next (depende da capacidade do ateliê) |
| Ma Malle (baú digital) | 20.000 | 2 | 50% | 16 | **1.250** | Later |
| Reparo agendado online | 3.000 | 2 | 80% | 6 | **800** | Later |
| Piloto de recompra Héritage | 2.000 | 3 | 50% | 14 | **214** | Later (aposta estratégica, aprovada fora do RICE) |
| App nativo | 30.000 | 1 | 50% | 60 | **250** | Fora de 2027 |

> **Nota:** o RICE orienta, mas não decide sozinho. O piloto Héritage tem RICE baixo e foi mantido porque é a **prova do posicionamento** do rebranding. A decisão está registrada em [D4](08-riscos-e-decisoes.md#d4--piloto-héritage-restrito-a-lyon-e-paris).

## User story em destaque

### US-301 · Comprar sem criar conta
**Épico:** E3 · **Persona:** Sophie · **Prioridade:** Must · **Estimativa:** 5 pts

> **Como** presenteadora com pouco tempo,
> **quero** finalizar minha compra sem criar uma conta,
> **para** comprar um presente em poucos minutos.

**Critérios de aceite**
```gherkin
Cenário: Compra como convidada
  Dado que tenho produtos no carrinho e não estou logada
  Quando escolho "Continuar sem conta" e informo e-mail, endereço e pagamento
  Então o pedido é criado e recebo a confirmação por e-mail

Cenário: E-mail já cadastrado
  Dado que informo um e-mail que já tem conta
  Quando finalizo a compra
  Então o pedido é ligado à minha conta, sem eu precisar fazer login
```

As demais histórias estão no [`backlog.csv`](../backlog/backlog.csv).

## Definition of Ready (DoR)
- [ ] Problema e persona claros
- [ ] Critérios de aceite escritos e revisados com QA
- [ ] Design aprovado, incluindo a versão mobile
- [ ] Métrica de sucesso definida

## Definition of Done (DoD)
- [ ] Critérios de aceite testados e aprovados
- [ ] Acessibilidade verificada
- [ ] Métricas funcionando
- [ ] Apresentado na Sprint Review

[← Anterior](04-roadmap.md) · [Próximo: 06 · Métricas e experimentos →](06-metricas-e-experimentos.md)
