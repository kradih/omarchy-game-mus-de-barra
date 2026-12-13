# Mus de barra

[Español](#español) · [English](#english) · [Omarchy Game Vibes](https://omarchy.org/)

![Inés sube a cuatro en grande y puedes dejar que decida Lola. Inés raises to four and you can let Lola decide.](docs/gameplay.png)

| Menú · Main menu | Personajes · Players | Recuento · Showdown |
| :---: | :---: | :---: |
| [![Baraja y tantos · Deck and score target](docs/menu.png)](docs/menu.png) | [![Elige a tu pareja y rivales · Pick your partner and opponents](docs/players.png)](docs/players.png) | [![Las cuatro manos y los tantos de cada pareja · All four hands and the points each team earned](docs/showdown.png)](docs/showdown.png) |

## Español

Inés sube a cuatro en grande. Con ocho reyes, ese tres de oros que llevas vale por un rey. ¿Quieres, subes o dejas que decida Lola?

**Mus de barra** lleva el mus por parejas a Omarchy Game Vibes. Tú ocupas un sitio en la mesa y el ordenador juega los otros tres. Hay doce personajes, cada uno con su forma de envidar, marcarse faroles y pasar señas. Ojo con los guiños, que los de enfrente también miran.

### Instalar y jugar

Ejecuta este comando en Omarchy con Game Vibes instalado.

```sh
omarchy games vibes install https://github.com/kradih/omarchy-game-mus-de-barra.git
```

El instalador abre el juego. La próxima vez, abre **Game Vibes** desde el lanzador de aplicaciones y elige **Mus de barra**.

- **Partida sencilla** te deja elegir a tu pareja y a los dos rivales. Pulsa **Espacio** dos veces desde el menú inicial para jugar con Lola contra Paco e Inés.
- En **Torneo** mantienes la misma pareja durante tres rondas contra tres parejas al azar. Con dos victorias ganáis el torneo.
- Elige **4 u 8 reyes** y juega a **30 o 40 tantos**. En **Ajustes** puedes cambiar la dificultad, el ritmo, las señas y hasta el tono de las pullas.

Elige **Sí, mus** para pedir un descarte. Si los cuatro estáis de acuerdo, podéis cambiar cartas. Basta un **No, corto** para empezar los lances de grande, chica, pares y juego. Si nadie llega a 31, se juega al punto. Para lanzar un **órdago**, abre **Más…** o **Subir**. Si lo aceptan, la pareja que gane ese lance se lleva el juego.

### Controles

Puedes jugar con el ratón o el teclado. La partida y los ajustes se guardan en local. Elige **Continuar** para retomar la mano.

| Tecla | Acción |
| --- | --- |
| Flechas o WASD | Elegir una opción o carta |
| Espacio o Intro | Confirmar, repartir o marcar cartas para el descarte |
| 1, 2, 3 | Elegir un botón por su posición |
| + / − | Ajustar el envite |
| F | Pasar una seña a tu pareja |
| T | Dejar que tu pareja responda al envite cuando pueda hacerlo |
| H / L | Consultar la ayuda o el historial de la mano |
| M | Activar o silenciar el sonido |
| G | Activar o desactivar la música de fondo |
| Esc o P | Pausar o reanudar |
| Q en pausa | Volver a Game Vibes |

<details>
<summary>Ejecutar una copia local y créditos</summary>

El juego requiere WebGL y la versión de Three.js 0.180 que incluye Game Vibes. No hay que compilar nada. Para probar una copia fuera de Game Vibes en Omarchy, ejecuta estos comandos desde la raíz del repositorio.

```sh
cp -n "$OMARCHY_PATH/default/games/vibes/three.min.js" ../three.min.js
xdg-open "$PWD/index.html"
```

El código de la [plantilla de Omarchy Game Vibes](https://github.com/omacom/omarchy/blob/quattro/default/agents/skills/omarchy-make-game/template.html) conserva su [licencia original](docs/omarchy-license.txt). La banda sonora incluye «Mus de barra» y «La última mano» (Fantasi · ACE-Step 1.5).

</details>

## English

Inés raises to four in *grande*, the high-card round. Under the eight-kings rule, the three of coins in your hand counts as a king. Do you call, raise or let Lola decide?

**Mus de barra** brings Mus, a Spanish card game played in pairs, to Omarchy Game Vibes. You take one seat and the computer plays the other three. Pick from twelve characters with different betting styles. Some bluff often, others watch for every signal. Be careful with those winks. The other team might spot them too.

### Install and play

Run this command on Omarchy with Game Vibes installed.

```sh
omarchy games vibes install https://github.com/kradih/omarchy-game-mus-de-barra.git
```

The installer opens the game. Next time, open **Game Vibes** from the app launcher and select **Mus de barra**. **The game interface is in Spanish.**

- **Partida sencilla** lets you pick your partner and both opponents for a single match. Press **Space** twice from the starting menu to team up with Lola against Paco and Inés.
- In **Torneo**, keep the same partner for three rounds against three randomly drawn teams. Win two rounds to take the tournament.
- Choose **4 or 8 kings** and play to **30 or 40 points**. Open **Ajustes** to change the difficulty, pace, signals and even how much the players tease each other.

Choose **Sí, mus** to draw new cards if all four players agree. One **No, corto** starts the betting rounds for high cards (*grande*), low cards (*chica*), pairs (*pares*) and a total of 31 or more (*juego*). If nobody reaches 31, the highest total wins *punto*. To stake the whole game on one round, choose **Órdago** under **Más…** or **Subir**. Your opponents can accept or decline.

### Controls

Play with the mouse or keyboard. Your match and settings are saved locally. Choose **Continuar** to pick up where you left off.

| Key | Action |
| --- | --- |
| Arrow keys or WASD | Select an option or card |
| Space or Enter | Confirm, deal or mark cards to discard |
| 1, 2, 3 | Choose a button by position |
| + / − | Adjust the bet |
| F | Signal your partner |
| T | Let your partner respond to a bet when eligible |
| H / L | Open help or the hand history |
| M | Toggle sound |
| G | Toggle background music |
| Esc or P | Pause or resume |
| Q while paused | Return to Game Vibes |

<details>
<summary>Run a local checkout and credits</summary>

The game needs WebGL and the Three.js 0.180 bundle supplied by Game Vibes. There is no build step. To test a checkout outside Game Vibes on Omarchy, run these commands from the repository root.

```sh
cp -n "$OMARCHY_PATH/default/games/vibes/three.min.js" ../three.min.js
xdg-open "$PWD/index.html"
```

The [Omarchy Game Vibes template](https://github.com/omacom/omarchy/blob/quattro/default/agents/skills/omarchy-make-game/template.html) code retains its [original license](docs/omarchy-license.txt). The soundtrack includes “Mus de barra” and “La última mano” (Fantasi · ACE-Step 1.5).

</details>
