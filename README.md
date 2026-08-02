# LP Hazap Computadores

[![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![React](https://img.shields.io/badge/React-18-61DAFB?logo=react&logoColor=black)](https://react.dev/)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind-38B2AC?logo=tailwind-css&logoColor=white)](https://tailwindcss.com/)

Landing page de conversão da **Hazap Computadores** (PCs gamers e estações de trabalho). Hero com vídeo, carrossel de produtos, SEO local (Campinas/SP) e CTAs para WhatsApp.

Autor: [Thomas Eduardo](https://thomaseduardo.com.br) · [GitHub](https://github.com/devthomaseduardo/LP-Hazap)

## Propósito

- **Marketing e conversão:** apresentar produtos e levar o visitante ao atendimento no WhatsApp.
- **SEO local:** posicionamento para venda de PCs em Campinas e região.
- **Resultado reportado:** +40% na taxa de conversão após o lançamento.

## Funcionalidades da landing (`/`)

| Área | Descrição |
|------|-----------|
| **Hero** | Vídeo/overlay, slogan, CTA WhatsApp, status de especialistas |
| **Carrossel de produtos** | Cards com diferenciais e mensagem pré-formatada no WhatsApp |
| **Atendimento WhatsApp** | Redirect com contagem e mensagem pronta |
| **Analytics** | Google Tag Manager |
| **SEO** | Meta tags, Open Graph, Schema.org (JSON-LD) |

## Stack

| Camada | Tecnologia |
|--------|------------|
| Linguagem | **TypeScript** |
| UI | **React 18** |
| Build | **Vite** (ou Next conforme branch) |
| Estilo | **Tailwind CSS** |
| Ícones | **React Icons** |
| Mídia | Storage / assets públicos |
| Analytics | **Google Tag Manager** |

## Requisitos

- **Node.js** 18 ou superior

## Instalação

```bash
git clone https://github.com/devthomaseduardo/LP-Hazap.git
cd LP-Hazap
npm install
npm run dev
```

## Scripts

| Comando | Efeito |
|---------|--------|
| `npm run dev` | Servidor de desenvolvimento |
| `npm run build` | Build de produção |
| `npm run preview` | Preview do build |

## Deploy

Artefatos estáticos adequados a **Vercel**, **Netlify** ou **Cloudflare Pages**. Configure domínio e SSL no provedor.

## Licença

MIT © Thomas Eduardo
