# Arquivo do Alice

O projeto está no repositório:

👉 **[baixar o projeto (7,5 MB)](https://github.com/gvalieri07/Storyboardproject/raw/main/trabalho%20projeto%20de%20software%20%281%29.a3w.zip)**

Feito no **Alice 3.9.1** (`version.txt`: `3.9.1.0+build1492`). Versões mais novas abrem normalmente; versões mais antigas podem reclamar.

## Como abrir

1. Baixe o arquivo pelo link acima.
2. Se o navegador acrescentar `.zip` ao nome no download, tire essa parte antes de abrir — o Alice espera a extensão original do projeto.
3. No Alice: **File → Open...** e escolha o arquivo.
4. Para assistir sem editar, use o botão **Run**.

Se só quiser ver a animação, o [vídeo explicativo](https://youtu.be/rzwIPrkcxmA) já mostra a cena rodando.

## O que tem dentro do arquivo

| Pasta / arquivo | Conteúdo |
|---|---|
| `src/` | as classes do projeto, em código (`.twe`) |
| `models/` | os modelos 3D (`.glb`) e as texturas de cada personagem e prop |
| `version.txt` | a versão do Alice que gerou o projeto |
| `thumbnail.png` | a miniatura da cena |

As classes em `src/` são exatamente as que aparecem em [Conceitos de OO](https://github.com/gvalieri07/Storyboardproject/wiki/Conceitos-de-OO):

```
src/Program.twe            main() e a criação da cena
src/Scene.twe              myFirstMethod() — toda a animação
src/Flyer.twe              classe pai do pinguim e da gaivota
src/Penguin.twe            extends Flyer
src/Seagull.twe            extends Flyer
src/Prop.twe               classe pai dos objetos de cenário
src/Cave.twe   src/Iceberg.twe   src/FirTreeTrunk.twe
src/CircusTrampoline.twe   src/ClothingRack.twe
```

## Objetos da cena

| Objeto | Classe | Papel |
|---|---|---|
| `penguin2` | `Penguin` | o pinguim |
| `seagull` | `Seagull` | a gaivota |
| `cave` | `Cave` | caverna ao fundo |
| `iceberg` | `Iceberg` | iceberg |
| `circusTrampoline` | `CircusTrampoline` | trampolim da abertura |
| `clothingRack` | `ClothingRack` | apoio de cenário |
| `firTreeTrunk` … `firTreeTrunk10` | `FirTreeTrunk` | as dez árvores com neve |
| `ground` | `SGround` | o chão, com textura de neve |
| `camera` | `SCamera` | a câmera |

Toda a animação está em um único método, `myFirstMethod()`, disparado quando a cena é ativada.
