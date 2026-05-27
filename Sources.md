# Sources & References

## TL;DR

- Read the repo file first.
- Use external docs only to understand framework behavior.
- Project behavior must be documented from the real implementation.

## Technical Contract

| Topic | Read this repo file first | External reference |
|---|---|---|
| NestJS app wiring | `backend/src/app.module.ts`, `backend/src/main.ts` | https://docs.nestjs.com/ |
| JWT guard and auth routes | `backend/src/auth/jwt-auth.guard.ts`, `backend/src/auth/auth.controller.ts` | https://docs.nestjs.com/security/authentication |
| 42 OAuth flow | `backend/src/auth/oauth.controller.ts`, `backend/src/auth/oauth.service.ts` | https://api.intra.42.fr/apidoc/guides/web_application_flow |
| 2FA/TOTP | `backend/src/auth/twofa.service.ts` | https://github.com/yeojz/otplib |
| Prisma schema | `backend/prisma/schema.prisma` | https://www.prisma.io/docs |
| Prisma Postgres adapter | `backend/src/prisma/prisma.service.ts` | https://www.prisma.io/docs/orm/overview/databases/postgresql |
| Reverse proxy routing | `proxy/nginx.dev.conf`, `proxy/nginx.conf` | https://docs.nginx.com/nginx/admin-guide/web-server/reverse-proxy/ |
| React routing | `frontend/src/App.tsx` | https://reactrouter.com/ |
| React forms | `frontend/src/components/auth/AuthForm.tsx` | https://react-hook-form.com/ |
| Tailwind | `frontend/src/styles/index.css`, `frontend/vite.config.ts` | https://tailwindcss.com/docs |
| i18n | `frontend/src/i18n/config.ts` | https://www.i18next.com/ |
| Socket.IO client | `frontend/src/pages/Game.tsx`, `frontend/src/components/BasicChat.tsx`, `frontend/src/services/presenceSocket.ts` | https://socket.io/docs/v4/client-api/ |

## Current Project Notes

| Topic | Real repo file |
|---|---|
| Current OAuth provider is 42 | `backend/src/auth/oauth.controller.ts` |
| Current frontend routes include friends and spectate pages | `frontend/src/App.tsx` |
| Current users history route exists | `backend/src/users/users.controller.ts` |
| Current live game state is in memory | `backend/src/modules/game/game.service.ts` |
| Current chat has no persistence model | `backend/src/modules/chat/chat.gateway.ts`, `backend/prisma/schema.prisma` |

## Examples

```bash
rg -n "APP_GUARD|JwtAuthGuard" backend/src/app.module.ts backend/src/auth/jwt-auth.guard.ts
rg -n "Route path" frontend/src/App.tsx
rg -n "prisma|Pool|PrismaPg" backend/src/prisma/prisma.service.ts backend/prisma/schema.prisma
```
