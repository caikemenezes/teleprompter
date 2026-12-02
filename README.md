# Teleprompter

Teleprompter para celular (iPhone e Android) que funciona direto no navegador e pode ser instalado na tela inicial. O roteiro rola no alto da tela, perto da lente, enquanto a câmera frontal grava o vídeo.

**Demo:** https://caikemenezes.github.io/teleprompter/

Criei para gravar os vídeos dos meus perfis lendo o roteiro sem desviar o olhar da câmera.

## O que ele faz

- Rola o roteiro com velocidade e tamanho de letra ajustáveis; toque para pausar e arraste para voltar ou avançar.
- Grava o vídeo pela câmera do celular enquanto o texto rola.
- Guarda os vídeos numa galeria dentro do app e salva na galeria do celular.
- Modo flutuante (Picture-in-Picture): o texto vira um vídeo que fica por cima de outros apps.
- Mantém a tela acesa durante a gravação.
- Funciona como app instalado (PWA) e guarda os roteiros só no próprio aparelho.

## Tecnologias

| Parte | Tecnologia |
|---|---|
| Interface | HTML, CSS e JavaScript puro, sem framework |
| Câmera e gravação | `getUserMedia` + `MediaRecorder` |
| Galeria de vídeos | IndexedDB, com o vídeo gravado em pedaços de 4 MB |
| Salvar no celular | Web Share API (`navigator.share`) |
| Modo flutuante | WebCodecs (`VideoEncoder`) + [mp4-muxer](https://github.com/Vanilagy/mp4-muxer) + Picture-in-Picture |
| Tela acesa | Screen Wake Lock API |
| Roteiros | `localStorage` |
| App instalável | Web App Manifest + Service Worker (cache para abrir offline) |
| Hospedagem | GitHub Pages |

## Problemas que resolvi no iPhone

- **Vídeo não salvava depois de fechar o app:** o Safari perde o acesso a um `Blob` lido do IndexedDB. Passei a guardar os bytes (`ArrayBuffer`) em pedaços de 4 MB, gravados em segundo plano com a porcentagem na tela.
- **Arquivo grande demais:** 38 segundos em 4K davam 211 MB, e o iPhone não conseguia compartilhar nem guardar. Baixei a taxa de bits (720p 4 Mbps, 1080p 8 Mbps) e o tamanho aparece no cronômetro.
- **Botão "salvar" abria uma aba quebrada:** no app instalado, o download por link não funciona no iOS. Troquei pela Web Share API, com o arquivo preparado antes do toque.

## Como rodar localmente

A câmera só funciona em `https` ou em `localhost`:

```bash
npx serve .
# abra http://localhost:3000
```

## Como usar no celular

1. Abra o link no Safari (iPhone) ou no Chrome (Android).
2. Toque em "Adicionar à Tela de Início".
3. Cole o roteiro, ajuste a velocidade e grave.
