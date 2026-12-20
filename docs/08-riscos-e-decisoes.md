# 08 · Riscos e decisões

[← Voltar ao README](../README.md)

## Matriz de riscos

| ID | Risco | Prob. | Impacto | Mitigação | Dono |
|---|---|---|---|---|---|
| R1 | Clientes fiéis rejeitam a nova identidade e reduzem as compras | Média | 🔴 Alto | Pré-acesso VIP, carta da CEO, guardrail de recompra monitorado semanalmente | PM e Marketing |
| R2 | Atraso do design system compromete a data de 06/04 | Média | 🔴 Alto | Escopo mínimo do *Atelier* (24 componentes) definido; o restante vem após o lançamento | Designer |
| R3 | Migração de contas com falhas no dia do lançamento | Baixa | 🔴 Alto | 3 ensaios de migração; login por link mágico como alternativa | Tech Lead |
| R4 | Ateliê sem capacidade para a demanda de personalização | Alta | 🟡 Médio | Limite diário no sistema; prazo exibido dinamicamente no PDP | PO e Operações |
| R5 | Queda de tráfego orgânico (SEO) após a troca de URLs | Média | 🟡 Médio | Mapa de redirecionamentos 301 e monitoramento no Search Console | Marketing digital |
| R6 | Fraude ou falsificação na recompra Héritage | Média | 🟡 Médio | Piloto apenas presencial, com autenticação por artesão | Operações |
| R7 | Integração com o ERP legado instável | Alta | 🟡 Médio | Fila assíncrona de pedidos e reconciliação diária | Tech Lead |

## Registro de decisões (Decision Log)

> Formato inspirado em ADRs (*Architecture Decision Records*) e adaptado para decisões de produto.

### D1 · Manter o nome e mudar a identidade
- **Data:** 15/09/2026 · **Decisores:** CEO, Marketing e Produto
- **Contexto:** a agência sugeriu encurtar o nome para “Héritière”.
- **Opções:** (a) novo nome · (b) nome encurtado · (c) manter o nome e ressignificá-lo
- **Decisão:** **(c)**. O nome tem 64 anos de reconhecimento, e o discovery mostrou que o conceito de “herança” ressoa com as jovens quando é pessoal.
- **Consequência:** o produto precisa provar o novo significado do nome (origem das apostas Ma Malle e Héritage).

### D2 · Não construir app nativo em 2027
- **Data:** 20/11/2026 · **Decisores:** PM e Tech Lead (diretoria informada)
- **Contexto:** a diretoria perguntou se o rebranding não seria o momento de lançar um app.
- **Dados:** a frequência de compra média é de 2,1 vezes por ano, baixa para justificar instalação; o custo estimado era de ~3× o do site mobile.
- **Decisão:** **não fazer app**. Investir no site mobile e reavaliar no T4 2027 com dados de uso do Ma Malle.
- **Consequência:** liberação de ~60 pessoas-semana para personalização e Ma Malle.

### D3 · Compra sem cadastro como padrão
- **Data:** 10/12/2026 · **Decisores:** PM (CRM consultado)
- **Contexto:** o CRM temia perder dados de clientes.
- **Dados:** EXP-01 mostrou **+27%** de conversão; 34% das convidadas criaram conta depois da compra.
- **Decisão:** compra sem cadastro como padrão, com convite para o Ma Malle após a compra.
- **Consequência:** o CRM passa a medir “contas criadas após a compra” como novo KPI.

### D4 · Piloto Héritage restrito a Lyon e Paris
- **Data:** 18/12/2026 · **Decisores:** CEO, Operações e Produto
- **Contexto:** o fake door (EXP-03) ficou abaixo da meta (1,6% vs. 2%), mas a iniciativa é central para o posicionamento.
- **Opções:** (a) cancelar · (b) lançar nacionalmente · (c) piloto restrito
- **Decisão:** **(c)** piloto em 2 lojas a partir de outubro de 2027, com meta de 400 peças, critério de sucesso claro e decisão de escala em janeiro de 2028.
- **Consequência:** menor risco operacional e de fraude; aprendizado sobre logística reversa antes de escalar.

### D5 · Escopo mínimo do design system para o lançamento
- **Data:** 08/01/2027 · **Decisores:** PM e Designer
- **Contexto:** o *Atelier* completo (68 componentes) não ficaria pronto até 06/04.
- **Decisão:** lançar com **24 componentes** que cobrem home, listagem, PDP, carrinho, checkout e conta. O restante evolui por demanda.
- **Consequência:** páginas institucionais ficam com layout provisório até o T2, risco aceito pela CEO.

[← Anterior](07-lancamento-e-rollout.md) · [Próximo: 09 · Stakeholders e rituais →](09-stakeholders-e-rituais.md)
