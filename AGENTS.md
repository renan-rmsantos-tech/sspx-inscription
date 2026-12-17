# Inscrições do festival

O prazo de [lib/deadline.ts](lib/deadline.ts) também é aplicado no servidor. Um formulário fechado pode ser o comportamento esperado. Para testar, cubra os dois lados do limite sem mudar a data do evento. A confirmação usa o código gerado na inscrição. Nomes repetidos no painel são um alerta, não uma chave para excluir inscrições.

O proxy protege o painel. Preserve a verificação do cookie assinado também em [deleteRsvp](app/actions/rsvp.ts) e na [exportação CSV](app/api/csv/route.ts).

- `pnpm lint` e `pnpm build`. Para mudanças no fluxo, confira inscrição e confirmação com dados fictícios, além da recusa de acesso sem sessão ao painel e ao CSV.
- `pnpm db:push` altera o banco diretamente. Confira o destino antes de usá-lo em desenvolvimento. [drizzle.config.ts](drizzle.config.ts) dá prioridade a `.env.local` até sobre `DATABASE_URL` do shell.

<!-- BEGIN:nextjs-agent-rules -->
# This is NOT the Next.js you know

This version has breaking changes — APIs, conventions, and file structure may all differ from your training data. Read the relevant guide in `node_modules/next/dist/docs/` before writing any code. Heed deprecation notices.
<!-- END:nextjs-agent-rules -->

## Protótipos

Protótipos de tela usam `@protohq/cli` (skills `proto` e `proto-apply-comments`; instale com `pnpm proto init --skills`, porque `.agents/skills/` não é versionado): `<view>.proto.tsx` ao lado da view real, fixtures em `<view>.fixtures.ts` e explorações em `drafts/<slug>/index.proto.tsx`. `pnpm proto dev` abre a galeria em `http://127.0.0.1:4400/p/<projeto>/` (outra porta com `PROTOHQ_PORT`); `pnpm proto check --json` precisa passar antes da revisão. A galeria compila com `vite.config.ts` (o `next build` não o usa) e troca `next/link` e `next/navigation` pelas versões de `proto/next/`. Views recebem dados e callbacks, inclusive server actions, por props; não importe `@/app/actions/*` nem `@/lib/db` (só `import type`) em view que tenha protótipo. Nunca afrouxe `guards.forbidRuntimeImports` em `proto.config.ts` para algo renderizar. Detalhes em `docs/design/prototyping.md`.
