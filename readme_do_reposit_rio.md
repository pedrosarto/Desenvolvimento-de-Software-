# Sistema Kanban de Pedidos para Lojistas

Sistema web estilo Kanban projetado para que lojistas e atendentes cadastrem e movimentem pedidos rapidamente, com controle rigoroso da máquina de estados e painéis de indicadores atualizados em tempo real.

---

## Objetivo do MVP

- **Cadastro ágil:** registro rápido de pedidos via modal ou atalho de teclado (`N`), com validação dos campos essenciais.
- **Gestão visual de estados:** quadro Kanban com colunas (`Novo`, `Em Preparo`, `Pronto` e `Entregue`), arrastar e soltar (*drag-and-drop*), bloqueio de saltos de etapa e histórico auditável.
- **Tempo real e indicadores:** sincronização automática entre múltiplos usuários conectados, indicador de status de rede e painel ao vivo com total de pedidos, pedidos em aberto, tempo médio e faturamento do dia.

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
