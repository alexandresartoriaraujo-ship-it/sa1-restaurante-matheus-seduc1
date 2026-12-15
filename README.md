# 🍣 KAIYO — Landing Page de Restaurante Japonês

Landing page para o **KAIYO**, restaurante de culinária japonesa que une tradição e apresentação moderna. Projeto feito com **HTML e CSS puros**, usando variáveis CSS e layout com Flexbox.

> **Tradição japonesa, sabor inesquecível.**

---

## 📸 Visão geral


<img width="346" height="712" alt="Captura de tela 2026-12-10 133015" src="https://github.com/user-attachments/assets/46ded1d1-8b02-4961-b1fd-02111217a7fa" />


---

## 📑 Seções da página

| Seção | Conteúdo |
|-------|----------|
| **Header** | Logo, nome "KAIYO" e menu: Início, Cardápio, Sobre, Contato |
| **Hero** | Chamada "Tradição japonesa, sabor inesquecível", texto de apresentação, botões "Ver cardápio" e "Sobre nós" e imagem principal |
| **Nossos Pratos** | Seis cards com foto, nome, descrição, quantidade e preço |
| **Nossa História** | Foto do sushiman e texto com os diferenciais do restaurante |
| **Footer** | Logo, endereço, horário de funcionamento e redes sociais |

---

## 🖼️ Detalhes de cada seção

### 1. Header e Hero

Cabeçalho com borda inferior em azul índigo, seguido da seção principal com título em duas cores (índigo e vermelho), botão preenchido e botão com borda.


<img width="1919" height="1009" alt="Captura de tela 2026-12-15 083153" src="https://github.com/user-attachments/assets/29c735b5-fab3-45c8-a795-34af443cff8c" />


### 2. Nossos Pratos

Fundo vermelho com cards em `flex-wrap`, três por linha. O preço aparece em dourado.


<img width="1885" height="886" alt="Captura de tela 2026-12-15 083309" src="https://github.com/user-attachments/assets/d880f378-0c15-4eae-8130-c6bdd524daa5" />


| Prato | Descrição | Porção | Preço |
|-------|-----------|--------|-------|
| Nigiri de Salmão | Fatias de salmão fresco sobre arroz temperado | 8 peças | R$ 22,00 |
| Temaki de Salmão | Cone de alga crocante com salmão e cream cheese | 1 unidade | R$ 24,00 |
| Sashimi Misto | Cortes de salmão, atum e peixe branco | 12 fatias | R$ 38,00 |
| Hot Roll Crocante | Empanado, finalizado com tarê | 8 peças | R$ 36,00 |
| Urumaki Especial | Salmão, cream cheese e gergelim | 10 unidades | R$ 34,00 |
| Combo Kaiyo | Uma seleção para compartilhar | 24 peças | R$ 98,00 |

### 3. Nossa História e Footer

Imagem à esquerda e texto à direita, com três diferenciais: **Ingredientes frescos**, **Feito na hora** e **Ambiente acolhedor**. Logo abaixo, o rodapé em azul índigo.


<img width="1891" height="879" alt="Captura de tela 2026-12-15 083319" src="https://github.com/user-attachments/assets/72e29469-c0e6-42bd-a70a-dc4f9fc090b2" />


**Informações do rodapé**

- **Endereço:** Rua das Cerejeiras, 120 — São Paulo, SP
- **Horário:** Terça a domingo, das 18h às 23h
- **Redes sociais:** Instagram, WhatsApp e X

---

## 🎨 Identidade visual

### Paleta de cores

Definida como variáveis em `global.css`:

| Cor | Variável | Hex |
|-----|----------|-----|
| Vermelho (primária) | `--color-Primary` | `#A83232` |
| Escuro | `--color-Dark` | `#171717` |
| Branco | `--color-Light` | `#FFFFFF` |
| Cinza | `--color-Grey` | `#777064` |
| Dourado | `--color-Dourado` | `#C9A03D` |
| Washi (fundo) | `--color-Washi` | `#F3ECDD` |
| Sakura | `--color-Sakura` | `#EDB8B8` |
| Índigo | `--color-Indigo` | `#1F2A44` |

### Tipografia

- **Títulos:** Bebas Neue
- **Corpo de texto:** Inter

### Escala de tamanhos

| Variável | Tamanho |
|----------|---------|
| `--font-size-h1` | 96px |
| `--font-size-h2` | 64px |
| `--font-size-h3` | 52px |
| `--font-size-h4` | 36px |
| `--font-size-h5` | 28px |
| `--font-size-h6` | 20px |
| `--font-size-body` | 18px |
| `--font-size-button` | 16px |
| `--font-size-caption` | 14px |

---

## 🛠️ Tecnologias

- HTML5
- CSS3 (variáveis CSS, Flexbox, `@import`)
- Google Fonts (Bebas Neue e Inter)

---

## 📁 Estrutura do projeto

```
kaiyo/
├── index.html
├── global.css        # reset + variáveis de cores e fontes
├── style.css         # estilos da página (importa o global.css)
├── img/
│   ├── logo.png
│   └── prints/
│       ├── pagina-inteira.png
│       ├── header-hero.png
│       ├── cardapio.png
│       └── sobre-footer.png
└── README.md
```

---

## 🚀 Como executar

1. Clone o repositório:
   ```bash
   git clone https://github.com/seu-usuario/kaiyo.git
   ```
2. Abra a pasta do projeto:
   ```bash
   cd kaiyo
   ```
3. Abra o `index.html` no navegador ou use a extensão **Live Server** do VS Code.

---

## 👩‍💻 Autor

Desenvolvido por **Alexandre Sartori de Araújo**
[GitHub]([https://github.com/seu-usuario](https://github.com/alexandresartoriaraujo-ship-it?tab=repositories))
