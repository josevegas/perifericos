# Módulo de pinpad e impresora

Este proyecto genera `SmartOne.Perifericos.dll` para servicios Windows de
.NET Framework 4.8. El ensamblado expone el cobro Niubiz/Ingenico mediante PCL
y la impresión de comprobantes ESC/POS por la cola de impresión de Windows.
También incluye un host HTTP local, `SmartOne.Perifericos.Host.exe`, para que
FastAPI solicite cobros en el pinpad y comprobantes en la impresora conectados
a esta misma máquina.

## Integración

Agrega una referencia a `SmartOne.Perifericos.dll` desde el servicio consumidor.
El proceso consumidor debe ejecutarse como x64 en Windows y tener junto a su
ejecutable las DLL nativas PCL distribuidas en `nativas`.

### Cobro con pinpad

```csharp
using PuntoVenta.Models.Pinpad;
using PuntoVenta.Services;

var pinpad = new PinpadService();
pinpad.Conectar();
CobroTarjetaResultado resultado = await pinpad.CobrarAsync(25.50m);
if (!resultado.Aprobado)
    throw new InvalidOperationException(resultado.MensajeError);
```

`CobroTarjetaResultado` conserva los datos del voucher y la respuesta cruda del
equipo. El servicio consumidor decide cómo registrar y presentar el resultado.

#### Conexión con el equipo

El pinpad se conecta por USB y Windows lo expone como puerto serie (en la caja
de referencia, `COM3`, con nombre `LANE3000-04224560`). El servicio PCL no
arranca solo: `AsegurarServicioEnSegundoPlano()` levanta la sesión en segundo
plano, y es lo que hace `SmartOne.Perifericos.Host.exe` al arrancar. Si no hay
pinpad, sólo queda anotado en `pinpad.log` y el módulo sigue cargando.

En una caja nueva hay un paso extra: PCL guarda el pareo del cable USB como
configuración **por máquina**. Hasta que no se parea, el equipo aparece
enchufado en `ListarUsb()` (`Activado = false`) pero `serverStatus` no reporta
canal y ninguna transacción responde. No hace falta hacerlo a mano:
`AsegurarServicioEnSegundoPlano()` activa el primer equipo visible sin parear.
El pareo se puede forzar por separado:

```csharp
var pinpad = new PinpadService();
pinpad.Conectar();
pinpad.AsegurarEquipoPareado();   // parea el primer equipo visible sin parear
// o, indicando el puerto concreto:
pinpad.ActivarUsb("COM3");
```

Para saber si el enlace está realmente vivo, `EstaConectado()` es un primer
filtro, pero la prueba definitiva es `LeerSerieDelEquipo()`: pide el número de
serie por el canal PCL y sólo el equipo puede contestarlo. `ProbarEcoAsync()`
va un paso más allá y lanza una transacción real contra la app de pago sin
cobrar nada (operación 20), así que sirve para verificar el circuito completo
sin tarjeta.

`serverStatus` no reporta canal al instante: tras `Conectar()` puede tardar
uno o dos segundos en dar el enlace por bueno. Por eso `Conectar()` es
idempotente — si vuelve a llamarse con la sesión ya arriba, `startPclService`
devuelve `false` y el módulo espera al canal antes de darlo por caído.

### Host local para FastAPI

Compila `Host\SmartOne.Perifericos.Host.csproj` en Release x64 y ejecuta
`SmartOne.Perifericos.Host.exe` en la misma PC que ejecuta FastAPI. Escucha
únicamente en `127.0.0.1:5005` y sólo acepta `POST` con el encabezado
`X-Peripheral-Token`:

| Ruta                                | Para qué                          | `Idempotency-Key` |
| ----------------------------------- | --------------------------------- | ----------------- |
| `/api/v1/pinpad/cobrar`             | Cobrar en el pinpad               | Obligatorio       |
| `/api/v1/pinpad/probar`             | Probar eco PCL sin cobrar         | No se usa         |
| `/api/v1/pinpad/parametros`         | Leer la configuración TMS del pinpad | No se usa      |
| `/api/v1/pinpad/componentes`        | Inventario de software del terminal | No se usa       |
| `/api/v1/pinpad/actualizar-tms`     | Pedir al pinpad una descarga TMS  | No se usa         |
| `/api/v1/pinpad/inicializar`        | Inicializar el terminal (operación 38) | No se usa    |
| `/api/v1/pinpad/cierre`             | Cerrar el lote del terminal (operación 15) | No se usa |
| `/api/v1/impresion/comprobante`     | Imprimir comprobante o anulación  | Obligatorio       |
| `/api/v1/impresion/gaveta`          | Abrir la gaveta de dinero         | No se usa         |
| `/api/v1/impresion/estado`          | Diagnóstico de la impresora       | No se usa         |

Los POST sin cuerpo deben mandar `Content-Length: 0` (o un cuerpo `{}`);
`HTTP.sys` responde `411` si no hay ni cuerpo ni longitud declarada.

La prueba del pinpad usa `POST /api/v1/pinpad/probar` con el encabezado
`X-Peripheral-Token` y cuerpo vacío. Ejecuta el eco PCL (operación 20), que no
cobra ni requiere tarjeta. Devuelve `comunicacion_ok` y `respuesta_recibida`;
si el equipo no responde, incluye `mensaje_error`.

Las rutas inexistentes responden `404` y cualquier método distinto de `POST`
responde `405`, en ese orden: primero se valida el origen local, después el
token, después el método y por último la ruta.

#### Orden de arranque

El host abre el puerto **antes** de parear el PCL. La sesión con el terminal
puede tardar más de un minuto y `Instalar.ps1` sólo espera 40 segundos: si se
pareaba primero, la instalación reportaba `[FALLO] El host no escucha en el
puerto 5005 después de 40 segundos` aunque el servicio estuviera sano. Ahora
el 5005 queda escuchando en pocos segundos y el pareo sigue en paralelo; las
rutas del pinpad (`cobrar`, `anular`, `probar`, `parametros`, `actualizar-tms`,
`inicializar`, `cierre`) esperan a que termine, mientras que impresión y estado responden
de inmediato.

#### Entrega de la respuesta al servidor (bridge)

Cuando el host trabaja como agente saliente del servidor remoto, cada orden
terminada se responde a `POST …/agente/respuesta`. La entrega se registra en
`bridge.log`, junto al ejecutable, y se reintenta hasta tres veces con espera
creciente. Sólo se abandona ante un `4xx` —que no se arregla repitiendo— o al
agotar los intentos; un `5xx`, un `408`, un `429` o la falta de respuesta sí se
reintentan, porque reenviar una respuesta ya aceptada es inofensivo: el servidor
la ignora si la orden está completada.

La orden `cierre_lote` también se ejecuta por el agente y lleva la clave de
idempotencia junto con el identificador del turno. Ejecuta la misma operación
PCL 15 que `/api/v1/pinpad/cierre`; el host conserva el resultado para que un
reintento con la misma clave no vuelva a cerrar el lote. El protocolo PCL
disponible sólo confirma el resultado: no entrega el voucher oficial ni los
totales del lote. La API puede imprimir un reporte POS informativo, pero no debe
presentarlo como conciliación bancaria.

Los tiempos de espera se imponen con `ConPlazo` y `Abort()`: `HttpWebRequest`
ignora `Timeout` y `ReadWriteTimeout` en los métodos `…Async()`, así que sin ese
plazo una lectura colgada bloqueaba el agente sin dejar rastro.

Un `500` al responder casi siempre es un carácter de control en el texto. El
voucher del PCL termina la etiqueta `DF FF 04` con un `NUL` (`… 0A 00`), y
PostgreSQL rechaza `\u0000` en una columna `jsonb` con `secuencia de escape
Unicode no soportado`: la venta quedaba aprobada en el terminal pero el servidor
nunca recibía el acuse. Por eso el módulo limpia el texto del equipo
(`LimpiarTexto`) y el backend lo vuelve a limpiar antes de guardarlo. Si vuelve
a aparecer, `bridge.log` lo dice: `RESPUESTA … abandonada: … con caracteres de
control escapados`.

#### Arranque en la caja

`IniciarPerifericos.cmd`, en la carpeta de despliegue, arranca el host con todo
lo que necesita: se coloca en su propia carpeta —las DLL nativas de PCL viven
ahí—, toma el token de `token.txt` y deja un rastro en `host.log`. Sin argumentos
deja la ventana abierta al terminar para que se lea el error; con `sinpausa`
—como lo invoca la tarea programada— sale sin esperar.

```
Host\bin\Release\
  token.txt                       token del servicio, una línea, 32 caracteres o más
  IniciarPerifericos.cmd          arranca el host
  RegistrarArranqueAutomatico.ps1 registra el arranque con la sesión
  Instalar.ps1                    instala, fija la impresora y verifica la caja
  LEEME.txt                       la guía que viaja con el paquete
  SmartOne.Perifericos.Host.exe   + la DLL del módulo, las DLL nativas y el .exe.config
```

Para instalar una caja nueva no hace falta copiar archivo por archivo: el
paquete de `dist\` ya trae todo y `Instalar.ps1` lo verifica. Ver
[Carpeta de despliegue para otra caja](#carpeta-de-despliegue-para-otra-caja).

El valor de `token.txt` debe ser el mismo que `PERIFERICOS_TOKEN` en FastAPI. Si
el archivo no está, el `.cmd` usa `PERIFERICOS_TOKEN` del entorno; si tampoco
existe, avisa y sale con código 1. En la caja no hay que copiarlo a mano: ver
[El token de la caja](#el-token-de-la-caja).

`RegistrarArranqueAutomatico.ps1` deja el host arrancando solo al iniciar sesión
y lo reanuda en menos de un minuto si el proceso se cae o alguien cierra la
ventana. No hace falta ejecutarlo elevado: el host escucha sólo en `127.0.0.1`,
así que no necesita reserva de URL.

```powershell
.\RegistrarArranqueAutomatico.ps1 -Token 'p0s_Caja3_2026_ClaveServicioLocal'  # escribe token.txt y registra la tarea
Start-ScheduledTask -TaskName 'SmartOne.Perifericos.Host'                     # arrancarlo ya, sin cerrar sesión
Get-ScheduledTaskInfo -TaskName 'SmartOne.Perifericos.Host'                   # LastTaskResult 267009 = sigue corriendo
.\RegistrarArranqueAutomatico.ps1 -Quitar                                     # deshacerlo
```

La tarea, `SmartOne.Perifericos.Host`, corre como el usuario que la registra y
sin privilegios, y se detiene con la sesión. Mientras el host vive, los intentos
del keep-alive no abren una segunda instancia (`MultipleInstances IgnoreNew`);
si el operador cierra la ventana, el servicio vuelve solo en el siguiente minuto.

El arranque está protegido por partida doble, porque el reintento de cada minuto
puede coincidir con una instancia anterior que todavía esté soltando el puerto
5005:

- `IniciarPerifericos.cmd` mira antes si el proceso ya está en la tabla de
  `tasklist` y, si está, termina con código 0 sin lanzarlo —así `host.log` no se
  llena de arranques que no ocurrieron—.
- El `.exe` toma un mutex con nombre (`Local\SmartOne.Perifericos.Host.5005`,
  por sesión de Windows) antes de inicializar la PCL. La copia que no lo consigue
  avisa `Ya hay un servicio de periféricos en marcha en esta sesión de Windows` y
  sale con código 0, sin tocar el puerto ni registrar un fallo falso. Si el
  proceso anterior murió de golpe, el mutex queda abandonado y el primero que
  llegue lo recupera: no hay bloqueo huérfano que impida el reinicio.

Para que un cambio de `token.txt` o del `.exe.config` surta efecto hay que
detener el host y volver a arrancarlo: la copia nueva se cierra sola mientras la
vieja siga viva.

Si `HttpListener` devolviera acceso denegado al arrancar en otra máquina —no es
el caso de un prefijo de bucle local—, registra la reserva una vez desde una
consola elevada para la cuenta que ejecutará el host:

```powershell
netsh http add urlacl url=http://127.0.0.1:5005/ user=DOMINIO\cuenta
```

#### El token de la caja

El token es un secreto simétrico: la API lo manda en `X-Peripheral-Token` y el
host lo exige en cada `POST`. El host no arranca con uno de menos de 32
caracteres (`A-Z a-z 0-9 . _ -`). Como la API de FastAPI corre en la misma PC
que el host, `Instalar.ps1` lo resuelve leyendo su `.env`, en vez de obligar a
copiar el mismo valor entre `token.txt` y `PERIFERICOS_TOKEN`. El orden es:

| Prioridad | Origen                    | Cuándo                                    |
| --------- | ------------------------- | ----------------------------------------- |
| 1         | `-Token`                  | Se pasa a mano                            |
| 2         | `-TokenAuto`              | Se quiere rotar el secreto                |
| 3         | `.env` de la API          | Declara `PERIFERICOS_TOKEN` con valor     |
| 4         | `token.txt` de la caja    | La caja ya tenía uno, o trae el paquete   |
| 5         | Generado                  | Ni el `.env` ni la caja tenían uno        |

El valor se valida **antes** de registrar la tarea: con un token inválido el
script hace `FALLO`, termina con código 1 y no escribe `token.txt` ni arranca
nada, así que la tarea nunca queda reintentando contra un token que el host
rechazaría.

El `.env` se busca solo entre cada carpeta padre de la carpeta de despliegue y
las hermanas de esos padres, hasta tres niveles, y se reconoce porque declara
`PERIFERICOS_TOKEN`. Con `-EnvApi <ruta>` se fija la ruta exacta; con
`-SinTocarApi` no se lee ni se escribe —es el caso de una API en otra máquina—.
Antes de reescribirlo guarda el anterior como `.env.bak` al lado.

La escritura es quirúrgica: se reemplaza sólo el valor de esa línea y se
conservan el BOM si lo había, los finales de línea, un comentario al final de la
misma línea y todo el resto del archivo. Si la clave no está declarada, se
agrega al final con el salto de línea dominante del archivo.

La API lee su `.env` una sola vez, al arrancar (`pydantic_settings`), así que
después de un cambio de token hay que reiniciar la API; el instalador lo avisa.

Un `HTTP 401` en la prueba de humo con el host **ya** en marcha es un desajuste
entre el host y quien lo llama —el proceso vivo todavía tiene el `token.txt`
anterior—, no un problema de la API: se reporta como `AVISO` y se saltea la
prueba del pinpad. Basta reiniciar el host para que lea el token nuevo.

#### Cobro con pinpad (HTTP)

El JSON de solicitud es `{"monto": 25.50}` y requiere los encabezados
`X-Peripheral-Token` e `Idempotency-Key` (UUID). Repetir la misma clave y monto
mientras el host siga ejecutándose devuelve el mismo resultado sin enviar otro
cobro al equipo; usar la misma clave con otro monto responde `409`. Las claves
se conservan durante 24 horas en memoria.

La respuesta incluye, además del resultado del cobro, con qué se pagó:

| Campo             | Ejemplo                     | Origen en el equipo        |
|-------------------|-----------------------------|----------------------------|
| `marca_equipo`    | `"VISA DEBITO"`             | tag `DF FF 41`             |
| `tipo_cuenta`     | `"DEBITO"`                  | tag `DF FF 40` (dentro de `DF FF 34`) |
| `producto_equipo` | `"VISA INTERNACIONAL"`      | tag `DF FF 44` (dentro de `DF FF 34`) |
| `billetera`       | `true`                      | `true` si esos textos nombran Yape, Plin, BIM, Tunki o QR |

##### Medio de pago y billeteras (Yape / Plin)

La trama PCL que este módulo arma sólo lleva la operación, la fecha/hora y el
monto: **no existe un campo para indicar el medio de pago**. El menú de medios
(tarjeta, Yape, Plin…) lo muestra la aplicación de Niubiz dentro del propio
LAN30BA, y depende de que Niubiz haya habilitado esas billeteras para el
comercio y el terminal (parámetros que llegan por TMS).

Por eso `POST /api/v1/pinpad/cobrar` acepta un campo opcional `medio_pago`:

```json
{ "monto": 25.50, "medio_pago": "TARJETA" }
```

- `TARJETA` (o el campo ausente) → se envía el cobro normal. El cliente elige
  tarjeta/Yape/Plin en la pantalla del pinpad.
- `BILLETERA`, `YAPE`, `PLIN`, `WALLET` → responde `501` con un mensaje que
  explica que el medio se elige en el equipo. No se inventa una trama: el
  protocolo no tiene ese tag.
- Cualquier otro valor → `400`.

Si en el pinpad no aparece el menú de billeteras al cobrar, el faltante está en
la habilitación del comercio/terminal con Niubiz, no en este módulo. Como el
equipo sí reporta el medio usado en los tags de arriba, un cobro con billetera
que llegue aprobado se distingue por `billetera: true`.

Para inspeccionar qué se le manda al equipo sin cobrar nada existe
`PinpadService.ConstruirTramaPCL(monto)`: devuelve la trama TLV de una COMPRA.
No es texto plano ni un prefijo de operación — es un documento con tag padre
`0xFC`, tags binarios de 3 bytes y el monto en centavos BCD de 6 bytes (por
ejemplo `S/ 12.50` → `DF FE 40 06 00 00 00 00 12 50`). La operación viaja en su
propio tag como un byte (`DC 01 0A` = compra), nunca como `"01"`/`"20"`.

##### Operaciones 20 y 22: no sirven para cobrar por billetera

Existe la idea de que se puede forzar el cobro QR/billetera cambiando el byte
de operación (tag `DC`) a `20` o `22`, o usando un supuesto flag
`TRANS_TYPE_QR`. Los binarios nativos del SDK (`PCLService.dll`,
`PCL_Bridge.dll`, `PclUtilities.dll`, `dllsign.dll`) **no contienen ningún
símbolo `TRANS_TYPE_QR` ni `TransType`**, y `ITransactionIn` sólo admite
`Amount, AuthorizationType, CtrlCheque, CurrencyCode, Operation, TermNum,
UserData1`. En PCL el tipo de transacción *es* el byte de operación, no un tag
aparte.

Se probó en el LAN30BA real enviando el byte de operación a mano:

| Operación enviada            | Respuesta del equipo                                              |
|------------------------------|-------------------------------------------------------------------|
| `22` sin monto               | `TRANSACCION FALLIDA` (`DF FF 2C`), código `03 00 00 00`, sin datos de medio |
| `22` con `S/ 0.01`           | idéntica a la anterior: `TRANSACCION FALLIDA`, contenedor `DF FF 34` vacío |
| `20` con `S/ 0.01`           | `TRANSACCION EXITOSA` y código `"00"`, **ignorando el monto**; sin voucher, sin tarjeta ni billetera, ~6 s |

Conclusión: `20` es el eco/prueba de comunicación y `22` no es una venta QR
(el equipo la rechaza con y sin monto). Ninguna de las dos cobra por billetera,
así que el medio se sigue eligiendo en el menú del terminal.

Cuidado al interpretar resultados de diagnóstico: `doTransactionEx` devuelve
`true` sólo cuando el equipo contestó, nunca cuando aprobó. El veredicto está en
el tag `DF FF 02` (estado numérico: `0` = salió bien, `3` = falló) y, en las
operaciones con voucher, en `CodigoRespuesta == "00"`. Las operaciones sin
voucher (eco, inicializar, cierre) **no traen `DF FF 2F`**, así que para ellas
`codigo_respuesta` viene nulo y el campo que manda es `estado_resultado`.

##### Inicialización del terminal (`POST /api/v1/pinpad/inicializar`)

Ejecuta la operación `38` (`DC 01 26`), con la que el equipo se conecta al host
de Niubiz y recarga parámetros. **No cierra el lote** —las ventas pendientes
siguen en él— pero deja el terminal ocupado mientras negocia: medido en el
LAN30BA de la caja 01, tarda ~34 s y **falla** cuando no hay a quién conectarse.

```
ENVÍO     op=38 trama=FC 26 DF FF 25 0A 46 43 39 44 30 35 32 36 46 33 DF FE 53 01 34 …
RESPUESTA hex=FD 29 DF FF 02 04 03 00 00 00 … DF FF 2C 13 "TRANSACCION FALLIDA" DF FF 34 00
```

`DF FF 02 04 03 00 00 00` es el estado: **3 = falló** (en el eco es
`00 00 00 00`). Con `tms_direccion` en `0.0.0.0` el terminal no tiene host de
inicialización configurado, así que la operación termina en timeout. La respuesta
completa es:

```json
{
  "aprobado": false,
  "estado_resultado": 3,
  "mensaje_equipo": "TRANSACCION FALLIDA",
  "codigo_respuesta": null,
  "operacion": 38,
  "respuesta_recibida": true
}
```

Tras un intento fallido el equipo queda unos **90 segundos ocupado** y el eco
puede devolver `doTransactionEx=False` en ese lapso; el enlace se recupera solo
(verificado con `/probar` a los 20 s). Ni la serie ni los parámetros TMS
cambiaron después de la prueba.

##### Cierre de lote (`POST /api/v1/pinpad/cierre`)

Ejecuta la operación `15` (`DC 01 0F`): vacía el lote del terminal y lo reporta
a Niubiz. No lleva monto ni referencia, así que el cuerpo puede ir vacío
(`Content-Length: 0` o `{}`).

Es una **escritura irreversible sobre el lote**: una vez cerrado, las ventas de
ese lote ya no se pueden anular en el equipo —`POST /api/v1/pinpad/anular` las
rechaza— y la devolución hay que gestionarla con Niubiz. Por eso corresponde al
cierre del día, después de resolver las anulaciones pendientes, y no a una
operación de venta.

```json
{
  "aprobado": true,
  "estado_resultado": 0,
  "mensaje_equipo": "<texto que devuelve el equipo>",
  "codigo_respuesta": null,
  "operacion": 15,
  "respuesta_recibida": true
}
```

Igual que la inicialización, esta operación no trae voucher ni `DF FF 2F`:
`codigo_respuesta` viene nulo y el veredicto es `estado_resultado` (`0` = el
lote quedó cerrado). Si el canal PCL no está arriba, `aprobado` es `false` y el
motivo llega en `mensaje_error`; si hay un cobro en curso responde con el
mensaje de que ya hay una operación en curso y no cierra nada.

El cierre también está disponible como orden del bridge (`"operacion":
"cierre"`, con `"cuadre"` como alias) para cuando el backend corre remoto y no
puede llegar al `127.0.0.1:5005` de la caja.

##### Configuración TMS del terminal (`POST /api/v1/pinpad/parametros`)

Es de **sólo lectura**: no cambia parámetros ni dispara descargas. Devuelve lo
que el equipo tiene cargado, que es lo que Niubiz pide para verificar la
habilitación del comercio:

```json
{
  "conectado": true,
  "serie": "190867313011087504219658",
  "serie_terminal": 69310040,
  "producto_terminal": 806422645,
  "tms_ok": true,
  "tms_direccion": "0.0.0.0",
  "tms_puerto": "2600",
  "tms_identificador": "87010139",
  "tms_ssl_actual": "",
  "tms_ssl_cantidad": 1
}
```

Origen: `getFullSerialNumber`, `getTerminalInfo` y `tmsReadParam` de
`PCLService.dll`. `tms_direccion` en `0.0.0.0` y puerto `2600` significan que el
terminal no tiene un servidor TMS propio configurado: usa el de Niubiz por
defecto. Si `tms_ok` es `false` el equipo no devolvió sus parámetros y el
diagnóstico hay que hacerlo en el propio terminal. Con una operación en curso
responde `tms_error` en vez de bloquear el cobro.

Para forzar que el terminal vuelva a bajar aplicación y parámetros desde el TMS
está `POST /api/v1/pinpad/actualizar-tms`, que llama a `doUpdate`. Es una
**escritura** sobre el equipo: mientras corre no se puede cobrar (se retiene el
candado de operación) y si la descarga se corta el terminal puede quedar sin la
aplicación de Niubiz hasta que el TMS se la vuelva a empujar. Responde `202`
con `{"iniciada": true}`, o `409` con el `motivo` si el canal no está listo o
hay un cobro en curso; el desenlace queda en `pinpad.log`. La llamada nativa
corre en segundo plano porque puede tardar minutos y no se puede cancelar.

Medido en el LAN30BA de la caja 01: `doUpdate` devolvió `ok=True,
resultado=1`. Según la documentación de PCL en `result` **0 es éxito**, así que
el terminal no hizo la descarga: el enlace siguió vivo, el eco respondió normal
y el equipo no se reinició. Con `tms_direccion` en `0.0.0.0` el terminal no
tiene un servidor TMS propio al que ir, de modo que la actualización hay que
lanzarla desde el menú del propio equipo o esperar a que Niubiz la empuje.

##### Inventario de software del terminal (`POST /api/v1/pinpad/componentes`)

Es de **sólo lectura** y responde qué programas tiene cargados el equipo: la
aplicación de pago, las librerías de esquema y las del sistema, cada una con su
identificador, nombre, tipo y CRC.

```json
{
  "conectado": true,
  "version_spmci": "0523",
  "ok": true,
  "total": 263,
  "por_tipo": { "P3L": 154, "P3P": 55, "P3A": 38, "P3S": 7, "P3O": 5, "P3T": 2, "P3K": 1, "AGN": 1 },
  "aplicacion": { "codigo": "8137000523", "nombre": "", "tipo": "AGN", "crc": "f000" },
  "componentes": [
    { "codigo": "8137000523", "nombre": "", "tipo": "AGN", "crc": "f000" },
    { "codigo": "8460100525", "nombre": "SPMCIWR", "tipo": "P3A", "crc": "7116" },
    { "codigo": "9990044626052335", "nombre": "LIBSPMCI", "tipo": "P3L", "crc": "da32" }
  ],
  "leido_en": "2026-11-10T12:30:05.452-05:00"
}
```

Origen: `getTerminalComponents` y `getSPMCIVersion` de `PCLService.dll`.
`getTerminalComponents` **no devuelve** los datos: los escribe en un fichero del
directorio de trabajo del proceso, así que el servicio le pasa una ruta absoluta
bajo el temporal y la borra al terminar. El formato de cada línea es
`CODIGO[_NOMBRE].TIPO;CRC`, y `codigo` es el identificador de Ingenico, no una
versión legible.

Devuelve `503` (no `500`) cuando `ok` es `false`: el equipo sigue sano, lo que
no está listo es el canal — desconectado u ocupado con un cobro, y en ese caso
el campo `error` lo explica.

Esto **no son las tablas del terminal**. Es la lista de programas; los
parámetros de pago (comercio, AIDs, llaves, lote, medios habilitados) viven en
las tablas de la aplicación de pago y PCL no las expone: se consultan en el menú
`TABLES` del propio equipo o llegan en un reporte TMS de Niubiz. Por eso este
endpoint sirve para saber que un equipo **tiene** las librerías de un esquema
(`LIBPAYWAVE`, `LIBQUICKPASS`, `LIBJCB`…), no para saber si el comercio tiene el
medio habilitado.

#### Impresión de comprobante (HTTP)

`POST /api/v1/impresion/comprobante` recibe el comprobante completo, sin
depender de los modelos de venta del POS:

```json
{
  "venta": {
    "tipo_documento": "BOLETA DE VENTA ELECTRONICA",
    "serie_numero": "B001-00012345",
    "fecha_emision": "14/10/2026",
    "hora_emision": "09:41:00",
    "cliente_documento": "45678912",
    "cliente_razon": "TRANSPORTES CAÑERIA MUÑOZ SAC",
    "subtotal": 42.37,
    "igv": 7.63,
    "total": 50.00,
    "vuelto": 0.00,
    "condicion_pago": "CONTADO",
    "linea": {
      "descripcion": "DIESEL B5 S-50",
      "galones": 5.128,
      "precio": 9.75,
      "total": 50.00,
      "lado": 1,
      "manguera": 2,
      "placa": "ABC-123"
    },
    "pagos": [
      { "descripcion": "TARJETA VISA", "monto": 50.00, "numero_operacion": "000123456" }
    ]
  },
  "emisor": {
    "ruc": "20512345678",
    "razon_social": "GRIFO LOS PERIFERICOS SAC",
    "nombre_comercial": "GRIFO PERIFERICOS",
    "direccion": "AV. SIEMPRE VIVA 123",
    "domicilio_fiscal": "JR. LOS OLIVOS 456",
    "distrito": "LIMA",
    "provincia": "LIMA",
    "departamento": "LIMA",
    "domicilio_fiscal_distrito": "LIMA",
    "domicilio_fiscal_provincia": "LIMA",
    "domicilio_fiscal_departamento": "LIMA",
    "telefono": "01-5551234"
  },
  "contexto": { "cajero": "JOSE VEGAS", "turno_numero": 1, "nro_serie_maquina": "CAJA-01" },
  "electronico": {
    "hash": "z95hatPfBCVl+8ntbzY2EqLfVcQ=",
    "contenido_qr": "z95hatPfBCVl+8ntbzY2EqLfVcQ=",
    "resolucion": "0340050003955",
    "url_validacion": "https://sfe.bizlinks.com.pe/"
  },
  "copia": false
}
```

`venta`, `emisor` y `contexto` son obligatorios, igual que `serie_numero`, el
`ruc` y la `razon_social` del emisor y la `descripcion` de la línea: no se
imprime un cargo sin nombre. `pagos` es opcional. `copia` marca el papel como
copia; se usa para la segunda impresión que pide el cliente.

La cabecera sale del bloque `emisor`, en el mismo orden y con la misma
información que el comprobante que emite el backend: la razón social, la
dirección de la sede con su ubigeo debajo, el domicilio fiscal con su ubigeo
debajo y el RUC, todo centrado y en un renglón por dato. Los ubigeos se
imprimen como `distrito - provincia - departamento`; el del domicilio fiscal
cae al de la sede cuando no viene, porque el emisor declara un solo ubigeo por
ahora. Los campos que falten simplemente no ocupan renglón: una sede sin
`direccion` cargada no imprime la dirección fiscal como si fuera suya.

`electronico` es la constancia que devolvió Bizlinks y es **opcional**: el
ticket se imprime igual sin ella, pero le falta el bloque del pie con el hash,
el QR, la resolución y la URL de validación. Va en la raíz de la solicitud, al
mismo nivel que `venta` —que es donde la manda el backend—; también se acepta
dentro de `venta` por compatibilidad. Esos datos no los puede deducir la
impresora —son de la emisión— y por eso no se rellenan cuando faltan:

- `hash`: cadena del comprobante, impresa sobre el QR. Junto con
  `contenido_qr` es lo único indispensable para que salga el bloque.
- `contenido_qr`: lo que codifica el QR. Si no viene se usa `hash`, que es lo
  que trae el comprobante real.
- `resolucion`: número que autoriza la representación impresa. Si no viene se
  usa `0340050003955`.
- `url_validacion`: portal de validación. Si no viene se usa
  `https://sfe.bizlinks.com.pe/`.

El texto «REPRESENTACION IMPRESA DE LA BOLETA» o «… DE LA FACTURA» se arma
según `tipo_documento`, y `tipo_documento` puede venir como nombre largo
(`BOLETA DE VENTA ELECTRONICA`, `FACTURA ELECTRONICA`).

La respuesta es `200`:

```json
{
  "impreso": true,
  "ya_impreso": false,
  "impresora": "EPSON TM-T20III",
  "serie_numero": "B001-00012345",
  "copia": false
}
```

Reglas de repetición:

- La impresión memoriza **sólo los éxitos**. Si la impresora está apagada o sin
  papel, la respuesta es `500` con el motivo en castellano y la misma clave
  puede reintentarse; en el cobro, en cambio, la clave se memoriza aunque falle,
  porque un cobro no se reintenta solo.
- Repetir la misma clave con el mismo comprobante y el mismo `copia` responde
  `200` con `ya_impreso: true` y **no** saca un segundo papel.
- La misma clave con otro `serie_numero` o con otro `copia` responde `409`.
- Para sacar físicamente un segundo papel hay que mandar `copia: true` con una
  clave **nueva**, así el papel adicional queda marcado como copia.
- La clave del comprobante es independiente de la del cobro, aunque sean el
  mismo UUID: se puede usar la clave de la venta para cobrar y para imprimir.
- El cuerpo máximo es 64 KB (`413` si se excede).

#### Constancia de anulación (HTTP)

El mismo `/api/v1/impresion/comprobante` imprime el papel que se le entrega al
cliente cuando se le devuelve el importe de una venta. El sobre cambia de
forma: en vez de `venta` trae `anulacion`, y `documento` dice cuál de los dos
papeles es:

```json
{
  "documento": "CONSTANCIA_ANULACION",
  "anulacion": {
    "comprobante": "B001-00000001",
    "tipo_comprobante": "BOLETA DE VENTA",
    "fecha_emision": "2026-10-15",
    "hora_emision": "10:32:11",
    "cliente_documento": "44556677",
    "importe_total": "3.50",
    "fecha_anulacion": "2026-10-15",
    "hora_anulacion": "10:41:07",
    "motivo": "Cliente devuelve el producto: empaque dañado",
    "monto_devuelto": "3.50",
    "medio_devuelto": "EFECTIVO",
    "baja_pendiente": true,
    "estado_comprobante": "ACEPTADO",
    "hash": "z95hatPfBCVI+8ntbzY2EqLFvCQ="
  },
  "emisor": { "ruc": "20175642341", "razon_social": "E/S SAN JOSE S.A.C." },
  "contexto": { "cajero": "MARIA LOPEZ", "turno_numero": 12, "nro_serie_maquina": "B001", "codigo_terminal": "CAJA-03" },
  "copia": false
}
```

`documento` es opcional y vacío significa ticket, para que un backend anterior a
la constancia siga imprimiendo igual. Además la constancia se reconoce por la
sola presencia de `anulacion` —un ticket nunca la trae—, así que un sobre mal
etiquetado no se imprime como si fuera una venta. Lo único obligatorio dentro
de `anulacion` es `comprobante`: sin él no se sabe qué documento quedó sin
efecto y la impresión falla en vez de gastar papel.

La constancia **no lleva QR ni resolución de autorización**: no es un
comprobante tributario y no se declara ante SUNAT. El `hash` que imprime es el
del comprobante anulado, rotulado «Hash del comprobante», para poder cotejarlo
contra el papel que el cliente ya tenía. Si `estado_comprobante`, `hash` y
`baja_pendiente` vienen vacíos no se imprime ese bloque: la venta no pasó por
Bizlinks y un renglón vacío sugeriría un trámite que no existe.

El motivo se imprime completo y envuelto —es la razón de ser del papel—, y
arriba lleva el renglón «Recibí conforme» para que el original firmado sostenga
el egreso de efectivo en el arqueo. La copia se marca `** COPIA **` arriba y
«COPIA - el original quedó en caja» al pie.

Las reglas de repetición son las mismas que las del ticket, con una diferencia:
la clave memorizada compara también **qué papel** es, además de `serie_numero`
y `copia`. Para la constancia, `serie_numero` es el número del comprobante
anulado. Así una constancia y un ticket que por error compartieran número no se
confunden, y la respuesta `200` sigue devolviendo el `serie_numero` que el
backend espera validar.

#### Abrir gaveta

`POST /api/v1/impresion/gaveta` recibe un cuerpo vacío y responde `200`
`{"abierta": true, "impresora": "EPSON TM-T20III"}`. No usa clave de
idempotencia: abrir dos veces la misma gaveta no deja nada a medias, y el
backend a veces sólo quiere el cajón (dar cambio, guardar un depósito) sin
venta de por medio.

#### Estado de la impresora

`POST /api/v1/impresion/estado` responde `200` aunque no haya impresora, con
`disponible: false` y el motivo. Sirve para saber desde el backend por qué no
sale un ticket sin gastar un papel:

```json
{
  "disponible": false,
  "impresora": null,
  "detalle": "No hay ninguna impresora térmica reconocible en esta caja. ...",
  "columnas": 64,
  "pagina_codigos": 19
}
```

#### Impresora de tickets

El host resuelve la impresora en cada petición (nunca la guarda en caché). Lee
`impresora_ticket` de `SmartOne.Perifericos.Host.exe.config`, el archivo que
`MSBuild` copia de `Host\App.config` y queda junto al ejecutable. En la caja se
edita ese `.exe.config`:

```xml
<add key="impresora_ticket" value="EPSON TM-T20III" />
```

Si se deja vacío, se busca una cola térmica reconocible por el nombre (`TM-T`,
`TM-U`, `EPSON TM`, `RECEIPT`, `TICKET`, `THERMAL`, `POS-`). Nunca se usa la
impresora predeterminada de Windows: en un grifo suele ser la láser de la
oficina y el ESC/POS crudo sale por ahí como varias hojas de basura.

Configura `PERIFERICOS_TOKEN` en el entorno de ambos procesos con el mismo valor
aleatorio de al menos 32 caracteres. El host rechaza el arranque si falta. La
API de FastAPI expone `POST /api/v1/pinpad/cobrar`, protegido por autenticación
y el permiso `VEN.EDIT`; envía el mismo `Idempotency-Key` en la cabecera y
`{"monto": 25.50}` en el cuerpo. Si la respuesta no viene o agota el tiempo,
consulta el pinpad y el voucher antes de reintentar. La API todavía no reenvía
`medio_pago`; si algún día necesita cobrar billeteras, el pinpad debe tenerlas
habilitadas por Niubiz (ver *Medio de pago y billeteras*). Las rutas de impresión se
usan igual: `POST /api/v1/impresion/comprobante` con el comprobante completo y
el mismo `Idempotency-Key` de la venta; repetirlo no saca un segundo papel. La
constancia de anulación entra por esa misma ruta con `documento` y `anulacion`
en lugar de `venta`, y con su propia clave derivada del `venta_id`.
Para una prueba no monetaria, FastAPI expone `POST /api/v1/pinpad/probar`,
protegido con autenticación y `VEN.VER`; `comunicacion_ok: true` confirma que el
eco PCL recibió respuesta del equipo. Para el corte del día, el host expone
`POST /api/v1/pinpad/cierre` (operación 15): cierra el lote en el terminal y el
veredicto hay que leerlo en `estado_resultado`, no en `codigo_respuesta`.

Mantén las DLL nativas PCL junto al ejecutable. Si el proceso se reinicia,
las claves de idempotencia en memoria se pierden; antes de repetir un cobro
iniciado antes del reinicio hay que conciliarlo en el terminal.

### Impresión de comprobante

`ImpresionService` recibe los datos mínimos del comprobante, del emisor y del
contexto operativo; no depende de una sesión ni de los modelos de venta del POS.

```csharp
using PuntoVenta.Models.Impresion;
using PuntoVenta.Services;

var impresora = new ImpresionService("EPSON TM-T20III");
impresora.Imprimir(venta, emisor,
    new ContextoImpresion(nombreCajero, numeroTurno, serieMaquina));
```

`venta` y `emisor` son instancias de `ComprobanteImpresion` y
`EmisorImpresion`; se asignan desde los datos del servicio consumidor.

Para que el ticket lleve el bloque del comprobante electrónico, asigna
`venta.Electronico` con los datos que devolvió Bizlinks; sin él el papel sale
sin QR:

```csharp
venta.Electronico = new ComprobanteElectronicoImpresion
{
    Hash = hash,             // se imprime sobre el QR
    ContenidoQr = hash,      // opcional; si falta se usa Hash
    Resolucion = "0340050003955",
    UrlValidacion = "https://sfe.bizlinks.com.pe/",
};
```

Si se omite el nombre en el constructor, se usa `impresora_ticket` de la
configuración del proceso consumidor; si no está configurado, se busca una
cola térmica reconocible. No se usa la impresora predeterminada.

La constancia de anulación tiene su propia entrada, con el mismo emisor y el
mismo contexto porque el cliente tiene que reconocer el mismo negocio y la misma
caja en los dos papeles:

```csharp
impresora.ImprimirConstancia(constancia, emisor, contexto, copia: false);
```

`constancia` es una `ConstanciaAnulacionImpresion`. No lleva QR ni resolución:
no es un comprobante tributario. El armado del papel vive en `TicketConstancia`
y comparte con `TicketVenta` la cabecera del emisor y el pie —cajero, turno,
caja, hora de impresión y versión—, para que los dos papeles se lean como del
mismo sistema.

## Despliegue

- Compilar y ejecutar el servicio consumidor como **x64**.
- Copiar junto al ejecutable consumidor `PCLService.dll`, `PCL_Bridge.dll`,
  `PclUtilities.dll`, `dllsign.dll`, `msvcp110.dll` y `msvcr110.dll` desde
  `nativas`. Son dependencias nativas y no se cargan desde el ensamblado .NET.
- Instalar la impresora térmica en Windows. El módulo envía comandos ESC/POS
  en modo RAW a la cola indicada. Si la ticketera está conectada pero Windows
  todavía no le creó la cola, ver
  [Cola de impresión de la ticketera](#cola-de-impresión-de-la-ticketera).
- Enchufar el pinpad por USB y encenderlo. Windows debe publicarlo como puerto
  serie. No hay que parearlo a mano: `AsegurarServicioEnSegundoPlano()` lo hace
  en el primer arranque y PCL recuerda el pareo en esa máquina. Para comprobar
  una caja recién instalada sin tarjeta, ver
  [Conexión con el equipo](#conexión-con-el-equipo).
- Llevar el `SmartOne.Perifericos.Host.exe.config` junto al ejecutable y poner
  ahí el nombre exacto de la cola térmica en `impresora_ticket`. Si se edita el
  `.exe.config` ya copiado, `MSBuild` no lo vuelve a sobrescribir en la
  siguiente compilación: si hay dudas, bórralo para que se regenere de
  `Host\App.config`.
- La DLL PCL, sus runtimes de Visual C++ y la impresora son requisitos de la
  máquina que ejecuta el servicio, no del servidor remoto.
- `PinpadService` escribe `pinpad.log` junto al ejecutable del proceso
  consumidor (no en el directorio de trabajo). Trae el arranque del servicio
  PCL y la trama de cada operación; es lo primero que se mira cuando el pinpad
  no responde.

### Carpeta de despliegue para otra caja

`CrearPaquete.ps1` (en `Host\Despliegue`, se queda en el repo y **no** viaja en
el paquete) compila en Release y arma `dist\SmartOne.Perifericos.Host\` con los
16 archivos que necesita una caja, más un ZIP hermano para copiar por red o
llevar en un pendrive.

```powershell
.\CrearPaquete.ps1                       # compila y empaqueta en dist\
.\CrearPaquete.ps1 -SinCompilar          # reusa lo último compilado
.\CrearPaquete.ps1 -DetenerServicio      # si el host corre en esta máquina (lo vuelve a levantar)
.\CrearPaquete.ps1 -Token 'p0s_Caja3_2026_ClaveServicioLocal'   # fija el token que viaja en token.txt
.\CrearPaquete.ps1 -SinToken             # paquete sin token.txt: la caja lo resuelve al instalar
```

El `.exe.config` del paquete se **regenera desde `Host\App.config`**, no se copia
de `bin\Release`: así `impresora_ticket` sale vacío y el paquete no arrastra el
nombre de la impresora de la máquina donde se compiló. Tampoco lleva `*.log` ni
`*.pdb`, y `version.txt` deja constancia del commit, la rama, la fecha de armado
y si el paquete incluyó token.

El paquete sale con `token.txt` pregrabado: 32 bytes al azar generados en cada
armado —uno distinto por paquete, para que las cajas no compartan secreto—, o el
valor de `-Token` si se quiere fijar uno. Con `-SinToken` el archivo no se
incluye. Se escribe sin BOM y con un solo salto de línea porque
`IniciarPerifericos.cmd` lo lee con `set /p`, que arrastraría un BOM dentro del
token. En la caja, ese token es el que entra en juego cuando no aparece ningún
`.env` de la API (prioridad 4 de [El token de la caja](#el-token-de-la-caja)); si
la API tiene uno propio, su valor manda y `token.txt` se reescribe con el de
ella.

En la caja, el paquete se instala y se verifica con `Instalar.ps1`, que es
idempotente y no necesita consola elevada:

```powershell
Get-ChildItem | Unblock-File                  # sólo si el ZIP vino de otra máquina o de internet
.\Instalar.ps1                                # toma el PERIFERICOS_TOKEN del .env y sincroniza los dos lados
.\Instalar.ps1 -Token 'p0s_Caja3_2026_ClaveServicioLocal'   # forzar un valor concreto
.\Instalar.ps1 -TokenAuto                     # rotar el secreto en los dos lados
.\Instalar.ps1 -EnvApi 'D:\api\.env'          # si el .env no está entre las carpetas vecinas
.\Instalar.ps1 -SinTocarApi                   # API en otra máquina: genera y muestra el token
.\Instalar.ps1 -Impresora 'EPSON TM-T20III'   # fijar la cola (debe existir ya) si no se autodetecta
.\Instalar.ps1 -PrepararImpresora -Impresora 'EPSON TM-T20III'   # y crearla si falta (pide UAC)
.\Instalar.ps1 -SinArrancar                   # revisar sin levantar el host
.\Instalar.ps1 -Quitar                        # detener y desinstalar de esta caja
```

Hace cinco pasos y termina con un informe; devuelve `exit 1` si algo quedó en
`FALLO`, no si quedó en `AVISO`:

1. Requisitos: Windows x64, .NET Framework 4.8 (`Release` 528040 o más) y los
   10 archivos obligatorios del paquete. El `.exe.config` es un `AVISO` aparte:
   sin él no se puede fijar la impresora con `-Impresora`.
2. Periféricos: busca la cola térmica entre las instaladas con el mismo patrón
   de nombres que usa el módulo, y el pinpad por PnP (`VID_0B00`, Ingenico) o
   por la existencia de algún puerto serie. Aquí sólo avisa: si falta el
   periférico, se instala después y no hay que repetir el paso. Con
   `-PrepararImpresora` y una cola que falta, en cambio, llama al asistente y
   vuelve a leer la lista antes de informar; el `AVISO` de "no hay ninguna
   impresora térmica" nombra al asistente, que también se puede ejecutar suelto.
3. Impresora fijada con `-Impresora`: si el nombre no existe en esa máquina es
   `FALLO` y no se registra ni se arranca nada. Un nombre elegido a mano se
   toma como decisión deliberada, no como algo a adivinar.
4. Token y arranque: resuelve el token como se describe en
   [El token de la caja](#el-token-de-la-caja) —sincronizando el `.env` de la
   API si hace falta—, escribe `token.txt` y delega el registro de la tarea en
   `RegistrarArranqueAutomatico.ps1`; no duplica esa lógica. Un token inválido
   es `FALLO` y no se registra ni se arranca nada.
5. Arranque y prueba de humo: espera a que el puerto escuche y consulta
   `/api/v1/impresion/estado` y `/api/v1/pinpad/probar`. Un `401` con el host
   ya en marcha es `AVISO` —el proceso vivo sigue con el token anterior y hay
   que reiniciarlo— y además se saltea la prueba del pinpad.

`-TokenAuto` genera 32 bytes al azar en base64url (43 caracteres, dentro del
alfabeto que valida el registrador) y lo imprime. En el caso normal —la API en la
misma máquina— no hay nada que pegar: el instalador adopta el token del `.env` y,
si la API todavía no tiene uno, lo escribe él mismo en los dos lados. Cuando no
hay `.env` a la vista, el host arranca de una con el `token.txt` del paquete y el
informe imprime ese valor para copiarlo en `PERIFERICOS_TOKEN` de la API.

### Cola de impresión de la ticketera

Conectar la ticketera por USB no siempre es suficiente. El caso que apareció en
la primera caja real: Windows la publicaba dos veces en el Administrador de
dispositivos (`EPSON TM-T20III`, como `SoftwareDevice` y como `USB`,
`VID_04B8&PID_0E28`, sin ningún problema de estado), pero `Get-Printer` no
devolvía ninguna cola suya y tampoco había driver de Epson instalado. El puerto
físico estaba bien y aun así `/api/v1/impresion/estado` respondía
`disponible:false`: el host no se equivocaba, le faltaba la cola.

`PrepararImpresora.ps1` (en `Host\Despliegue`, viaja en el paquete) la crea con el
driver de bandeja **Generic / Text Only** de Windows (`prnge001.inf`), que es el
paso directo de ESC/POS crudo: no reinterpreta el trabajo, sólo lo entrega al
puerto. Es el mismo criterio con el que imprime el módulo.

```powershell
.\PrepararImpresora.ps1                                  # 'EPSON TM-T20III' en el primer USB libre
.\PrepararImpresora.ps1 -Nombre 'EPSON TM-T20III' -Puerto 'USB001'
.\PrepararImpresora.ps1 -Forzar                          # la rehace aunque exista
.\PrepararImpresora.ps1 -Quitar                          # la elimina; el driver queda
```

Decisiones que no son obvias:

- **Pide UAC, y sólo cuando hay algo que hacer.** Crear una cola es una
  operación de máquina. El script se vuelve a abrir elevado por su cuenta (mismo
  `Start-Process -Verb RunAs` que usa `RegistrarArranqueAutomatico.ps1` con las
  tareas) y, si al terminar resulta que la cola ya existía con el mismo driver,
  no toca nada y sale con código 0. Por eso `Instalar.ps1` puede seguir siendo
  no elevado: el UAC lo pide el asistente, y su `-PrepararImpresora` sólo lo
  invoca cuando de verdad falta la cola.
- **No cuenta su propio puerto como ocupado.** La primera versión elegía "el
  primer USB libre" mirando todos los puertos en uso, así que en la segunda
  corrida encontraba el `USB001` que ella misma había ocupado y se negaba con
  "todos los puertos USB están ocupados". Ahora la comprobación previa va primero
  y los puertos de las demás colas se cuentan sin contar la nuestra.
- **No toca la impresora predeterminada.** Agregar una cola puede cambiarla. El
  módulo nunca usa la predeterminada y no depende de ella, pero el script la
  devuelve a la que estaba para no moverle la impresora a las otras
  aplicaciones de la caja.
- **Nada de esto ocurre en el arranque del host.** La cola se prepara una vez,
  cuando la caja se instala. `ImpresionService` resuelve la impresora en cada
  comprobante, leyendo las colas instaladas en ese instante, así que una cola
  creada mientras el host corre ya se ve sin reiniciarlo.
- **El nombre por defecto cumple el patrón que busca el módulo**
  (`TM-T`, `TM-U`, `EPSON TM`, `RECEIPT`, `TICKET`, `THERMAL`, `POS-`, en ese
  orden), así que no hace falta escribir `impresora_ticket` en el
  `.exe.config` para que se encuentre sola.
