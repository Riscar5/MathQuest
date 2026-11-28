# MathQuest · El reino de las mates

Juego de aventura y matemáticas con estilo de RPG: derrota enemigos resolviendo operaciones, crea tu propio Mii, construye aldeas y consigue el tesoro.
*(EN: a fantasy math-adventure RPG made in a single HTML5 file, with Android and Windows builds.)*

## Características
- **50 niveles en 3 reinos:**
  - Niveles 1–10: sumas y restas.
  - Niveles 11–30: tablas de multiplicar.
  - Niveles 31–50: álgebra.
- **Combate por turnos:** elige el resultado correcto para atacar. Hay 7 enemigos con animación y un jefe cada 10 niveles.
- **Dos modos de juego:**
  - Fácil: 3 PV y sin tiempo.
  - Medio: barra de vida que baja con el tiempo y los fallos y se recupera con respuestas rápidas. Gana monedas y entra en el Salón de la fama.
- **Creador de Miis por capas:** piel, peinado, color de pelo, ojos, nariz, boca y ropa. Tiene animación y parpadeo.
- **Aldeas:** una por reino. Muévete tocando o manteniendo pulsado. Crea al Archimago y a sus vecinos con papeles de creación, que ganas al superar niveles.
- **Árbol mágico:** salta a cualquier nivel una vez. Se recarga resolviendo tablas.
- **Salón de la fama** con el nombre de tu personaje y sus monedas.
- **Música y efectos de sonido** con botones para activarlos o quitarlos.
- **Funciona sin conexión.** Guarda el progreso en el dispositivo.

## Cómo jugar
1. Crea tu Mii.
2. Elige un nivel en el mapa.
3. Pulsa el número correcto para atacar al enemigo. Si fallas, te golpea.
4. Toca el plátano 🍌 para recuperar vida.
5. Supera los 50 niveles para abrir el tesoro.

**Controles:** ratón o toque. En Windows, F11 o Alt+Enter para pantalla completa.

## Descargas
Los binarios están en [Releases](https://github.com/TU-USUARIO/mathquest/releases):
- `index.html`: ábrelo en cualquier navegador moderno.
- `MathQuest.apk`: Android 5.0 o superior. Permite instalar apps desconocidas.
- `MathQuest-portable-1.0.0.exe`: Windows 10/11 de 64 bits. Si SmartScreen avisa, pulsa "Más información" y luego "Ejecutar de todos modos".

## Tecnología
- HTML, CSS y JavaScript sin dependencias, en un único archivo.
- Web Audio API para los efectos de sonido.
- Android: actividad con WebView.
- Windows: Electron.

## Estructura
```
index.html          el juego completo
android/            proyecto del APK
windows/            proyecto de Electron
```

## Compilar
- **Windows:** `cd windows && npm install && npx electron-builder --win nsis portable`
- **Android:** el proyecto está en `android/`. Hay que compilarlo con las herramientas del SDK de Android y firmarlo con tu propia clave.

## Créditos y licencias
- Código: [MIT](LICENSE).
- Ilustraciones: generadas con IA (Gemini). Revisa sus términos antes de un uso comercial.
- Música: versión del archivo MIDI propio renderizada con el soundfont FluidR3_GM.
- Fuentes: Cinzel y Fredoka (SIL Open Font License).
