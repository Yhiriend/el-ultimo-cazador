# Guía de producción con IA


- **Ficha visual fija de Nahu**: mismo peinado, la marca en la muñeca y la misma ropa, a la que se suman los objetos que va ganando. Hay que mantener la coherencia del personaje entre clips; es lo más difícil en video con IA.
- **Paleta de color por zona**: verde cálido en Kaywa, gris azulado en el Bosque Oscuro, dorado en la playa, blanco frío en la montaña, rojo en el desierto y azul neón en la nave. Ayuda a que cada episodio se reconozca de un vistazo.
- **Recursos de serie**: un sonido o frase de cierre recurrente y un contador visible en la portada ("Ep. 7/22") para que quieran ver la serie completa.
- **Ventanas del sistema: se añaden en edición, no con la IA de video.** Los generadores de video deforman el texto, así que las ventanas se hacen con plantillas en CapCut o After Effects. Reglas:
  - **Un solo estilo siempre**: holograma cian translúcido con borde de espiral y fuente legible. **Única excepción:** la ventana de alerta `⚠ DETECTADO` (Ep. 19), con el mismo diseño pero en **rojo**.
  - **Máximo 3 líneas** y **2 a 3 segundos** en pantalla.
  - **En el tercio superior del video**, lejos de los botones de la derecha y del texto inferior de TikTok, Reels y Shorts.
  - **Máximo 1 o 2 ventanas por episodio** para que no tapen la historia.
  - **Indicadores aparte:** la barra de vida y el contador `AGUA DEL OJO x/5` no son ventanas. Son una sola línea, sin marco, en una esquina del tercio superior, y aparecen solo cuando cambian. No cuentan para el máximo de 2 ventanas.
  - **Un sonido propio** (un "ding" suave, y uno distinto para los títulos o logros). Se vuelve la marca sonora de la serie.
- **Cómo se mezclan las voces** (lo que elegiste):
  - **Voz en off de Nahu** (monólogo interior, en presente): sirve para avanzar rápido y para los ganchos.
  - **Diálogos en escena**: para los momentos con emoción (padre, madre, Ilka, Borak).
  - **Ventanas del sistema en silencio**: solo texto y sonido. **El sistema no tiene voz hasta el Ep. 22**, y por eso el final pega tan fuerte.
- **Etiquetar como contenido generado con IA** en TikTok, YouTube y Meta, y que cada episodio tenga narrativa original (no plantillas repetidas) para no chocar con la política de contenido "inauténtico" de YouTube.

---

## Herramientas y flujo de trabajo (✅ decidido el 06/12/2026)

| Paso | Herramienta | Qué se hace |
|---|---|---|
| Estilo | — | **Cinemática de videojuego**: 3D semirrealista (ver [biblia visual](biblia-visual.md)) |
| 1. Referencias | Muse Image (u otro generador de imagen) | Hojas de referencia de cada personaje y objeto clave; se guardan y se reutilizan siempre |
| 2. Imagen clave | Muse Image | El primer fotograma de cada plano, con los bloques de la biblia |
| 3. Video | **Muse Video** (Meta) | Un clip por plano, a partir de la imagen clave si Muse lo admite; sonido de ambiente y efectos |
| 4. Voces | **ElevenLabs** | Una voz fija por personaje (ver [voces.md](voces.md)), una toma por frase |
| 5. Montaje | CapCut o After Effects | Clips, voces, ventanas, indicadores, subtítulos y contador `Ep. X/22` |

**Reglas para escribir prompts de Muse Video** (según guías de terceros; confirmar en el piloto):
- **Un plano y una acción principal por prompt.** Varias escenas en un mismo prompt dan malos resultados.
- **Orden de las capas:** encuadre → personaje (bloque fijo) → acción → lugar → cámara → luz y paleta → sonido → estilo → formato.
- **El formato se escribe en palabras** al final (`Vertical portrait format, nine by sixteen.`), sin parámetros ni números raros.
- **El sonido que se pide a Muse es solo ambiente y efectos** (`no music, no voices`). Las voces y la música se ponen en el montaje.
- **Prompts en inglés**, explicaciones en español.

**Organización de los prompts:** un archivo por episodio en [prompts/parte-1/](prompts/parte-1/). El primero, [ep01.md](prompts/parte-1/ep01.md), es el **piloto**: al terminarlo se rellena su tabla de resultados y se ajustan la biblia y estas reglas antes de seguir con el resto.
