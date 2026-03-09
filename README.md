# SneakerLab Control

Proyecto Next.js listo para Vercel.

## Variables de entorno
Configura estas variables en Vercel > Settings > Environment Variables:

- `NEXT_PUBLIC_POSTHOG_KEY`
- `NEXT_PUBLIC_POSTHOG_HOST`

Para desarrollo local, crea un archivo `.env.local` con:

```env
NEXT_PUBLIC_POSTHOG_KEY=phc_LAhJPXm8d8TOPYmyA4CHrU0677gV6tKwKRuu2Qeaego
NEXT_PUBLIC_POSTHOG_HOST=https://us.i.posthog.com
```

## Comandos

```bash
npm install
npm run dev
npm run build
```
