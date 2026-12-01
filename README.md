# Fernando Thomaz · Fotografia

Portfólio de fotografia esportiva (basquete e futebol) e retratos.

**Site no ar:** [thomazfotografia.netlify.app](https://thomazfotografia.netlify.app/)

## Sobre o projeto

Site estático de uma página só: HTML, CSS e JavaScript puro, sem frameworks nem etapa de build. Tudo fica em `index.html` e as fotos na pasta `fotos/`.

- **Topo:** quatro molduras verticais que trocam de foto sozinhas, com fade suave (pausa ao passar o mouse e botão "Pausar fotos")
- **Trabalhos:** carrossel arrastável por categoria (Esporte, Retratos, Outros), com setas, barra de progresso e contador
- **Visualizador:** abre a foto em tela cheia, com navegação por setas, teclado e deslizar no celular
- **Sobre** e **Contato:** e-mail, Instagram e WhatsApp
- **Visual:** fundo claro, azul-marinho e fonte Schibsted Grotesk
- **Acessibilidade:** navegação por teclado e respeito à preferência de "reduzir movimento" do sistema

## Como adicionar ou trocar fotos

1. Coloque o arquivo `.jpg` na pasta `fotos/`.
2. No `index.html`, procure o bloco **"COMO ADICIONAR OU TROCAR FOTOS"** e adicione uma linha na lista certa:

   ```js
   {"src": "fotos/NOME-DO-ARQUIVO.jpg", "alt": "o que aparece na foto"},
   ```

   - `DESTAQUES`: fotos que se revezam nas molduras do topo (prefira verticais)
   - `FOTOS`: carrosséis da seção Trabalhos (`esporte`, `retratos`, `outros`)
   - `HERO`: sua foto na seção Sobre

3. A ordem das linhas é a ordem no site. Para tirar uma foto, apague a linha.

## Deploy

Cada push na branch `main` é publicado automaticamente pelo Netlify.

Para ver o site no computador antes de publicar:

```bash
python3 -m http.server 8000
```

Depois abra `http://localhost:8000` no navegador.
