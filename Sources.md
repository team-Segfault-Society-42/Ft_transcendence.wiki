# Sources & References

## TL;DR

- Use this page to map project topics to the real repo files and the official docs that match them
- Read the repo file first, then the external reference if you need framework behavior

## Technical Contract

| Topic | Read this repo file first | Then check this external source |
|---|---|---|
| NestJS app wiring | `backend/src/app.module.ts`, `backend/src/main.ts` | https://docs.nestjs.com/ |
| JWT guard and auth routes | `backend/src/auth/jwt-auth.guard.ts`, `backend/src/auth/auth.controller.ts` | https://docs.nestjs.com/security/authentication |
| OAuth flow | `backend/src/auth/oauth.controller.ts`, `backend/src/auth/oauth.service.ts` | https://api.intra.42.fr/apidoc/guides/web_application_flow |
| Prisma schema | `backend/prisma/schema.prisma` | https://www.prisma.io/docs |
| Prisma Postgres adapter | `backend/src/prisma/prisma.service.ts` | https://www.prisma.io/docs/orm/overview/databases/postgresql |
| Reverse proxy routing | `proxy/nginx.dev.conf`, `proxy/nginx.conf` | https://docs.nginx.com/nginx/admin-guide/web-server/reverse-proxy/ |
| React routing | `frontend/src/App.tsx` | https://reactrouter.com/ |
| React forms | `frontend/src/components/auth/AuthForm.tsx` | https://react-hook-form.com/ |
| i18n | `frontend/src/i18n/config.ts` | https://www.i18next.com/ |
| Socket.IO client | `frontend/src/pages/Game.tsx`, `frontend/src/Store/gameStore.ts` | https://socket.io/docs/v4/client-api/ |

| Topic with current project gap | Real repo file |
|---|---|
| frontend history route expected but missing in backend | `frontend/src/services/userService.ts`, `backend/src/users/users.controller.ts` |
| sidebar links with no mounted route | `frontend/src/components/layout/Sidebar.tsx`, `frontend/src/App.tsx` |
| Google OAuth code exists but setup files do not wire env vars | `backend/src/auth/oauth.controller.ts`, `compose*.yaml`, `.env.example` |

## Examples

```bash
rg -n "APP_GUARD|JwtAuthGuard" backend/src/app.module.ts backend/src/auth/jwt-auth.guard.ts
```

```bash
rg -n "Route path|Dashboard" frontend/src/App.tsx frontend/src/components/layout/Dashboard.tsx
```

```bash
rg -n "prisma|Pool|PrismaPg" backend/src/prisma/prisma.service.ts backend/prisma/schema.prisma
```
