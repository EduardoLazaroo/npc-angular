# NPC Angular

Interface em Angular 20 para criar NPCs (personagens não jogáveis), consultar suas fichas e conversar com eles, consumindo a API do [NPCVerse / cogna-persona](https://github.com/EduardoLazaroo/cogna-persona).

![Angular](https://img.shields.io/badge/Angular-20-DD0031?logo=angular&logoColor=white)
![Firebase](https://img.shields.io/badge/Firebase-Auth-FFCA28?logo=firebase&logoColor=black)
![SSR](https://img.shields.io/badge/SSR-Angular%20%2B%20Express-000000?logo=express&logoColor=white)
![Licença](https://img.shields.io/badge/licen%C3%A7a-MIT-green)

> Contexto: front-end desenvolvido em agosto de 2025 para o projeto NPCVerse, que estuda NPCs com memória vetorial e modulação emocional. O back-end em Python (Flask + MySQL + Qdrant + LLM) fica no repositório [cogna-persona](https://github.com/EduardoLazaroo/cogna-persona).

## Sobre

A tela principal é dividida em três painéis. À esquerda, uma busca por termo (ex.: "guerreiro") pede à API um NPC gerado e preenche automaticamente a ficha, que pode ser ajustada e cadastrada. No centro, a lista de NPCs cadastrados mostra avatar e ficha completa (mundo de origem, arquétipo, alinhamento, traços, voz, humor, emoção, habilidades, bordão e história). À direita fica o histórico da narrativa e o campo para enviar mensagens ao NPC selecionado; a resposta, o humor e a emoção vêm da API.

O projeto usa componentes standalone, detecção de mudanças *zoneless*, renderização no servidor (SSR com Express e hidratação no cliente) e animações do Angular na entrada das mensagens. A autenticação usa o Firebase Authentication com e-mail/senha ou conta Google.

Existe um `authGuard` em `src/auth/auth.guard.ts`, mas ele não está aplicado à rota `/home` nesta versão; o botão "Entrar sem senha" leva direto à tela principal.

## Funcionalidades

- Login e cadastro com e-mail e senha ou Google (Firebase Authentication)
- Barra superior com nome e foto do usuário autenticado e logout
- Busca de NPC por termo com preenchimento automático do formulário
- Cadastro de NPC com 12 campos (identidade, personalidade, estado emocional e história)
- Seleção de NPC com avatar e ficha completa
- Histórico da narrativa e envio de mensagens ao NPC, com indicação de envio e restauração da mensagem em caso de erro

## Demonstração

| Login | Cadastro |
|---|---|
| ![Tela de login](docs/screenshots/01-login.png) | ![Tela de cadastro](docs/screenshots/02-cadastro.png) |

Tela principal:

![Painéis de cadastro, NPCs e narrativa](docs/screenshots/03-home.png)

NPC selecionado, com a ficha preenchida pela busca e o histórico da conversa:

![Conversa com NPC](docs/screenshots/04-npc-conversa.png)

As capturas foram feitas com uma API fictícia local que imita as respostas do back-end; os NPCs mostrados são apenas exemplos.

## Tecnologias

| Camada | Tecnologia |
|---|---|
| Framework | Angular 20 (standalone, zoneless, SSR), RxJS 7 |
| Autenticação | Firebase Authentication via `@angular/fire` |
| Servidor SSR | Express 5 (`@angular/ssr`) |
| Estilo | SCSS |
| Back-end consumido | API Flask do [cogna-persona](https://github.com/EduardoLazaroo/cogna-persona) em `http://127.0.0.1:5000` |

## Estrutura do projeto

```
src/
├── app/
│   ├── home/           # tela principal (busca, cadastro, NPCs, narrativa)
│   ├── login/          # login (o register reaproveita o mesmo SCSS)
│   ├── register/
│   └── app.routes.ts
├── auth/               # AuthService (Firebase) e authGuard
├── services/
│   └── api.service.ts  # chamadas à API de NPCs
├── env/
│   └── firebase.config.example.ts
└── server.ts           # servidor Express para SSR
```

## Como executar

### Pré-requisitos

- Node.js 20 ou 22 e npm
- Um projeto no [Firebase](https://console.firebase.google.com/) com Authentication (e-mail/senha e Google) ativado
- A API do [cogna-persona](https://github.com/EduardoLazaroo/cogna-persona) rodando em `http://127.0.0.1:5000` (veja o README dele para MySQL, Qdrant e chave da LLM)

### Instalação

```bash
git clone https://github.com/EduardoLazaroo/npc-angular.git
cd npc-angular
npm ci
```

### Configuração do Firebase

As credenciais não ficam no repositório. Copie o modelo e preencha com os dados do seu app web no Firebase:

```bash
cp src/env/firebase.config.example.ts src/env/firebase.config.ts
```

O arquivo `firebase.config.ts` está no `.gitignore`. O endereço da API fica em `src/services/api.service.ts`.

### Rodando

```bash
npm start                            # http://localhost:4200
npm run build                        # build com SSR em dist/npc-angular
npm run serve:ssr:npc-angular        # serve o build SSR em http://localhost:4000
```

Endpoints usados: `GET /npcs`, `GET /npc/:name`, `POST /register_npc`, `POST /search_npc`, `POST /interact_npc`, `GET /story_log?npc_name=`.

## Autor

**Eduardo Lázaro** — [GitHub](https://github.com/EduardoLazaroo) · [LinkedIn](https://www.linkedin.com/in/eduardo-lazaro666/)

## Licença

Distribuído sob a licença MIT. Veja [LICENSE](LICENSE).
