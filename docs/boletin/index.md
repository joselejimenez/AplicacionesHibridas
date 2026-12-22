# Boletín de repaso

!!! abstract "Datos del boletín"
    - **Individual**, en casa. **Entrega:** domingo 10 de enero de 2027, 23:59.
    - **Acepta la tarea en Classroom50:** [boletin-repaso](https://classroom50.org/IES-Rafael-Alberti/aplicaciones-hibridas/assignments/boletin-repaso/accept). Se crea tu repositorio con los ficheros de partida de cada ejercicio.
    - **En Moodle** entrega la URL de tu repositorio (tarea «Tema 03. Boletín de repaso»).

**10 ejercicios tipo examen**, más cortos que la Parte 1 del examen pero con su misma dificultad, para repasar lo que hemos visto y adelantar lo que viene.

- Los ejercicios **1 a 8** repasan lo que ya hemos visto: Dart, widgets, listas, estado, comunicación entre widgets, navegación y `provider`.
- Los ejercicios **9 y 10** son de **conceptos nuevos**: formularios con validación, tema oscuro y diseño adaptable. Están en el Tema 3 de la web, apartados 9 y 10. A ver si eres capaz de adelantarte.
- Cada ejercicio vale **1 punto**. Cada uno indica qué se mira para puntuarlo.
- Se trabaja **en casa** y de forma **individual**. Puedes consultar los apuntes de la web y la documentación oficial de Flutter. **No se permite usar IA ni copiar código de compañeros.**

## La regla más importante: un commit cada 15 minutos

!!! danger "Commit y push cada 15 minutos como máximo"
    Mientras trabajas, haz **un commit y un push cada 15 minutos como máximo**, aunque el ejercicio esté a medias. El profesor revisa el **historial** de commits.

```
git add .
```

```
git commit -m "Ej3: la fila ya tiene el dorsal y el nombre"
```

```
git push
```

**Un ejercicio que aparezca entero en un solo commit, o con saltos de muchas líneas de golpe, no se puntúa.** En caso de duda, el profesor te pedirá que lo expliques en clase.

En el mensaje de cada commit, pon el número de ejercicio y lo que has hecho (`Ej5: botones +1 +2 +3`, `Ej5: no baja de 0`…).

## Cómo empezar

1. Clona tu repositorio (la URL está en el botón verde **Code**):

   ```
   git clone URL-DE-TU-REPOSITORIO
   ```

2. Entra en la carpeta:

   ```
   cd NOMBRE-DE-LA-CARPETA
   ```

3. Genera las carpetas de Flutter. No toca los ficheros de `lib/`. Cambia `tusiniciales` por tus iniciales en minúscula, sin tildes ni ñ (por ejemplo, `boletin_repaso_jajr`):

   ```
   flutter create --project-name boletin_repaso_tusiniciales .
   ```

4. Descarga los paquetes (`provider` para el ejercicio 8):

   ```
   flutter pub get
   ```

5. Abre el proyecto:

   ```
   code .
   ```

**Cada ejercicio es un fichero independiente** de `lib/` con su propio `main()`. No hace falta importar nada de otro fichero.

- Los ejercicios 1 y 2 son de **consola**:

  ```
  dart run lib/ej01.dart
  ```

- Los ejercicios 3 a 10 son **apps Flutter**. Se arrancan indicando el fichero con `-t`:

  ```
  flutter run -d windows -t lib/ej03.dart
  ```

Si te cuesta escribir `-t lib/ej03.dart` cada vez: en VS Code, abre el fichero y pulsa **Run** encima de `main()`.

---

## Ejercicio 1 · Liga de baloncesto (Dart, consola)

En `lib/ej01.dart` tienes los equipos de una liga de baloncesto.

1. En la clase `Equipo`, añade tres *getters*:
   - `partidos`: ganados + perdidos.
   - `porcentaje`: porcentaje de victorias, de 0 a 100.
   - `diferencia`: puntos a favor − puntos en contra.
2. Escribe `List<Equipo> clasificacion(List<Equipo> equipos)`. Devuelve **una copia** ordenada por partidos ganados, de más a menos. Si dos equipos tienen las mismas victorias, va antes el de mayor diferencia de puntos. La lista original no debe cambiar.
3. En `main`, imprime la clasificación con este formato, con el porcentaje con un decimal:

   ```
   1. Bahía Basket       9-3  75.0 %  (+96)
   ```

4. Imprime después, con `where`, los equipos que ganan **más de la mitad** de sus partidos.

**Se mira:** los *getters* (0,3) · ordenar con desempate sin tocar la lista original (0,4) · el formato y el filtro (0,3).

## Ejercicio 2 · Resultados en directo (Dart, consola, asincronía)

En `lib/ej02.dart`, la función `consultarMarcador` simula que pide un resultado a un servidor: tarda un segundo y lanza una excepción si el partido está aplazado.

1. Escribe `main` como `async`. Recorre la lista `partidos` y, para cada uno, espera su marcador con `await`. Imprime cada resultado así: `Cádiz - Xerez: 1-2`.
2. Si un partido lanza la excepción, imprime `Cádiz - Sevilla: APLAZADO` y **sigue con los demás**: el programa no puede pararse.
3. Al final, imprime `Consultados 4 de 5 partidos` y el total de goles de los partidos consultados.
4. Al final del fichero, en un comentario, responde: ¿cuánto tarda el programa en total? ¿Qué cambiaría si usaras `Future.wait` con todos los partidos a la vez?

**Se mira:** `async`/`await` bien usados (0,3) · el `try`/`catch` dentro del bucle (0,3) · el recuento y el total (0,2) · la respuesta razonada del comentario (0,2).

## Ejercicio 3 · El cromo del jugador (layout)

En `lib/ej03.dart`, crea un widget `Cromo` que reciba un `Jugador` y dibuje una tarjeta como esta:

```
┌─────────────────────────────────────────┐
│ (10)  Álex Cortadura                  ⚽ │
│       Centrocampista                    │
│ ─────────────────────────────────────── │
│   Partidos        Goles      Asistencias│
│      18             7             9     │
└─────────────────────────────────────────┘
```

- Un `Container` con margen, relleno, bordes redondeados y un color de fondo suave.
- Arriba, una `Row`: un `CircleAvatar` con el dorsal, una `Expanded` con el nombre en negrita y la posición debajo, y un icono a la derecha.
- Abajo, tres columnas de estadísticas repartidas con `Expanded`.
- La pantalla muestra **los tres jugadores** del fichero, uno debajo de otro.
- Si estrechas la ventana, **no puede salir la franja amarilla**: los nombres largos se cortan con `...` (`overflow: TextOverflow.ellipsis`).

**Se mira:** `Cromo` recibe el jugador por el constructor (0,2) · la fila de arriba con `Expanded` (0,3) · las estadísticas repartidas (0,2) · sin desbordamiento al estrechar (0,3).

## Ejercicio 4 · Las etapas de la Vuelta (listas)

En `lib/ej04.dart` tienes las etapas de una vuelta ciclista que pasa por la provincia de Cádiz.

- Muestra las etapas con un `ListView.separated`. Cada fila es un `ListTile`:
  - **Izquierda:** un icono según el tipo de etapa, con un `switch`: llana (`Icons.directions_bike`), montaña (`Icons.terrain`) o contrarreloj (`Icons.timer`).
  - **Título:** `Etapa 3 · Ubrique → Grazalema`.
  - **Subtítulo:** `42 km · Montaña`.
- Las etapas de **montaña** muestran el título en **negrita** y el icono en marrón.
- El `AppBar` muestra el total de kilómetros de la vuelta, calculado con `fold`: **La Vuelta · 712 km**.
- Al tocar una etapa sale un `SnackBar` con `Etapa 3: 42 km de montaña`.

**Se mira:** `ListView.separated` con todas las etapas (0,3) · el icono con `switch` y el estilo de las de montaña (0,3) · el total con `fold` (0,2) · el `SnackBar` (0,2).

## Ejercicio 5 · Marcador de baloncesto (estado local)

En `lib/ej05.dart`, haz un marcador para un partido entre **Bahía Basket** y **Club Náutico**.

- Para cada equipo: su nombre, sus puntos en grande y tres botones: **+1**, **+2** y **+3**.
- Un botón **−1** por equipo para corregir errores. **Los puntos nunca bajan de 0.**
- El equipo que va ganando muestra sus puntos **en verde**. Si van empatados, los dos en gris.
- Debajo, el cuarto: **Cuarto 1**. Un botón **Siguiente cuarto** lo sube hasta el 4. En el cuarto 4 el botón queda **desactivado** (`onPressed: null`).
- Un botón **Reiniciar** lo pone todo a 0 y vuelve al cuarto 1.

**Se mira:** `StatefulWidget` con `setState` (0,3) · nunca baja de 0 (0,2) · el color del que gana (0,2) · los cuartos con el botón desactivado (0,2) · reiniciar (0,1).

## Ejercicio 6 · Campeonato de surf (comunicación entre widgets)

En `lib/ej06.dart` tienes los surfistas de un campeonato en la playa de Santa María del Mar.

- Crea un widget `Marcador` que reciba un `valor` (de 0 a 10) y una función `alCambiar`. Muestra un botón **−**, el número y un botón **+**. Al pulsar, llama a `alCambiar` con el valor nuevo, **sin bajar de 0 ni pasar de 10**. Los botones se desactivan en los extremos.
- Crea un widget `FichaSurfista` para cada fila: muestra el nombre y la tabla y, a la derecha, el `Marcador`.
- La pantalla `Campeonato` guarda las notas de todos (empiezan en 0) y el `AppBar` muestra al **líder**: **Líder: Lucía Cortadura (8)**. Si todos tienen 0, muestra **Aún no hay puntuaciones**.

**Se mira:** `Marcador` con `valor` y `alCambiar` y los límites (0,3) · `FichaSurfista` pasa la función hacia abajo (0,2) · las notas en el padre con `setState` (0,3) · el líder en el `AppBar` (0,2).

## Ejercicio 7 · La convocatoria (navegación)

En `lib/ej07.dart` tienes la plantilla de un equipo de balonmano. El entrenador solo puede convocar a **7** jugadores.

- La lista muestra a todos los jugadores. Al tocar uno, se abre `Detalle` con su nombre, dorsal, posición y goles de la temporada.
- `Detalle` tiene dos botones: **Convocar**, que vuelve devolviendo `true`, y **Descartar**, que vuelve devolviendo `false`. Con la flecha de atrás no cambia nada.
- En la lista, los convocados llevan a la izquierda un check verde y los descartados una cruz roja. Los que aún no se han decidido llevan su icono normal.
- El `AppBar` muestra **Convocados: 3 / 7**.
- Si ya hay 7 convocados, el botón **Convocar** del detalle sale **desactivado**. Pásale a `Detalle` lo que necesite para saberlo.

**Se mira:** `Detalle` recibe los datos por el constructor (0,2) · `await Navigator.push<bool>` y distinguir `true`, `false` y `null` (0,3) · los iconos y el contador (0,3) · el límite de 7 (0,2).

## Ejercicio 8 · Mi equipo fantasy (`provider`)

En `lib/ej08.dart` tienes el mercado de jugadores de una liga fantasy. Tienes un **presupuesto de 100 millones**.

- Crea una clase `MiEquipo extends ChangeNotifier` con el presupuesto que queda y la lista de jugadores fichados. Métodos `fichar(jugador)` y `vender(jugador)`, que llaman a `notifyListeners()`.
- La app tiene dos pestañas con una `NavigationBar`:
  - **Mercado:** todos los jugadores con su precio y un botón **Fichar**. El botón queda desactivado si ya lo has fichado o si no te llega el presupuesto.
  - **Mi equipo:** los fichados con un botón **Vender**, que devuelve el dinero. Si no hay ninguno, muestra **Todavía no has fichado a nadie**.
- En las **dos** pestañas, el `AppBar` muestra lo que queda: **Presupuesto: 37 M**.

**Se mira:** la clase con `ChangeNotifier` y `notifyListeners` (0,3) · `ChangeNotifierProvider` por encima de la app (0,2) · `watch` para mostrar y `read` en los botones (0,3) · el botón desactivado y la pestaña vacía (0,2).

## Ejercicio 9 · Inscripción en la carrera popular (formularios · NUEVO)

Este ejercicio es de contenido nuevo: está en el **Tema 3, apartado 9**.

En `lib/ej09.dart`, haz el formulario de inscripción de la **Carrera Popular Cádiz–San Fernando**:

- **Nombre:** obligatorio, mínimo 3 letras.
- **Edad:** un número entero entre 16 y 90, con teclado numérico. Si escriben letras, el error es **Escribe un número**.
- **Email:** con formato válido.
- **Distancia:** un desplegable con **5 km**, **10 km** y **Media maratón**.
- **Acepto el reglamento:** una casilla obligatoria.

Al pulsar **Inscribirme**:

- Si algo falla, se ven los errores debajo de cada campo.
- Para la **media maratón** hay que tener al menos **18 años**. Si no, el error sale en el campo de la edad.
- Si todo está bien, se asigna el **siguiente dorsal** (1, 2, 3…), sale un `SnackBar` con **Dorsal 3 para Ana (10 km)**, el formulario se vacía y la persona se añade a una lista de inscritos debajo del formulario.
- Los `TextEditingController` se liberan en `dispose`.

**Se mira:** `Form` con `GlobalKey` y `validate()` (0,3) · los `validator` de cada campo (0,3) · la regla de la media maratón (0,2) · el dorsal, el `SnackBar`, vaciar el formulario y la lista (0,2).

## Ejercicio 10 · Medallero de natación (tema y diseño adaptable · NUEVO)

Este ejercicio es de contenido nuevo: está en el **Tema 3, apartado 10**.

En `lib/ej10.dart` tienes los resultados de un campeonato de natación.

- La app tiene **tema claro y tema oscuro**. Un `Switch` en el `AppBar` cambia entre los dos mientras la app está abierta.
- **No uses colores fijos** (`Colors.blue`…) en las tarjetas: usa los del tema (`Theme.of(context).colorScheme`). Así se ven bien en los dos modos.
- Con `LayoutBuilder`:
  - Si la ventana mide **menos de 600** de ancho, los resultados se ven en una **lista**.
  - Entre **600 y 1000**, en una **cuadrícula de 2 columnas**.
  - **A partir de 1000**, en **3 columnas**.
- Cada resultado muestra la prueba, el nadador, el tiempo y un icono de medalla. El oro, la plata y el bronce se distinguen por el texto o por el icono, no solo por el color.

Pruébalo estrechando y ensanchando la ventana de Windows.

**Se mira:** tema claro y oscuro con el `Switch` (0,3) · colores del tema, sin colores fijos (0,2) · `LayoutBuilder` con los tres tamaños (0,4) · la tarjeta reutilizada en la lista y en la cuadrícula (0,1).

---

## Resumen de la entrega

| Qué | Cómo |
|---|---|
| Dónde | En este repositorio, **haciendo push** |
| Cuándo | Commits **cada 15 minutos como máximo** mientras trabajas |
| Fecha límite | La que diga la tarea de Moodle. Lo que no esté subido entonces no cuenta |
| Si no compila | Ese ejercicio vale como máximo el **75 %** de lo que esté bien orientado |
| IA o copia | El ejercicio no se puntúa y puede pedirse una explicación en clase |
