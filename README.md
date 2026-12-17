# SINEBOY

Site de uma página para uma memecoin, com fundo animado em canvas. O foco foi manter a animação leve e acessível.

![Página inicial do SINEBOY, com o personagem e as ondas em neon](docs/tela.webp)

## Destaques

- **Animação que se adapta ao aparelho.** Em telas menores que 768 px, o fundo usa menos ondas, menos linhas e 30 quadros por segundo.
- **Respeita quem evita movimento.** Com `prefers-reduced-motion`, o fundo vira uma imagem parada.
- **Pausa sozinha.** A animação para quando a aba fica escondida.
- **Texto legível.** O fundo perde brilho e amplitude conforme a pessoa desce a página.
- **Conteúdo em um lugar só.** Endereço, links e textos ficam em `src/config.ts`.

## Tecnologias

React, TypeScript, Vite, Tailwind CSS v4, Canvas e Cloudflare Workers.

## Rodar

```sh
npm install
npm run dev
npm run build
```

## Onde está cada parte

| Arquivo | Função |
|---|---|
| `src/components/WaveBackground.tsx` | Fundo animado em canvas |
| `src/components/` | Seções da página |
| `src/config.ts` | Textos, links e dados |
