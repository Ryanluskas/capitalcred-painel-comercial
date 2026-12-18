# CapitalCred — Painel Comercial

Painel web de gestão comercial para consultorias financeiras — controla clientes, listas de distribuição, vendas, comissões, metas, ranking de vendedores e chat interno em tempo real. SPA em React, com backend em Supabase (auth, banco e realtime).

## Stack

- **Frontend:** React 18 + Vite 6
- **Estilo:** TailwindCSS
- **Backend/BaaS:** Supabase (Postgres + Auth + Realtime)
- **Roteamento:** react-router-dom
- **Outras libs:** `@hello-pangea/dnd` (kanban drag-and-drop), `lucide-react` (ícones), `sonner` (notificações)
- **Deploy:** Vercel

## Como instalar

```bash
git clone https://github.com/Ryanluskas/capitalcred-painel-comercial.git
cd capitalcred-painel-comercial
npm install
```

## Como rodar

```bash
npm run dev       # ambiente de desenvolvimento
npm run build     # build de produção (gera pasta dist/)
npm run preview   # preview do build de produção
```

## Configuração do backend

O projeto usa Supabase. O passo a passo completo (schema do banco, Realtime para o chat, login com Google, criação do admin) está em [`SETUP.md`](./SETUP.md).

Resumo das tabelas (ver `supabase_schema.sql`):

| Tabela | Descrição |
|---|---|
| `profiles` | usuários (nome, role, avatar) |
| `approved_emails` | e-mails autorizados para login via Google |
| `listas` | listas de distribuição de clientes |
| `clientes` | clientes cadastrados |
| `mensagens` | chat em tempo real |
| `comissoes` | registro de comissões pagas |

## Estrutura do projeto

```
src/
  main.jsx           # ponto de entrada
  App.jsx             # rotas e proteção de acesso
  Layout.jsx           # layout comum (sidebar, topo)
  contexts/
    AuthContext.jsx    # sessão, perfil e papel do usuário
    ThemeContext.jsx    # tema claro/escuro
  lib/
    supabase.js         # client do Supabase
    cache.js, utils.js
  components/
    Modal.jsx
  pages/
    Dashboard.jsx, Clients.jsx, Sales.jsx, Commissions.jsx,
    Lists.jsx, Captacao.jsx, Chat.jsx, Ranking.jsx, RankingTV.jsx,
    Reports.jsx, Goals.jsx, Profits.jsx, Team.jsx, Config.jsx, Login.jsx, CRM.jsx
supabase_schema.sql   # schema do banco
SETUP.md              # guia de configuração passo a passo
```

## Papéis de usuário

O sistema tem 3 papéis controlados por RLS no Supabase: **admin**, **operacional** e **consultor** — cada um com permissões diferentes sobre clientes, listas e comissões (detalhes em `SETUP.md`).

## Status

Funcional — em desenvolvimento ativo, com deploy contínuo na Vercel.

## Sugestão de bio (descrição curta do repo)

> Painel React para gestão de clientes, vendas, comissões e ranking de consultores — integrado com Supabase.

## Topics sugeridos

`react` `vite` `supabase` `tailwindcss` `dashboard` `crm` `javascript` `realtime`
