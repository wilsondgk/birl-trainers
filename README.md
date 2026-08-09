# birl-trainers

Landing page de prévia do **Birl**, enviada individualmente a alguns personal
trainers. Servida por GitHub Pages, sem build e sem dependências.

`index.html` traz o CSS e o ícone embutidos, e carrega o resto de `assets/`.
Os cinco vídeos do app usam `preload="none"` com pôster: nada de vídeo é
baixado até alguém apertar o play, então a página abre com ~470 KB mesmo
tendo ~60 MB de material ao lado.

`noindex` no HTML e `robots.txt` bloqueando tudo: a página é aberta a partir
de um link enviado a uma pessoa, não encontrada numa busca.

As animações de exercício em `assets/demo-*.mp4` e a miniatura do YouTube são
material de terceiros ([Gym Animations](https://gym-animations.com/),
[MoveKit](https://movekit.com/)), usados como referência de estilo enquanto a
biblioteca não é licenciada. Não são material do Birl.
