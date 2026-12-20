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

### Insight 1: a “herança” atrai quando é pessoal, não institucional

> *“Eu tenho um carré da minha avó que eu amo. Mas quando entro no site, parece um museu, não parece algo que eu usaria.”* (Inès, 29)

**7 de 8** não-clientes tinham uma história afetiva com um acessório herdado. Nenhuma se conectava com a história *da marca*. **A herança que importa é a da cliente.**

### Insight 2: o checkout mobile é o maior vazamento do funil

- **5 de 6** participantes tiveram dificuldade no checkout atual; **2 desistiram** na etapa de cadastro obrigatório.
- No analytics, **61%** das sessões mobile que chegam ao carrinho não chegam ao pagamento.
- Tempo médio de carregamento da página de produto no mobile: **5,8 s**.

### Insight 3: as fiéis temem mudança no produto, não no logo

> *“Podem mudar a vitrine. Só não quero que a seda fique mais fina.”* (Martine, 58)

Na pesquisa, **72%** das clientes 45+ disseram que aceitam bem uma nova identidade **se a qualidade e o atendimento forem mantidos**. O que mais preocupa: perder o reconhecimento como cliente antiga (citado por **64%**).

### Insight 4: personalização é o gatilho número 1 para presentear

- **58%** das respondentes de 25 a 40 anos pagariam mais por uma peça com iniciais ou bordado.
- Presentes representam **35%** dos pedidos online no 4º trimestre.

### Insight 5: as lojas não enxergam a cliente digital

As vendedoras não têm acesso ao histórico de compras online. A cliente que compra no site e vai à loja é tratada como desconhecida. Reparos são registrados em papel.

### Insight 6: circularidade é valor, não nicho

**46%** das respondentes de 25 a 40 anos já compraram acessórios de segunda mão. **39%** venderiam uma peça de volta à marca em troca de crédito.

## Personas

### 👩🏻‍💻 Inès, “A herdeira que reinventa”: persona primária
- **29 anos**, Paris, designer de UX, compra **95% pelo celular**
- Herdou um carré da avó e o usa como faixa de cabelo
- Valoriza durabilidade, personalização e marcas com propósito
- **Frustrações:** sites lentos, cadastro obrigatório, sensação de que “essa marca não é para mim”
- **JTBD:** *Quando quero um acessório especial, quero algo que conte uma história minha, para não parecer igual a todo mundo.*

### 👩🏼‍🦳 Martine, “A guardiã da casa”: persona a proteger
- **58 anos**, Lyon, cliente há 22 anos, compra **80% em loja**
- Conhece as vendedoras pelo nome e tem 14 peças da marca
- **Frustrações:** medo de que a marca “vire moda passageira”; acha difícil comprar online
- **JTBD:** *Quando volto à minha marca de confiança, quero ser reconhecida e encontrar a qualidade de sempre, para continuar me sentindo em casa.*

### 🎁 Sophie, “A presenteadora”: persona secundária
- **36 anos**, Bordeaux, gerente de marketing, compra presentes 4 a 6 vezes por ano
- **Frustrações:** pouco tempo, dúvida sobre prazos de entrega, embalagem sem personalização
- **JTBD:** *Quando preciso de um presente marcante com pouco tempo, quero escolher, personalizar e enviar em minutos, para impressionar sem estresse.*

### 🛍️ Claire, “A vendedora”: persona interna
- **44 anos**, gerente da loja Lyon Bellecour há 11 anos
- **JTBD:** *Quando uma cliente entra na loja, quero saber o histórico dela, para atender de forma pessoal.*

## Opportunity Solution Tree

```mermaid
flowchart TD
    O["🎯 Resultado: aumentar clientes engajadas<br/>sem perder a base fiel"]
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

    S1 --> E1["🧪 Teste A/B<br/>compra sem cadastro"]
    S3 --> E2["🧪 Protótipo e pré-venda<br/>de monograma"]
    S5 --> E3["🧪 Fake door<br/>'Revenda sua peça'"]
```

## Hipóteses priorizadas para validação

| # | Hipótese | Experimento | Critério de sucesso |
|---|---|---|---|
| H1 | Permitir a compra sem cadastro aumenta a conversão mobile | Teste A/B no checkout atual (4 semanas) | +20% de conversão carrinho → pedido |
| H2 | Mulheres de 25 a 40 pagam a mais por monograma | Pré-venda de carré com iniciais (300 unidades) | Esgotar em até 3 semanas com preço +€ 25 |
| H3 | Há demanda por recompra certificada | Botão fake door “Revenda sua peça” | ≥ 2% de cliques nas páginas de produto elegíveis |
| H4 | Fiéis aceitam a nova identidade se forem avisadas antes | Teste de conceito com 40 clientes VIP | ≥ 80% de avaliação positiva |

[← Anterior](01-contexto-e-problema.md) · [Próximo: 03 · Visão e estratégia →](03-visao-e-estrategia.md)
