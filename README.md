# Dicas das Prósperas — página ponte do Grupo VIP

Página estática (HTML, CSS e JavaScript puros) que leva quem clica no anúncio até o Grupo VIP no WhatsApp e registra o evento `Lead` no Pixel da Meta.

## Como trocar o link do grupo, o ID do pixel e a faixa de campanha

Abra `index.html` e procure o bloco **CONFIGURAÇÃO** no topo do `<script>` (dentro do `<head>`):

```js
const LINK_GRUPO = "COLE_AQUI_O_LINK_DO_GRUPO";   // ex.: "https://chat.whatsapp.com/XXXXXXXX"
const PIXEL_ID = "COLE_AQUI_O_ID_DO_PIXEL";       // só números, ex.: "123456789012345"
const MOSTRAR_FAIXA = true;                       // true = mostra a faixa; false = esconde
```

- **Link do grupo**: cole o link de convite completo, com `https://`.
- **ID do pixel**: só os números (Gerenciador de Eventos > seu Pixel). Enquanto estiver o texto de exemplo, o Pixel não carrega e não aparece erro no console.
- **Faixa de campanha**: o texto fica na `<div class="faixa" id="faixa-campanha">` (hoje: Natal). Troque o texto a cada data ou mude para `false` para esconder (ex.: depois de 25/12).

Depois de editar, salve e publique de novo (`git add . && git commit -m "ajuste" && git push`). O GitHub Pages atualiza em cerca de 1 minuto.

## Imagens (pasta `assets/`)

- `avatar.webp`: Pri Próspera, a personagem 3D (a mesma foto do grupo). Para trocar, suba outra com o mesmo nome, quadrada, uns 300×300 px.
- `og.jpg`: imagem de compartilhamento, 1200×630 px.
- `favicon.svg`: ícone da aba.

## Estrutura

- `index.html`: página principal
- `privacidade.html`: Política de Privacidade
- `assets/`: imagens
