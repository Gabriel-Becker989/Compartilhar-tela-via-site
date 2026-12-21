# Compartilhar tela (Screen Share Collab)

App para compartilhar a tela inteira ou uma janela, com o áudio daquele programa, para um grupo pequeno de amigos. Quem transmite usa o app Electron; quem assiste pode usar o app ou o navegador. A transmissão passa pelo LiveKit Cloud.

## Como funciona

- **App Electron** (`main.js`, `preload.js`): escolhe a tela ou janela e captura o áudio do processo com um addon nativo em C++ (WASAPI no Windows).
- **Interface** (`public/`): tela de entrada, sala, controles de qualidade e o AudioWorklet que envia o áudio.
- **Token da sala** (`api/get-token.js`): função serverless na Vercel que confere a senha da sala e gera o token do LiveKit.

## Estrutura

```
api/                  Função serverless da Vercel (token do LiveKit)
public/               Interface (HTML, CSS, JS e AudioWorklet)
src/native/           Addon nativo de captura de áudio (C++)
scripts/              Build isolado do addon e scripts de verificação
infra/livekit-local/  Docker Compose e config para rodar um LiveKit próprio (opcional)
docs/                 Handoff e relatório de continuidade do projeto
main.js, preload.js   Processo principal do Electron
binding.gyp           Configuração de build do addon
vercel.json           Configuração da Vercel
```

## Variáveis de ambiente

Copie `.env.example` para `.env` e preencha. Na Vercel, cadastre as mesmas variáveis em Settings > Environment Variables.

| Variável | Para quê |
| --- | --- |
| `LIVEKIT_API_KEY` | Chave da API do LiveKit Cloud |
| `LIVEKIT_API_SECRET` | Segredo da API do LiveKit Cloud |
| `LIVEKIT_URL` | Endereço do servidor LiveKit (`wss://...`) |

O `.env` está no `.gitignore`. Nunca faça commit de valores reais.

## Rodando

```
npm install
npm run dev      # Electron com DevTools
npm start        # Electron normal
```

O addon nativo é compilado fora do repositório com `npm run build:native:electron:isolated`. Veja `docs/HANDOFF.md` antes de trocar o binário em `build/Release`.

## Gerando o instalador

```
npm run build:win     # Windows (NSIS), saída em dist-release/
npm run build:linux   # Linux (AppImage)
```

## LiveKit próprio (opcional)

Em `infra/livekit-local/`, copie `.env.example` para `.env`, preencha e rode `docker compose up`.
