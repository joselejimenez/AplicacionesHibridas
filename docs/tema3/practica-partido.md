# Práctica Tema 3 · Valora el partido

!!! abstract "Datos de la práctica"
    - **Individual**, para practicar en casa o en clase. No es evaluable.
    - **Es igual que la Parte 1 del examen** (Mi COAC), pero con otra temática y sin las guías del tema.
    - **Todo va en un único fichero:** `lib/main.dart`.
    - **Tiempo orientativo:** 1 h 30 min, el mismo que en el examen.

Vas a hacer una app para puntuar la actuación de cada jugador del **CD Bahía** en el último partido, ver la media del equipo y elegir al mejor jugador del partido (el **MVP**).

!!! tip "Cómo practicar"
    Intenta hacerla **sin mirar los apuntes**, con el reloj puesto. Si te atascas en una parte, consulta el apartado del tema que corresponde y sigue. Al final, compara tu nota con la rúbrica.

## Cómo empezar

Crea un proyecto nuevo:

```bash
flutter create valora_partido
```

```bash
cd valora_partido
```

```bash
code .
```

Sustituye **todo** el contenido de `lib/main.dart` por este código de partida y arranca la app:

```bash
flutter run -d windows
```

Si ves «Hay 8 jugadores. Empieza por la Parte 1», ya puedes empezar.

??? example "Código de partida (`lib/main.dart`)"

    ```dart
    import 'package:flutter/material.dart';

    // Práctica Tema 3 · «Valora el partido»
    // Todo el ejercicio va en este fichero.

    // ─────────────── DATOS (no hace falta tocarlos) ───────────────
    class Jugador {
      const Jugador({
        required this.nombre,
        required this.posicion,
        required this.dorsal,
        required this.goles,
      });

      final String nombre;
      final String posicion; // 'Portero', 'Defensa', 'Centrocampista' o 'Delantero'
      final int dorsal;
      final int goles; // goles marcados en el partido
    }

    const jugadores = [
      Jugador(nombre: 'Rubén Caleta', posicion: 'Portero', dorsal: 1, goles: 0),
      Jugador(nombre: 'Íker Santa María', posicion: 'Defensa', dorsal: 4, goles: 0),
      Jugador(nombre: 'Moha Puntales', posicion: 'Defensa', dorsal: 5, goles: 1),
      Jugador(nombre: 'Dani Viña', posicion: 'Centrocampista', dorsal: 8, goles: 0),
      Jugador(nombre: 'Álex Cortadura', posicion: 'Centrocampista', dorsal: 10, goles: 1),
      Jugador(nombre: 'Lucas Bahía', posicion: 'Centrocampista', dorsal: 14, goles: 0),
      Jugador(nombre: 'Sergio Levante', posicion: 'Delantero', dorsal: 9, goles: 2),
      Jugador(nombre: 'Nico Victoria', posicion: 'Delantero', dorsal: 11, goles: 0),
    ];

    // ─────────────── TU APP ───────────────
    void main() => runApp(const MaterialApp(home: Puntuaciones()));

    class Puntuaciones extends StatelessWidget {
      const Puntuaciones({super.key});

      @override
      Widget build(BuildContext context) {
        return Scaffold(
          appBar: AppBar(title: const Text('CD Bahía')),
          body: Center(
            child: Text('Hay ${jugadores.length} jugadores. Empieza por la Parte 1.'),
          ),
        );
      }
    }
    ```

## Parte 1 · La plantilla (2 p)

La pantalla principal se llama `Puntuaciones` y tiene un `AppBar` con el título **CD Bahía**.

El cuerpo muestra todos los jugadores con un `ListView.builder`. Cada fila es un `ListTile` con un icono a la izquierda (por ejemplo, `Icons.sports_soccer`), el **nombre** del jugador y, como subtítulo, su **dorsal y posición** (`10 · Centrocampista`).

## Parte 2 · Estrellas (2,5 p)

Crea un widget `Estrellas` que reciba un `valor` (de 0 a 5) y una función `alCambiar`. Pinta cinco `IconButton` con estrellas: llenas hasta el valor y vacías el resto. Al pulsar una, llama a `alCambiar` con su número.

Crea un widget `FichaJugador` para cada fila: muestra el nombre y, debajo, las estrellas.

Las notas las guarda la pantalla `Puntuaciones` (una por jugador, empiezan en 0). Al pulsar una estrella, la nota de ese jugador cambia y se redibuja.

## Parte 3 · La media del equipo (1,5 p)

El título del `AppBar` muestra la media de todas las notas con un decimal: **CD Bahía · Media: 3.4 ⭐**. Se actualiza sola al pulsar estrellas.

## Parte 4 · Ficha del jugador (2,5 p)

Al tocar una fila se abre una pantalla nueva, `Detalle` (un widget más dentro de `main.dart`).

Recibe el jugador y su nota, y muestra: el **nombre** en el `AppBar`, y en el cuerpo el **dorsal**, la **posición**, los **goles** del partido y **Tu nota: 4 ⭐**.

Un botón **Volver** regresa a la lista (también se puede volver con la flecha).

## Parte 5 · El MVP (1,5 p)

En el detalle, un botón **Elegir MVP** vuelve a la lista devolviendo `true`.

En la lista, el MVP muestra a la izquierda un trofeo dorado (`Icons.emoji_events`, color `Colors.amber`) en lugar del icono normal. **Solo puede haber un MVP:** si eliges a otro, el anterior vuelve a su icono normal. Si se vuelve con **Volver** o con la flecha, no cambia nada.

!!! info "La diferencia con el examen"
    En Mi COAC podías tener varias favoritas. Aquí solo hay un MVP: piensa qué tipo de dato necesitas guardar en `Puntuaciones` para eso.

## Ampliación · Pestañas (+1 p)

Solo si has terminado lo anterior. Añade abajo una `NavigationBar` con dos destinos, **Plantilla** y **Goleadores**: la segunda muestra solo los jugadores que han marcado algún gol, ordenados de más a menos goles, o el texto **Nadie ha marcado** si no hay ninguno. La nota de esta parte no pasa de 10.

## Rúbrica

Es la misma que la del examen. Úsala para corregirte.

| Parte | Qué se mira | Puntos |
|---|---|---|
| 1 · La plantilla | `AppBar` con el título | 0,5 |
| | `ListView.builder` con todos los jugadores | 1 |
| | `ListTile` con icono, nombre y subtítulo con dorsal y posición | 0,5 |
| 2 · Estrellas | `Estrellas` recibe `valor` y `alCambiar` | 0,75 |
| | Cinco estrellas con un bucle, llenas hasta el valor | 0,5 |
| | `FichaJugador` recibe los datos y pasa la función a las estrellas | 0,5 |
| | Las notas están en `Puntuaciones` y cambian con `setState` | 0,75 |
| 3 · La media | Cálculo correcto de la media | 1 |
| | Se muestra con un decimal en el `AppBar` y se actualiza | 0,5 |
| 4 · Ficha del jugador | `Detalle` recibe el jugador y la nota por el constructor | 0,5 |
| | `Navigator.push` con `MaterialPageRoute` pasando los datos | 0,75 |
| | Muestra nombre, dorsal, posición, goles y la nota | 0,75 |
| | Botón **Volver** con `Navigator.pop` | 0,5 |
| 5 · El MVP | `Navigator.pop(context, true)` en el botón | 0,5 |
| | `await Navigator.push<bool>` y comprobar `== true` | 0,5 |
| | Se guarda en `Puntuaciones`, solo uno, y se ve el trofeo | 0,5 |
| Ampliación | Pestañas, filtro de goleadores ordenado y texto si no hay | +1 |

!!! warning "Si no compila"
    Como en el examen: si la app no arranca, cada parte vale como máximo el 75 % de lo que esté bien orientado. Comprueba que arranca antes de dar la práctica por terminada.
