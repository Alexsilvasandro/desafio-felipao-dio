# Desafio Classificador de Nível de Herói

Este projeto é uma solução para o desafio de classificar o nível de heróis com base em sua experiência (XP), proposto pela DIO.

## Objetivo

- Armazenar o nome e a quantidade de experiência (XP) de vários heróis.
- Utilizar estruturas de decisão para classificar o nível de cada herói.
- Exibir a mensagem: `O Herói de nome {nome} está no nível de {nivel}`

## Níveis de Classificação

- XP < 1.000: **Ferro**
- 1.001 <= XP <= 2.000: **Bronze**
- 2.001 <= XP <= 5.000: **Prata**
- 5.001 <= XP <= 7.000: **Ouro**
- 7.001 <= XP <= 8.000: **Platina**
- 8.001 <= XP <= 9.000: **Ascendente**
- 9.001 <= XP <= 10.000: **Imortal**
- XP >= 10.001: **Radiante**

## Como executar

1. Certifique-se de ter o Node.js instalado.
2. Clone este repositório ou baixe os arquivos.
3. No terminal, execute:

```bash
node index.js
```

## Exemplo de saída

```
O Herói de nome Artemis está no nível de Ferro
O Herói de nome Baldur está no nível de Bronze
O Herói de nome Cassandra está no nível de Prata
O Herói de nome Darius está no nível de Ouro
O Herói de nome Ezio está no nível de Platina
O Herói de nome Freya está no nível de Ascendente
O Herói de nome Garen está no nível de Imortal
O Herói de nome Hera está no nível de Radiante
```

---

Feito com 💻 para fins de estudo.
