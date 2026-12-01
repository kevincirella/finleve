# FinLeve – Dashboard

Tela inicial (dashboard) do **FinLeve**, projeto Fintech de organização financeira pessoal desenvolvido na FIAP (Fase 4).

## Tecnologias
- HTML5
- CSS3
- Tailwind CSS 3

## Como abrir
Basta abrir o arquivo `index.html` no navegador. O CSS do Tailwind já está gerado em `css/style.css`, então a página funciona sem internet e sem instalar nada.

## Estrutura
```
index.html          → estrutura da tela
css/style.css       → CSS final (gerado pelo Tailwind)
src/input.css       → arquivo-fonte do Tailwind com os componentes do padrão visual
tailwind.config.js  → cores, fonte e bordas da identidade visual do FinLeve
```

## Como gerar o CSS novamente (opcional)
```
npm install
npx tailwindcss -i ./src/input.css -o ./css/style.css --minify
```

## Responsividade
- Desktop: menu lateral fixo, cards em 4 colunas e tabela de transações.
- Celular: menu inferior, cards empilhados e transações em lista.
