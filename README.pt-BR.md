# screen-kei

[Read in English](README.md)

Compartilhe sua tela com outra pessoa por uma sessão identificada por código. O **screen-kei** é um app desktop de compartilhamento de tela feito para tornar a conexão simples: quem compartilha inicia a sessão; quem assiste informa o ID recebido.

> Projeto de demonstração de uma experiência de compartilhamento em tempo real com interface desktop em Rust e transporte de mídia via WebRTC.

## Visão do produto

![Tela inicial do screen-kei: opções para compartilhar a tela ou entrar em uma sessão](docs/images/screen-kei-home.png)

Na tela inicial, as duas ações ficam lado a lado: iniciar o compartilhamento e entrar com um ID. A interface também oferece uma prévia local da captura e uma opção para exibir logs de diagnóstico.

## Como usar

1. Abra o screen-kei e selecione **Share My Screen**.
2. Escolha a janela, aba ou tela no seletor de captura do sistema. A permissão de captura é solicitada pelo navegador/WebView.
3. Compartilhe o ID da sessão gerado com quem vai assistir.
4. A outra pessoa abre o app, cola o ID em **Join a session** e seleciona **Join Screen**.
5. Para encerrar, quem está compartilhando fecha a sessão no app.

A captura de tela depende de um contexto seguro e das permissões do sistema. O áudio depende da fonte escolhida e do suporte do navegador/WebView.

## Como funciona

- O app desktop é construído com **Tauri** e **Leptos** (Rust compilado para WebAssembly).
- Ao iniciar uma sessão, o app pede a captura de tela/áudio, cria um ID e estabelece uma conexão **WebRTC**.
- Um servidor **WebSocket** em Rust (Axum) coordena a sinalização: troca oferta, resposta e candidatos ICE entre quem compartilha e quem assiste. O servidor mantém as sessões ativas em memória.
- Depois da negociação, o fluxo de mídia é enviado entre os pares pelo WebRTC; o servidor de sinalização não retransmite o vídeo. O WebRTC protege a mídia em trânsito.
- O app usa um servidor STUN público para ajudar os pares a encontrar uma rota de conexão. A disponibilidade pode depender da rede e das configurações de firewall.

```text
App de quem compartilha ──┐                 ┌── App de quem assiste
                          ├─ WebSocket ─────┤   sinalização (SDP/ICE)
                          └════ WebRTC ═════┘   mídia da tela/áudio
                              peer a peer
```

## Rodar localmente

É necessário ter Rust, `trunk` e Tauri CLI instalados. Configure o endereço do servidor de sinalização em `frontend/.env`:

```env
SIGNALING_WS_URL=ws://127.0.0.1:9001
```

Em um terminal, inicie o servidor:

```sh
cd backend
cargo run
```

Em outro terminal, inicie o app desktop:

```sh
cd frontend
trunk serve
cargo tauri dev
```

## CI/CD e deploy no Google Cloud

O deploy do servidor de sinalização é automatizado pelo **GitHub Actions**. Quando há mudanças em `backend/` na branch `main`, o workflow constrói a imagem Docker, envia a imagem ao **Artifact Registry** e aplica a infraestrutura com **Terraform** para atualizar o serviço no **Cloud Run**.

O plano inicial era automatizar também a compilação e publicação do app desktop pelo pipeline. Como o build do frontend para Windows exige uma etapa de compilação cruzada e mais tempo e recursos de execução, os limites disponíveis no plano gratuito do GitHub Actions tornaram esse caminho pouco viável para este projeto. Por isso, o frontend segue outra via: o script [`deploy-frontend.sh`](deploy-frontend.sh) compila o app Windows na máquina local e envia o pacote para um bucket do Google Cloud Storage. Assim, o backend tem deploy contínuo no Cloud Run, enquanto o build e a publicação do frontend são acionados localmente.


## Tecnologias

**Rust · Tauri · Leptos · WebAssembly · WebRTC · WebSocket · Axum · GCP (Google Cloud Platform)**

## Estrutura do projeto

- [`frontend/`](frontend/): interface, integração Tauri e cliente WebRTC.
- [`backend/`](backend/): servidor de sinalização WebSocket e configuração de infraestrutura.
- [`docs/images/`](docs/images/): imagens usadas nesta apresentação.
