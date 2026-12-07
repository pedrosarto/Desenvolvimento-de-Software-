# Sistema Kanban de Pedidos para Lojistas

Sistema web estilo Kanban projetado para que lojistas e atendentes cadastrem e movimentem pedidos rapidamente, com controle rigoroso da máquina de estados e painéis de indicadores atualizados em tempo real.

---

## Objetivo do MVP

- **Cadastro ágil:** registro rápido de pedidos via modal ou atalho de teclado (`N`), com validação dos campos essenciais.
- **Gestão visual de estados:** quadro Kanban com colunas (`Novo`, `Em Preparo`, `Pronto` e `Entregue`), arrastar e soltar (*drag-and-drop*), bloqueio de saltos de etapa e histórico auditável.
- **Tempo real e indicadores:** sincronização automática entre múltiplos usuários conectados, indicador de status de rede e painel ao vivo com total de pedidos, pedidos em aberto, tempo médio e faturamento do dia.

---

## Estrutura do Repositório

```text
├── 01_descoberta/
│   ├── 01_visao_do_produto.md
│   ├── 02_personas.md
│   └── 03_product_backlog.md
├── 02_refinamento/
│   ├── 01_product_backlog_refinado.md
│   └── img/
│       ├── wireframe-cadastro-pedidos.png
│       ├── wireframe-quadro-kanban.png
│       └── wireframe-painel-tempo-real.png
└── README.md
```

---

## Artefatos Documentados

| Etapa | Artefato | Descrição |
| :--- | :--- | :--- |
| **Etapa 1 — Descoberta** | [`01_visao_do_produto.md`](./01_descoberta/01_visao_do_produto.md) | Proposta de valor, problema resolvido e diferencial competitivo |
| **Etapa 1 — Descoberta** | [`02_personas.md`](./01_descoberta/02_personas.md) | Perfis de **Lojista** e **Atendente**, dores e objetivos |
| **Etapa 1 — Descoberta** | [`03_product_backlog.md`](./01_descoberta/03_product_backlog.md) | Backlog inicial e priorização macro |
| **Etapa 2 — Refinamento** | [`01_product_backlog_refinado.md`](./02_refinamento/01_product_backlog_refinado.md) | 13 histórias de usuário (Connextra), critérios BDD (Gherkin), wireframes, matriz INVEST e plano de sprints |

---

## Resumo do Backlog Refinado (MVP)

| Funcionalidade | Histórias | Pontos | Prioridade Predominante |
| :--- | :---: | :---: | :--- |
| **FN-01:** Cadastro e Gestão de Pedidos | `HU-001` a `HU-004` | `13` | 🔴 Crítica / 🟠 Alta |
| **FN-02:** Quadro Kanban e Gerenciamento de Estados | `HU-005` a `HU-009` | `19` | 🔴 Crítica / 🟠 Alta |
| **FN-03:** Atualização em Tempo Real e Painéis | `HU-010` a `HU-013` | `15` | 🔴 Crítica / 🟠 Alta |
| **Total** | **13 histórias** | **47 pts** | **3 Sprints planejadas** |

---

## Máquina de Estados dos Pedidos

```text
Novo ──► Em Preparo ──► Pronto ──► Entregue
  │          │            │
  └──────────┴────────────┴──► Cancelado
```

- **Avanço:** apenas para a etapa imediatamente seguinte.
- **Retrocesso:** apenas para a etapa imediatamente anterior (antes de `Entregue`).
- **Cancelamento:** permitido em qualquer etapa ativa com registro obrigatório de motivo.
- **Estados Finais:** `Entregue` e `Cancelado` são imutáveis.