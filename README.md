# Missão Bibi

Jogo 3D de navegador que a Bel está fazendo para a irmã gêmea, a Bi. A aventura se passa em Bilândia, uma cidade aconchegante de outono no estilo livro de histórias, com carrinho para dirigir, missões, corrida contra o relógio e uma vila das fadas.

## Arquivos

- `index.html`: o jogo inteiro (Three.js r128, carregado de um CDN).
- `tex/`: texturas pintadas usadas pelo jogo.

## Como abrir

O jogo carrega as texturas da pasta `tex/`, então ele precisa rodar num servidor local simples (abrir o arquivo direto com dois cliques não funciona bem). Também é preciso estar conectado à internet, porque o Three.js vem de um CDN.

Com Python instalado, na pasta do repositório:

```
python -m http.server 8000
```

Depois abra http://localhost:8000 no navegador.

No VS Code, outra opção é instalar a extensão Live Server, clicar com o botão direito em `index.html` e escolher "Open with Live Server".
