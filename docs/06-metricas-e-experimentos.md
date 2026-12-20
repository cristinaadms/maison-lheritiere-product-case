# 06 · Métricas e experimentos

[← Voltar ao README](../README.md)

## Árvore de métricas

```mermaid
flowchart TD
    NS["⭐ North Star<br/>Clientes engajadas em 90 dias"]
    NS --> A["Novas clientes<br/>que compram"]
    NS --> B["Clientes recorrentes<br/>que compram"]
    NS --> C["Clientes que interagem<br/>sem comprar"]

    A --> A1["Sessões mobile"]
    A --> A2["Conversão mobile"]
    A2 --> A21["Adição ao carrinho / PDP"]
    A2 --> A22["Carrinho → pedido"]
    A2 --> A23["LCP do PDP"]

    B --> B1["Recompra 12 meses<br/>(clientes 45+)"]
    B --> B2["Pedidos com<br/>personalização"]

    C --> C1["Peças registradas<br/>no Ma Malle"]
    C --> C2["Reparos agendados"]
    C --> C3["Recompras Héritage"]
```

## Métricas por nível

| Nível | Métrica | Frequência | Dono |
|---|---|---|---|
| **North Star** | Clientes engajadas em 90 dias | Semanal | PM |
| **Entrada** | Conversão mobile · % de novas clientes de 25 a 40 anos | Semanal | PM e Dados |
| **Funcionalidade** | Taxa de uso da compra sem cadastro · % de pedidos personalizados · registros no Ma Malle | Por sprint | PO |
| **Saúde técnica** | LCP p75 · taxa de erro no checkout · disponibilidade | Diária | Tech Lead |

## Guardrails

> Métricas que **não podem piorar** enquanto perseguimos os OKRs. Se um guardrail for violado, o rollout é pausado.

| Guardrail | Limite | Por quê |
|---|---|---|
| Recompra das clientes 45+ | Queda máxima de 2 p.p. | Proteger a base que sustenta a receita |
| Ticket médio | Queda máxima de 5% | Evitar que o rebranding “barateie” a marca |
| Taxa de devolução | Alta máxima de 1 p.p. | Personalização e novas fotos não podem gerar expectativa errada |
| Contatos no atendimento por pedido | Alta máxima de 10% | Mudanças não podem gerar confusão |
| NPS das clientes VIP | ≥ 50 | Termômetro da percepção das fiéis |

## Plano de experimentos

| ID | Hipótese | Tipo | Amostra / duração | Métrica primária | Resultado |
|---|---|---|---|---|---|
| **EXP-01** | Compra sem cadastro aumenta a conversão carrinho → pedido no mobile | A/B (50/50) | ~18.000 sessões / 4 semanas | Carrinho → pedido | ✅ **+27%** (p < 0,01). Implementado |
| **EXP-02** | Clientes de 25 a 40 pagam € 25 a mais por monograma | Pré-venda | 300 carrés / 3 semanas | Sell-through | ✅ Esgotou em **9 dias**. Seguiu para o roadmap |
| **EXP-03** | Há demanda por recompra certificada | Fake door | PDPs de bolsas / 3 semanas | CTR do botão | 🟡 **1,6%** (meta 2%). Piloto mantido, mas restrito |
| **EXP-04** | Fotos com mulheres reais de várias gerações aumentam a adição ao carrinho | A/B no PDP | 4 semanas | Adição ao carrinho | 📅 Planejado para o T2 |
| **EXP-05** | Mostrar o prazo de entrega no PDP reduz o abandono de presentes | A/B | 3 semanas | Carrinho → pedido (pedidos de presente) | 📅 Planejado para o T2 |

## Plano de instrumentação (amostra)

| Evento | Quando dispara | Propriedades |
|---|---|---|
| `checkout_started` | Clique em “Finalizar compra” | `is_guest`, `cart_value`, `items_count`, `device` |
| `guest_checkout_selected` | Escolha de “Continuar sem conta” | `cart_value` |
| `personalization_previewed` | Pré-visualização do monograma gerada | `product_id`, `letters_count`, `color` |
| `personalization_added` | Monograma adicionado ao carrinho | `product_id`, `price_delta` |
| `malle_item_registered` | Peça registrada no Ma Malle | `method` (code/photo), `item_age_years` |
| `account_migrated_login` | Primeiro login de uma conta migrada | `customer_segment`, `is_vip` |

[← Anterior](05-backlog.md) · [Próximo: 07 · Lançamento e rollout →](07-lancamento-e-rollout.md)
