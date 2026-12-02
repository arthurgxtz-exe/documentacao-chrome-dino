# Jogo do dinossauro do Chrome

O **Chrome Dino** é o minijogo de corrida que aparece na página de erro do Chrome quando falta internet. O dinossauro corre automaticamente. O jogador pula ou se abaixa para desviar dos obstáculos e tenta avançar o máximo possível. Também é possível abrir o jogo diretamente no Chrome pelo endereço `chrome://dino`. [Apresentação oficial do jogo](https://blog.google/products-and-platforms/products/chrome/chrome-dino/)

Esta documentação analisa o modo clássico a partir do código original do Chromium. A pasta do jogo reúne os arquivos TypeScript. O README da pasta superior descreve os recursos das páginas de erro e menciona o jogo brevemente. [Código-fonte do jogo](https://github.com/chromium/chromium/tree/main/components/neterror/resources/dino_game) · [README das páginas de erro](https://chromium.googlesource.com/chromium/src/+/refs/heads/main/components/neterror/README.md)

## Como jogar

1. Abra o Google Chrome e digite `chrome://dino` na barra de endereço.
2. Pressione **Espaço** para começar.
3. Durante a corrida, use **Espaço** ou **↑** para pular e **↓** para se abaixar.
4. Quando aparecer **Game Over**, pressione **Enter** ou clique no ícone de reinício.

### Tela inicial

![Dinossauro parado na tela inicial do jogo](docs/inicio.png)

### Fim da partida

![Tela de fim de jogo com obstáculo, pontuação e ícone de reinício](docs/fim-de-jogo.png)

*Capturas do jogo original aberto no Google Chrome.*

## Fluxo da partida

```mermaid
flowchart TD
    Inicio["Tela inicial"] -->|Espaço| Corrida["Inicia a corrida"]
    Corrida --> Quadro["Atualiza o movimento e o cenário"]
    Quadro --> Colisao{"O dinossauro bateu em um obstáculo?"}
    Colisao -->|Não| Pontos["Acumula distância e atualiza o placar"]
    Pontos --> Quadro
    Colisao -->|Sim| Fim["Encerra a corrida e exibe Game Over"]
    Fim -->|Enter ou botão de reinício| Corrida
```

A velocidade aumenta até o limite configurado. A pontuação é calculada a partir da distância acumulada. Ao colidir, o jogo interrompe a atualização da corrida, exibe o painel de fim de partida e compara a distância alcançada com o recorde. Ao reiniciar, a distância volta a zero. [Controle da partida em `offline.ts`](https://github.com/chromium/chromium/blob/main/components/neterror/resources/dino_game/offline.ts) · [Cálculo e exibição do placar em `distance_meter.ts`](https://github.com/chromium/chromium/blob/main/components/neterror/resources/dino_game/distance_meter.ts)

## Como o código está organizado

| Arquivo | Responsabilidade |
| --- | --- |
| `offline.ts` | Recebe os comandos, coordena o ciclo de atualização, detecta colisões e alterna entre corrida e fim de jogo. |
| `trex.ts` | Mantém o estado do dinossauro e calcula o movimento de salto. |
| `horizon.ts` e `obstacle.ts` | Atualizam o cenário e movimentam os obstáculos. |
| `distance_meter.ts` | Converte a distância para o valor mostrado no placar e desenha a pontuação e o recorde. |
| `game_over_panel.ts` | Desenha o aviso de fim de jogo e o ícone de reinício. |

[Código dos módulos](https://github.com/chromium/chromium/tree/main/components/neterror/resources/dino_game)

```mermaid
flowchart LR
    Teclado["Eventos do teclado"] --> Runner["Runner — offline.ts"]
    Runner --> Trex["Movimento do dinossauro"]
    Runner --> Cenario["Cenário e obstáculos"]
    Runner --> Placar["Distância e placar"]
    Runner --> Fim["Painel de fim de jogo"]
    Trex --> Canvas["Canvas 2D"]
    Cenario --> Canvas
    Placar --> Canvas
    Fim --> Canvas
    Runner -->|Novo recorde| Controlador["Controlador interno do Chrome"]
    Controlador --> Perfil["Preferências do perfil"]
```

### Tecnologias, APIs e armazenamento

- **Linguagem e framework.** A lógica do jogo está em TypeScript e usa a infraestrutura de páginas internas do Chromium. Os módulos analisados usam APIs do navegador diretamente, sem um framework de interface como React.
- **APIs do navegador.** O jogo usa o Canvas 2D para desenhar o cenário e os sprites, eventos de teclado para receber comandos e `requestAnimationFrame` para agendar as atualizações da animação. [Implementação em `offline.ts`](https://github.com/chromium/chromium/blob/main/components/neterror/resources/dino_game/offline.ts)
- **Banco de dados e recorde.** A partida funciona sem um banco de dados próprio ou uma API HTTP. A distância da partida fica em memória. Quando integrado ao controlador da página de erro, o jogo pode guardar o recorde nas preferências do perfil do navegador, na chave `net.easter_egg_high_score`. [Integração com o perfil](https://github.com/chromium/chromium/blob/main/chrome/browser/net/net_error_tab_helper.cc) · [Chave da preferência](https://github.com/chromium/chromium/blob/main/chrome/common/pref_names.h)

## Demonstração para a turma

1. Abra `chrome://dino` e comece uma partida. Mostre que o placar sobe enquanto o dinossauro corre.
2. Deixe o dinossauro bater em um obstáculo e reinicie. Aponte no fluxograma onde essas duas ações acontecem.
3. Abra `offline.ts` e mostre como o código decide entre continuar a corrida e encerrar a partida. Use o diagrama de componentes para explicar onde entram o cenário, o placar e o recorde.

## Créditos

Jogo original desenvolvido pela equipe do Chrome. O código-fonte está no projeto Chromium e é distribuído sob licença BSD. [Licença do Chromium](https://github.com/chromium/chromium/blob/main/LICENSE)
