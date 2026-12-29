# 🎲 D&D Dice Roller

*Un simulador realista de dados 3D para juegos de rol de Dungeons & Dragons*

## Tiradas básicas

Usa los botones **+** y **−** de cada dado (d4, d6, d8, d10, d12, d20) para elegir cuántos quieres lanzar. Pulsa **Tirar** para lanzarlos. El total y los resultados individuales aparecen en el panel flotante de la parte superior del tablero.

Pulsa **Limpiar** para quitar todos los dados del tablero y poner a cero los contadores y el modificador.

## Modificador

Usa el control **Mod.** de la fila inferior para sumar un número positivo o negativo al total. El modificador aparece en el desglose del resultado y se aplica a la suma final.

## Ventaja y Desventaja

Los botones **Ventaja** y **Desventaja** lanzan al instante dos dados d20, sin tener en cuenta los dados que hayas seleccionado.

- **Ventaja:** el valor más alto de los dos cuenta para el total.
- **Desventaja:** el valor más bajo de los dos cuenta para el total.

> Las mismas opciones están disponibles al tirar desde la *Hoja de personaje*.

## d100 – Tirada porcentual

Toca **d100** para hacer una tirada porcentual. Se lanzan dos dados d10: el primero representa las **decenas** (00, 10, 20 … 90) y el segundo las **unidades** (0–9). Los resultados van de 1 a 100. Un doble cero (00 + 0) cuenta como **100**.

## 1 natural y 20 natural

Cuando lanzas **un solo d20**, o una tirada con **Ventaja/Desventaja** (**2d20**), un resultado de **1** o **20** muestra un aviso en pantalla:

- **Nat. 1** – fallo automático.
- **Nat. 20** – crítico o éxito automático.

El aviso desaparece solo tras unos segundos.

## Hoja de personaje 👤

Toca **👤** para abrir la Hoja de personaje. Tiene estas secciones:

**Nombre, Nivel y PG** – Indica el nombre del personaje, su nivel (de 1 a 20) y sus PG/PG máximos.

**Estadísticas básicas** – cambia los valores con **+/−**

- **CA:** indica tu Clase de Armadura.
- **Iniciativa:** indica tu Iniciativa; toca el valor para lanzar un d20 y aplicar el modificador.
- **Velocidad:** indica tu velocidad; toca la etiqueta "Velocidad" para cambiar de tipo (Velocidad, Volar, Trepar, Nadar y Excavar).
- **Perc. Pasiva:** indica tu Percepción Pasiva.
- **Bono Comp.:** se calcula automáticamente según tu nivel y se suma a tus Tiradas de salvación y Habilidades.
- **Dado PG:** elige el tipo de Dado de golpe (d6, d8, d10, d12) y cuántos tienes (como máximo, tantos como tu nivel). Toca el valor para lanzar un dado y sumar el resultado a tus PG.

**Características** – Ajusta tus seis puntuaciones (FUE, DES, CON, INT, SAB, CAR) con los botones **+/−**. Los modificadores se calculan y muestran automáticamente.

**Tiradas de salvación** – Toca el botón con el modificador de cada característica para hacer la tirada de salvación. Marca la casilla inferior para sumar tu Bono de Competencia.

**Habilidades** – Toca el nombre de una habilidad para hacer una prueba con el modificador correspondiente. Usa el botón de la derecha para cambiar la competencia:

- **•** Sin competencia
- **C** Competente
- **E** Experto

**Espacios de conjuro** – Lleva la cuenta de los espacios gastados si tu personaje lanza conjuros.

> Las tiradas de **habilidades**, **salvaciones** e **iniciativa** abren un selector para elegir **Normal**, **Ventaja** o **Desventaja** antes de lanzar los dados.

## Historial de tiradas 📋

Un registro sencillo e intuitivo que muestra tus **últimas 10 tiradas.** Guarda tiradas de todo tipo con el **Total** y los **Detalles**, como el número de dados y el tipo de tirada.

## Tiradas personalizadas 🎲

Toca **🎲** para gestionar tus tiradas guardadas. Ponle un nombre, elige cualquier combinación de dados y un modificador opcional, y toca **+ Añadir tirada** para guardarla. Las tiradas guardadas aparecen en una lista: toca una para lanzarla al instante, o **✕** para borrarla.

## Temas de dados 🎨

Toca 🎨 para cambiar el aspecto de tus dados. Elige un color con el selector y cierra el panel para aplicar los cambios.

## Ajustes de física ⚙️

Toca **⚙️** para ajustar la simulación física. Cada tarjeta cambia de opción al tocarla:

| Ajuste | Opciones |
| --- | --- |
| 📏 Tamaño | **Pequeño / Mediano / Grande** — cambia la escala de todos los dados. |
| 🌑 Gravedad | **Nula / Suave / Normal** — la rapidez con la que caen los dados. |
| 🥌 Fricción | **No / Sí** — controla cuánto agarra la superficie a los dados. |
| 🏀 Rebote | **No / Normal / Alto** — controla la energía con la que rebotan los dados. |
| 💡 Luz | **Tenue / Brillante / Intensa** — intensidad de la luz ambiental de la escena. |
| 🔲 Sombra | **No / Sí** — activa o desactiva las sombras sobre la superficie. |

> Los cambios de física se aplican al cerrar el panel. El motor de dados se reinicia automáticamente.

## Idioma

Usa los botones 🇪🇸 y 🇺🇸 de la parte superior de este panel para cambiar entre español e inglés. Tu elección se recuerda.

## Estado guardado

Todas tus preferencias se guardan automáticamente en el almacenamiento local del navegador: dados seleccionados, modificador, características, competencias, tiradas personalizadas, color de dados, ajustes de física e idioma. Todo se restaura la próxima vez que abras la aplicación.

## Guardar personaje y tiradas personalizadas

Puedes guardar los datos de tu Hoja de personaje y tus Tiradas personalizadas. Para ello, abre 👤 **Hoja de personaje** y usa los botones 💾 / 📁 para exportar o importar los datos. Se guardará un archivo JSON en tu carpeta de Descargas, que podrás cargar más adelante para recuperarlos si los pierdes o los modificas por error.

## Créditos

### MOTOR DE RENDERIZADO

El renderizado 3D de los dados y la simulación física funcionan con **@3d-dice/dice-box**, una biblioteca WebGL de dados de código abierto basada en Babylon.js y Cannon-es.

Creado por **Frank Meeuwissen:**

- [github.com/3d-dice/dice-box](https://github.com/3d-dice/dice-box)
- [fantasticdice.games](https://fantasticdice.games/)

Paquete: `@3d-dice/dice-box v1.1.4` · Licencia: MIT

---

### APLICACIÓN v2.1.5

**D&D Dice Roller** es una webapp complementaria para D&D, gratuita y de código abierto.

Hecha con ❤️ por [**williamwolf92**](https://github.com/williamwolf92/)

[📧 Enviar comentarios](mailto:lamorrongadepapo@gmail.com?subject=DnD%20Dice%20Roller%20feedback)
