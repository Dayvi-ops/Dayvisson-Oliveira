<!-- README.md do perfil GitHub -->

<div align="center">
  
# 👋 Olá, eu sou Dayvisso Oliveira!

[![Typing SVG](https://readme-typing-svg.herokuapp.com?font=Fira+Code&weight=600&size=22&pause=1000&color=58A6FF&center=true&vCenter=true&width=500&lines=Desenvolvedor+Front-End;HTML+%7C+CSS+%7C+JavaScript;Sempre+aprendendo+algo+novo!)](https://git.io/typing-svg)

</div>

---

### 🚀 Sobre mim

- 🔭 Atualmente trabalhando nos meus **4 repositórios** no GitHub
- 🌱 Estudando **HTML, CSS e JavaScript**
- 💬 Pode me perguntar sobre **desenvolvimento web**
- 📫 Como me encontrar: [GitHub @Dayvi-ops](https://github.com/Dayvi-ops)

---

### 🛠️ Tecnologias & Ferramentas

<div align="center">
  <img src="https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white" />
  <img src="https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white" />
  <img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black" />
  <img src="https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white" />
  <img src="https://img.shields.io/badge/VS_Code-007ACC?style=for-the-badge&logo=visual-studio-code&logoColor=white" />
</div>

---

### 📊 GitHub Stats

<div align="center">
  <img height="170em" src="https://github-readme-stats.vercel.app/api?username=Dayvi-ops&show_icons=true&theme=tokyonight&hide_border=true" />
  <img height="170em" src="https://github-readme-stats.vercel.app/api/top-langs/?username=Dayvi-ops&layout=compact&theme=tokyonight&hide_border=true" />
</div>

---

### 🔥 Streak Stats

<div align="center">
  <img src="https://github-readme-streak-stats.herokuapp.com/?user=Dayvi-ops&theme=tokyonight&hide_border=true" />
</div>

---

### 🐍 Contribuições

<div align="center">
  <img src="https://github.com/Dayvi-ops/Dayvi-ops/blob/output/github-snake-dark.svg" />
</div>

---

### 📌 Repositórios em Destaque

<div align="center">
  <a href="https://github.com/Dayvi-ops?tab=repositories">
    <img src="https://img.shields.io/badge/Ver%20todos%20os%20reposit%C3%B3rios-58A6FF?style=for-the-badge&logo=github&logoColor=white" />
  </a>
</div>

---

<div align="center">
  
  ![](https://komarev.com/ghpvc/?username=Dayvi-ops&color=58A6FF&style=flat-square&label=Visitantes)

</div>
Como usar:

Crie um repositório com o mesmo nome do seu usuário: Dayvi-ops
Adicione um arquivo README.md com o código acima
Faça o commit e ele aparecerá automaticamente no seu perfil
Para a animação da cobra funcionar, crie o arquivo .github/workflows/snake.yml no mesmo repositório:

name: Generate Snake
on:
  schedule:
    - cron: "0 */12 * * *"
  workflow_dispatch:

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: Platane/snk@v3
        with:
          github_user_name: Dayvi-ops
          outputs: |
            dist/github-snake-dark.svg?palette=github-dark
      - uses: crazy-max/ghaction-github-pages@v3
        with:
          target_branch: output
          build_dir: dist
        env:
          GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
