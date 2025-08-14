# 🌆 Lazy Load - Arranha-céus pelo Mundo

Este projeto é um exemplo simples de **Lazy Loading** (carregamento lento) de imagens utilizando **HTML**, **CSS** e **JavaScript** puro.  
A técnica garante que as imagens só sejam carregadas quando estiverem próximas de entrar na área visível da página, economizando largura de banda e melhorando o desempenho.

## 🚀 Demonstração
![Pré-visualização do projeto]:
<img width="1099" height="622" alt="image" src="https://github.com/user-attachments/assets/2bfd890b-8a5c-4a5e-ad86-fd3681634d73" />

## 🛠️ Tecnologias utilizadas
- **HTML5**: Estrutura da página.
- **CSS3**: Estilização e layout responsivo.
- **JavaScript (ES6)**: Implementação do lazy loading com `IntersectionObserver`.
- **Unsplash**: Fonte das imagens.

## 📂 Estrutura de Pastas

📦 projeto-lazy-load
┣ 📂 css
┃ ┗ 📜 styles.css
┣ 📂 js
┃ ┗ 📜 scripts.js
┣ 📜 index.html
┗ 📜 README.md

## ⚙️ Como funciona
1. As imagens são carregadas inicialmente com resolução muito baixa (`w=10` no link).
2. Quando uma imagem entra no campo de visão do usuário (detectado pelo `IntersectionObserver`), o script substitui o parâmetro da URL para `w=1000`.
3. Isso força o carregamento da versão em alta resolução **apenas quando necessário**.

## ▶️ Como executar localmente
1. **Clone** o repositório: https://github.com/MarceloDavid76/Projeto-Lazy-Load
   
