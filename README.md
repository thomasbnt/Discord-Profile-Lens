# Discord Profile Lens

![Cloudflare Workers](https://img.shields.io/badge/Cloudflare-Workers-F38020?logo=cloudflare&logoColor=white)
![Wrangler](https://img.shields.io/badge/Wrangler-v4-F38020?logo=cloudflare&logoColor=white)
![HTML5](https://img.shields.io/badge/HTML5-statique-E34F26?logo=html5&logoColor=white)
![Discord](https://img.shields.io/badge/Discord-preview-5865F2?logo=discord&logoColor=white)
![Local](https://img.shields.io/badge/donn%C3%A9es-100%25%20navigateur-success)

Page statique : avatar, bannière, icône de serveur. Tout reste dans le navigateur.

## Déploiement

Cloudflare Workers, assets seuls, pas de script Worker.

```bash
npm install
npx wrangler login
npm run deploy
```

## Test local

```bash
npm run dev
```
