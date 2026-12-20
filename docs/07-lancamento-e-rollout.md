# 07 · Lançamento e rollout

[← Voltar ao README](../README.md)

## Estratégia: “primeiro quem já é da casa”

Um rebranding mal comunicado pode afastar justamente quem sustenta o negócio. Por isso o lançamento segue a ordem da **proximidade com a marca**:

```mermaid
flowchart LR
    A["Colaboradoras<br/>08/03"] --> B["Beta fechado<br/>200 clientes<br/>08/03–21/03"]
    B --> C["Pré-acesso VIP<br/>~3.500 clientes<br/>22/03–05/04"]
    C --> D["Lançamento público<br/>06/04"]
    D --> E["Rollout gradual<br/>10% → 50% → 100%"]
```

## Fases

| Fase | Quem | O que acontece | Critério para avançar |
|---|---|---|---|
| **0 · Dogfooding** | 120 colaboradoras, lojas incluídas | Compras reais com desconto de colaboradora | 0 bugs críticos abertos |
| **1 · Beta fechado** | 200 clientes (metade 25–40, metade fiéis) | Acesso por convite e formulário de feedback no site | Checkout concluído por ≥ 90% · nota de satisfação ≥ 4/5 |
| **2 · Pré-acesso VIP** | ~3.500 clientes VIP | Carta pessoal da CEO, prévia da coleção e acesso antecipado ao novo site | ≥ 99,5% das contas migradas · NPS VIP ≥ 50 |
| **3 · Lançamento público** | Todo o tráfego, de forma gradual | Feature flag: 10% (dia 1) → 50% (dia 3) → 100% (dia 7) | Guardrails dentro do limite em cada degrau |

## Comunicação com as clientes fiéis

| Momento | Canal | Mensagem-chave |
|---|---|---|
| D−21 | Carta impressa e e-mail da CEO | *“A casa muda de roupa, não de alma.”* Explica o que muda e o que permanece |
| D−15 | Vendedoras (ligação ou WhatsApp das VIPs) | Convite para a pré-visualização na loja |
| D−15 | E-mail | Acesso antecipado ao novo site com login de sempre |
| D0 | Site e redes sociais | Lançamento da campanha *Ce qui se transmet* |
| D+14 | Pesquisa | NPS e pergunta aberta: *“O que você sentiu?”* |

## Preparação das lojas

- Treinamento de 2 horas para as 14 equipes: nova identidade, compra sem cadastro, como ajudar no login, roteiro de respostas sobre o rebranding
- Material de apoio: FAQ impresso e QR code para o novo site
- Canal direto (Teams) entre lojas e time de produto durante as 2 primeiras semanas

## Checklist de go-live

**Produto e tecnologia**
- [ ] Redirecionamentos 301 de todas as URLs antigas (SEO) testados
- [ ] Testes de carga com 3× o pico do Natal de 2026
- [ ] Feature flags configuradas e rollback testado em homologação
- [ ] Monitoramento e alertas de erro no checkout ativos
- [ ] Auditoria de acessibilidade aprovada

**Negócio**
- [ ] Atendimento treinado e com roteiros de resposta
- [ ] Textos jurídicos atualizados (CGV, privacidade, política de troca de personalizados)
- [ ] Banner de cookies e consentimentos RGPD validados pelo DPO
- [ ] Plano de comunicação aprovado por Marketing e pela CEO

## Plano de rollback

| Gatilho | Ação | Quem decide |
|---|---|---|
| Taxa de erro no checkout > 2% por 15 min | Flag de volta ao checkout anterior | Tech Lead (automático, com alerta) |
| Conversão mobile < baseline por 48 h | Pausar o rollout no degrau atual e investigar | PM |
| Guardrail das fiéis violado por 2 semanas | Comitê de crise com Marketing e CEO | CEO |

## Sala de guerra (war room) do lançamento

- **Quando:** 06/04 a 12/04, com check-ins às 9h e às 17h
- **Quem:** PM, Tech Lead, Dados, Atendimento, representante das lojas
- **Painel:** North Star, conversão, erros, contatos no atendimento e menções nas redes sociais

[← Anterior](06-metricas-e-experimentos.md) · [Próximo: 08 · Riscos e decisões →](08-riscos-e-decisoes.md)
