# 05 · Backlog do produto

[← Voltar ao README](../README.md)

> O backlog completo, pronto para importar no GitHub Projects ou no Jira, está em [`backlog/backlog.csv`](../backlog/backlog.csv).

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
> Alcance: clientes impactadas por trimestre · Impacto: 0,25 a 3 · Confiança: 50% a 100% · Esforço: pessoas-semana

| Iniciativa | Alcance | Impacto | Confiança | Esforço | **RICE** | Decisão |
|---|---|---|---|---|---|---|
| Compra sem cadastro | 60.000 | 2 | 100% | 4 | **30.000** | ✅ Now |
| PDP leve (performance) | 90.000 | 1 | 80% | 6 | **12.000** | ✅ Now |
| Checkout em 3 etapas | 60.000 | 2 | 80% | 10 | **9.600** | ✅ Now |
| Migração de contas com histórico | 28.000 | 2 | 100% | 6 | **9.333** | ✅ Now (obrigatória para o lançamento) |
| Monograma em couro | 15.000 | 3 | 80% | 8 | **4.500** | ✅ Next |
| Mensagem e embalagem de presente | 12.000 | 1 | 80% | 3 | **3.200** | ✅ Next |
| Bordado em carrés | 10.000 | 2 | 50% | 8 | **1.250** | ✅ Next (depende da capacidade do ateliê) |
| Ma Malle (baú digital) | 20.000 | 2 | 50% | 16 | **1.250** | 🔜 Later |
| Reparo agendado online | 3.000 | 2 | 80% | 6 | **800** | 🔜 Later |
| Piloto de recompra Héritage | 2.000 | 3 | 50% | 14 | **214** | 🔜 Later (aposta estratégica, aprovada fora do RICE) |
| App nativo | 30.000 | 1 | 50% | 60 | **250** | ❌ Fora de 2027 |

> 💡 **Nota de PO:** o RICE orienta, mas não decide sozinho. O piloto Héritage tem RICE baixo e foi mantido porque é a **prova do posicionamento** do rebranding. A decisão está registrada em [D4](08-riscos-e-decisoes.md#d4--piloto-héritage-restrito-a-lyon-e-paris).

## User stories em destaque

### US-301 · Comprar sem criar conta
**Épico:** E3 · **Persona:** Sophie · **Prioridade:** Must · **Estimativa:** 5 pts

> **Como** presenteadora com pouco tempo,
> **quero** finalizar minha compra sem criar uma conta,
> **para** comprar um presente em poucos minutos.

**Critérios de aceite**
```gherkin
Funcionalidade: Compra sem cadastro

  Cenário: Cliente finaliza compra como convidada
    Dado que tenho produtos no carrinho e não estou logada
    Quando escolho "Continuar sem conta"
    E informo e-mail, endereço de entrega e pagamento válidos
    Então o pedido é criado
    E recebo a confirmação por e-mail em até 2 minutos

  Cenário: Oferta de criar conta depois da compra
    Dado que concluí uma compra como convidada
    Quando vejo a página de confirmação
    Então vejo a opção "Guardar esta peça no meu Ma Malle" com criação de senha em 1 passo
    E a opção não é pré-selecionada

  Cenário: E-mail já cadastrado
    Dado que informo um e-mail que já possui conta
    Quando avanço para o pagamento
    Então a compra continua normalmente como convidada
    E o pedido é associado à conta existente após a confirmação do e-mail
```
**Notas:** o consentimento de marketing (RGPD) deve ser opcional e desmarcado por padrão.

---

### US-402 · Migrar conta antiga mantendo meu histórico
**Épico:** E4 · **Persona:** Martine · **Prioridade:** Must · **Estimativa:** 8 pts

> **Como** cliente fiel há muitos anos,
> **quero** entrar no novo site com meu login de sempre e ver minhas compras anteriores,
> **para** sentir que a marca continua me reconhecendo.

**Critérios de aceite**
```gherkin
Funcionalidade: Migração de conta

  Cenário: Primeiro acesso após o rebranding
    Dado que tenho uma conta criada antes de 06/04/2027
    Quando faço login com meu e-mail e senha de sempre
    Então acesso minha conta sem precisar redefinir a senha
    E vejo meu histórico de pedidos online desde 2016
    E vejo uma mensagem de boas-vindas assinada pela CEO, exibida uma única vez

  Cenário: Cliente com status VIP
    Dado que sou cliente VIP
    Quando acesso minha conta
    Então meu status VIP e minha vendedora de referência aparecem no perfil

  Cenário: Falha na migração
    Dado que minha conta não pôde ser migrada automaticamente
    Quando tento fazer login
    Então recebo um link de acesso por e-mail
    E o caso é registrado para o atendimento entrar em contato em até 24 h
```

---

### US-501 · Adicionar monograma a uma peça de couro
**Épico:** E5 · **Persona:** Inès · **Prioridade:** Must · **Estimativa:** 13 pts

> **Como** cliente que quer uma peça única,
> **quero** adicionar minhas iniciais a uma bolsa ou cinto e ver como vai ficar,
> **para** ter uma peça que conta a minha história.

**Critérios de aceite**
```gherkin
Funcionalidade: Monograma

  Cenário: Pré-visualização do monograma
    Dado que estou na página de um produto personalizável
    Quando digito até 3 letras e escolho a cor da gravação (dourado, prata ou natural)
    Então vejo a pré-visualização na foto do produto em até 1 segundo
    E vejo o acréscimo de preço (€ 25) e o novo prazo de entrega

  Cenário: Caracteres não permitidos
    Dado que estou personalizando uma peça
    Quando digito números, símbolos ou mais de 3 letras
    Então o campo não aceita o caractere
    E vejo a mensagem "Use até 3 letras, de A a Z"

  Cenário: Política de troca
    Dado que adicionei um monograma
    Quando vou para o carrinho
    Então vejo um aviso claro de que peças personalizadas não podem ser trocadas
    E preciso confirmar a leitura antes de pagar
```
**Dependências:** capacidade do ateliê (máximo de 120 gravações por dia) · conteúdo jurídico sobre a política de troca.

---

### US-702 · Registrar uma peça antiga no Ma Malle
**Épico:** E7 · **Persona:** Inès e Martine · **Prioridade:** Should · **Estimativa:** 8 pts

> **Como** dona de uma peça herdada,
> **quero** registrar essa peça no meu baú digital,
> **para** guardar sua história e ter acesso a reparos.

**Critérios de aceite**
```gherkin
Funcionalidade: Registro de peça

  Cenário: Registro por código de autenticidade
    Dado que tenho uma peça com etiqueta de autenticidade
    Quando informo o código ou escaneio o QR
    Então a peça aparece no meu Ma Malle com nome, coleção e ano

  Cenário: Peça antiga sem código
    Dado que minha peça é anterior a 2010 e não tem código
    Quando envio fotos e uma breve história da peça
    Então a peça fica com status "Em verificação"
    E a equipe do ateliê responde em até 5 dias úteis
```

## Definition of Ready (DoR)

- [ ] Problema e persona claros, com link para o insight de discovery
- [ ] Critérios de aceite em Gherkin revisados com QA
- [ ] Design aprovado no Figma, com versão mobile e estados de erro
- [ ] Textos finais revisados pela UX writer em francês (e inglês, quando aplicável)
- [ ] Dependências identificadas e sem bloqueios
- [ ] Métrica de sucesso definida e eventos de analytics especificados

## Definition of Done (DoD)

- [ ] Critérios de aceite validados por QA
- [ ] Acessibilidade WCAG 2.1 AA verificada (contraste, leitor de tela, foco)
- [ ] Performance: LCP ≤ 2,5 s no p75 mobile para páginas afetadas
- [ ] Eventos de analytics disparando e validados no ambiente de homologação
- [ ] Atrás de feature flag, quando aplicável
- [ ] Documentação e notas de versão atualizadas
- [ ] Demonstrado na Sprint Review

[← Anterior](04-roadmap.md) · [Próximo: 06 · Métricas e experimentos →](06-metricas-e-experimentos.md)
