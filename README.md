# Jogo de tarefas da casa

**Um jogo de corrida no celular em que as tarefas de casa são o vento do barco.** Feito para vencer a procrastinação nas tarefas que mais ficam para depois, com um critério só: dar vontade de abrir todo dia.

> Este repositório é só a **apresentação** do projeto. O código é privado.

| | |
|---|---|
| **5** telas | Hoje, Rota, Carta, Barco e Ajustes, com botões embaixo |
| **1** função de regras | refaz a corrida inteira a partir dos dias marcados |
| **12** regras numéricas | vento, bônus, rival, teto de desvantagem e portos, num lugar só |
| **60** temporadas sorteadas por perfil | na simulação que calibrou os números |
| **4** cenas de teste no navegador | em telas de 360 a 412 px |

**Tecnologias:** HTML, CSS e JavaScript sem biblioteca, desenhos em SVG feitos à mão no código, banco da própria página e cópia no aparelho, Playwright para os testes de tela.

## Mapa do jogo

```mermaid
flowchart LR
    R["Ronda do dia<br/>tarefas fixas, um toque"] --> V["Vento"]
    C["Carta do dia<br/>a tarefa adiada que importa"] --> G["Garrafas<br/>bônus guardado"]
    V --> B["Barco anda"]
    G -->|só com vento| B
    B --> P["Porto<br/>prêmio real"]
    N["Rival anda toda noite<br/>mais quando falta ronda"] --> X{"Quem chega<br/>primeiro?"}
    B --> X
    B --> M["Barco melhora<br/>pelo total navegado"]
```

## Como ele funciona

| Parte | O que faz |
|---|---|
| Ronda | As tarefas fixas da casa, cada uma com os dias da semana e o turno. Um toque marca, e o dia parcial anda parcial. |
| Peso das tarefas | Metade do vento vem das tarefas que mais ficam para depois. Fazer só as fáceis não leva o barco longe. |
| Carta do dia | Uma tarefa adiada escolhida pela pessoa. Vira bônus guardado, que só entra quando há vento. |
| Rival | Um adversário anda toda noite, um pouco mais quando a ronda não foi feita, e se irrita quando fica para trás. |
| Teto de desvantagem | O rival nunca abre mais que uma distância fixa. A corrida nunca parece perdida. |
| Barco | Ganha peças pelo total navegado. Um dia ruim não tira nada do que foi conquistado. |
| Ajustes | Criar, editar e tirar tarefas da ronda sem apagar o histórico já marcado. |

## Problemas reais e como resolvi

### Apps de hábito dão pontos que não significam nada
**Decisão:** Sem pontos soltos. A recompensa é a posição na rota contra o rival e um prêmio real escolhido pela pessoa no fim da temporada.

**Resultado:** Cada tarefa feita aparece como distância, e a distância tem um sentido.

### Dava para fugir das tarefas difíceis e ganhar mesmo assim
**Decisão:** Metade do vento vem das tarefas mais adiadas, e o bônus da carta só entra quando há vento.

**Resultado:** Na simulação, quem pula as tarefas mais pesadas não chega ao porto nem em 120 dias, mesmo fazendo a carta todo dia.

### Castigo gera culpa, e culpa faz largar o jogo
**Decisão:** Nada se perde num dia ruim. O rival só ganha posição, e a vantagem dele tem teto.

**Resultado:** Voltar depois de uma semana ruim é sempre possível.

### Os números do jogo precisavam ser justos
**Decisão:** Uma simulação roda 60 temporadas sorteadas por perfil de uso e mede em quantos dias cada perfil chega ao porto.

**Resultado:** Com 80% da ronda e três cartas por semana, a mediana é de 31 dias; com 60% e duas cartas, 43. Quem faz a ronda ganha por pouco, e quem não faz perde posição.

### Marcar errado não pode estragar a temporada
**Decisão:** O estado guardado são só os dias marcados. A corrida é refeita do zero a cada abertura.

**Resultado:** Dá para corrigir o dia de ontem, e todo o resto se acerta sozinho.

## Estado atual

- **Protótipo jogável,** com arte e mecânica próprias.
- Os números das regras ainda estão sendo ajustados no uso.

<details>
<summary>Como os números foram contados</summary>

- **5 telas:** botões da barra de navegação.
- **1 função de regras:** o arquivo de regras, uma função pura que recebe os dias e devolve a corrida.
- **12 regras numéricas:** constantes do arquivo de regras.
- **60 temporadas por perfil:** sorteios da simulação.
- **4 cenas:** cenários do teste de tela.

</details>

## Sobre o código

O código é privado, porque o jogo guarda a rotina de uma família. Mostro o jogo funcionando em conversa.
