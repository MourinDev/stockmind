# StockMind

Controle de estoque para pequeno comércio: saldo, alertas de ruptura, operação por QR Code e sugestão de reposição calculada pelo giro real de cada produto.

Projeto Integrado de Engenharia de Produto (ENSOF), Uniceplac 2026. O saldo não é recalculado no navegador. Cada entrada e cada saída vira uma movimentação, e um trigger do PostgreSQL atualiza a quantidade e recusa saldo negativo.

## O que dá para fazer

- **Dashboard.** Valor do estoque, entradas e saídas dos últimos 15 dias, valor por categoria, itens em nível crítico, mais vendidos e atividade recente. O sino do cabeçalho lista o que está para faltar.
- **Produtos.** Cadastro com validação no campo (obrigatório, código duplicado, quantidade fracionada, preço inválido). Excluir desativa o item. A linha e o histórico permanecem.
- **Movimentações.** Prévia do saldo antes de gravar. Se a saída não cabe, o campo fica vermelho na hora. O preço unitário sai do produto no servidor, não do formulário.
- **QR Code.** Etiqueta de prateleira e leitor. A leitura busca o produto pelo código e registra entrada ou saída no mesmo fluxo da movimentação.
- **Reposição.** Média ponderada de 30, 60 e 90 dias, estoque de segurança e fator por dia da semana. A tela mostra a cobertura em dias e a projeção de ruptura. Aceitar a sugestão não dá entrada no estoque: a compra continua sendo uma movimentação.
- **Curva ABC.** Pareto do valor parado em estoque, com faixas de 80% e 95%, e exportação do histórico em CSV.
- **Dois perfis.** O gestor cadastra e decide sugestão. O operador consulta e movimenta. A permissão é a do usuário no banco, conferida em toda rota.

No celular o menu vira gaveta e as tabelas de produto viram cartão. Os gráficos foram conferidos para daltonismo. Quem ativa "reduzir movimento" no sistema vê a tela sem animação.

## Stack

Next.js 16 (App Router) e React 19, TypeScript, Prisma 7, PostgreSQL no Neon, Tailwind CSS, Recharts, `jose` (sessão JWT em cookie `httpOnly`), `zod` e `bcryptjs`. Sem NextAuth.

## Como rodar

```bash
cp .env.example .env
# preencha DATABASE_URL, DIRECT_URL e SESSION_SECRET
# o segredo não pode ir para o cliente: openssl rand -base64 32
# não use o prefixo NEXT_PUBLIC_

npm install
npm run db:deploy
npm run db:seed
npm run dev
```

Abre em [http://localhost:3000](http://localhost:3000).

| Comando | O que faz |
| --- | --- |
| `npm run typecheck` | `tsc --noEmit` |
| `npm run test` | cálculo de reposição, sem banco |
| `npm run build` / `npm run start` | versão de produção |
| `npm run db:studio` | Prisma Studio |

`DATABASE_URL` é a conexão com pooler do Neon, usada pela aplicação. `DIRECT_URL` é a conexão direta, usada pelo Prisma nas migrações.

Logins gravados pelo seed (senha com hash bcrypt):

| Perfil | E-mail | Senha |
| --- | --- | --- |
| Gestor | gestor@stockmind.com | 123456 |
| Operador | operador@stockmind.com | 123456 |

O seed cria 30 produtos de mercearia, com 90 dias de giro. Alguns itens terminam no mínimo de propósito (feijão, leite, detergente, água sanitária), para o dashboard e a reposição terem o que mostrar.

## Como o estoque fica consistente

```
tela  →  POST /api/movimentacoes  →  trigger fn_atualizar_estoque  →  saldo novo
```

A API só insere a movimentação. O trigger soma a entrada, subtrai a saída e devolve erro se o saldo não chega. A resposta da API, nesse caso, é `422` com o disponível e o solicitado. Não existe edição nem exclusão de movimentação: o banco bloqueia as duas.

O cadastro de produto não grava quantidade. O saldo nasce em zero. Se o formulário pede uma quantidade inicial, ou se a quantidade editada muda, a diferença vira uma movimentação de ajuste.

Sessão: JWT HS256 de 8 horas no cookie `stockmind_sessao` (`httpOnly`, `sameSite=lax`). O JavaScript da página não lê o token. Página sem sessão vai para `/login`. Rota de API sem sessão responde `401`; perfil sem permissão responde `403`.

A fórmula da reposição, os códigos de resposta e o contrato de cada rota estão em [docs/api.md](docs/api.md).

## Reposição

Para cada produto com histórico de saída:

```
consumo médio     = 0,5 × média 30 dias + 0,3 × média 60 dias + 0,2 × média 90 dias
estoque segurança = 1,65 × desvio do consumo × √ prazo de entrega
ponto de reposição = demanda no prazo de entrega + estoque de segurança
quantidade        = demanda (prazo + 7 dias de cobertura) + segurança − saldo
```

O prazo de entrega usado no cálculo é de 3 dias. Com pelo menos 14 dias de histórico, o consumo de cada dia da semana vira um fator em cima da média. Sem histórico de saída, o produto é pulado. A sugestão entra quando o saldo está no ponto de reposição ou abaixo dele.

## Curva ABC

```
valor do item = quantidade × valor unitário
% do item     = valor do item / valor total do estoque
% acumulado   = soma dos percentuais até ele
```

Classe A até 80% do valor acumulado, B de 80% a 95%, C o restante. O item que cruza a linha dos 80% ainda entra em A, porque a comparação usa o acumulado de antes dele.

## Pastas

```
src/
├── app/                  páginas e route handlers da API
├── components/           casca, estado global e telas
├── lib/                  sessão, validação, queries e regras puras
│   └── ia/               cálculo de reposição e o teste dele
prisma/                   schema, migrações e seed
docs/api.md               rotas, perfis e códigos de resposta
```

As telas não alteram estado direto. Elas chamam o `ProvedorEstoque`, que fala com a API e devolve produtos, movimentações e sessão no mesmo formato para o dashboard, os alertas, a Curva ABC e o histórico.
