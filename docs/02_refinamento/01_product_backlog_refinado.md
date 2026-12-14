
# ETAPA 2: BACKLOG DO PRODUTO REFINADO

**Produto:** Sistema Kanban de Pedidos para Lojistas  
**Objetivo do MVP:** Permitir que o lojista e o atendente cadastrem e movam pedidos rapidamente, com gerenciamento rigoroso de estados e painéis de atualização em tempo real.

---

> **Nota sobre Personas:** As histórias abaixo utilizam **Lojista** (dono/gerente, focado em controle, auditoria e métricas do negócio) e **Atendente** (operador diário do quadro, focado em agilidade no atendimento).

## 1. Artefatos da Etapa 1

Consulte os artefatos da etapa anterior para alinhar o contexto e as decisões que fundamentam esta etapa.

| Artefato | Localização | Propósito |
| :---- | :---- | :---- |
| **Visão do Produto** | [`../01_descoberta/01_visao_do_produto.md`](../01_descoberta/01_visao_do_produto.md) | Estabelece a proposta de valor e diferencial competitivo |
| **Personas** | [`../01_descoberta/02_personas.md`](../01_descoberta/02_personas.md) | Define os públicos-alvo, dores e expectativas |
| **Product Backlog (v1)** | [`../01_descoberta/03_product_backlog.md`](../01_descoberta/03_product_backlog.md) | Lista as funcionalidades preliminares e sua priorização |

### Premissas do MVP

- **Identificação do usuário:** o MVP **não inclui** cadastro nem login de usuários. Considera-se que cada operador já está identificado pelo sistema (por exemplo, nome informado no início da sessão). Essa identificação é usada apenas para registrar o **usuário responsável** no histórico (`HU-004`, `HU-008`) e para diferenciar usuários conectados na sincronização (`HU-010`). Autenticação e perfis de acesso ficam para uma versão futura.
- **Pedidos cancelados:** contam em "Pedidos hoje" (pedidos criados no dia), mas não contam em "Em aberto" nem em "Faturamento" (`HU-012`).
- **Alertas:** o alerta de novo pedido (`HU-013`) é sempre ativo; não há tela de configurações no MVP.

---

### Funcionalidades do MVP

| ID | Funcionalidade | Nº de histórias | Wireframe associado |
| :---- | :---- | :---: | :---- |
| **FN-01** | Cadastro e Gestão de Pedidos | 4 | [`wireframe-cadastro-pedidos.png`](./img/wireframe-cadastro-pedidos.png) |
| **FN-02** | Quadro Kanban e Gerenciamento de Estados | 5 | [`wireframe-quadro-kanban.png`](./img/wireframe-quadro-kanban.png) |
| **FN-03** | Atualização em Tempo Real e Painéis | 4 | [`wireframe-painel-tempo-real.png`](./img/wireframe-painel-tempo-real.png) |

### Máquina de Estados dos Pedidos (Regra Global)

```text
Novo ──► Em Preparo ──► Pronto ──► Entregue
  │          │            │
  └──────────┴────────────┴──► Cancelado
```

- **Avanço:** permitido apenas para o **próximo estado imediato** (`Novo → Em Preparo → Pronto → Entregue`).
- **Retrocesso:** permitido apenas para o **estado imediatamente anterior** em pedidos ainda não finalizados (`Pronto → Em Preparo` ou `Em Preparo → Novo`).
- **Cancelamento:** permitido a partir de qualquer estado ativo (`Novo`, `Em Preparo` ou `Pronto`), mediante justificativa obrigatória. Pedidos cancelados saem das colunas ativas do quadro, mas permanecem consultáveis no histórico e no filtro de cancelados.
- **Estados finais:** **Entregue** e **Cancelado** são imutáveis (não permitem edição nem movimentação).

---

## 2. Backlog do Produto Refinado

### 2.1. Legenda de Prioridade

- 🔴 **CRÍTICA**: Essencial para MVP; sem ela o produto não funciona
- 🟠 **ALTA**: Muito importante; afeta experiência do usuário ou negócio significativamente
- 🟡 **MÉDIA**: Importante; agrega valor complementar
- 🟢 **BAIXA**: Implementar se houver tempo no sprint

### 2.2. Tabela Consolidada

| ID | Funcionalidade | História de Usuário (Connextra) | Prioridade | Estimativa | Status |
| :---- | :---- | :---- | :---- | :---: | :---- |
| **HU-001** | FN-01 | Como um Lojista, eu quero cadastrar um novo pedido com cliente, itens, valor e campos opcionais, para que ele entre no fluxo de atendimento. | 🔴 CRÍTICA | 5 | ⬜ Não iniciado |
| **HU-002** | FN-01 | Como um Atendente, eu quero abrir o cadastro com um atalho e preencher só o essencial, para que eu registre pedidos em poucos segundos. | 🟠 ALTA | 3 | ⬜ Não iniciado |
| **HU-003** | FN-01 | Como um Lojista, eu quero editar os dados de um pedido já cadastrado, para que eu corrija erros ou mudanças pedidas pelo cliente. | 🟡 MÉDIA | 3 | ⬜ Não iniciado |
| **HU-004** | FN-01 | Como um Lojista, eu quero cancelar um pedido informando o motivo, para que pedidos desistidos saiam do fluxo sem serem perdidos. | 🟡 MÉDIA | 2 | ⬜ Não iniciado |
| **HU-005** | FN-02 | Como um Atendente, eu quero ver os pedidos organizados em colunas por estado com contadores, para que eu entenda a situação de todos de relance. | 🔴 CRÍTICA | 5 | ⬜ Não iniciado |
| **HU-006** | FN-02 | Como um Atendente, eu quero mover um pedido entre colunas arrastando o cartão ou pelo menu, para que eu atualize o estado rapidamente. | 🔴 CRÍTICA | 5 | ⬜ Não iniciado |
| **HU-007** | FN-02 | Como um Lojista, eu quero que o sistema valide as transições de estado, para que pedidos não pulem etapas por engano. | 🟠 ALTA | 3 | ⬜ Não iniciado |
| **HU-008** | FN-02 | Como um Lojista, eu quero consultar o histórico de mudanças de estado de um pedido, para que eu saiba quando e quem alterou cada etapa. | 🟡 MÉDIA | 3 | ⬜ Não iniciado |
| **HU-009** | FN-02 | Como um Atendente, eu quero buscar e filtrar pedidos no quadro, para que eu encontre um pedido específico sem rolar a tela. | 🟡 MÉDIA | 3 | ⬜ Não iniciado |
| **HU-010** | FN-03 | Como um Atendente, eu quero que o quadro se atualize sozinho quando outro usuário criar ou mover um pedido, para que todos vejam a mesma informação sem recarregar a página. | 🔴 CRÍTICA | 5 | ⬜ Não iniciado |
| **HU-011** | FN-03 | Como um Atendente, eu quero ver o status da conexão e ter reconexão automática, para que eu saiba se os dados estão atualizados. | 🟠 ALTA | 3 | ⬜ Não iniciado |
| **HU-012** | FN-03 | Como um Lojista, eu quero um painel de resumo com totais e tempo médio atualizados ao vivo, para que eu acompanhe o desempenho do dia. | 🟠 ALTA | 5 | ⬜ Não iniciado |
| **HU-013** | FN-03 | Como um Atendente, eu quero ser avisado visualmente quando um novo pedido chegar, para que ele não passe despercebido. | 🟢 BAIXA | 2 | ⬜ Não iniciado |

**Total estimado:** `47 pontos` (13 histórias).

---

### 2.3. Especificação Detalhada das Histórias de Usuário

### FN-01: Cadastro e Gestão de Pedidos

> **Valor de Negócio:** O cadastro é a porta de entrada do fluxo. Se registrar ou corrigir um pedido for lento ou propenso a erros, o lojista perde tempo no atendimento e o quadro deixa de refletir a realidade operacional.

#### HU-001: Cadastrar novo pedido

**Descrição (Padrão Connextra):**

```text
Como um Lojista,
eu quero cadastrar um novo pedido com cliente, itens, valor e campos opcionais,
para que ele entre no fluxo de atendimento.
```

- **Dependências:** Nenhuma (história independente)
- **Estimativa (Planning Poker):** `5` pontos
- **Prioridade:** 🔴 CRÍTICA

**Critérios de Aceitação (Formato BDD - Gherkin):**

```gherkin
História: Cadastrar novo pedido

  Cenário 1: Cadastro completo com dados válidos
    Dado que o lojista está no quadro Kanban
    Quando clica em "+ Novo Pedido"
    E preenche:
      | Campo            | Valor             |
      | Cliente          | Maria Silva       |
      | Telefone         | (35) 99999-0000   |
      | Itens do pedido  | 2x Camiseta M     |
      | Valor total (R$) | 120,00            |
      | Observações      | Retirar no balcão |
    E clica em "Salvar e fechar"
    Então o sistema cria o pedido com número sequencial único
    E o pedido aparece na coluna "Novo"
    E exibe a mensagem "Pedido criado com sucesso!"

  Cenário 2: Campo obrigatório vazio [Validação]
    Dado que o formulário de novo pedido está aberto
    Quando o lojista deixa o campo "Cliente" ou "Itens do pedido" em branco
    E clica em "Salvar e fechar"
    Então o sistema exibe a mensagem de obrigatoriedade no campo vazio
    E não cria o pedido
    E mantém o formulário aberto com os dados já preenchidos

  Cenário 3: Valor total inválido [Validação]
    Dado que o formulário de novo pedido está aberto
    Quando o lojista informa o valor total "-10" ou "0"
    E clica em "Salvar e fechar"
    Então o sistema exibe "Valor deve ser maior que zero"
    E não cria o pedido

  Cenário 4: Cancelar preenchimento do formulário [Exceção]
    Dado que o formulário de novo pedido está aberto com dados digitados
    Quando o lojista clica em "Cancelar"
    Então o formulário é fechado sem salvar
    E nenhum pedido é adicionado ao quadro
```

---

#### HU-002: Cadastro rápido com atalho

**Descrição (Padrão Connextra):**

```text
Como um Atendente,
eu quero abrir o cadastro com um atalho e preencher só o essencial,
para que eu registre pedidos em poucos segundos.
```

- **Dependências:** `HU-001`
- **Estimativa (Planning Poker):** `3` pontos
- **Prioridade:** 🟠 ALTA

**Critérios de Aceitação (Formato BDD - Gherkin):**

```gherkin
História: Cadastro rápido de pedido

  Cenário 1: Abrir o formulário pelo atalho de teclado
    Dado que o atendente está no quadro Kanban
    Quando pressiona a tecla "N"
    Então o modal "Novo Pedido" é aberto
    E o cursor já inicia focado no campo "Cliente"

  Cenário 2: Salvar apenas com os campos obrigatórios
    Dado que o modal "Novo Pedido" está aberto
    Quando o atendente preenche apenas "Cliente", "Itens do pedido" e "Valor total (R$)"
    E deixa "Telefone" e "Observações" em branco
    E pressiona "Enter"
    Então o pedido é criado na coluna "Novo"
    E o formulário é fechado

  Cenário 3: Atalho ignorado durante digitação [Exceção]
    Dado que o atendente está digitando no campo "Buscar / filtrar"
    Quando pressiona a tecla "N"
    Então o caractere "n" é inserido no campo de busca
    E o modal de novo pedido não é aberto

  Cenário 4: Cadastrar vários pedidos em sequência
    Dado que o atendente marcou a opção "Salvar e criar outro"
    Quando salva um pedido válido
    Então o pedido é criado na coluna "Novo"
    E o formulário permanece aberto com os campos limpos e foco em "Cliente"
```

---

#### HU-003: Editar pedido

**Descrição (Padrão Connextra):**

```text
Como um Lojista,
eu quero editar os dados de um pedido já cadastrado,
para que eu corrija erros ou mudanças pedidas pelo cliente.
```

- **Dependências:** `HU-001`
- **Estimativa (Planning Poker):** `3` pontos
- **Prioridade:** 🟡 MÉDIA

**Critérios de Aceitação (Formato BDD - Gherkin):**

```gherkin
História: Editar pedido

  Cenário 1: Editar pedido em andamento
    Dado que existe o pedido #101 no estado "Novo"
    Quando o lojista abre o pedido, altera o valor total para "150,00" e salva
    Então o sistema atualiza os dados do pedido
    E o cartão exibe o novo valor
    E o pedido permanece na mesma coluna

  Cenário 2: Pedido em estado final não pode ser editado [Exceção]
    Dado que existe o pedido #090 no estado "Entregue" ou "Cancelado"
    Quando o lojista abre o pedido
    Então os campos são exibidos somente para leitura
    E o botão "Salvar" não está disponível

  Cenário 3: Edição com dado inválido [Validação]
    Dado que o lojista está editando o pedido #101
    Quando apaga o campo "Itens do pedido" e clica em "Salvar"
    Então o sistema exibe "Itens do pedido são obrigatórios"
    E mantém os dados originais do pedido
```

---

#### HU-004: Cancelar pedido

**Descrição (Padrão Connextra):**

```text
Como um Lojista,
eu quero cancelar um pedido informando o motivo,
para que pedidos desistidos saiam do fluxo sem serem perdidos.
```

- **Dependências:** `HU-001`, `HU-005`
- **Estimativa (Planning Poker):** `2` pontos
- **Prioridade:** 🟡 MÉDIA

**Critérios de Aceitação (Formato BDD - Gherkin):**

```gherkin
História: Cancelar pedido

  Cenário 1: Cancelamento com motivo válido
    Dado que existe o pedido #102 no estado "Em Preparo"
    Quando o lojista abre o pedido, clica em "Cancelar pedido"
    E informa o motivo "Cliente desistiu"
    E confirma a ação
    Então o pedido passa para o estado "Cancelado"
    E sai das colunas ativas do quadro
    E o motivo, data/hora e usuário ficam registrados no histórico

  Cenário 2: Motivo não informado [Validação]
    Dado que o lojista abriu a confirmação de cancelamento
    Quando confirma sem preencher o motivo
    Então o sistema exibe "Informe o motivo do cancelamento"
    E o pedido permanece no estado atual

  Cenário 3: Pedido entregue não pode ser cancelado [Exceção]
    Dado que existe o pedido #090 no estado "Entregue"
    Quando o lojista abre o pedido
    Então a opção "Cancelar pedido" não está disponível
```

---

#### Especificação de Interface — FN-01 (Wireframe)

> **Localização da imagem:** `02_refinamento/img/wireframe-cadastro-pedidos.png`

![Wireframe - Cadastro de Pedidos](./img/wireframe-cadastro-pedidos.png)

---

### FN-02: Quadro Kanban e Gerenciamento de Estados

> **Valor de Negócio:** O quadro é o núcleo operacional do produto. Ele substitui anotações manuais e planilhas por uma visão única e visual do andamento dos pedidos, reduzindo esquecimentos, gargalos e erros de etapa.

#### HU-005: Visualizar quadro por estado

**Descrição (Padrão Connextra):**

```text
Como um Atendente,
eu quero ver os pedidos organizados em colunas por estado com contadores,
para que eu entenda a situação de todos de relance.
```

- **Dependências:** `HU-001`
- **Estimativa (Planning Poker):** `5` pontos
- **Prioridade:** 🔴 CRÍTICA

**Critérios de Aceitação (Formato BDD - Gherkin):**

```gherkin
História: Visualizar quadro Kanban

  Cenário 1: Exibir colunas e cartões padronizados
    Dado que existem pedidos nos estados "Novo", "Em Preparo", "Pronto" e "Entregue"
    Quando o atendente acessa o quadro
    Então o sistema exibe quatro colunas na ordem do fluxo: "Novo", "Em Preparo", "Pronto" e "Entregue"
    E cada cabeçalho mostra o contador de pedidos da coluna (ex.: "Novo (2)")
    E cada cartão exibe número, nome do cliente, valor formatado e hora de criação (ex.: "#101 Maria · R$ 120,00 · 12:30")

  Cenário 2: Quadro vazio [Exceção]
    Dado que não existem pedidos cadastrados
    Quando o atendente acessa o quadro
    Então as quatro colunas são exibidas com contador "(0)"
    E a coluna "Novo" exibe "Nenhum pedido. Clique em + Novo Pedido"

  Cenário 3: Ordenação cronológica dos cartões
    Dado que a coluna "Novo" possui os pedidos #101 (12:10) e #102 (12:30)
    Quando o quadro é carregado
    Então o pedido mais antigo (#101) aparece acima do mais recente (#102)
```

---

#### HU-006: Mover pedido entre colunas

**Descrição (Padrão Connextra):**

```text
Como um Atendente,
eu quero mover um pedido entre colunas arrastando o cartão ou pelo menu,
para que eu atualize o estado rapidamente.
```

- **Dependências:** `HU-005`
- **Estimativa (Planning Poker):** `5` pontos
- **Prioridade:** 🔴 CRÍTICA
- **Escopo nesta história:** o sistema aceita apenas o **avanço para a coluna imediatamente seguinte**. As demais regras da máquina de estados (retrocesso, bloqueio de saltos e de pedidos finalizados, mensagens de alerta) são completadas na `HU-007`. Assim, a Sprint 1 já entrega um fluxo funcional sem permitir saltos de etapa.

**Critérios de Aceitação (Formato BDD - Gherkin):**

```gherkin
História: Mover pedido entre colunas

  Cenário 1: Arrastar cartão para o próximo estado
    Dado que o pedido #101 está na coluna "Novo"
    Quando o atendente arrasta o cartão para a coluna "Em Preparo"
    Então o cartão é exibido na coluna "Em Preparo"
    E o novo estado é persistido no servidor
    E os contadores das colunas "Novo" e "Em Preparo" são atualizados

  Cenário 2: Soltar cartão fora de uma coluna válida [Exceção]
    Dado que o atendente está arrastando o cartão do pedido #101
    Quando solta o cartão fora de qualquer coluna
    Então o cartão retorna suavemente à posição original
    E o estado do pedido não é alterado

  Cenário 3: Falha ao salvar movimentação [Exceção]
    Dado que o atendente moveu o pedido #101 para "Em Preparo"
    Quando o servidor retorna erro ao salvar
    Então o cartão volta para a coluna "Novo"
    E o sistema exibe "Não foi possível mover o pedido. Tente novamente"

  Cenário 4: Mover por menu de contexto (acessibilidade / toque)
    Dado que o atendente está em um dispositivo sem suporte a arrastar
    Quando abre o menu do cartão e seleciona "Mover para: Em Preparo"
    Então o pedido muda de estado com a mesma regra de avanço do arrastar
```

---

#### HU-007: Validar transições de estado

**Descrição (Padrão Connextra):**

```text
Como um Lojista,
eu quero que o sistema valide as transições de estado,
para que pedidos não pulem etapas por engano.
```

- **Dependências:** `HU-006`
- **Estimativa (Planning Poker):** `3` pontos
- **Prioridade:** 🟠 ALTA

**Critérios de Aceitação (Formato BDD - Gherkin):**

```gherkin
História: Validar transições de estado

  Cenário 1: Bloquear salto de etapas
    Dado que o pedido #101 está em "Novo"
    Quando o atendente tenta movê-lo diretamente para "Pronto" ou "Entregue"
    Então o sistema bloqueia a movimentação
    E exibe o alerta "Não é possível pular etapas"
    E o pedido permanece em "Novo"

  Cenário 2: Permitir retrocesso de uma etapa
    Dado que o pedido #099 está em "Pronto"
    Quando o atendente o move de volta para "Em Preparo"
    Então o sistema permite a movimentação
    E registra o retrocesso no histórico do pedido

  Cenário 3: Bloquear movimentação de pedido finalizado [Exceção]
    Dado que o pedido #090 está na coluna "Entregue"
    Quando o atendente tenta arrastar o cartão ou usar o menu de movimentação
    Então o sistema impede a ação
    E exibe "Pedidos finalizados não podem ser movidos"
```

---

#### HU-008: Consultar histórico de estados

**Descrição (Padrão Connextra):**

```text
Como um Lojista,
eu quero consultar o histórico de mudanças de estado de um pedido,
para que eu saiba quando e quem alterou cada etapa.
```

- **Dependências:** `HU-006`
- **Estimativa (Planning Poker):** `3` pontos
- **Prioridade:** 🟡 MÉDIA

**Critérios de Aceitação (Formato BDD - Gherkin):**

```gherkin
História: Histórico de estados do pedido

  Cenário 1: Exibir linha do tempo de alterações
    Dado que o pedido #099 passou por "Novo", "Em Preparo" e "Pronto"
    Quando o lojista abre os detalhes do pedido e acessa "Histórico"
    Então o sistema lista cada transição com estado anterior, novo estado, data/hora e usuário responsável
    E ordena da alteração mais recente para a mais antiga

  Cenário 2: Pedido recém-criado
    Dado que o pedido #103 acabou de ser cadastrado
    Quando o lojista abre o histórico
    Então o sistema exibe apenas o registro "Pedido criado" com data/hora e autor

  Cenário 3: Registro de cancelamento com motivo
    Dado que o pedido #102 foi cancelado com o motivo "Cliente desistiu"
    Quando o lojista consulta o histórico do pedido
    Então o evento de cancelamento exibe o motivo registrado
```

---

#### HU-009: Buscar e filtrar pedidos

**Descrição (Padrão Connextra):**

```text
Como um Atendente,
eu quero buscar e filtrar pedidos no quadro,
para que eu encontre um pedido específico sem rolar a tela.
```

- **Dependências:** `HU-005`
- **Estimativa (Planning Poker):** `3` pontos
- **Prioridade:** 🟡 MÉDIA

**Critérios de Aceitação (Formato BDD - Gherkin):**

```gherkin
História: Buscar e filtrar pedidos

  Cenário 1: Buscar por nome do cliente
    Dado que existem pedidos de "Maria" e "João" no quadro
    Quando o atendente digita "Maria" no campo "Buscar / filtrar"
    Então o quadro exibe apenas os cartões de "Maria"
    E os contadores das colunas refletem os itens filtrados

  Cenário 2: Buscar por número do pedido
    Dado que existe o pedido #099 no quadro
    Quando o atendente digita "099" no campo "Buscar / filtrar"
    Então apenas o pedido #099 é exibido

  Cenário 3: Filtrar pedidos cancelados
    Dado que existem pedidos cancelados no dia
    Quando o atendente ativa o filtro "Exibir cancelados"
    Então os pedidos cancelados são listados com seu motivo de cancelamento

  Cenário 4: Nenhum resultado encontrado [Exceção]
    Dado que o atendente digita "Zzz" no campo de busca
    Quando nenhum pedido corresponde ao termo
    Então o quadro exibe "Nenhum pedido encontrado"
    E mostra o botão "Limpar busca"
```

---

#### Especificação de Interface — FN-02 (Wireframe)

> **Localização da imagem:** `02_refinamento/img/wireframe-quadro-kanban.png`

![Wireframe - Quadro Kanban](./img/wireframe-quadro-kanban.png)

---

### FN-03: Atualização em Tempo Real e Painéis

> **Valor de Negócio:** Com mais de uma pessoa operando o balcão e a produção simultaneamente, a informação precisa estar sincronizada sem recarregamento manual. O painel de resumo ao vivo oferece indicadores imediatos para tomada de decisão.

#### HU-010: Sincronizar quadro em tempo real

**Descrição (Padrão Connextra):**

```text
Como um Atendente,
eu quero que o quadro se atualize sozinho quando outro usuário criar ou mover um pedido,
para que todos vejam a mesma informação sem recarregar a página.
```

- **Dependências:** `HU-001`, `HU-006`
- **Estimativa (Planning Poker):** `5` pontos
- **Prioridade:** 🔴 CRÍTICA

**Critérios de Aceitação (Formato BDD - Gherkin):**

```gherkin
História: Sincronização em tempo real

  Cenário 1: Novo pedido aparece para outros usuários
    Dado que os usuários A e B estão com o quadro Kanban aberto
    Quando o usuário A cria o pedido #104
    Então o cartão #104 aparece na coluna "Novo" do usuário B em até 2 segundos
    E sem necessidade de recarregar a página

  Cenário 2: Movimentação refletida para outros usuários
    Dado que os usuários A e B estão com o quadro aberto
    Quando o usuário A move o pedido #101 para "Em Preparo"
    Então o cartão muda para "Em Preparo" na tela do usuário B em até 2 segundos
    E os contadores das colunas são atualizados automaticamente

  Cenário 3: Resolução de conflito de movimentação simultânea [Exceção]
    Dado que o pedido #101 está em "Novo" nas telas de A e B
    Quando A e B movem o mesmo pedido quase simultaneamente
    Então prevalece a última alteração válida processada pelo servidor
    E a tela divergente é atualizada para o estado final
    E exibe o aviso "Este pedido foi atualizado por outro usuário"
```

---

#### HU-011: Indicador de conexão e reconexão

**Descrição (Padrão Connextra):**

```text
Como um Atendente,
eu quero ver o status da conexão e ter reconexão automática,
para que eu saiba se os dados estão atualizados.
```

- **Dependências:** `HU-010`
- **Estimativa (Planning Poker):** `3` pontos
- **Prioridade:** 🟠 ALTA

**Critérios de Aceitação (Formato BDD - Gherkin):**

```gherkin
História: Indicador de conexão

  Cenário 1: Conexão ativa no cabeçalho
    Dado que o cliente está conectado ao canal em tempo real
    Quando o atendente visualiza o canto superior direito do quadro
    Então vê o indicador "(*) Conectado" em verde

  Cenário 2: Queda de conexão com tentativa automática [Exceção]
    Dado que o quadro está aberto
    Quando a conexão com o servidor é interrompida
    Então o indicador muda para "Desconectado" em vermelho
    E o sistema inicia tentativas automáticas de reconexão
    E exibe aviso de que os dados podem estar desatualizados

  Cenário 3: Reconexão e ressincronização automática
    Dado que o quadro estava em estado "Desconectado"
    Quando a conexão é restabelecida
    Então o sistema sincroniza o estado atual de todos os pedidos e indicadores
    E o indicador retorna para "(*) Conectado"
```

---

#### HU-012: Painel de resumo ao vivo

**Descrição (Padrão Connextra):**

```text
Como um Lojista,
eu quero um painel de resumo com totais e tempo médio atualizados ao vivo,
para que eu acompanhe o desempenho do dia.
```

- **Dependências:** `HU-010`
- **Estimativa (Planning Poker):** `5` pontos
- **Prioridade:** 🟠 ALTA

**Critérios de Aceitação (Formato BDD - Gherkin):**

```gherkin
História: Painel de resumo em tempo real

  Cenário 1: Exibir os quatro indicadores do dia
    Dado que existem pedidos registrados no dia atual
    Quando o lojista acessa o quadro
    Então o painel superior exibe: "Pedidos hoje", "Em aberto", "Tempo médio" (da criação até "Entregue") e "Faturamento" (soma dos pedidos "Entregues")

  Cenário 2: Atualizar métricas ao concluir um pedido
    Dado que o painel mostra "Em aberto: 9" e "Faturamento: R$ 1.240"
    Quando um pedido de R$ 60,00 é movido para "Entregue"
    Então o painel atualiza automaticamente para "Em aberto: 8" e "Faturamento: R$ 1.300"
    E recalcula o "Tempo médio" sem recarregar a página

  Cenário 3: Excluir pedido cancelado das métricas ativas
    Dado que um pedido em aberto é cancelado
    Quando o cancelamento é confirmado
    Então o contador "Em aberto" é decrementado em 1
    E o contador "Pedidos hoje" permanece inalterado
    E o valor do pedido não é somado ao "Faturamento"

  Cenário 4: Dia sem pedidos [Exceção]
    Dado que nenhum pedido foi criado no dia atual
    Quando o lojista acessa o painel
    Então "Pedidos hoje" e "Em aberto" exibem "0", "Faturamento" exibe "R$ 0,00" e "Tempo médio" exibe "-"
```

---

#### HU-013: Alerta visual de novo pedido

**Descrição (Padrão Connextra):**

```text
Como um Atendente,
eu quero ser avisado visualmente quando um novo pedido chegar,
para que ele não passe despercebido.
```

- **Dependências:** `HU-010`
- **Estimativa (Planning Poker):** `2` pontos
- **Prioridade:** 🟢 BAIXA

**Critérios de Aceitação (Formato BDD - Gherkin):**

```gherkin
História: Alerta de novo pedido

  Cenário 1: Destaque visual no cartão recém-chegado
    Dado que o quadro está aberto na tela
    Quando outro usuário cadastra um novo pedido (ex.: #103)
    Então o cartão aparece na coluna "Novo" com destaque visual colorido
    E o destaque desaparece automaticamente após 5 segundos ou ao clicar no cartão

  Cenário 2: Notificação no título da aba em segundo plano
    Dado que o quadro está aberto em uma aba inativa do navegador
    Quando chega um novo pedido
    Então o título da aba passa a exibir o contador de novos pedidos, como "(1) Kanban Pedidos"

  Cenário 3: Aba ativa não acumula contador [Exceção]
    Dado que o quadro está aberto na aba ativa do navegador
    Quando chega um novo pedido
    Então o título da aba permanece "Kanban Pedidos" sem contador
    E o contador de novos pedidos da aba, se houver, é zerado quando o atendente volta a ela
```

---

#### Especificação de Interface — FN-03 (Wireframe)

> **Localização da imagem:** `02_refinamento/img/wireframe-painel-tempo-real.png`

![Wireframe - Painel em Tempo Real](./img/wireframe-painel-tempo-real.png)

---

## 3. Validação INVEST

| ID | Independente | Negociável | Valiosa | Estimável | Pequena | Testável | Observação |
| :---- | :---: | :---: | :---: | :---: | :---: | :---: | :---- |
| **HU-001** | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | História base do fluxo de pedidos |
| **HU-002** | ⚠️ | ✅ | ✅ | ✅ | ✅ | ✅ | Depende de `HU-001` (formulário base) |
| **HU-003** | ⚠️ | ✅ | ✅ | ✅ | ✅ | ✅ | Depende de `HU-001` |
| **HU-004** | ⚠️ | ✅ | ✅ | ✅ | ✅ | ✅ | Depende de `HU-001` e `HU-005` |
| **HU-005** | ⚠️ | ✅ | ✅ | ✅ | ✅ | ✅ | Depende de `HU-001` (exige pedidos cadastrados) |
| **HU-006** | ⚠️ | ✅ | ✅ | ✅ | ✅ | ✅ | Depende de `HU-005` (colunas do quadro); entrega só o avanço simples, validação completa na `HU-007` |
| **HU-007** | ⚠️ | ✅ | ✅ | ✅ | ✅ | ✅ | Depende de `HU-006`; regras de retrocesso negociáveis com PO |
| **HU-008** | ⚠️ | ✅ | ✅ | ✅ | ✅ | ✅ | Depende de `HU-006` |
| **HU-009** | ⚠️ | ✅ | ✅ | ✅ | ✅ | ✅ | Depende de `HU-005` |
| **HU-010** | ⚠️ | ✅ | ✅ | ✅ | ✅ | ✅ | Depende de `HU-001` e `HU-006`; protocolo (WebSocket/SSE) definido na Etapa 3 |
| **HU-011** | ⚠️ | ✅ | ✅ | ✅ | ✅ | ✅ | Depende de `HU-010` |
| **HU-012** | ⚠️ | ✅ | ✅ | ✅ | ✅ | ✅ | Depende de `HU-010`; KPIs podem ser ajustados com o PO |
| **HU-013** | ⚠️ | ✅ | ✅ | ✅ | ✅ | ✅ | Depende de `HU-010`; candidata a corte se faltar tempo |

> **Legenda:** ✅ Atende plenamente | ⚠️ Atende com dependência técnica/funcional declarada.  
> Todas as histórias possuem entre **2 e 5 pontos** (nenhuma com 8 ou 13 pontos), cabendo confortavelmente dentro de uma sprint sem necessidade de decomposição adicional.

---

## 4. Sequência Sugerida de Sprints

| Sprint | Histórias | Pontos | Objetivo da Entrega |
| :--- | :--- | :---: | :--- |
| **Sprint 1** | `HU-001`, `HU-005`, `HU-006` | `15` | Fluxo mínimo viável: cadastrar pedido, visualizar quadro e mover cartões (apenas avanço de uma etapa) |
| **Sprint 2** | `HU-007`, `HU-010`, `HU-002`, `HU-011` | `14` | Validação completa de estados (retrocesso e bloqueios), sincronização em tempo real, atalho rápido e status de conexão |
| **Sprint 3** | `HU-012`, `HU-003`, `HU-004`, `HU-008`, `HU-009`, `HU-013` | `18` | Painel de resumo ao vivo, edição, cancelamento, histórico, busca/filtros e alertas visuais |
