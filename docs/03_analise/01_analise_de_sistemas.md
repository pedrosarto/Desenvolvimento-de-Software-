# ETAPA 3: ANÁLISE DE SISTEMAS

**Produto:** Sistema Kanban de Pedidos para Lojistas  
**Base:** [Backlog Refinado (Etapa 2)](../02_refinamento/01_product_backlog_refinado.md)

---

## 1. CARTÕES CRC (ANÁLISE DE RESPONSABILIDADES)

As classes foram identificadas a partir dos **substantivos** das Histórias de Usuário (`HU-001` a `HU-013`): *pedido, cliente, itens, valor, estado, quadro, coluna, cartão, histórico, motivo, painel, indicadores, conexão, usuário/operador*.

| Substantivo nas HUs | Decisão |
| :--- | :--- |
| Pedido, cliente, itens, valor, telefone, observações | Classe `Pedido` (cliente, itens e valor são atributos, pois o MVP não tem cadastro de clientes nem de produtos) |
| Estado (Novo, Em Preparo, Pronto, Entregue, Cancelado) | Enumeração `EstadoPedido` |
| Regras de avanço, retrocesso, bloqueio e cancelamento | Classe `MaquinaDeEstados` (isola a regra global da Etapa 2) |
| Histórico, motivo, data/hora, usuário responsável | Classe `RegistroHistorico` |
| Quadro, colunas, cartões, contadores, busca/filtro | Classe `Quadro` (colunas e cartões são a *visão* do quadro sobre os pedidos e seus estados) |
| Painel, indicadores | Classe `PainelResumo` |
| Conexão, canal em tempo real, reconexão | Classe `ServicoSincronizacao` |
| Lojista, Atendente | Classe `Operador` (com perfil). Pela premissa do MVP, não há login, apenas identificação por nome |

### Cartão CRC: `Pedido`

| Responsabilidades (O que sabe / O que faz) | Colaboradores |
| :--- | :--- |
| **Sabe:** número sequencial, cliente, telefone (opcional), itens, valor total, observações (opcional), estado atual, data de criação, data de entrega e motivo de cancelamento | `EstadoPedido` |
| **Faz:** valida seus dados (cliente e itens obrigatórios, valor > 0) | `MaquinaDeEstados` |
| **Faz:** edita seus dados, exceto em estado final | `RegistroHistorico` |
| **Faz:** muda de estado consultando a máquina de estados e registra a transição | |
| **Faz:** cancela exigindo motivo e informa se está finalizado e seu tempo de atendimento | |

### Cartão CRC: `EstadoPedido`

| Responsabilidades (O que sabe / O que faz) | Colaboradores |
| :--- | :--- |
| **Sabe:** os valores possíveis (Novo, Em Preparo, Pronto, Entregue, Cancelado) | `Pedido` |
| **Faz:** informa se o estado é final (Entregue ou Cancelado) | `MaquinaDeEstados` |

### Cartão CRC: `MaquinaDeEstados`

| Responsabilidades (O que sabe / O que faz) | Colaboradores |
| :--- | :--- |
| **Sabe:** as transições permitidas (avanço só para o próximo, retrocesso só para o anterior, cancelamento a partir de estado ativo) | `Pedido` |
| **Faz:** valida uma transição origem → destino e devolve o motivo da negativa ("Não é possível pular etapas", "Pedidos finalizados não podem ser movidos") | `EstadoPedido` |
| **Faz:** informa o próximo estado e o estado anterior | |

### Cartão CRC: `RegistroHistorico`

| Responsabilidades (O que sabe / O que faz) | Colaboradores |
| :--- | :--- |
| **Sabe:** tipo do evento (criação, avanço, retrocesso, cancelamento), estado anterior, novo estado, data/hora, motivo (se cancelamento) e autor | `Pedido` |
| **Faz:** registra criação, transição e cancelamento de um pedido | `Operador` |
| **Faz:** é imutável depois de criado (auditoria) | `EstadoPedido` |

### Cartão CRC: `Operador`

| Responsabilidades (O que sabe / O que faz) | Colaboradores |
| :--- | :--- |
| **Sabe:** nome e perfil (Lojista ou Atendente) | `RegistroHistorico` |
| **Faz:** identifica-se no início da sessão | `Quadro` |
| | `ServicoSincronizacao` |

### Cartão CRC: `Quadro`

| Responsabilidades (O que sabe / O que faz) | Colaboradores |
| :--- | :--- |
| **Sabe:** o conjunto de pedidos e sua distribuição nas colunas por estado | `Pedido` |
| **Faz:** registra um novo pedido (valida, gera o número sequencial único e cria o histórico) | `Operador` |
| **Faz:** move e cancela pedidos, repassando a regra ao `Pedido` | `PainelResumo` |
| **Faz:** calcula os contadores por coluna, ordena por criação, busca por cliente ou número e filtra cancelados | `ServicoSincronizacao` |
| **Faz:** destaca visualmente novos pedidos recebidos de outros usuários | `RegistroHistorico` |

### Cartão CRC: `PainelResumo`

| Responsabilidades (O que sabe / O que faz) | Colaboradores |
| :--- | :--- |
| **Sabe:** pedidos hoje, em aberto, tempo médio (criação até Entregue) e faturamento (soma dos Entregues) | `Pedido` |
| **Faz:** recalcula os indicadores a cada criação, movimentação ou cancelamento (cancelado conta em "hoje", mas não em "em aberto" nem em faturamento) | `Quadro` |

### Cartão CRC: `ServicoSincronizacao`

| Responsabilidades (O que sabe / O que faz) | Colaboradores |
| :--- | :--- |
| **Sabe:** status da conexão (conectado ou desconectado) e os operadores conectados | `Quadro` |
| **Faz:** publica eventos (pedido criado, movido, cancelado) e os difunde aos demais operadores em até 2 s | `Operador` |
| **Faz:** reconecta automaticamente e ressincroniza o estado dos pedidos e indicadores | `PainelResumo` |
| **Faz:** resolve movimentações simultâneas mantendo a última alteração válida processada pelo servidor | |

> **Validação rápida do CRC:**
>
> - [x] Cada classe possui um papel único e bem definido (as regras de transição ficaram em `MaquinaDeEstados`, e não dentro de `Quadro` ou `Pedido`).
> - [x] Todo colaborador listado existe como Cartão CRC (não há sistema externo no MVP).
> - [x] Todas as entidades citadas nas `HU` do MVP foram contempladas (ver tabela de substantivos acima).

---

## 2. MODELO DE DOMÍNIO (DIAGRAMA DE CLASSES DE ANÁLISE)

O diagrama consolida os cartões CRC: o que a classe *sabe* virou **atributo**, o que *faz* virou **operação** e os colaboradores viraram **associações** com multiplicidade nas duas pontas. O fonte PlantUML está em [`src/modelo-dominio.puml`](./src/modelo-dominio.puml).

![Modelo de Domínio - MVP](./img/modelo-dominio.png)

| Associação | Multiplicidade | Justificativa |
| :--- | :---: | :--- |
| `Quadro` contém `Pedido` | `1` → `0..*` | O quadro pode estar vazio (HU-005, Cenário 2) |
| `Pedido` possui `RegistroHistorico` | `1` → `1..*` | Todo pedido nasce com o registro "Pedido criado" (HU-008, Cenário 2) |
| `Pedido` está em `EstadoPedido` | `0..*` → `1` | Todo pedido tem exatamente um estado |
| `Pedido` consulta `MaquinaDeEstados` | `0..*` → `1` | A regra de transição é única e global |
| `RegistroHistorico` tem autor `Operador` | `0..*` → `1` | Auditoria: quem alterou (HU-008) |
| `Quadro` é operado por `Operador` | `0..*` → `1..*` | Vários operadores usam o mesmo quadro (HU-010) |
| `Quadro` exibe `PainelResumo` | `1` → `1` | Um painel por quadro (HU-012) |
| `Quadro` usa `ServicoSincronizacao` | `1` → `1` | Um canal em tempo real por quadro (HU-010, HU-011) |
| `ServicoSincronizacao` tem `Operador` conectados | `1` → `0..*` | Os operadores conectados em cada momento |
| `PainelResumo` agrega `Pedido` | `1` → `0..*` | Os indicadores são calculados sobre os pedidos |

> **Validação rápida:**
>
> - [x] Todas as classes e colaborações dos Cartões CRC aparecem no diagrama com os mesmos nomes.
> - [x] Não há classes desconectadas (órfãs).
> - [x] Todas as associações possuem multiplicidade definida nas duas pontas.

---

## 3. DIAGRAMAS DE SEQUÊNCIA (FLUXOS CRÍTICOS DO MVP)

Foram modelados dois fluxos de prioridade 🔴 **CRÍTICA**: o que **cria** o pedido (`HU-001`) e o que **move** o pedido (`HU-006`). Juntos eles percorrem o ciclo central do MVP. As histórias `HU-005` (visualizar o quadro) e `HU-010` (sincronização) são exercitadas nos dois fluxos, por meio dos contadores e da mensagem `publicarEvento`.

### 3.1. `HU-001` — Cadastrar novo pedido

> **Caminho feliz:** Cenário 1 (cadastro completo com dados válidos).  
> **Exceção (bloco `alt`):** Cenários 2 e 3 (campo obrigatório vazio ou valor inválido).  
> O fonte PlantUML está em [`src/seq-hu001.puml`](./src/seq-hu001.puml).

![Diagrama de Sequência - HU-001](./img/seq-hu001.png)

### 3.2. `HU-006` — Mover pedido entre colunas

> **Caminho feliz:** Cenário 1 da `HU-006` (avanço para o estado imediatamente seguinte).  
> **Exceções (bloco `alt`):** Cenário 1 da `HU-007` (salto de etapa) e Cenário 3 da `HU-007` (pedido finalizado).  
> O fonte PlantUML está em [`src/seq-hu006.puml`](./src/seq-hu006.puml).

![Diagrama de Sequência - HU-006](./img/seq-hu006.png)

> **Validação rápida:**
>
> - [x] Os nomes das classes e mensagens batem com os Cartões CRC e o Modelo de Domínio (`Quadro`, `Pedido`, `MaquinaDeEstados`, `RegistroHistorico`, `PainelResumo`, `ServicoSincronizacao`).
> - [x] Os blocos `alt` refletem cenários de exceção documentados no Gherkin da Etapa 2.
> - [x] As interações respeitam o requisito de sincronização em até 2 s (`HU-010`), que aparece na mensagem `difundirAosOperadores`. **Conferir** os demais RNFs da Etapa 1, que não estavam disponíveis ao elaborar este documento.

### Observações de modelagem

- `FormularioNovoPedido` e `TelaQuadro` são **interfaces** (fronteira com o ator). Não são classes de domínio e por isso não aparecem no Modelo de Domínio.
- A `HU-006` entrega só o avanço simples, e a `HU-007` completa as regras. O diagrama já mostra a validação via `MaquinaDeEstados` para refletir o modelo final.
- Os cenários de falha de persistência (`HU-006`, Cenário 3) e de conflito simultâneo (`HU-010`, Cenário 3) dependem de detalhes de infraestrutura. Ficam para o projeto (Etapa 4), junto com a escolha do protocolo de tempo real (WebSocket ou SSE).
