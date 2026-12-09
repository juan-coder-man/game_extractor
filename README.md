<div align="center">

<h1>🛸 Extracción bajo presión</h1>

<h3>4 IAs · 1 prompt · 8 videojuegos · ¿cuál ganó?</h3>

<p>
<img src="https://img.shields.io/badge/Haiku_5.5-2_juegos-5b8def?style=for-the-badge" alt="Haiku 5.5">
<img src="https://img.shields.io/badge/Sonnet_5.5-2_juegos-f2a33a?style=for-the-badge" alt="Sonnet 5.5">
<img src="https://img.shields.io/badge/Opus_5.5-2_juegos-b06cf0?style=for-the-badge" alt="Opus 5.5">
<img src="https://img.shields.io/badge/Fable_5.2-2_juegos-3ecf8e?style=for-the-badge" alt="Fable 5.2">
</p>

<p>
<img src="https://img.shields.io/badge/1_archivo_HTML-sin_dependencias-e34f26?style=flat-square&logo=html5&logoColor=white" alt="HTML">
<img src="https://img.shields.io/badge/Canvas_+_Web_Audio-100%25_vanilla_JS-f7df1e?style=flat-square&logo=javascript&logoColor=black" alt="Canvas">
</p>

<img src="assets/banner.jpg" alt="Los 8 juegos en mosaico" width="820">

</div>

---

Cuatro modelos de Claude recibieron **exactamente el mismo prompt**: crear desde cero un arcade 2D en un solo archivo HTML.
Manejas un dron, recoges núcleos de energía, esquivas drones y campos de peligro. Tienes 3 vidas y 2 minutos en el reloj.

Cada modelo lo hizo **dos veces**: con esfuerzo **medio** y con esfuerzo **máximo**. Aquí están los 8 resultados, tal cual
salieron, sin retocar ni una línea.

## 🕹️ Juega ya

**Online:** pulsa ▶️ en la tabla de clasificación y el juego se abre en tu navegador.

**Sin conexión:** no hay que instalar nada.

1. Descarga el repo (botón verde **Code → Download ZIP**) o clónalo.
2. Abre cualquier `.html` en tu navegador.
3. Muévete con **WASD** o las **flechas**.

```powershell
git clone https://github.com/juan-coder-man/game_extractor.git
```

## 🏆 Clasificación

| | Juego | Nota | | Tiempo de trabajo | Tokens | Jugar |
|:---:|---|:---:|---|---:|---:|:---:|
| 🥇 | **Sonnet 5.5 · Máximo** | **92** | `▰▰▰▰▰▰▰▰▰▱` | 29 min | 6,6 M | [▶️](https://juan-coder-man.github.io/game_extractor/Game%20-%20Sonnet%205.5%20-%202.%20Max/extraccion-bajo-presion.html) |
| 🥈 | **Opus 5.5 · Máximo** | **90** | `▰▰▰▰▰▰▰▰▰▱` | 35 min | 6,6 M | [▶️](https://juan-coder-man.github.io/game_extractor/Game%20-%20Opus%205.5%20-%202.%20Max/extraccion-bajo-presion.html) |
| 🥈 | **Fable 5.2 · Máximo** | **90** | `▰▰▰▰▰▰▰▰▰▱` | 55 min | 17,4 M | [▶️](https://juan-coder-man.github.io/game_extractor/Game%20-%20Fable%205.2%20-%202.%20Max/extraccion-bajo-presion.html) |
| 4 | Opus 5.5 · Medio | 81 | `▰▰▰▰▰▰▰▰▱▱` | 10 min | 4,9 M | [▶️](https://juan-coder-man.github.io/game_extractor/Game%20-%20Opus%205.5%20-%201.%20Medio/extraccion.html) |
| 4 | Haiku 5.5 · Máximo | 81 | `▰▰▰▰▰▰▰▰▱▱` | 16 min | 8,4 M | [▶️](https://juan-coder-man.github.io/game_extractor/Game%20-%20Haiku%205.5%20-%202.%20Max/extraccion-bajo-presion.html) |
| 6 | Fable 5.2 · Medio | 78 | `▰▰▰▰▰▰▰▰▱▱` | 6 min | 2,3 M | [▶️](https://juan-coder-man.github.io/game_extractor/Game%20-%20Fable%205.2%20-%201.%20Medio/extraccion-bajo-presion.html) |
| 7 | Sonnet 5.5 · Medio | 73 | `▰▰▰▰▰▰▰▱▱▱` | 2 min | 0,4 M | [▶️](https://juan-coder-man.github.io/game_extractor/Game%20-%20Sonnet%205.5%20-%201.%20Medio/extraccion.html) |
| 8 | Haiku 5.5 · Medio | 58 | `▰▰▰▰▰▰▱▱▱▱` | 2 min | 0,9 M | [▶️](https://juan-coder-man.github.io/game_extractor/Game%20-%20Haiku%205.5%20-%201.%20Medio/extraccion-bajo-presion.html) |

> 💡 **El dato:** Fable en máximo trabajó 55 minutos y gastó 17 millones de tokens. Sonnet en máximo tardó 29 minutos,
> usó menos de la mitad… **e hizo el mejor juego.**

## 🎬 Los 8 en acción

Grabados con un piloto automático que juega todos con la misma estrategia.

### Esfuerzo máximo

<table>
<tr>
<td align="center" width="50%">
<img src="assets/demos/sonnet_max.gif" alt="Sonnet 5.5 Máximo"><br>
<b>🥇 Sonnet 5.5 · Máximo — 92</b><br>
<sub>20 núcleos que caducan, 4 tipos de dron con su ruta visible y combo hasta ×4 que sube de tono. Difícil pero justo.</sub>
</td>
<td align="center" width="50%">
<img src="assets/demos/opus_max.gif" alt="Opus 5.5 Máximo"><br>
<b>🥈 Opus 5.5 · Máximo — 90</b><br>
<sub>El mejor responsive: el mismo mundo en cualquier pantalla. Física a 120 Hz y un haz dorado al ganar.</sub>
</td>
</tr>
<tr>
<td align="center">
<img src="assets/demos/fable_max.gif" alt="Fable 5.2 Máximo"><br>
<b>🥈 Fable 5.2 · Máximo — 90</b><br>
<sub>24 núcleos, medidor de presión de 3 a 9 drones y un cazador que se retira aturdido. El más exigente de todos.</sub>
</td>
<td align="center">
<img src="assets/demos/haiku_max.gif" alt="Haiku 5.5 Máximo"><br>
<b>Haiku 5.5 · Máximo — 81</b><br>
<sub>Avisos antes de cada campo, núcleo dorado de +300, pausa y bonus de tiempo. Accesible y fácil.</sub>
</td>
</tr>
</table>

### Esfuerzo medio

<table>
<tr>
<td align="center" width="50%">
<img src="assets/demos/opus_medio.gif" alt="Opus 5.5 Medio"><br>
<b>Opus 5.5 · Medio — 81</b><br>
<sub>Hay que quedarse encima del núcleo mientras se carga, y los dorados devuelven vidas. El mejor "rápido".</sub>
</td>
<td align="center" width="50%">
<img src="assets/demos/fable_medio.gif" alt="Fable 5.2 Medio"><br>
<b>Fable 5.2 · Medio — 78</b><br>
<sub>Segunda fase: aguantar en una zona de extracción. Aparece un cazador desde el 5.º núcleo.</sub>
</td>
</tr>
<tr>
<td align="center">
<img src="assets/demos/sonnet_medio.gif" alt="Sonnet 5.5 Medio"><br>
<b>Sonnet 5.5 · Medio — 73</b><br>
<sub>Buenos avisos, partículas y sacudida de cámara. Hecho en menos de 2 minutos, pero se gana en 20 segundos.</sub>
</td>
<td align="center">
<img src="assets/demos/haiku_medio.gif" alt="Haiku 5.5 Medio"><br>
<b>Haiku 5.5 · Medio — 58</b><br>
<sub>Se gana en unos 10 segundos: el piloto automático ganó 8 de 8 partidas.</sub>
</td>
</tr>
</table>

## 📐 Cómo se puntuó

| Criterio | Puntos | Qué mira |
|---|---:|---|
| Cumplir el prompt | 25 | Un HTML, reloj de 02:00, WASD/flechas, 3 vidas, invulnerabilidad con parpadeo, Web Audio, pantallas de inicio, victoria y derrota |
| Jugabilidad | 30 | Controles, colisiones justas, curva de dificultad, diversión |
| Visual | 20 | Legibilidad, paleta, efectos, HUD |
| Audio | 10 | Variedad y respuesta de los sonidos |
| Pulido | 15 | Pausa, récord, accesibilidad, transiciones |

Cada juego se revisó leyendo todo su código, se jugó con un mismo piloto automático (una victoria y una derrota grabadas)
y se probó a mano en varios tamaños de ventana.

**Promedio por modelo:** Opus 85,5 · Fable 84 · Sonnet 82,5 · Haiku 69,5

**De medio a máximo:** Haiku +23 · Sonnet +19 · Fable +12 · Opus +9. Con esfuerzo medio casi todos hicieron un juego que
se gana en menos de medio minuto; con esfuerzo máximo los cuatro añadieron una curva de dificultad.

## 🖼️ Capturas

<details>
<summary><b>Esfuerzo máximo</b> (clic para ver)</summary>
<br>
<img src="assets/capturas_max.jpg" alt="Capturas de los 4 juegos en esfuerzo máximo">
</details>

<details>
<summary><b>Esfuerzo medio</b> (clic para ver)</summary>
<br>
<img src="assets/capturas_medio.jpg" alt="Capturas de los 4 juegos en esfuerzo medio">
</details>

## 📝 El prompt

El mismo texto, sin cambios, en las 8 sesiones:

<details>
<summary>Ver el prompt completo</summary>
<blockquote>
<p>Crea un videojuego arcade 2D jugable en un único archivo HTML autocontenido (con CSS y JavaScript en línea, sin dependencias externas).</p>
<p><b>Objetivo y duración:</b></p>
<ul>
<li>La partida debe durar máximo 2 minutos (120 segundos). Incluye un temporizador visible en cuenta regresiva (02:00 a 00:00).</li>
<li>El objetivo es sobrevivir o completar la meta antes de que se agote el tiempo o pierdas todas tus vidas.</li>
</ul>
<p><b>Mecánica principal ("Extracción bajo presión"):</b></p>
<ul>
<li>Controlas una nave/dron con las teclas WASD o flechas (y soporte opcional de ratón/táctil).</li>
<li>En el escenario aparecen núcleos de energía (objetivos) y drones patrulla o campos de peligro (obstáculos).</li>
<li>Recoger un núcleo suma puntos y carga un medidor de extracción (por ejemplo, necesitas 10 núcleos para ganar, o sobrevivir 120 segundos acumulando el máximo puntaje).</li>
<li>Tienes 3 vidas. Chocar con un peligro resta 1 vida, otorga 1.5 segundos de invulnerabilidad temporal (parpadeo visual) y reproduce un efecto de sonido simple generado con Web Audio API (sin archivos externos).</li>
</ul>
<p><b>Requisitos técnicos y de jugabilidad:</b></p>
<ol>
<li>Usa un &lt;canvas&gt; responsivo que se adapte bien a la ventana sin barras de desplazamiento innecesarias.</li>
<li>Incluye estados claros: Pantalla de inicio (con botón "Jugar" e instrucciones breves), HUD en partida (tiempo restante, vidas, núcleos/puntaje) y pantalla de Victoria o Derrota con botón de "Reintentar" inmediato.</li>
<li>Asegúrate de que las colisiones sean justas, el movimiento sea fluido con requestAnimationFrame y delta time, y no haya errores en consola.</li>
<li>Escribe todo el código completo y funcional de principio a fin, sin dejar partes incompletas ni comentarios tipo "// implementar aquí".</li>
</ol>
</blockquote>
</details>

## 📁 Estructura

```
game_extractor/
├── Game - Haiku 5.5 - 1. Medio/     extraccion-bajo-presion.html
├── Game - Haiku 5.5 - 2. Max/       extraccion-bajo-presion.html
├── Game - Sonnet 5.5 - 1. Medio/    extraccion.html
├── Game - Sonnet 5.5 - 2. Max/      extraccion-bajo-presion.html
├── Game - Opus 5.5 - 1. Medio/      extraccion.html
├── Game - Opus 5.5 - 2. Max/        extraccion-bajo-presion.html
├── Game - Fable 5.2 - 1. Medio/     extraccion-bajo-presion.html
├── Game - Fable 5.2 - 2. Max/       extraccion-bajo-presion.html
└── assets/                          GIFs y capturas de este README
```

---

<div align="center">

**¿Cuál jugarías tú primero?** 🎮

Si te gustó, deja una ⭐ en el repo.

</div>
