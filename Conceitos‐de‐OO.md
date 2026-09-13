# Conceitos de Orientação a Objetos no projeto

Os trechos de código desta página não foram escritos por nós: são o código que o Alice guarda dentro do arquivo do projeto (`src/Scene.twe`, `src/Penguin.twe`, `src/Seagull.twe`) a partir dos blocos que montamos na interface.

## 1. Herança

Na galeria do Alice os modelos são organizados por classe. O pinguim e a gaivota estão os dois em **`Flyer classes`**, a categoria dos animais que voam:

```
SFlyer
 └── Flyer
       ├── Penguin
       └── Seagull
```

No código:

```java
class Flyer   extends SFlyer models Flyer   { ... }
class Penguin extends Flyer  models Penguin { ... }
class Seagull extends Flyer  models Seagull { ... }
```

`extends` é a herança. Nem `Penguin` nem `Seagull` definem `move`, `turn`, `say`, `spreadWings` ou `foldWings` — os arquivos das duas classes só têm o construtor e qual modelo 3D usar. Todo o resto veio da classe pai.

| Método herdado | Onde usamos na animação |
|---|---|
| `say` | todas as falas, com `duration` e `bubbleFillColor` |
| `move` | pular no trampolim, andar até a gaivota, subir e cair |
| `turn` | virar o pinguim e derrubá-lo de cara no chão |
| `spreadWings` | abrir as asas |
| `foldWings` | fechar as asas |

## 2. Classe e objeto

| Conceito | No projeto |
|---|---|
| **Classe** | `Penguin` — o molde que já existe na galeria do Alice |
| **Objeto** | `penguin2` — o pinguim que existe na nossa cena |

A cena cria os objetos assim:

```java
Penguin u_penguin2 <- new Penguin(resource: PenguinResource.ADULT);
Seagull u_seagull  <- new Seagull();
```

`new Penguin(...)` é a instanciação: entra uma classe, sai um objeto. O que é do objeto, e não da classe, é o estado — posição, tamanho, cor:

```java
u_penguin2.setPositionRelativeToVehicle(position: new Position(x: 11.964, y: 0.8, z: 41.298));
u_penguin2.setSize(size: new Size(width: 1.72, height: 2.614, depth: 1.35));
```

O exemplo mais direto de *uma classe, vários objetos* está no cenário: a classe `FirTreeTrunk` aparece **dez vezes** na cena (`u_firTreeTrunk`, `u_firTreeTrunk2`, ... `u_firTreeTrunk10`), cada árvore com sua posição e até com texturas diferentes (`SNOW`, `SNOW_TALL`, `SNOW_MIRROR`).

> O nome `penguin2` tem história: no começo arrastamos o pinguim duas vezes sem querer e ficamos com dois objetos da mesma classe na cena. Apagamos um e o nome ficou.

## 3. Métodos e parâmetros

```java
u_penguin2.say(text: "Como você voa?", duration: 3.0, bubbleFillColor: Color.CYAN);
u_seagull.say (text: "Eu tenho asas",   duration: 3.0, bubbleFillColor: Color.ORANGE);
```

Mesmo método, objetos diferentes, parâmetros diferentes. O `bubbleFillColor` (ciano para o pinguim, laranja para a gaivota) serve para o espectador saber quem está falando sem precisar acompanhar de quem sai o balão.

## 4. Estruturas de controle

| Bloco | Para que serviu |
|---|---|
| `count` | repetir o pulo no trampolim dez vezes sem duplicar blocos |
| `do together` | subir e abrir as asas ao mesmo tempo |
| `do in order` | garantir a ordem da sequência final: falar, abrir as asas, subir, girar, cair |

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

## 5. A conclusão do trabalho

**Herdar um método não garante que o comportamento faça sentido na classe filha.**

O pinguim herdou `spreadWings`, `foldWings` e `move` de `Flyer`. Ele executa os três sem erro nenhum. O que ele não faz é voar — porque voar não é um método, é o resultado de uma combinação que, para ele, não funciona.

A animação mostra isso usando **os mesmos blocos duas vezes**:

| Momento | Blocos | Resultado |
|---|---|---|
| Começo | `spreadWings` + `move UP`, em cima do trampolim | sobe |
| Fim | `spreadWings` + `move UP 0.5` + `turn FORWARD` | sobe meio metro e cai de cara na neve |

Olhando como modelagem de classes, o problema é que `voar` está no lugar errado: se voar fosse um comportamento de `Flyer`, `Penguin` herdaria uma coisa que não consegue cumprir. O desenho mais honesto seria uma classe com o que todo pássaro faz (andar, ter asas, abrir e fechar as asas) e deixar o voo só nas classes que realmente voam.

---

➡️ [Planejamento da implementação](https://github.com/gvalieri07/Storyboardproject/wiki/Planejamento-da-implementacao) · [Arquivo do Alice](https://github.com/gvalieri07/Storyboardproject/wiki/Arquivo-do-Alice)
