# Storyboard

Storyboard desenhado à mão antes de montar a cena no Alice. São oito quadros, lidos da esquerda para a direita, de cima para baixo.

<img src="https://github.com/user-attachments/assets/fa524f53-dd5d-4acd-8f72-161cf4d89b8e" alt="Storyboard desenhado à mão, oito quadros" width="560" />

## Quadro a quadro

| # | O que acontece | Falas |
|---|---|---|
| 1 | Pinguim e gaivota frente a frente. O pinguim puxa assunto. | **Pinguim:** "Como você voa?" <br> **Gaivota:** "Eu tenho asas" |
| 2 | O pinguim rebate na hora. | **Pinguim:** "Eu também tenho" <br> **Gaivota:** "Mas você é um pinguim" |
| 3 | O pinguim cruza as asas, ofendido. | **Pinguim:** "Você tá duvidando de mim?" |
| 4 | Ele se agacha para tomar impulso. | **Pinguim:** "Então olha isso" |
| 5 | Pinguim no ar, já desequilibrado, de cabeça para baixo. | — |
| 6 | Queda de cabeça, com as linhas de movimento. | — |
| 7 | Pinguim estatelado na neve; a gaivota olha. | **Gaivota:** "E aí?" |
| 8 | Ele responde sem levantar. | **Pinguim:** "Talvez existam algumas limitações biológicas" |

## Do storyboard para a animação

A animação segue o storyboard de ponta a ponta. Dois trechos foram acrescentados já dentro do Alice:

1. **Abertura** — antes da pergunta os dois se cumprimentam ("Olá!", "Tudo bem?"). Serve para dar tempo dos personagens se posicionarem na cena antes do diálogo começar.
2. **Trampolim** — o pinguim entra pulando num trampolim e abrindo e fechando as asas dez vezes, em um bloco `count`. Esse trecho existe por causa do final: são **os mesmos** `spreadWings`, `move` e `foldWings` das duas vezes. No começo, com o trampolim, ele sobe; no fim, sem o trampolim, os mesmos blocos não tiram ele do chão.

O resto — a pergunta, a resposta da gaivota, a ofensa, a tentativa de voo, a queda e a fala final — é exatamente o que está desenhado.

---

➡️ Como isso virou código: [Conceitos de OO](https://github.com/gvalieri07/Storyboardproject/wiki/Conceitos-de-OO) e [Planejamento da implementação](https://github.com/gvalieri07/Storyboardproject/wiki/Planejamento-da-implementacao)
