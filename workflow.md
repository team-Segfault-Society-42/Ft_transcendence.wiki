```mermaid
flowchart TD

subgraph group_deployment["Deployment"]
  node_compose["Compose stack<br/>docker orchestration<br/>[compose.yaml]"]
  node_make["Make tasks<br/>lifecycle scripts"]
  node_proxy["NGINX proxy<br/>edge proxy<br/>[nginx.conf]"]
  node_deploy_ci["Deploy workflow<br/>ci/cd<br/>[deploy.yml]"]
end

subgraph group_frontend["Frontend"]
  node_frontend_app["SPA shell<br/>React + Vite<br/>[App.tsx]"]
  node_frontend_pages["Feature pages<br/>Game, Profile, History, etc."]
  node_frontend_layout["Layout components<br/>Dashboard, Sidebar, Topbar"]
  node_frontend_auth_comp["Auth components<br/>AuthForm, AuthModal"]
  node_frontend_home_comp["Home components<br/>PlayCard, AboutCard, etc."]
  node_frontend_game_comp["Game components<br/>Board, Square"]
  node_frontend_ui["UI library<br/>Avatar, Button, Card, etc."]
  node_frontend_store(("Client store<br/>state management"))
  node_game_store["Game store<br/>game state"]
  node_live_games_store["Live games store<br/>real-time matches"]
  node_frontend_services["API services<br/>api, gameApi, userService"]
  node_frontend_lib["Lib utilities<br/>match, utils, errorMsg"]
  node_frontend_i18n["i18n resources<br/>localization"]
end

subgraph group_backend["Backend"]
  node_backend_main["Nest bootstrap<br/>application entry<br/>[main.ts]"]
  node_backend_app["App module<br/>module composition<br/>[app.module.ts]"]
  node_auth_module["Auth module<br/>identity & JWT"]
  node_oauth_controller["OAuth controller<br/>42 auth endpoints"]
  node_oauth_service["OAuth service<br/>42 authentication"]
  node_twofa_service["2FA service<br/>two-factor auth"]
  node_users_module["Users module<br/>profile data"]
  node_game_module["Game module<br/>multiplayer domain"]
  node_game_gateway["Game Gateway<br/>WebSocket realtime"]
  node_game_controller["Game controller<br/>REST endpoints"]
  node_game_service["Game service<br/>game logic"]
  node_game_logic["Game logic<br/>game rules engine"]
  node_matches_service["Matches service<br/>match history"]
  node_achievements_service["Achievements service<br/>player achievements"]
  node_prisma_module["Prisma module<br/>data access"]
end

subgraph group_data["Data"]
  node_db_schema["Prisma schema<br/>schema + migrations<br/>[schema.prisma]"]
  node_postgres[("PostgreSQL<br/>persistent store")]
end

node_make -->|"wraps"| node_compose
node_compose -->|"starts"| node_proxy
node_compose -->|"starts"| node_backend_main
node_compose -->|"starts"| node_frontend_app
node_compose -->|"provisions"| node_postgres

node_proxy -->|"serves"| node_frontend_app
node_proxy -->|"routes API"| node_backend_app

node_frontend_app -->|"navigates"| node_frontend_pages
node_frontend_app -->|"uses layout"| node_frontend_layout
node_frontend_app -->|"composes"| node_frontend_home_comp
node_frontend_app -->|"composes"| node_frontend_auth_comp
node_frontend_app -->|"renders game"| node_frontend_game_comp
node_frontend_layout -->|"uses"| node_frontend_ui
node_frontend_pages -->|"uses"| node_frontend_ui
node_frontend_home_comp -->|"uses"| node_frontend_ui
node_frontend_auth_comp -->|"uses"| node_frontend_ui
node_frontend_game_comp -->|"uses"| node_frontend_ui
node_frontend_app -->|"manages"| node_frontend_store
node_frontend_store -->|"includes"| node_game_store
node_frontend_store -->|"includes"| node_live_games_store
node_frontend_app -->|"calls"| node_frontend_services
node_frontend_services -->|"uses"| node_frontend_lib
node_frontend_app -->|"localizes"| node_frontend_i18n

node_backend_main -->|"boots"| node_backend_app
node_backend_app -->|"includes"| node_auth_module
node_backend_app -->|"includes"| node_users_module
node_backend_app -->|"includes"| node_game_module
node_backend_app -->|"includes"| node_prisma_module

node_auth_module -->|"exposes"| node_oauth_controller
node_auth_module -->|"uses"| node_oauth_service
node_auth_module -->|"uses"| node_twofa_service

node_game_module -->|"exposes"| node_game_controller
node_game_module -->|"exposes WS"| node_game_gateway
node_game_module -->|"uses"| node_game_service
node_game_module -->|"uses"| node_matches_service
node_game_module -->|"uses"| node_achievements_service
node_game_service -->|"uses"| node_game_logic

node_oauth_service -.->|"authenticates"| node_frontend_app
node_twofa_service -.->|"validates 2FA"| node_frontend_auth_comp
node_users_module -.->|"serves profiles"| node_frontend_services
node_game_gateway -.->|"pushes updates"| node_game_store
node_game_gateway -.->|"pushes live games"| node_live_games_store
node_matches_service -.->|"provides history"| node_frontend_services
node_achievements_service -.->|"tracks progress"| node_frontend_services

node_game_service -->|"persists"| node_prisma_module
node_matches_service -->|"persists"| node_prisma_module
node_achievements_service -->|"persists"| node_prisma_module
node_users_module -->|"persists"| node_prisma_module
node_prisma_module -->|"uses"| node_db_schema
node_db_schema -->|"applies to"| node_postgres

node_deploy_ci -.->|"deploys"| node_compose

click node_compose "https://github.com/team-segfault-society-42/ft_transcendence/blob/dev/compose.yaml"
click node_make "https://github.com/team-segfault-society-42/ft_transcendence/tree/dev/Makefile"
click node_proxy "https://github.com/team-segfault-society-42/ft_transcendence/blob/dev/proxy/nginx.conf"
click node_frontend_app "https://github.com/team-segfault-society-42/ft_transcendence/blob/dev/frontend/src/App.tsx"
click node_frontend_pages "https://github.com/team-segfault-society-42/ft_transcendence/tree/dev/frontend/src/pages"
click node_frontend_layout "https://github.com/team-segfault-society-42/ft_transcendence/tree/dev/frontend/src/components/layout"
click node_frontend_auth_comp "https://github.com/team-segfault-society-42/ft_transcendence/tree/dev/frontend/src/components/auth"
click node_frontend_home_comp "https://github.com/team-segfault-society-42/ft_transcendence/tree/dev/frontend/src/components/home"
click node_frontend_game_comp "https://github.com/team-segfault-society-42/ft_transcendence/tree/dev/frontend/src/components"
click node_frontend_ui "https://github.com/team-segfault-society-42/ft_transcendence/tree/dev/frontend/src/components/ui"
click node_frontend_store "https://github.com/team-segfault-society-42/ft_transcendence/tree/dev/frontend/src/Store"
click node_game_store "https://github.com/team-segfault-society-42/ft_transcendence/blob/dev/frontend/src/Store/gameStore.ts"
click node_live_games_store "https://github.com/team-segfault-society-42/ft_transcendence/blob/dev/frontend/src/Store/liveGamesStore.ts"
click node_frontend_services "https://github.com/team-segfault-society-42/ft_transcendence/tree/dev/frontend/src/services"
click node_frontend_lib "https://github.com/team-segfault-society-42/ft_transcendence/tree/dev/frontend/src/lib"
click node_frontend_i18n "https://github.com/team-segfault-society-42/ft_transcendence/tree/dev/frontend/src/i18n"
click node_backend_main "https://github.com/team-segfault-society-42/ft_transcendence/blob/dev/backend/src/main.ts"
click node_backend_app "https://github.com/team-segfault-society-42/ft_transcendence/blob/dev/backend/src/app.module.ts"
click node_auth_module "https://github.com/team-segfault-society-42/ft_transcendence/tree/dev/backend/src/auth"
click node_oauth_controller "https://github.com/team-segfault-society-42/ft_transcendence/blob/dev/backend/src/auth/oauth.controller.ts"
click node_oauth_service "https://github.com/team-segfault-society-42/ft_transcendence/blob/dev/backend/src/auth/oauth.service.ts"
click node_twofa_service "https://github.com/team-segfault-society-42/ft_transcendence/blob/dev/backend/src/auth/twofa.service.ts"
click node_users_module "https://github.com/team-segfault-society-42/ft_transcendence/tree/dev/backend/src/users"
click node_game_module "https://github.com/team-segfault-society-42/ft_transcendence/tree/dev/backend/src/modules/game"
click node_game_gateway "https://github.com/team-segfault-society-42/ft_transcendence/blob/dev/backend/src/modules/game/game.gateway.ts"
click node_game_controller "https://github.com/team-segfault-society-42/ft_transcendence/blob/dev/backend/src/modules/game/game.controller.ts"
click node_game_service "https://github.com/team-segfault-society-42/ft_transcendence/blob/dev/backend/src/modules/game/game.service.ts"
click node_game_logic "https://github.com/team-segfault-society-42/ft_transcendence/blob/dev/backend/src/modules/game/game.logic.ts"
click node_matches_service "https://github.com/team-segfault-society-42/ft_transcendence/blob/dev/backend/src/modules/game/matches.service.ts"
click node_achievements_service "https://github.com/team-segfault-society-42/ft_transcendence/blob/dev/backend/src/modules/game/achievement/achievements.service.ts"
click node_prisma_module "https://github.com/team-segfault-society-42/ft_transcendence/tree/dev/backend/src/prisma"
click node_db_schema "https://github.com/team-segfault-society-42/ft_transcendence/blob/dev/backend/prisma/schema.prisma"
click node_postgres "https://github.com/team-segfault-society-42/ft_transcendence/tree/dev/database"
click node_deploy_ci "https://github.com/team-segfault-society-42/ft_transcendence/blob/dev/.github/workflows/deploy.yml"

classDef toneNeutral fill:#f8fafc,stroke:#334155,stroke-width:1.5px,color:#0f172a
classDef toneBlue fill:#dbeafe,stroke:#2563eb,stroke-width:1.5px,color:#172554
classDef toneAmber fill:#fef3c7,stroke:#d97706,stroke-width:1.5px,color:#78350f
classDef toneMint fill:#dcfce7,stroke:#16a34a,stroke-width:1.5px,color:#14532d
classDef toneRose fill:#ffe4e6,stroke:#e11d48,stroke-width:1.5px,color:#881337
classDef toneIndigo fill:#e0e7ff,stroke:#4f46e5,stroke-width:1.5px,color:#312e81
classDef toneTeal fill:#ccfbf1,stroke:#0f766e,stroke-width:1.5px,color:#134e4a
classDef tonePurple fill:#f3e8ff,stroke:#9333ea,stroke-width:1.5px,color:#581c87

class node_compose,node_make,node_proxy,node_deploy_ci toneBlue
class node_frontend_app,node_frontend_pages,node_frontend_layout,node_frontend_auth_comp,node_frontend_home_comp,node_frontend_game_comp,node_frontend_ui,node_frontend_store,node_game_store,node_live_games_store,node_frontend_services,node_frontend_lib,node_frontend_i18n toneAmber
class node_backend_main,node_backend_app,node_auth_module,node_oauth_controller,node_oauth_service,node_twofa_service,node_users_module,node_game_module,node_game_gateway,node_game_controller,node_game_service,node_game_logic,node_matches_service,node_achievements_service,node_prisma_module toneMint
class node_db_schema,node_postgres toneRose
```
