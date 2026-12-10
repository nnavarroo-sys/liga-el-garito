# Liga El Garito · Ranking y torneos

Página de la Liga de Pádel El Garito, Temporada Clausura 2026: ranking individual, fechas con su torneo, jugadores y estadísticas.

- Los jugadores la abren desde el enlace, sin instalar nada y sin cuenta.
- El organizador entra con un PIN y arma el torneo de cada fecha desde la misma página: registro de parejas, tómbola, grupos, canchas, resultados partido a partido, copas y cierre de la fecha.
- Todo se guarda solo en una planilla de Google. Los jugadores ven los cambios sin que haya que subir nada a GitHub.

## Archivos

| Archivo | Qué es |
| --- | --- |
| `index.html` | La página, publicada con GitHub Pages. Trae una copia de los datos para mostrarse al instante. |
| `config.js` | Las direcciones de los servidores: el de la liga y el de Inscripción. |
| `logo.png` | El logo de la liga. |
| `Codigo.gs` | El servidor, que corre en Google Apps Script. Este archivo es solo una copia de referencia: el que funciona es el que pegas en Apps Script. |

## 1. Instalar el servidor en Google (unos 5 minutos)

Es un proyecto aparte del de Inscripción, con su propia planilla. Así uno no afecta al otro.

1. Abre [script.google.com](https://script.google.com) con tu cuenta de Google y toca **Nuevo proyecto**. Ponle de nombre *Liga El Garito*.
2. Borra lo que aparece en `Código.gs` y pega todo el contenido de `Codigo.gs`.
3. Cambia esta línea por un PIN que solo conozcas tú:
   ```js
   const PIN_ORGANIZADOR = 'CAMBIA-ESTE-PIN';
   ```
   Cambia el PIN solo en el editor de Apps Script. No lo subas a GitHub.
4. Guarda el proyecto. En la barra de arriba, elige la función **setup** y toca **Ejecutar**.
   - Google te pedirá permisos. Toca *Revisar permisos*, elige tu cuenta, entra a *Configuración avanzada*, toca *Ir a Liga El Garito* y luego *Permitir*.
   - Esto crea en tu Drive la planilla **Liga El Garito · Datos**. El enlace aparece en el registro de ejecución. La planilla queda vacía hasta que entres como organizador (paso 3).
5. Toca **Implementar → Nueva implementación** y elige el tipo **Aplicación web**. Configúrala así:
   - Ejecutar como: **Yo**
   - Quién tiene acceso: **Cualquier usuario**
6. Toca **Implementar** y copia la URL de la aplicación web. Termina en `/exec`.

> Si usas una cuenta de trabajo y no aparece la opción *Cualquier usuario*, tu empresa no permite publicar aplicaciones abiertas. En ese caso, haz estos mismos pasos con una cuenta personal de Gmail.

## 2. Conectar la página

1. En GitHub, abre `config.js` y toca el lápiz para editarlo.
2. Pega la URL de Apps Script entre las comillas:
   ```js
   window.LIGA_API = 'https://script.google.com/macros/s/…/exec';
   ```
3. Toca **Commit changes**. Uno o dos minutos después, la página queda conectada en:
   **https://nnavarroo-sys.github.io/liga-el-garito/**

Mientras `config.js` esté vacío, la página muestra la copia de datos que trae `index.html` y no tiene modo organizador.

En el mismo archivo va la dirección de Inscripción, `window.INSCRIPCION_API`, que es la misma de su `config.js`. De ahí el registro de cada fecha trae las parejas anotadas. Si se deja vacía, las parejas se eligen a mano.

## 3. Primera vez como organizador

1. Abre la página y baja hasta el final.
2. Toca **Soy el organizador**, escribe tu PIN y toca **Entrar**.
3. La primera vez, la página sube sola a Google los datos de la liga: jugadores, las 9 fechas jugadas y el calendario. Aparece el aviso *Listo: la liga quedó guardada en Google*.

Ese teléfono queda en modo organizador hasta que toques *Salir del modo organizador*. Puedes entrar desde más de un teléfono.

## 4. Armar el torneo de cada fecha

1. Entra a **Fechas** y elige la fecha.
2. Elige la categoría y el formato, y toca **Armar torneo**. Hay seis formatos:
   - **12 parejas:** 3 grupos en 6 canchas, copas Oro, Plata y Caca.
   - **16 parejas:** 4 grupos en 8 canchas, para el Open Special.
   - **8 parejas:** 2 grupos en 4 canchas, para el Open Special 2.0. A la Copa de Oro van el 1° y el 2° de cada grupo (semis 1° A vs 2° B y 1° B vs 2° A) y a la Copa de Plata el 3° y el 4° (3° A vs 4° B y 3° B vs 4° A). Reparte la tabla Open del 1° al 8°, que se puede cambiar en Ajustes.
   - **10 parejas:** 2 grupos de 5 en 5 canchas, para el Master Special 2.0. Son 4 rondas de grupo sin parejas libres: en cada ronda juegan 2 partidos por grupo y la pareja libre de un grupo juega contra la libre del otro; ese partido suma en la tabla de su grupo. En la ronda 5 se juega la final por puestos: 1° A vs 1° B define el 1° y 2° de la fecha, 2° A vs 2° B el 3° y 4°, y así hasta el 9° y 10°. Cada pareja juega 4 partidos, así que no todas se enfrentan con todas las de su grupo. Reparte la tabla Master del 1° al 10°.
   - **24 parejas:** 12 canchas, para el Open Extra Extendido. El Grupo A (zonas A1, A2 y A3, canchas 1 a 6) y el Grupo B (zonas B1, B2 y B3, canchas 7 a 12) juegan cada uno una jornada Open: 3 rondas de zonas, cuartos de final (semis de copa) en la ronda 4 y semifinales (finales y 3er puesto de copa) en la ronda 5. Eso deja a cada grupo ordenado del 1° al 12°. En la ronda 6 se juega la gran final: 1° A vs 1° B define el 1° y 2° de la fecha, y así hasta 12° A vs 12° B, que define el 23° y 24°. La tabla de puntos parte en 0 y se completa en **Ajustes → Tablas de puntos**.
   - **22 parejas:** 11 canchas, para el Open Extra Extendido cuando faltan 2 parejas. El Grupo A (zonas A1, A2 y A3, 12 parejas, canchas 1 a 6) juega una jornada Open y el Grupo B (zonas B1 y B2, 10 parejas, canchas 7 a 11) juega un Master Special 2.0: 4 rondas de zonas sin libres y final por puestos en la ronda 5. En la ronda 6 se juega la gran final: 1° A vs 1° B … 10° A vs 10° B, y 11° A vs 12° A define el 21° y 22°. Usa la misma tabla del Open Extra Extendido. En una fecha pendiente, el formato que elijas queda guardado para todos los organizadores.

   Si la fecha se juega en otro club, escribe los nombres de sus canchas en **Canchas**, en orden y separados por coma (por ejemplo `H, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13`). La página, el programa y los textos para WhatsApp usan esos nombres en vez de 1, 2, 3… Se guardan solo para esa fecha; si lo dejas vacío, las canchas se numeran desde el 1.
3. **Registro:** las parejas llegan solas desde Inscripción, en el mismo orden de su lista: los campeones primero y luego los titulares.
   - Si un nombre de Inscripción no está en la lista de jugadores, aparece en un cuadro para que elijas quién es o lo agregues como jugador nuevo. La próxima vez se reconoce solo.
   - Los nombres que se asociaron por parecido (por ejemplo, «Lucas» con Lucas Troya) se muestran para que los revises.
   - Si la lista de Inscripción cambia, por una baja o un Partner completado, la página avisa. Toca **Actualizar desde Inscripción** para traerla de nuevo.
   - También puedes cambiar cualquier pareja a mano.
4. **Tómbola, en vivo el día de la fecha:** toca **Sortear tómbola** o elige el número que sacó cada pareja. Los grupos, los partidos y las canchas se arman solos. Después de la tómbola ya no se traen parejas desde Inscripción; si hace falta, primero toca *Borrar números*.
5. **Resultados:** carga los games de cada partido, ronda por ronda. Si empatan, aparece el tie-break. Las tablas, la clasificación a copas y los cruces se actualizan solos.
6. **Final:** revisa la clasificación y toca **Cerrar fecha y sumar al ranking**. Si hay que corregir algo, puedes reabrirla.

Si una fecha no se puede jugar, entra a ella y toca **Suspender fecha**. Queda marcada como suspendida en el calendario, no suma puntos y la página pasa a mostrar la siguiente fecha como próxima. Si se llega a jugar más adelante, toca **Quitar la suspensión** y cambia el día en **Ajustes → Calendario**.

Mientras tanto:

- **Guardado:** cada cambio se guarda solo a los pocos segundos. Abajo a la derecha se ve *Guardando…* y luego *Guardado ✓*.
- **Sin señal:** los cambios quedan en el teléfono y se guardan solos cuando vuelve la conexión. Si cierras la página antes, se recuperan al abrirla de nuevo.
- **Jugadores:** ven los resultados sin recargar, cada 30 segundos mientras hay una fecha en juego. El resto del tiempo, cada 5 minutos o al abrir la página.
- **Dos organizadores a la vez:** si cada uno carga partidos distintos, se juntan los dos. Si cambian el mismo partido, queda el último que se guardó.

## Clasificación al Master Finals

La pestaña **Clasificación al Master Finals** suma las mejores 15 fechas de cada jugador, sin contar el Master Finals ni las fechas suspendidas. Mientras falte alguna fecha antes del Master Finals, la clasificación dice «Provisoria». Cuando se cierra la última (la Fecha 20), pasa a «Definitiva»: clasifican los 24 primeros y los que siguen quedan de reserva, en orden. Si hay un empate justo en el corte, la página lo marca y lo define el reglamento. Tocando un jugador se ven sus fechas y cuáles no cuentan. El botón **Copiar clasificados para WhatsApp** copia la lista con los clasificados y las 10 primeras reservas.

La cantidad de fechas que cuentan (15) y de clasificados (24) se cambian en **Ajustes → Bonos, clasificación y horario**. La pestaña **Ranking** sigue sumando todas las fechas.

## La planilla

- **Ranking** y **Resultados:** se actualizan solas al cerrar o reabrir una fecha. Sirven para mirar o copiar; si las editas, la página no cambia y se reescriben en el próximo cierre.
- **Registro:** cada guardado importante, con su hora. Por ejemplo, cuándo se cerró cada fecha.
- **Respaldos:** las copias de seguridad.
- **Datos:** los datos de la liga en formato interno. No la edites.

Los cambios se hacen siempre desde la página, en modo organizador.

## Copias de seguridad

Se guarda una copia al subir los datos la primera vez, al cerrar o reabrir una fecha, y cada 6 horas si hubo cambios. Se conservan las últimas 40.

Para volver atrás, entra a **Ajustes → Datos en Google → Ver copias de seguridad** y toca **Restaurar** en la copia que quieras. Lo que había antes queda guardado como otra copia, así que también se puede deshacer.

## Si cambias el código del servidor o el PIN

Después de editar `Codigo.gs` en Apps Script, entra a **Implementar → Gestionar implementaciones**. Toca el lápiz, elige *Versión: Nueva versión* y toca **Implementar**. La URL no cambia, así que no hay que tocar `config.js`.

Para cambiar el PIN, haz lo mismo con la línea `PIN_ORGANIZADOR`. Los teléfonos que tenían el PIN anterior salen del modo organizador y piden el nuevo. Los cambios que no alcanzaron a guardarse quedan en el teléfono.

## Importante

No subas a este repositorio un `index.html` descargado desde la app de Claude. Reemplazaría esta página y se perdería el modo organizador.
