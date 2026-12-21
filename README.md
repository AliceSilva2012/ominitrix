# Omnitrix Web 👽⌚️

<img width="1440" height="900" alt="Interface interativa do projeto Omnitrix Web" src="https://github.com/user-attachments/assets/a1bb5110-cf3f-43b7-b2cb-6056758c661e" />

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
[![Live Demo](https://img.shields.io/badge/Live_Demo-Testar_Omnitrix-2ECC71?style=for-the-badge&logo=githubpages&logoColor=white)](https://alicesilva2012.github.io/ominitrix/)

> Uma aplicação web interativa inspirada no clássico Omnitrix do Ben 10, utilizando manipulação do DOM e animações CSS para simular a projeção holográfica dos alienígenas.

> [!NOTE]
> **🚧 Projeto em Desenvolvimento:** Esta não é a versão final do projeto. Novas funcionalidades e melhorias (como efeitos sonoros e controles pelo teclado) estão sendo implementadas continuamente.

---

## 💻 Sobre o Projeto

O **Omnitrix Web** é um projeto front-end que simula o funcionamento do relógio icônico do desenho **Ben 10**. A aplicação renderiza dinamicamente projeções de alienígenas utilizando JavaScript Vanilla, permitindo que o usuário interaja clicando no visor do relógio para alternar entre os heróis.

Um destaque do desenvolvimento foi a decisão arquitetural de migrar de uma API externa instável para o consumo de **assets locais** (imagens PNG) estruturados em um array de objetos JavaScript. Isso garantiu que o projeto se tornasse independente, com carregamento instantâneo e funcionamento 100% offline.

---

## ⚙️ Funcionalidades

- **Renderização Dinâmica:** Troca instantânea da imagem do alienígena e do painel digital com o nome correspondente utilizando um array de objetos no JavaScript.
- **Animações CSS Avançadas (Holograma):** Efeito de flutuação suave (`@keyframes`) aplicado aos alienígenas para simular uma projeção holográfica.
- **Design Responsivo:** Adaptação completa para dispositivos móveis utilizando `@media queries`, ajustando proporcionalmente o relógio, as projeções e a tipografia.
- **Brilho Pulsante Otimizado:** Uso de filtros CSS (`drop-shadow`) combinados com propriedades de aceleração de hardware (`will-change` e `transform: translateZ(0)`) para criar o brilho verde de energia do núcleo sem engasgos visuais.
- **Estrutura Offline:** Gerenciamento de arquivos locais com tratamento de imagens com canal Alpha (transparência) para sobreposição no visor do relógio.

---

## 👽 Catálogo de Alienígenas

> Uma seleção dos aliens clássicos já implementados e estruturados no código da aplicação:

| Alienígena | Espécie / Poder Principal |
| :--- | :--- |
| **Chama** | Pirocinético (Manipulação de Fogo) |
| **Quatro Braços** | Tetramando (Super Força) |
| **Besta** | Vulpimancer (Sentidos Aguçados) |
| **Diamante** | Petrosapien (Cristalização) |
| **XLR8** | Kineceleran (Super Velocidade) |
| **Fantasmático** | Ectonurita (Intangibilidade) |

---

## 🛠️ Tecnologias Utilizadas

- **HTML5:** Estruturação semântica do contêiner principal, visor do relógio e painel digital de informações.
- **CSS3:** 
  - Estilização visual com Flexbox (`flex-direction: column`, `gap`).
  - Posicionamento absoluto (`position: absolute`) para centralizar os elementos nos eixos X e Y.
  - Efeitos visuais de Neon (`text-shadow`) e tipografia digital (`monospace`).
- **JavaScript (ES6+):**
  - **Manipulação do DOM:** Atualização em tempo real das propriedades `src` e `innerText` dos elementos HTML.
  - **Estruturas de Dados:** Uso de arrays e objetos (`{ nome: "Chama", imagem: "./img/chama.png" }`) para organizar os heróis.
  - **Eventos:** Gerenciamento de eventos de clique (`addEventListener`) para rotacionar o catálogo em loop.

---

## 🌎 Teste meu projeto no seu navegador!

> Interface 100% responsiva — teste diretamente no desktop ou no celular:

- **Omnitrix Web:** [VEJA ESTE PROJETO NO SEU NAVEGADOR!](https://alicesilva2012.github.io/ominitrix/)

---

## 🚀 Como Executar o Projeto Localmente

### Pré-requisitos
- Um navegador web moderno (Google Chrome, Firefox, Edge, etc.).
- [Git](https://git-scm.com) instalado na máquina.
- Um editor de código como o [VS Code](https://code.visualstudio.com/) (opcional).

### ☕ Passo a Passo

1. **Clone este repositório:**
   ```bash
   git clone https://github.com/AliceSilva2012/ominitrix.git
   ```

2. **Acesse a pasta do projeto:**
   ```bash
   cd ominitrix
   ```

3. **Execute a aplicação:**
   - Dê um duplo clique no arquivo `index.html` para abri-lo no navegador, ou
   - Clique com o botão direito no `index.html` e selecione **Open with Live Server**.

---

## 📁 Estrutura de Arquivos

```mermaid
graph TD
    A[ominitrix] --> B[img/]
    B --> B1[quatrobracos.png]
    B --> B2[chama.png]
    B --> B3[fantasmatico.png...]
    A --> C[index.html]
    A --> D[style.css]
    A --> E[script.js]

    style C fill:#e34f26,stroke:#fff,stroke-width:2px,color:#fff
    style D fill:#1572b6,stroke:#fff,stroke-width:2px,color:#fff
    style E fill:#f7df1e,stroke:#333,stroke-width:2px,color:#000
    style B fill:#4caf50,stroke:#fff,stroke-width:2px,color:#fff
```

---

<div align="center">
  <p>Gostou? Deixa uma estrela no repositório! ⭐️</p>
</div>