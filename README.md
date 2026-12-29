# Fernando Thomaz · Fotografia

Portfólio de fotografia esportiva (basquete e futebol) e retratos.

🔗 **Site:** [thomazfotografia.netlify.app](https://thomazfotografia.netlify.app/)

## O site

Página única, estática, feita em HTML, CSS e JavaScript puro, sem dependências nem etapa de build.

- **Topo:** nome com entrada animada e quatro molduras verticais que trocam de foto sozinhas, em ordem aleatória a cada visita (pausa ao passar o mouse e botão "Pausar fotos").
- **Trabalhos:** carrossel arrastável por categoria (Esporte, Retratos, Outros), com setas, contador e barra de progresso.
- **Visualizador:** clique em qualquer foto para ampliar; navega com setas, teclado ou deslizando no celular.
- **Sobre e Contato:** texto curto, e-mail, Instagram, WhatsApp e link para os álbuns à venda na [Banlek](https://banlek.com/fernandolthomaz).
- **Acessibilidade:** navegação por teclado e respeito à opção "reduzir movimento" do sistema.

## Como adicionar ou trocar fotos

Tudo fica em um único bloco no `index.html`, marcado como **"COMO ADICIONAR OU TROCAR FOTOS"**:

1. Coloque o arquivo `.jpg` na pasta `fotos/`.
2. Adicione uma linha na lista certa:
   ```js
   {"src": "fotos/NOME-DO-ARQUIVO.jpg", "alt": "o que aparece na foto"},
   ```
3. A ordem das linhas é a ordem no site. Para tirar uma foto, apague a linha.

| Lista | Onde aparece |
|---|---|
| `FOTOS.esporte`, `FOTOS.retratos`, `FOTOS.outros` | Carrosséis da seção Trabalhos. As verticais de `esporte` também entram no sorteio das molduras do topo (`"topo": false` na linha tira a foto do sorteio) |
| `HERO` | Foto da seção Sobre |

## Estrutura

```
index.html   página inteira (estilos e scripts incluídos)
fotos/       imagens do portfólio
```

## Publicação

Deploy automático no Netlify a cada push na branch `main`.

© 2026 Fernando Thomaz. Todas as fotos são de minha autoria.
