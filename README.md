# Memórias do Rio — Página de Vendas

Livro informativo **Rio Antigo Ilustrado** — R$ 9,99
Checkout Cakto conectado nos botões de compra.

## Estrutura (modelo Vercel)

```
├── public/
│   └── index.html   ← página completa (arquivo único, imagens embutidas)
├── vercel.json      ← config de deploy/headers
└── package.json
```

## Deploy na Vercel

1. Suba este projeto pro GitHub (commit na raiz do repo).
2. Na Vercel: **Add New → Project → Import** o repositório.
3. Framework Preset: **Other** (site estático, sem build).
4. Deploy. A URL sai tipo `memorias-do-rio-site.vercel.app`.

Ou direto pela CLI: `npx vercel --prod`
