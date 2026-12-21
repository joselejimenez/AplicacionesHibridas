# Práctica Tema 3 · Encuentra los fallos

!!! abstract "Datos de la práctica"
    - **Individual**, para practicar en casa o en clase. No es evaluable.
    - **Tiempo orientativo:** 1 hora.
    - Repasa todo el Tema 3: widgets con parámetros, listas, estado con `setState`, navegación y devolver datos con `Navigator.pop`.

El **Club Pádel Bahía** encargó una app para su ranking de parejas, pero quien la hizo la dejó llena de errores. Te toca arreglarla.

La app tiene **12 fallos** metidos a propósito:

- **Algunos no dejan compilar.** VS Code los marca en rojo.
- **Otros compilan, pero la app hace algo distinto de lo que debería.** Para esos tienes que probar la app y comparar con lo que se pide abajo.

## Cómo empezar

Crea un proyecto nuevo:

```bash
flutter create padel_bahia
```

```bash
cd padel_bahia
```

```bash
code .
```

Sustituye **todo** el contenido de `lib/main.dart` por el código de abajo. Al principio no arrancará: los primeros fallos que tienes que arreglar son los que salen en rojo.

```bash
flutter run -d windows
```

??? example "Código con fallos (`lib/main.dart`)"

    ```dart
    import 'package:flutter/material.dart';

    // Práctica Tema 3 · «Encuentra los fallos» · Club de pádel
    // Esta app tiene 12 fallos escondidos. Encuéntralos y arréglalos.

    // ─────────────── DATOS ───────────────
    class Pareja {
      const Pareja({
        required this.nombre,
        required this.jugadores,
        required this.victorias,
        required this.derrotas,
      });

      final String nombre;
      final String jugadores;
      final int victorias;
      final int derrotas;
    }

    const parejas = [
      Pareja(nombre: 'Los Bandejas', jugadores: 'Ana y Lucía', victorias: 9, derrotas: 3),
      Pareja(nombre: 'Víbora Team', jugadores: 'Marcos y Pablo', victorias: 7, derrotas: 5),
      Pareja(nombre: 'Globo y Remate', jugadores: 'Carmen y Rocío', victorias: 6, derrotas: 6),
      Pareja(nombre: 'Por Tres', jugadores: 'Javi y Manu', victorias: 4, derrotas: 8),
      Pareja(nombre: 'La Pared', jugadores: 'Sara y Elena', victorias: 8, derrotas: 4),
      Pareja(nombre: 'Chiquita Power', jugadores: 'Hugo y Adrián', victorias: 2, derrotas: 10),
    ];

    // ─────────────── APP ───────────────
    void main() => runApp(const MaterialApp(home: Ranking()));

    class Pelotas extends StatelessWidget {
      const Pelotas({super.key, this.valor, required this.alCambiar});

      final int valor;
      final ValueChanged<int> alCambiar;

      @override
      Widget build(BuildContext context) {
        return Row(
          mainAxisSize: MainAxisSize.min,
          children: [
            for (var i = 1; i < 5; i++)
              IconButton(
                onPressed: () => alCambiar(i),
                icon: Icon(
                  Icons.sports_tennis,
                  color: i <= valor ? Colors.green : Colors.grey,
                ),
              ),
          ],
        );
      }
    }

    class FichaPareja extends StatelessWidget {
      const FichaPareja({
        super.key,
        required this.pareja,
        required this.valoracion,
        required this.reservada,
        required this.alCambiar,
        required this.alTocar,
      });

      final Pareja pareja;
      final int valoracion;
      final bool reservada;
      final ValueChanged<int> alCambiar;
      final VoidCallback alTocar;

      @override
      Widget build(BuildContext context) {
        ListTile(
          leading: Icon(
            reservada ? Icons.event_available : Icons.sports_tennis,
            color: reservada ? Colors.green : null,
          ),
          title: Text(pareja.nombre),
          subtitle: Pelotas(valor: valoracion, alCambiar: alCambiar),
          trailing: Text('${porcentaje(pareja)} %'),
          onTap: alTocar,
        );
      }
    }

    // Porcentaje de partidos ganados, sin decimales.
    String porcentaje(Pareja p) {
      final partidos = p.victorias + p.derrotas;
      return (p.victorias / p.derrotas * 100).toStringAsFixed(0);
    }

    class Ranking extends StatefulWidget {
      const Ranking({super.key});

      @override
      State<Ranking> createState() => _RankingState();
    }

    class _RankingState extends State<Ranking> {
      final _valoraciones = List.filled(parejas.length, 0);
      final _reservadas = <int>{};

      double get _media =>
          _valoraciones.reduce((a, b) => a + b) / 4;

      Future<void> _abrir(int i) async {
        final reservada = Navigator.push<bool>(
          context,
          MaterialPageRoute(
            builder: (context) =>
                Detalle(pareja: parejas[i], valoracion: 0),
          ),
        );
        if (reservada == true) {
          setState(() => _reservadas.add(i));
        }
      }

      @override
      Widget build(BuildContext context) {
        return Scaffold(
          appBar: AppBar(
            title: const Text('Club Pádel Bahía · Media: ${_media.toStringAsFixed(1)}'),
          ),
          body: ListView.builder(
            itemCount: parejas.length,
            itemBuilder: (context, i) => FichaPareja(
              pareja: parejas[i],
              valoracion: _valoraciones[i],
              reservada: _reservadas.contains(i),
              alCambiar: (n) => _valoraciones[i] = n,
              alTocar: () => _abrir(i),
            ),
          ),
        );
      }
    }

    class Detalle extends StatelessWidget {
      const Detalle({super.key, required this.pareja, required this.valoracion});

      final Pareja pareja;
      final int valoracion;

      @override
      Widget build(BuildContext context) {
        return Scaffold(
          appBar: AppBar(title: Text(pareja.nombre)),
          body: Center(
            child: Column(
              mainAxisSize: MainAxisSize.min,
              children: [
                const Icon(Icons.sports_tennis, size: 48),
                const SizedBox(height: 16),
                Text(pareja.nombre, style: const TextStyle(fontSize: 20)),
                const SizedBox(height: 8),
                Text(pareja.victorias + ' victorias · ${pareja.derrotas} derrotas'),
                Text('Gana el ${porcentaje(pareja)} % de sus partidos'),
                const SizedBox(height: 8),
                Text('Tu valoración: $valoracion de 5'),
                const SizedBox(height: 24),
                FilledButton.icon(
                  onPressed: () => Navigator.pop(context),
                  icon: const Icon(Icons.event_available),
                  label: const Text('Reservar pista'),
                ),
                TextButton(
                  onPressed: () => Navigator.pop(context),
                  child: const Text('Volver'),
                ),
              ],
            ),
          ),
        );
      }
    }
    ```

## Lo que tiene que hacer la app

Cuando esté arreglada, la app tiene que funcionar así:

1. **La lista.** La pantalla `Ranking` muestra las 6 parejas. Cada fila tiene un icono de pádel a la izquierda, el nombre de la pareja, debajo las pelotas para valorarla y, a la derecha, el **porcentaje de partidos ganados** (por ejemplo, Los Bandejas ganó 9 de 12 partidos: **75 %**).
2. **Las pelotas.** Hay **cinco** pelotas. Al pulsar una, la valoración de esa pareja pasa a ese número y se ven en verde las pelotas hasta ese valor. La valoración no se pierde al pulsar otra pareja.
3. **La media.** El título muestra la media de las valoraciones de **todas** las parejas con un decimal: **Club Pádel Bahía · Media: 2.5**. Se actualiza sola al pulsar pelotas.
4. **El detalle.** Al tocar una fila se abre `Detalle`, que muestra el nombre de la pareja arriba y, en el cuerpo, los **nombres de los jugadores**, las victorias y derrotas, el porcentaje de victorias y **la valoración que le has dado** en la lista.
5. **Reservar pista.** El botón **Reservar pista** vuelve a la lista devolviendo `true`, y esa pareja pasa a mostrar a la izquierda un calendario verde (`Icons.event_available`). Con **Volver** o con la flecha no cambia nada.

## Qué tienes que entregar

Además del código arreglado, rellena esta tabla con los 12 fallos:

| Nº | Línea | Qué estaba mal | Cómo lo has arreglado | ¿Impedía compilar? |
|---|---|---|---|---|
| 1 | | | | Sí / No |
| … | | | | |

!!! tip "Cómo buscarlos"
    1. Empieza por los que salen **en rojo**: hasta que no estén arreglados, la app no arranca.
    2. Mira también los avisos **en amarillo**: alguno da una pista.
    3. Luego prueba cada punto de la lista de arriba, de uno en uno. Cuando algo no salga como se pide, busca en el código el widget que se encarga de eso.
    4. Arregla un fallo cada vez y vuelve a probar. Si cambias muchas cosas a la vez, no sabrás qué ha funcionado.

!!! info "Pistas generales (sin decir dónde están)"
    - Hay fallos de **tipos** (un número donde se espera un texto).
    - Hay fallos de **estado**: algo cambia por dentro, pero la pantalla no se entera.
    - Hay fallos de **navegación**: datos que no llegan a la otra pantalla o que no vuelven.
    - Y hay fallos de **cuentas**: revisa con calma cada operación.
