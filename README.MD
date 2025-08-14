# Super Trunfo - Jogo em C



---

## 🎮 Sobre o jogo

O jogo consiste em criar cartas de cidades com os seguintes atributos:

- Estado
- Código da cidade
- Nome da cidade
- População
- Pontos turísticos
- Área geográfica (km²)
- PIB (em bilhões)
- Densidade populacional (calculada automaticamente)
- PIB per capita (calculado automaticamente)
- Super Poder (soma de atributos menos densidade populacional)

O jogador compara duas cartas para ver qual cidade vence em cada categoria.

---

## ⚙️ Funcionalidades

- Entrada de dados do usuário para duas cartas de cidades.
- Cálculo automático de:
  - Densidade populacional
  - PIB per capita
  - Super Poder
- Comparação das cartas, mostrando qual cidade venceu em cada atributo.
- Resultado exibido como `"1"` (GANHOU) ou `"0"` (PERDEU).

---

## 💻 Tecnologias

- Linguagem: C
- Compilador recomendado: GCC
- Sistema operacional: Compatível com Windows, Linux e macOS

---

## 📝 Como jogar

1. Compile o código:

```bash
gcc super_trunfo.c -o super_trunfo
