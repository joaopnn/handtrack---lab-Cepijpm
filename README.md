# Handtrack Lab — VR Box + PC Webcam

Projeto em um único `index.html`, com dois modos:

- **VR Box (celular):** câmera do celular, renderização 3D estereoscópica e gestos para manipular o modelo.
- **PC Webcam:** webcam do computador, cursor controlado pela ponta do indicador e pinça para clicar nos botões do próprio site.

## Publicar no GitHub Pages

1. Crie um repositório público no GitHub.
2. Envie `index.html` para a raiz do repositório.
3. Abra **Settings → Pages**.
4. Em **Build and deployment**, selecione **Deploy from a branch**.
5. Selecione a branch `main` e a pasta `/ (root)`, depois salve.
6. Aguarde a publicação e abra o endereço HTTPS exibido pelo GitHub Pages.

## Permissão da câmera

A câmera continua exigindo autorização do navegador. HTTPS permite que o navegador ofereça a API de câmera, mas não elimina o pedido de permissão.

## Controles

### VR Box
- Pinça: gira o modelo.
- Afastar as duas mãos: abre o blueprint.
- Juntar as duas mãos: fecha o blueprint.

### PC Webcam
- Indicador: move o cursor dentro da página.
- Pinça: clica nos botões da interface.
- Botões na tela: blueprint, centralizar e voltar.

> O modo PC controla a interface deste site. Para controlar o mouse e outros programas do sistema operacional, será necessária uma aplicação local complementar.

## Dependências externas

O projeto carrega Three.js e MediaPipe Hands por CDN; portanto, precisa de conexão com a internet para baixar essas bibliotecas.
