# Planejamento da implementação

- **Disciplina:** Conceitos de Orientação a Objetos
- **Ferramenta:** Alice 3.9.1

## A história

Nossa animação conta uma conversa entre um pinguim e uma gaivota. O pinguim pergunta como ela faz para voar, a gaivota responde que tem asas, e o pinguim diz que também tem. A gaivota lembra que ele é um pinguim. Ele fica ofendido e resolve provar que consegue voar, mas abre as asas, tenta subir e cai de cara na neve. No fim ele diz que talvez existam algumas limitações biológicas.

O desenho original está em [Storyboard](https://github.com/gvalieri07/Storyboardproject/wiki/Storyboard).

## Escolha dos modelos e a herança

Para montar a cena, fomos procurar os modelos na galeria do Alice. Achamos o pinguim e a gaivota, e os dois estavam na mesma categoria, `Flyer classes`, que é a categoria dos animais que voam. Isso quer dizer que as duas classes, `Penguin` e `Seagull`, herdam da mesma classe pai, que é `Flyer`. Achamos interessante porque o pinguim está classificado como um animal que voa, mesmo não voando na vida real, e isso combinou bem com a nossa história.

Como os dois herdam de `Flyer`, eles já vêm com vários métodos prontos, e nós usamos esses métodos na animação:

| Método herdado | Para que usamos |
|---|---|
| `say` | mostrar o balão de fala |
| `move` | andar, subir e descer |
| `turn` | girar o personagem |
| `spreadWings` | abrir as asas |
| `foldWings` | fechar as asas |

Não precisamos criar nenhum desses métodos, porque os dois personagens já receberam tudo da classe pai. É isso que é herança.

## Classe e objeto

Também dá para ver a diferença entre classe e objeto no nosso projeto. `Penguin` é a classe, que é o modelo que já existe na galeria do Alice, e `penguin2` é o objeto, que é o pinguim que está na nossa cena com posição e tamanho próprios. No começo a gente até arrastou o pinguim duas vezes sem querer e ficou com dois pinguins na cena, cada um separado do outro, que é um exemplo de uma classe só com dois objetos diferentes. O nome `penguin2` ficou dessa época.

## Cenário

O cenário foi montado com modelos da categoria `Prop`, que são os objetos que não se mexem sozinhos:

| Modelo | Papel na cena |
|---|---|
| `Cave` | a caverna ao fundo |
| `Iceberg` | o iceberg |
| `FirTreeTrunk` | as árvores com neve, em dez objetos e várias texturas |
| `CircusTrampoline` | o trampolim do começo |
| `ClothingRack` | apoio de cenário |

O chão da cena usa a textura de neve (`SurfaceAppearance.SNOW`).

## Como a cena foi montada

A animação começa com o pinguim pulando no trampolim e abrindo e fechando as asas. Para não repetir os mesmos blocos várias vezes, usamos o `count`, que repete dez vezes o que está dentro dele. E usamos o `do together` para o pinguim subir e abrir as asas ao mesmo tempo, porque se fosse um depois do outro ia ficar estranho.

```java
countUpTo( indexA < 10 ) {
  doTogether {
    u_penguin2.move(direction: MoveDirection.UP, amount: 1.0, duration: 0.25);
    u_penguin2.spreadWings(duration: 0.25);
  }
  doTogether {
    u_penguin2.move(direction: MoveDirection.DOWN, amount: 1.0, duration: 0.25);
    u_penguin2.foldWings(duration: 0.25);
  }
}
```

Depois ele desce do trampolim e anda até a gaivota com os blocos de `move` e `turn`.

Aí começa o diálogo. Cada fala é um bloco `say`, e colocamos `duration` para o balão ficar tempo suficiente na tela para dar para ler. Também usamos `bubbleFillColor` com cores diferentes, ciano para o pinguim e laranja para a gaivota, para ficar claro quem está falando.

```java
u_penguin2.say(text: "Como você voa?", duration: 3.0, bubbleFillColor: Color.CYAN);
u_seagull.say (text: "Eu tenho asas",   duration: 3.0, bubbleFillColor: Color.ORANGE);
```

No final o pinguim tenta voar. Usamos os mesmos blocos do começo, `spreadWings`, `move` e `foldWings`, e depois um `turn` para frente para ele cair de cara no chão. São os mesmos métodos das duas vezes, mas no começo ele subia por causa do trampolim e no final não sobe, porque só as asas não bastam.

## O que a gente entendeu

O que a gente entendeu com isso é que herdar um método não quer dizer que ele vai funcionar igual para todas as classes filhas. O pinguim herdou tudo da classe `Flyer`, tem asas e consegue abrir e fechar, mas mesmo assim não voa. Então na hora de montar as classes é preciso pensar bem em onde colocar cada comportamento, senão a classe filha acaba recebendo uma coisa que ela não consegue fazer de verdade.

A versão com o código da cena está em [Conceitos de OO](https://github.com/gvalieri07/Storyboardproject/wiki/Conceitos-de-OO).

## Integrantes

| Nome | RA |
|---|---|
| Gabriel Valieri dos Santos | 10736421 |
| Enzo Bueno Nichimura | 10737959 |
