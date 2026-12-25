# Tenchu 2 para Windows x64

**Demo cooperativa actual · 5ES** · [Jugar](Jugar-Coop-ES.cmd) · [Descargar el ZIP](Tenchu2-Coop-ES.zip) · [Controles y guardado](Tenchu2-Coop-ES/LEEME.txt)

Esta versión usa el motor nativo con el CHD español y admite hasta tres ninjas. Cada participante necesita el mismo ZIP y su propia copia española. Para probar la voz, el anfitrión activa «Los guardias oyen tu voz» en Opciones. En la selección de misión, H crea la sala y U permite entrar por LAN o VPN privada. En la misión, M activa el micrófono y la barra. La marca muestra el nivel que hace investigar al guardia que puede oírte con menos ruido.

Cada ninja elige su equipo en la pantalla de objetos del CHD. Espacio añade, Retroceso quita e Intro confirma. El anfitrión puede recuperar el inicio de la última zona pulsando C en la sala con la misma misión y los mismos personajes en el mismo orden. La versión es de prueba. La progresión de recompensas entre misiones, la campaña completa, el sonido y la fidelidad visual aún requieren comprobaciones.

El selector muestra cuatro misiones por página con los textos y las fuentes de la edición española. La cámara libre empieza a volver 0,2 segundos después de soltar la palanca derecha y completa el movimiento en otros 0,8 segundos. Para interrumpir el regreso, mueve la palanca. Para centrar al instante, púlsala. La puntería mantiene sus controles independientes.

## Versiones anteriores

**Demo del motor nativo en solitario** · [Jugar](Jugar-Demo.cmd) · [Controles y guardado](Tenchu2-Demo-ES/LEEME.txt) · [ZIP](Tenchu2-Demo.zip)

Esta es la versión para probar el combate, el sigilo, los movimientos, los guardias y la presentación del CHD español. Guarda por zona en una carpeta independiente. Usa el código de Tenchu Native adaptado a SLES-02465. El doblaje sigue procediendo del disco español. La equivalencia completa con PS1 está pendiente de validación.

## Prototipo cooperativo anterior

Esta revisión utiliza otra simulación simplificada. Los siguientes apartados describen únicamente ese prototipo.

**Revisión 2 de prueba para la edición española SLES-02465.** Abre [Jugar.cmd](Jugar.cmd) en este equipo o ejecuta [Tenchu2.exe](Tenchu2-PC/Tenchu2.exe) y selecciona el CHD. El archivo se abre en modo de solo lectura. El motor funciona sin emulador, BIOS ni lector físico.

Comparte [Tenchu2-PC-Coop.zip](Tenchu2-PC-Coop.zip). El ZIP incluye el ejecutable, SDL2, las instrucciones y los avisos. Cada persona usa su propio CHD v5 español de ocho sectores por bloque. [La guía](Tenchu2-PC/LEEME.txt) explica los controles, la conexión, la voz y los guardados.

## Primera prueba en grupo

Usad todos el mismo ZIP de la revisión 2. Ha cambiado el protocolo de red. Las partidas guardadas siguen siendo compatibles.

1. Conecta los equipos a la misma LAN o VPN privada de confianza. Cada uno elige su ninja. Se admiten personajes repetidos.
2. El anfitrión elige la historia y la misión o usa el punto guardado. En **Crear sala** escribe una clave nueva y abre la sala. Comparte la IPv4 de la red común y la clave por privado. El juego usa TCP 47652. La voz y los estados viajan sin cifrado propio. Evita publicar el puerto en Internet.
3. Los invitados eligen **Unirme a una sala**. Cuando todos aparezcan en la lista, el anfitrión selecciona **Empezar misión**.
4. En la misión, **M** activa o silencia la voz. Los guardias pueden investigar el ruido si el anfitrión mantiene esa opción activa. Un aviso indica a quién han oído. El volumen entre jugadores se atenúa hasta los 17,5 m. Las escenas y la sala permiten hablar a todo el equipo.
5. Si alguien alcanza una meta, todos entran en la escena. Para saltarla, todos deben votar con Intro. Los jefes multiplican su salud máxima y daño por el número de jugadores conectados, conservando el porcentaje de vida al cambiar el grupo.

El programa guarda el inicio del tramo del anfitrión en `%LOCALAPPDATA%\Tenchu2-ES\partida.sav`. Hay un respaldo y una única ranura compartida con el modo en solitario. La partida almacena la ruta, misión, secuencia, selección y misiones completadas. La posición exacta y el inventario no se restauran.

## Comprobaciones realizadas

- Pasaron 35 pruebas automatizadas en Windows. Los recorridos completaron las 29 misiones con uno, dos y tres personajes usando órdenes de movimiento, salto, gancho y combate. En 936 combates se comprobaron 26 jefes. El ajuste de las colisiones en El puerto secreto permite alcanzar al jefe incluso bajo el techo.
- En una prueba acelerada por TCP local, un anfitrión y dos clientes coincidieron en 3210 estados compartidos a lo largo de 56 tramos y 140 escenas de las tres historias. Consulta el [registro de campaña](evidencias/PC-Campana.txt).
- Tres procesos gráficos en el mismo PC sincronizaron el entrenamiento por TCP. J3 llegó a la meta con movimiento, salto y gancho mientras los otros dos se quedaron atrás. Los tres entraron en la escena y cargaron el siguiente tramo. Se verificó el nuevo punto de control. Las pruebas de red también cubren clave incorrecta, cuarta conexión, salida y reconexión.
- Se comprobaron 28 derrotas con 27 escenas distintas y el reintento del tramo. El ensayo gráfico dibuja una muestra de las escenas de victoria y derrota. La prueba de lectura de vídeos decodificó 12 260 fotogramas. Se probaron bancos de efectos y muestras de las pistas españolas.
- El motor simuló a 25 pasos por segundo e interpoló la imagen hacia 60 FPS. En el entrenamiento se midieron alrededor de 60 FPS con resolución interna 1920 × 1080. La ventana puede tener otra medida. Las texturas originales conservan su resolución de origen.
- Las pruebas de voz emplearon datos sintéticos y verificaron el transporte, la atenuación y la reacción de la IA. El micrófono empieza apagado.
- Un mando virtual de SDL2 comprobó 14 botones, las dos palancas, ambos gatillos, la zona muerta y la desconexión con el botón de ataque pulsado.

## Límites de la versión

Los recorridos automáticos siguen rutas preparadas. Pueden aparecer fallos al jugar de otra manera. El combate, la IA, las colisiones, el gancho y varias animaciones se han reimplementado de forma simplificada. El inventario, algunos efectos y los eventos de la partida original están incompletos. Queda por probar la conexión entre PC distintos, la latencia a través de una VPN, los micrófonos y mandos físicos DualSense y Xbox Series. El rendimiento depende del equipo.

Las capturas de [menú](evidencias/PC-Menu.png), [cooperativo](evidencias/PC-Cooperativo.png), [escena](evidencias/PC-Escena.png), [jefe](evidencias/PC-Jefe.png) y [derrota](evidencias/PC-Derrota.png) corresponden al motor de Windows. Las imágenes sin prefijo PC proceden de las pruebas previas con el original. La carpeta Prueba-Windows conserva el diagnóstico anterior.

## Desarrollo

El proyecto Rust se encuentra en [nativo](nativo). La entrada gráfica es [tenchu.rs](nativo/src/bin/tenchu.rs). La lectura y decodificación de datos adapta tenchu-assets de [Tenchu Native](https://github.com/Fuuzetsu/tenchu-native) 0.57.0. Consulta [su licencia](nativo/LICENCIA-Tenchu-Native.txt) y los [avisos completos](Tenchu2-PC/Avisos.txt).

En PowerShell 7 desde `nativo`, con Rust y las herramientas MSVC x64, usa la caché local si está presente. Define `TENCHU2_CHD` con la ruta de tu archivo para las pruebas de integración.

```powershell
if (Test-Path -LiteralPath .cargo-local) { $env:CARGO_HOME = Join-Path $PWD '.cargo-local' }
cargo test --release --locked --offline -- --include-ignored
cargo clippy --release --locked --offline --bin tenchu -- -D warnings
cargo run --release --locked --offline --example video_comprobar
cargo run --release --locked --offline --example prueba_sonidos
& .\scripts\distribuir.ps1
```

Desde `nativo`, ejecuta `..\Tenchu2-PC\Tenchu2.exe --ensayo 3` para una partida individual o `--ensayo 4` para recorrer las tres historias con los controles de `tests/rutas` y probar las derrotas. Para probar una sesión TCP local abre el proceso con `--ensayo 0` y a continuación dos procesos con `--ensayo 1` y `--ensayo 2`. Esos modos leen la variable de entorno, usan el puerto de bucle local 48371 para el ensayo en grupo y guardan [capturas y registros](evidencias/PC-Pruebas.txt) bajo `../.pruebas` desde el directorio de trabajo. Se ejecutan sin capturar el micrófono y sin escribir en la partida del usuario.
