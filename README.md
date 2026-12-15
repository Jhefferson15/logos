# LOGOS

> O Jogo da Filosofia

![Node.js](https://img.shields.io/badge/Node.js-000000?style=flat-square&logo=node.js&logoColor=339933)
![Express](https://img.shields.io/badge/Express-000000?style=flat-square&logo=express&logoColor=white)
![Flutter](https://img.shields.io/badge/Flutter-000000?style=flat-square&logo=flutter&logoColor=02569B)
![Firebase](https://img.shields.io/badge/Firebase-000000?style=flat-square&logo=firebase&logoColor=FFCA28)

Jogo de filosofia com cartas, filósofos, progressão e batalhas, organizado em frontend web, backend de API e aplicativo mobile.

## Recursos

Com base no código e na documentação do repositório:

- Catálogo de filósofos e cartas, servidos por endpoints públicos de conteúdo.
- Sincronização do estado do jogo e sistema de baús com desbloqueio e recompensas.
- Multiplayer PvP com fila de matchmaking e envio de movimentos de batalha.
- Guildas/escolas, com criação e entrada em grupos existentes.
- Telas de biblioteca, loja, simpósio, reels, perfil e nível/XP no frontend.
- Autenticação com Firebase, incluindo login com Google no aplicativo mobile.
- Frontend web com manifesto e service worker, em formato de aplicativo web instalável.
- Documentação gerada com JSDoc a partir do código do frontend.

Parte das funcionalidades sociais ainda está em estágio inicial; a lista de amigos, por exemplo, consta como mock no backend.

## Tecnologias

- **Frontend:** HTML, CSS e JavaScript, com manifesto web e service worker.
- **Backend:** Node.js e Express, com Firebase Admin, Helmet, CORS, Morgan e dotenv.
- **Mobile:** Flutter e Dart, com Firebase Core, Firebase Auth, Google Sign-In e Provider.
- **Documentação:** JSDoc, com scripts de geração e acompanhamento de alterações.

## Como executar

### Backend

Requer uma chave de serviço do Firebase, baixada do Firebase Console.

```bash
cd Backend
npm install
```

Crie um arquivo `.env` dentro de `Backend`:

```env
PORT=3000
GOOGLE_APPLICATION_CREDENTIALS=./caminho/para/serviceAccountKey.json
```

Depois, inicie o servidor em modo de desenvolvimento:

```bash
npm run dev
```

As rotas da API, exceto as de conteúdo público, exigem o cabeçalho `Authorization: Bearer <FIREBASE_ID_TOKEN>`. Os endpoints de jogo, PvP, social e conteúdo estão detalhados em [`Backend/README.md`](Backend/README.md).

### Documentação

Na raiz do repositório:

```bash
npm install
npm run docs:build
```

### Frontend e mobile

O frontend é estático, em `Frontend/`, e o aplicativo Flutter fica em `mobile/`. O repositório ainda não documenta um comando oficial de execução para essas duas partes.

## Estrutura do projeto

```text
LOGOS/
├── Backend/        API Node.js/Express do jogo
├── Frontend/       interface web em HTML, CSS e JavaScript
├── mobile/         aplicativo Flutter
├── data/           dados do projeto
├── docs/           documentação gerada
├── modelo_game/    modelo do jogo
├── scripts/        scripts auxiliares
├── package.json    scripts de documentação
└── Readme.md
```

## Status

Em desenvolvimento. O repositório reúne frontend, backend, mobile e documentação, com funcionalidades em diferentes estágios de maturidade e sem licença definida até o momento.
