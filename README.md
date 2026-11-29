# Ficha de Diseño — Especificación del Minijuego

| Elemento de Diseño | Especificación del Minijuego |
| :--- | :--- |
| **Nombre de la mecánica** | Golpea al mayor número de topos posibles en VR |
| **Acciones VR** | • **Posicionamiento:** Control de movimiento, aprender a moverse por el entorno VR.<br>• **Agarre (Grab):** Sujeción del mazo con la mano virtual y aprender a controlarla.<br>• **Coordinación ojo-mano y golpeo (Swing / Hit):** Impacto directo con el mazo sobre los topos, observar cómo este golpeo los hace desaparecer y, por tanto, sumar puntos. |
| **Comunicación sin texto** | • **Restricciones espaciales:** El espacio está limitado por una sala cerrada donde los agujeros de los topos focalizan toda la atención en un único punto.<br>• **Señales visuales:** El mazo se encuentra sobre un cofre justo frente al jugador emitiendo un brillo (*Point Light*) que atrae la mirada desde el primer segundo y se apaga automáticamente en el instante en que el jugador lo agarra.<br>• **Señales sonoras:** Se indica mediante un sonido que el contador ha llegado a cero y la partida ha terminado.<br>• **Affordances físicos:** La geometría del mazo incita a que sea agarrado y el movimiento de subir y bajar de los topos sugiere intuitivamente la acción de golpearlos o interactuar de alguna forma con ellos. |
| **Recompensa y feedback inmediato** | • **Feedback sensorial al golpear:** Confirmación sonora inmediata al impactar al topo y desaparición del topo indicando que ha sido golpeado.<br>• **Recompensa acumulativa:** Cada impacto suma puntos (monedas) y en tiempo real se puede ver en el marcador, lo que motiva al jugador a tratar de superarse a sí mismo haciendo mayor puntuación que la anterior. |
| **Duración estimada** | 3 minutos aproximadamente, de 3 rondas rápidas de 60s. |
| **Paso de tutorial – Experiencia principal** | El paso del tutorial al juego ocurre de forma natural. Nada más entrar te encuentras delante el martillo brillando, que incita al jugador a cogerlo; una vez lo agarras, la luz se apaga y los topos suben y bajan de la madriguera. En la ronda de 60 segundos, el jugador tiene tiempo de aprender a moverse por el entorno, aprender a golpear a los topos y observar cómo su puntuación se acumula. Tras haber aprendido todo esto, en las próximas rondas el jugador estará centrado en hacer puntos, ya que ya habrá dominado y aprendido a controlar las mecánicas. |

---

## Controles

* **Movimiento jugador:** `WASD` *(recomendable subir velocidad en simulador a gusto propio, preferiblemente entre 5 y 7)*
* **Agarrar / Soltar objeto:** Doble clic rueda central ratón
* **Mover cámara:** Clic derecho

---

## Créditos — Recursos Utilizados

**Fuente:** Fab

* **Modelos 3D topos, martillos, texture atlas**
  * **Autor:** Zekirak
  * **Licencia:** Estándar de Fab (CC-BY)
* **Audio monedas, fin de partida**
  * **Autor:** DayDream Sound
  * **Licencia:** Estándar de Fab (CC-BY)
* **Texturas tierra**
  * **Autor:** Quixel Megascans
  * **Licencia:** Estándar de Fab (CC-BY)
