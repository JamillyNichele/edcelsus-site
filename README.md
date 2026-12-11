# Edcelsu's

Site do restaurante **Edcelsu's**, um buffet familiar no Capão Raso, em Curitiba (PR), aberto desde 27 de maio de 1996.

Feito com carinho para a minha família.

## Sobre o restaurante

- Fundado por Celso José Nichele
- Hoje comandado por Edson Ernesto Nichele e Roseli de Fátima Franco Nichele
- Buffet de segunda a sexta, das 11h às 14h
- Av. Winston Churchill, 469, Capão Raso, Curitiba - PR
- WhatsApp: (41) 99968-5501

## O que tem no site

- Página única, sem frameworks: só HTML, CSS e JavaScript
- Aviso de "Aberto agora" calculado pelo horário de Curitiba
- Fotos do buffet, lista do que tem todo dia e contato
- Balão flutuante que abre a conversa no WhatsApp
- Animações de entrada e de rolagem, que ficam mais calmas para quem pede menos movimento no aparelho

## Como está organizado

```
index.html      a página inteira (estilo e script dentro dele)
img/            fotos do buffet (quentes.jpg e saladas.jpg)
robots.txt      deixa o Google ler o site
```

## Como publicar no Cloudflare Pages

1. Em **Workers & Pages**, escolha **Create application** e a opção de enviar arquivos.
2. Arraste a pasta do projeto (ou um zip com `index.html` na raiz).
3. Clique em **Deploy site**. O endereço fica como `nome-do-projeto.pages.dev`.

Para atualizar, use **Create a new deployment** no projeto e envie os arquivos de novo.

## Como mudar as coisas mais comuns

- **Fotos:** troque os arquivos em `img/` mantendo o mesmo nome.
- **Horário de funcionamento:** procure `status(n)` no `index.html` para a regra do "Aberto agora" e `11h` e `14h` nos textos.
- **WhatsApp:** o número aparece nos links que começam com `https://wa.me/` e no texto `(41) 99968-5501`.
- **Cardápio fixo do dia:** procure por `Todo dia na mesa` no `index.html`.
