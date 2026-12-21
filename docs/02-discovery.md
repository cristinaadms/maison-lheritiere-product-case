# 02 · Product Discovery

[← Voltar ao README](../README.md)

## Objetivos de aprendizado

Antes de propor soluções, o time definiu o que precisava descobrir:

1. O que faz uma mulher de 25 a 40 anos considerar (ou descartar) uma marca de acessórios *premium heritage*?
2. Onde exatamente a jornada mobile quebra?
3. O que as clientes fiéis temem perder com o rebranding?
4. Que papel as lojas físicas e as vendedoras têm na relação com a cliente?

## Métodos (6 semanas, out.–nov. 2026)

| Método | Amostra | Responsáveis |
|---|---|---|
| Entrevistas em profundidade | 18 pessoas: 8 não-clientes de 25 a 40, 6 clientes fiéis 45+, 4 vendedoras | PM e Designer |
| Pesquisa quantitativa online | 1.240 respondentes (base CRM e painel) | PM e Dados |
| Análise de funil (analytics) | 12 meses de dados do site | Dados |
| Teste de usabilidade do checkout atual | 6 participantes, mobile | Designer |
| Benchmark | 7 marcas de acessórios premium e de revenda certificada | PM |
| Shadowing em loja | 2 lojas (Lyon Bellecour, Paris Saint-Germain), 2 dias cada | PM |

## Principais achados

| # | Achado | Evidência |
|---|---|---|
| 1 | **A herança que atrai é a da cliente, não a da marca** | 7 de 8 não-clientes têm um acessório herdado com valor afetivo |
| 2 | **O checkout no celular é onde mais se perdem vendas** | 61% abandonam entre o carrinho e o pagamento |
| 3 | **As fiéis aceitam o novo visual, desde que a qualidade continue** | 72% aceitam a nova identidade; 64% temem não ser reconhecidas |
| 4 | **Personalização é o que mais motiva presentes** | 58% pagariam mais por iniciais ou bordado |
| 5 | **A loja não vê o que a cliente compra online** | Sem histórico online na loja; reparos anotados em papel |
| 6 | **Comprar e revender peças usadas já é comum** | 46% já compraram de segunda mão; 39% revenderiam à marca |

## Personas

| Persona | Tipo | Perfil | Principal frustração | O que ela quer |
|---|---|---|---|---|
| **Inès** · A herdeira que reinventa | Primária | 29 anos, Paris, designer de UX; compra 95% pelo celular; usa o carré da avó como faixa de cabelo | Site lento, cadastro obrigatório, sente que a marca “não é para ela” | Peças que contem a história dela |
| **Martine** · A guardiã da casa | A proteger | 58 anos, Lyon; cliente há 22 anos; compra 80% na loja; tem 14 peças da marca | Medo de a marca virar moda passageira; dificuldade para comprar online | Ser reconhecida e manter a qualidade de sempre |
| **Sophie** · A presenteadora | Secundária | 36 anos, Bordeaux, gerente de marketing; compra presentes de 4 a 6 vezes por ano | Pouco tempo e dúvida sobre o prazo de entrega | Um presente marcante, resolvido em minutos |
| **Claire** · A vendedora | Interna | 44 anos, gerente da loja Lyon Bellecour há 11 anos | Não vê o histórico da cliente | Atender cada cliente de forma pessoal |

## Opportunity Solution Tree

```mermaid
flowchart TD
    O[" Resultado: aumentar clientes engajadas<br/>sem perder a base fiel"]
    O --> OP1["Oportunidade<br/>A jornada mobile é lenta e burocrática"]
    O --> OP2["Oportunidade<br/>A marca não parece 'para mim' (25–40)"]
    O --> OP3["Oportunidade<br/>Fiéis temem não ser reconhecidas"]
    O --> OP4["Oportunidade<br/>Loja e online não se conversam"]

    OP1 --> S1["Checkout em 3 etapas<br/>com compra sem cadastro"]
    OP1 --> S2["Novo PDP leve<br/>(Core Web Vitals)"]
    OP2 --> S3["Personalização<br/>monograma e bordado"]
    OP2 --> S4["Histórias reais<br/>'Ce qui se transmet'"]
    OP2 --> S5["Héritage<br/>reparo e recompra"]
    OP3 --> S6["Pré-acesso VIP<br/>e carta da CEO"]
    OP3 --> S7["Migração de conta<br/>com histórico preservado"]
    OP4 --> S8["Ma Malle<br/>baú digital de peças"]
    OP4 --> S9["Perfil da cliente<br/>no tablet da loja"]

    S1 --> E1[" Teste A/B<br/>compra sem cadastro"]
    S3 --> E2[" Protótipo e pré-venda<br/>de monograma"]
    S5 --> E3[" Fake door<br/>'Revenda sua peça'"]
```

## Hipóteses priorizadas para validação

| # | Hipótese | Experimento | Critério de sucesso |
|---|---|---|---|
| H1 | Permitir a compra sem cadastro aumenta a conversão mobile | Teste A/B no checkout atual (4 semanas) | +20% de conversão carrinho → pedido |
| H2 | Mulheres de 25 a 40 pagam a mais por monograma | Pré-venda de carré com iniciais (300 unidades) | Esgotar em até 3 semanas com preço +€ 25 |
| H3 | Há demanda por recompra certificada | Botão fake door “Revenda sua peça” | ≥ 2% de cliques nas páginas de produto elegíveis |
| H4 | Fiéis aceitam a nova identidade se forem avisadas antes | Teste de conceito com 40 clientes VIP | ≥ 80% de avaliação positiva |

[← Anterior](01-contexto-e-problema.md) · [Próximo: 03 · Visão e estratégia →](03-visao-e-estrategia.md)
