# Protocolo de Aplicación de la Plataforma de Telemetría

## Control del documento

| Campo | Valor |
|---|---|
| Proyecto | Plataforma Distribuida de Telemetría y Gestión de Infraestructura Inteligente |
| Asignatura | Telemática / Internet: Arquitectura y Protocolos |
| Versión del protocolo | 2.0 |
| Lenguajes de implementación | C y Python |
| Responsables de la primera versión | Isa C y Wendy |
| Revisión técnica | Todo el equipo |

---

## Tabla de contenido

1. [Introducción](#1-introducción)
2. [Objetivos del protocolo](#2-objetivos-del-protocolo)
3. [Componentes participantes](#3-componentes-participantes)
4. [Protocolos de transporte](#4-protocolos-de-transporte)
5. [Configuración de red](#5-configuración-de-red)
6. [Codificación y formato general](#6-codificación-y-formato-general)
7. [Identificación de nodos](#7-identificación-de-nodos)
8. [Variables de telemetría](#8-variables-de-telemetría)
9. [Estados de los nodos](#9-estados-de-los-nodos)
10. [Tipos de mensajes](#10-tipos-de-mensajes)
11. [Especificación de solicitudes y respuestas](#11-especificación-de-solicitudes-y-respuestas)
12. [Tipos de alerta](#12-tipos-de-alerta)
13. [Códigos de error](#13-códigos-de-error)
14. [Reglas de validación](#14-reglas-de-validación)
15. [Delimitación de mensajes TCP](#15-delimitación-de-mensajes-tcp)
16. [Manejo de conexiones TCP](#16-manejo-de-conexiones-tcp)
17. [Manejo de telemetría UDP](#17-manejo-de-telemetría-udp)
18. [Ejemplos completos de intercambio](#18-ejemplos-completos-de-intercambio)
19. [Seguridad y robustez](#19-seguridad-y-robustez)
20. [Concurrencia](#20-concurrencia)
21. [Pruebas mínimas del protocolo](#21-pruebas-mínimas-del-protocolo)
22. [Relación con las capas TCP/IP](#22-relación-con-las-capas-tcpip)

---

## 1. Introducción

Este documento especifica el protocolo de capa de aplicación utilizado por la Plataforma Distribuida de Telemetría y Gestión de Infraestructura Inteligente.

El protocolo permite la comunicación entre los siguientes componentes:

1. Nodos de telemetría simulados.
2. Servidor central.
3. Clientes operadores.
4. Servicio web de consulta.

El protocolo fue diseñado específicamente para este proyecto y está basado en mensajes de texto. No se utiliza HTTP, MQTT ni otro protocolo de aplicación existente para la comunicación principal entre los nodos, los clientes operadores y el servidor central.

HTTP se utiliza únicamente para proporcionar la interfaz web de consulta requerida por el proyecto.

---

## 2. Objetivos del protocolo

El protocolo tiene los siguientes objetivos:

- Permitir que los nodos envíen mediciones al servidor mediante UDP.
- Permitir que los clientes operadores realicen consultas mediante TCP.
- Identificar de manera única cada nodo de telemetría.
- Consultar el estado general del sistema.
- Consultar los nodos registrados y sus estados.
- Consultar las últimas mediciones de un nodo específico.
- Consultar las alertas recientes.
- Informar errores mediante códigos y descripciones estandarizadas.
- Facilitar la implementación compatible entre el servidor en C y los clientes en Python.
- Permitir el conteo de mensajes UDP enviados, recibidos y posiblemente perdidos.
- Permitir que el servidor continúe funcionando ante mensajes incorrectos o desconexiones.

---

## 3. Componentes participantes

### 3.1. Nodo de telemetría

El nodo de telemetría es un programa escrito en Python que simula un dispositivo IoT.

Cada nodo debe:

- Tener un identificador único.
- Simular por lo menos tres variables.
- Resolver mediante DNS el nombre del servidor.
- Enviar mediciones periódicamente mediante UDP.
- Incrementar un número de secuencia por cada mensaje enviado.
- Registrar la cantidad de mensajes transmitidos.
- Manejar errores de comunicación sin finalizar abruptamente.

Deben ejecutarse simultáneamente cinco o más nodos.

### 3.2. Servidor central

El servidor central es un programa escrito en C.

El servidor debe:

- Recibir los mensajes de telemetría mediante UDP.
- Validar los mensajes recibidos.
- Identificar los nodos de telemetría.
- Registrar las últimas mediciones de cada nodo.
- Determinar cuáles nodos se encuentran activos.
- Detectar valores anómalos.
- Generar alertas.
- Atender consultas de clientes operadores mediante TCP.
- Atender al menos dos operadores simultáneamente.
- Responder mediante los mensajes definidos en este protocolo.
- Manejar conexiones, desconexiones y mensajes incorrectos.
- Continuar funcionando después de recibir información inválida.
- Registrar la cantidad de mensajes UDP recibidos.
- Estimar la cantidad de mensajes UDP perdidos.

### 3.3. Cliente operador

El cliente operador es un programa escrito en Python.

El cliente debe:

- Resolver mediante DNS el nombre del servidor.
- Establecer una conexión TCP con el servidor.
- Enviar las solicitudes definidas en este protocolo.
- Recibir e interpretar las respuestas.
- Mostrar la información al operador.
- Consultar nodos registrados.
- Consultar un nodo específico.
- Consultar alertas recientes.
- Consultar el estado general del sistema.
- Manejar errores de conexión.
- Manejar respuestas inválidas.
- Manejar desconexiones sin finalizar abruptamente.

### 3.4. Servicio web

El servicio web proporciona una interfaz HTTP de solo lectura.

El servicio web debe permitir consultar:

- Estado del servidor.
- Cantidad de nodos registrados.
- Nodos activos.
- Últimas mediciones.
- Alertas recientes.

El servicio web consulta al servidor central mediante TCP utilizando el protocolo definido en este documento. De esta forma, el servidor central se mantiene como la fuente oficial de información.

HTTP no reemplaza la comunicación principal entre los nodos, los operadores y el servidor.

---

## 4. Protocolos de transporte

### 4.1. UDP para telemetría

Los nodos envían sus mediciones al servidor utilizando UDP.

UDP se utiliza porque:

- Las mediciones se generan periódicamente.
- La pérdida ocasional de una medición puede tolerarse.
- Las siguientes mediciones vuelven a actualizar el estado del nodo.
- UDP tiene menor sobrecarga que TCP.
- UDP no requiere establecer una conexión antes de transmitir.
- Es adecuado para datos frecuentes que cambian constantemente.

El número de secuencia incluido en cada mensaje permite detectar posibles pérdidas de datagramas.

### 4.2. TCP para consultas

Los clientes operadores realizan sus consultas utilizando TCP.

TCP se utiliza porque:

- Las consultas requieren entrega confiable.
- Las respuestas deben llegar completas.
- Los datos deben recibirse en orden.
- Permite detectar una desconexión.
- Es adecuado para mantener una sesión de consulta.
- Las operaciones solicitadas por el operador no deben perderse silenciosamente.

### 4.3. HTTP para la interfaz web

HTTP se utiliza únicamente para permitir que un navegador consulte información general del sistema.

El servicio web obtiene la información del servidor central mediante consultas TCP definidas en este protocolo.

---

## 5. Configuración de red

Los siguientes valores se proponen para el desarrollo inicial:

| Servicio | Protocolo de transporte | Puerto propuesto |
|---|---|---:|
| Recepción de telemetría | UDP | `5000` |
| Consultas de operadores | TCP | `5001` |
| Servicio web | HTTP sobre TCP | `8080` |

Los puertos deben almacenarse en archivos de configuración o variables de entorno. No deben quedar repetidos como valores fijos en diferentes archivos del código.

Los clientes y nodos deben localizar al servidor mediante un nombre DNS. El código no debe contener una dirección IP pública fija.

Ejemplo de configuración:

```env
SERVER_HOST=telemetria.example.com
SERVER_UDP_PORT=5000
SERVER_TCP_PORT=5001
WEB_PORT=8080
```

Durante el desarrollo local se permite utilizar:

```text
localhost
```

Para las pruebas finales debe utilizarse el dominio DNS del servidor desplegado en la nube.

---

## 6. Codificación y formato general

Todos los mensajes deben cumplir las siguientes reglas:

- La codificación utilizada es UTF-8.
- Los mensajes están basados en texto.
- Los campos se separan mediante el carácter `|`.
- Las listas se separan mediante el carácter `,`.
- Los registros de una colección se separan mediante el carácter `;`.
- Los números decimales utilizan punto.
- Los mensajes TCP terminan con el carácter de salto de línea `\n`.
- Cada datagrama UDP contiene exactamente un mensaje completo.
- El tamaño máximo de un mensaje es de 1024 bytes.
- Los nombres de mensajes, variables, estados y alertas se escriben en mayúsculas.
- Los mensajes no deben contener espacios antes o después de los separadores.
- Los campos no pueden contener los caracteres reservados `|`, `,`, `;`, `\n` o `\r`.
- Los valores numéricos deben ser finitos.
- No se aceptan valores como `NaN`, `Infinity` o `-Infinity`.

Formato general:

```text
MESSAGE_TYPE|PARAMETER_1|PARAMETER_2|...\n
```

Ejemplo:

```text
GET_NODE|NODE03\n
```

En la documentación, `\n` representa el salto de línea. Al transmitir el mensaje, debe enviarse como un salto de línea real.

---

## 7. Identificación de nodos

Cada nodo debe tener un identificador único con el siguiente formato:

```text
NODE seguido de dos dígitos
```

Expresión regular de referencia:

```text
^NODE[0-9]{2}$
```

Ejemplos válidos:

```text
NODE01
NODE02
NODE15
NODE99
```

Ejemplos inválidos:

```text
NODE1
node01
SENSOR01
NODE-01
NODE|01
```

El servidor debe rechazar cualquier mensaje que contenga un identificador inválido.

---

## 8. Variables de telemetría

El protocolo define inicialmente cuatro variables:

| Código | Descripción | Unidad recomendada |
|---|---|---|
| `TEMP` | Temperatura | Grados Celsius |
| `HUM` | Humedad relativa | Porcentaje |
| `ENERGY` | Consumo energético | Kilovatios |
| `VIBRATION` | Nivel de vibración | Milímetros por segundo |

Cada nodo debe simular por lo menos tres de estas variables.

Para mantener un comportamiento uniforme, se recomienda que todos los nodos simulen las cuatro variables.

---

## 9. Estados de los nodos

Un nodo puede encontrarse en uno de los siguientes estados:

| Estado | Descripción |
|---|---|
| `ACTIVE` | El servidor ha recibido telemetría reciente del nodo |
| `INACTIVE` | El servidor no ha recibido telemetría durante el tiempo máximo permitido |

Un nodo se considera inactivo cuando han transcurrido más de 15 segundos desde la recepción de su última medición.

El tiempo de 15 segundos debe poder modificarse mediante la configuración del servidor.

---

## 10. Tipos de mensajes

### 10.1. Mensajes enviados por UDP

| Mensaje | Emisor | Receptor | Descripción |
|---|---|---|---|
| `TELEMETRY` | Nodo | Servidor | Envía la medición de una variable |

### 10.2. Solicitudes enviadas por TCP

| Mensaje | Emisor | Receptor | Descripción |
|---|---|---|---|
| `GET_STATUS` | Cliente | Servidor | Consulta el estado general |
| `GET_NODES` | Cliente | Servidor | Consulta los nodos registrados |
| `GET_NODE` | Cliente | Servidor | Consulta un nodo específico |
| `GET_ALERTS` | Cliente | Servidor | Consulta las alertas recientes |

### 10.3. Respuestas enviadas por TCP

| Mensaje | Emisor | Receptor | Descripción |
|---|---|---|---|
| `STATUS` | Servidor | Cliente | Informa el estado general |
| `NODES` | Servidor | Cliente | Informa los nodos registrados |
| `NODE_DATA` | Servidor | Cliente | Informa las mediciones de un nodo |
| `ALERTS` | Servidor | Cliente | Informa las alertas recientes |
| `ERROR` | Servidor | Cliente | Informa un error |

---

## 11. Especificación de solicitudes y respuestas

### 11.1. Envío de telemetría

Transporte:

```text
UDP
```

Formato:

```text
TELEMETRY|NODE_ID|SEQUENCE_NUMBER|VARIABLE|VALUE
```

Parámetros:

| Posición | Campo | Tipo | Descripción |
|---:|---|---|---|
| 1 | `TELEMETRY` | Texto | Tipo de mensaje |
| 2 | `NODE_ID` | Texto | Identificador único del nodo |
| 3 | `SEQUENCE_NUMBER` | Entero | Número consecutivo del mensaje |
| 4 | `VARIABLE` | Texto | Variable medida |
| 5 | `VALUE` | Decimal | Valor de la medición |

Ejemplo:

```text
TELEMETRY|NODE03|15|TEMP|24.8
```

Cada nodo comienza su número de secuencia en `1` y lo incrementa en uno por cada datagrama UDP enviado.

Ejemplo:

```text
TELEMETRY|NODE03|1|TEMP|24.8
TELEMETRY|NODE03|2|HUM|61.5
TELEMETRY|NODE03|3|ENERGY|18.4
TELEMETRY|NODE03|4|VIBRATION|2.1
```

El servidor no envía confirmación por cada mensaje UDP. La ausencia de confirmación conserva el comportamiento simple y no confiable propio de UDP.

El servidor registra el número de secuencia recibido. Si existe un salto entre números consecutivos, puede estimar la cantidad de mensajes perdidos.

Ejemplo:

```text
Secuencias recibidas: 10, 11, 14
Posibles mensajes perdidos: 2
Secuencias faltantes: 12 y 13
```

La detección representa una estimación. Un mensaje retrasado o recibido fuera de orden no debe contarse definitivamente como perdido sin aplicar la lógica definida por el servidor.

---

### 11.2. Consulta del estado general

Transporte:

```text
TCP
```

Solicitud:

```text
GET_STATUS
```

Respuesta:

```text
STATUS|OK|REGISTERED=TOTAL|ACTIVE=TOTAL|ALERTS=TOTAL|UDP_RECEIVED=TOTAL|UDP_LOST=TOTAL
```

Ejemplo:

```text
STATUS|OK|REGISTERED=5|ACTIVE=4|ALERTS=2|UDP_RECEIVED=250|UDP_LOST=3
```

Significado:

| Campo | Descripción |
|---|---|
| `REGISTERED` | Cantidad total de nodos conocidos |
| `ACTIVE` | Cantidad de nodos activos |
| `ALERTS` | Cantidad de alertas almacenadas |
| `UDP_RECEIVED` | Cantidad de mensajes UDP recibidos |
| `UDP_LOST` | Cantidad estimada de mensajes UDP perdidos |

---

### 11.3. Consulta de nodos

Transporte:

```text
TCP
```

Solicitud:

```text
GET_NODES
```

Respuesta:

```text
NODES|OK|COUNT|NODE_ID,STATE;NODE_ID,STATE
```

Ejemplo:

```text
NODES|OK|3|NODE01,ACTIVE;NODE02,INACTIVE;NODE03,ACTIVE
```

Si no existen nodos registrados:

```text
NODES|OK|0|NO_DATA
```

El campo `COUNT` indica la cantidad de nodos incluidos en la respuesta.

Esta respuesta permite visualizar tanto los nodos activos como los inactivos. El cliente puede filtrar los nodos que tengan el estado `ACTIVE`.

---

### 11.4. Consulta de un nodo específico

Transporte:

```text
TCP
```

Solicitud:

```text
GET_NODE|NODE_ID
```

Ejemplo:

```text
GET_NODE|NODE03
```

Respuesta:

```text
NODE_DATA|OK|NODE_ID|STATE|TEMP=VALUE|HUM=VALUE|ENERGY=VALUE|VIBRATION=VALUE|LAST_SEEN=TIMESTAMP
```

Ejemplo:

```text
NODE_DATA|OK|NODE03|ACTIVE|TEMP=24.8|HUM=61.5|ENERGY=18.4|VIBRATION=2.1|LAST_SEEN=2026-09-12T20:35:10Z
```

La fecha y hora utilizan el formato ISO 8601 en UTC:

```text
YYYY-MM-DDTHH:MM:SSZ
```

Si una variable todavía no tiene una medición, se utiliza `NO_DATA`:

```text
NODE_DATA|OK|NODE03|ACTIVE|TEMP=24.8|HUM=61.5|ENERGY=NO_DATA|VIBRATION=NO_DATA|LAST_SEEN=2026-09-12T20:35:10Z
```

Si el nodo no existe:

```text
ERROR|404|NODE_NOT_FOUND
```

---

### 11.5. Consulta de alertas recientes

Transporte:

```text
TCP
```

Solicitud:

```text
GET_ALERTS
```

Respuesta:

```text
ALERTS|OK|COUNT|NODE_ID,ALERT_TYPE,VALUE,TIMESTAMP;NODE_ID,ALERT_TYPE,VALUE,TIMESTAMP
```

Ejemplo:

```text
ALERTS|OK|2|NODE03,TEMP_HIGH,42.1,2026-09-12T20:35:10Z;NODE04,VIBRATION_HIGH,12.5,2026-09-12T20:36:42Z
```

Si no existen alertas:

```text
ALERTS|OK|0|NO_DATA
```

El servidor devuelve como máximo las 20 alertas más recientes, ordenadas desde la más reciente hasta la más antigua.

El límite de alertas debe poder modificarse mediante configuración.

---

## 12. Tipos de alerta

El protocolo define inicialmente los siguientes tipos:

| Tipo de alerta | Descripción |
|---|---|
| `TEMP_HIGH` | Temperatura superior al límite permitido |
| `HUM_HIGH` | Humedad superior al límite permitido |
| `ENERGY_HIGH` | Consumo energético superior al límite permitido |
| `VIBRATION_HIGH` | Vibración superior al límite permitido |

Los valores exactos que generan las alertas deben almacenarse en la configuración del servidor.

Valores iniciales propuestos:

| Variable | Condición de alerta propuesta |
|---|---|
| `TEMP` | Mayor que 40 °C |
| `HUM` | Mayor que 85 % |
| `ENERGY` | Mayor que 50 kW |
| `VIBRATION` | Mayor que 10 mm/s |

Estos valores deben ser aprobados por el equipo antes de implementar la detección de anomalías.

---

## 13. Códigos de error

Los mensajes de error tienen el siguiente formato:

```text
ERROR|CODE|DESCRIPTION
```

Códigos definidos:

| Código | Nombre | Uso |
|---:|---|---|
| `400` | Solicitud incorrecta | El mensaje tiene formato o valores inválidos |
| `404` | Recurso no encontrado | El nodo solicitado no existe |
| `500` | Error interno | El servidor no pudo procesar una solicitud válida |

Descripciones definidas:

| Descripción | Código | Significado |
|---|---:|---|
| `INVALID_MESSAGE` | 400 | Tipo de mensaje desconocido o estructura incorrecta |
| `INVALID_NODE_ID` | 400 | Identificador de nodo inválido |
| `INVALID_SEQUENCE` | 400 | Número de secuencia inválido |
| `INVALID_VARIABLE` | 400 | Variable no reconocida |
| `INVALID_VALUE` | 400 | Valor numérico inválido |
| `MESSAGE_TOO_LONG` | 400 | El mensaje supera 1024 bytes |
| `NODE_NOT_FOUND` | 404 | El nodo solicitado no está registrado |
| `INTERNAL_SERVER_ERROR` | 500 | Error inesperado en el servidor |

Ejemplos:

```text
ERROR|400|INVALID_MESSAGE
ERROR|400|INVALID_NODE_ID
ERROR|400|INVALID_VARIABLE
ERROR|404|NODE_NOT_FOUND
ERROR|500|INTERNAL_SERVER_ERROR
```

El servidor no debe finalizar su ejecución después de recibir un mensaje incorrecto.

---

## 14. Reglas de validación

### 14.1. Validación de mensajes UDP

Un mensaje `TELEMETRY` es válido únicamente si:

- Contiene exactamente cinco campos.
- El primer campo es `TELEMETRY`.
- El identificador cumple el formato `NODE` seguido de dos dígitos.
- El número de secuencia es un entero positivo.
- La variable pertenece a la lista de variables admitidas.
- El valor puede convertirse a un número decimal finito.
- El mensaje no supera 1024 bytes.

Ejemplo válido:

```text
TELEMETRY|NODE01|25|TEMP|26.7
```

Ejemplos inválidos:

```text
TELEMETRY
TELEMETRY|NODE01|TEMP|26.7
TELEMETRY|NODE1|25|TEMP|26.7
TELEMETRY|NODE01|ABC|TEMP|26.7
TELEMETRY|NODE01|25|PRESSURE|26.7
TELEMETRY|NODE01|25|TEMP|ABC
```

Como UDP no establece una conexión, el servidor puede registrar el error sin responder al nodo.

### 14.2. Validación de solicitudes TCP

Las solicitudes sin parámetros deben contener exactamente un campo:

```text
GET_STATUS
GET_NODES
GET_ALERTS
```

`GET_NODE` debe contener exactamente dos campos:

```text
GET_NODE|NODE03
```

Ejemplos inválidos:

```text
GET_STATUS|NODE03
GET_NODE
GET_NODE|NODE03|EXTRA
GET_ALERTS|10
UNKNOWN_MESSAGE
```

Ante una solicitud TCP inválida, el servidor debe responder:

```text
ERROR|400|INVALID_MESSAGE
```

---

## 15. Delimitación de mensajes TCP

TCP transmite un flujo continuo de bytes. Una llamada a `recv()` no garantiza que se reciba exactamente un mensaje completo.

Por esta razón, cada mensaje TCP termina con:

```text
\n
```

Ejemplo transmitido:

```text
GET_NODE|NODE03\n
```

El receptor debe:

1. Acumular los bytes recibidos.
2. Buscar el carácter `\n`.
3. Extraer el mensaje completo.
4. Conservar cualquier información posterior para el siguiente mensaje.
5. Rechazar el mensaje si supera 1024 bytes antes de encontrar `\n`.

El salto de línea no forma parte de los campos después de interpretar el mensaje.

---

## 16. Manejo de conexiones TCP

El cliente puede conservar una conexión TCP para realizar varias consultas.

Ejemplo de una misma conexión:

```text
Cliente -> Servidor: GET_STATUS
Servidor -> Cliente: STATUS|OK|REGISTERED=5|ACTIVE=5|ALERTS=1|UDP_RECEIVED=250|UDP_LOST=2

Cliente -> Servidor: GET_NODE|NODE03
Servidor -> Cliente: NODE_DATA|OK|NODE03|ACTIVE|TEMP=24.8|HUM=61.5|ENERGY=18.4|VIBRATION=2.1|LAST_SEEN=2026-09-12T20:35:10Z

Cliente -> Servidor: GET_ALERTS
Servidor -> Cliente: ALERTS|OK|1|NODE03,TEMP_HIGH,42.1,2026-09-12T20:34:20Z
```

El cliente debe cerrar el socket cuando termine.

El servidor debe detectar el cierre de la conexión y liberar los recursos utilizados por ese cliente.

Si el cliente pierde la conexión, debe mostrar el error y permitir intentar una nueva conexión sin cerrar abruptamente la interfaz.

---

## 17. Manejo de telemetría UDP

Cada nodo envía una medición por datagrama.

Ejemplo de un ciclo de `NODE01`:

```text
TELEMETRY|NODE01|101|TEMP|24.8
TELEMETRY|NODE01|102|HUM|61.5
TELEMETRY|NODE01|103|ENERGY|18.4
TELEMETRY|NODE01|104|VIBRATION|2.1
```

El servidor debe guardar:

- Identificador del nodo.
- Último número de secuencia recibido.
- Último valor de cada variable.
- Fecha y hora de la última medición.
- Estado del nodo.
- Cantidad de mensajes recibidos.
- Cantidad estimada de mensajes perdidos.

El servidor debe tolerar:

- Mensajes duplicados.
- Mensajes recibidos fuera de orden.
- Saltos en los números de secuencia.
- Valores inválidos.
- Datagramas incompletos.
- Nodos que dejan de transmitir.

---

## 18. Ejemplos completos de intercambio

### 18.1. Telemetría normal

```text
Nodo -> Servidor UDP:
TELEMETRY|NODE01|1|TEMP|24.8

Nodo -> Servidor UDP:
TELEMETRY|NODE01|2|HUM|61.5

Nodo -> Servidor UDP:
TELEMETRY|NODE01|3|ENERGY|18.4

Nodo -> Servidor UDP:
TELEMETRY|NODE01|4|VIBRATION|2.1
```

### 18.2. Consulta del estado general

```text
Cliente -> Servidor TCP:
GET_STATUS

Servidor -> Cliente TCP:
STATUS|OK|REGISTERED=1|ACTIVE=1|ALERTS=0|UDP_RECEIVED=4|UDP_LOST=0
```

### 18.3. Consulta de nodos

```text
Cliente -> Servidor TCP:
GET_NODES

Servidor -> Cliente TCP:
NODES|OK|1|NODE01,ACTIVE
```

### 18.4. Consulta de un nodo

```text
Cliente -> Servidor TCP:
GET_NODE|NODE01

Servidor -> Cliente TCP:
NODE_DATA|OK|NODE01|ACTIVE|TEMP=24.8|HUM=61.5|ENERGY=18.4|VIBRATION=2.1|LAST_SEEN=2026-09-12T20:35:10Z
```

### 18.5. Generación de una alerta

```text
Nodo -> Servidor UDP:
TELEMETRY|NODE01|5|TEMP|42.1
```

El servidor detecta que el valor supera el límite configurado y registra:

```text
NODE01,TEMP_HIGH,42.1,2026-09-12T20:36:00Z
```

Después, un operador consulta:

```text
Cliente -> Servidor TCP:
GET_ALERTS
```

El servidor responde:

```text
ALERTS|OK|1|NODE01,TEMP_HIGH,42.1,2026-09-12T20:36:00Z
```

### 18.6. Consulta de un nodo inexistente

```text
Cliente -> Servidor TCP:
GET_NODE|NODE99
```

Respuesta:

```text
ERROR|404|NODE_NOT_FOUND
```

### 18.7. Mensaje incorrecto

```text
Cliente -> Servidor TCP:
GET_UNKNOWN|NODE01
```

Respuesta:

```text
ERROR|400|INVALID_MESSAGE
```

---

## 19. Seguridad y robustez

Aunque el proyecto tiene fines académicos, la implementación debe cumplir las siguientes medidas básicas:

- Limitar cada mensaje a 1024 bytes.
- Validar la cantidad de campos antes de acceder a ellos.
- Validar todos los valores numéricos.
- No confiar en datos recibidos desde la red.
- Evitar desbordamientos de búfer en el servidor C.
- Finalizar correctamente las cadenas de C con `\0`.
- No utilizar funciones inseguras para copiar cadenas.
- Manejar errores de `socket`, `bind`, `listen`, `accept`, `recv`, `recvfrom`, `send` y `sendto`.
- Cerrar los sockets que ya no se utilicen.
- Liberar los recursos asociados a clientes desconectados.
- No finalizar el servidor completo por un mensaje incorrecto.
- No incluir direcciones IP públicas directamente en el código.
- No mostrar mensajes técnicos incomprensibles al operador final.
- Registrar los errores necesarios para facilitar las pruebas.

Este protocolo no incluye autenticación ni cifrado. Estas funciones quedan fuera del alcance inicial del proyecto académico.

---

## 20. Concurrencia

El protocolo permite que varios nodos envíen telemetría y que varios operadores realicen consultas al mismo tiempo.

El servidor debe soportar simultáneamente:

- Cinco o más nodos enviando datagramas UDP.
- Dos o más clientes operadores conectados mediante TCP.
- El servicio web realizando consultas TCP.

La estrategia de concurrencia del servidor puede implementarse mediante:

- Hilos.
- Procesos.
- Multiplexación de sockets.
- Otra estrategia justificada técnicamente.

La decisión debe justificarse en el informe técnico.

La información compartida de nodos y alertas debe protegerse para evitar condiciones de carrera.

---

## 21. Pruebas mínimas del protocolo

El equipo debe ejecutar y documentar las siguientes pruebas:

| Prueba | Resultado esperado |
|---|---|
| Enviar telemetría válida | El servidor actualiza la medición |
| Enviar una variable inválida | El servidor descarta el mensaje sin cerrarse |
| Enviar un valor inválido | El servidor descarta el mensaje sin cerrarse |
| Consultar el estado general | El servidor devuelve `STATUS` |
| Consultar los nodos | El servidor devuelve `NODES` |
| Consultar un nodo existente | El servidor devuelve `NODE_DATA` |
| Consultar un nodo inexistente | El servidor devuelve `ERROR\|404\|NODE_NOT_FOUND` |
| Consultar alertas sin registros | El servidor devuelve `ALERTS\|OK\|0\|NO_DATA` |
| Generar una medición anómala | El servidor registra una alerta |
| Enviar una solicitud desconocida | El servidor devuelve `ERROR\|400\|INVALID_MESSAGE` |
| Desconectar un cliente | El servidor continúa funcionando |
| Ejecutar dos clientes | Ambos clientes reciben respuestas |
| Ejecutar cinco nodos | El servidor recibe telemetría simultánea |
| Omitir una secuencia UDP | El servidor registra una posible pérdida |
| Utilizar el dominio DNS | La comunicación funciona sin IP fija |
| Ejecutar desde otra red | El servidor responde mediante Internet |
| Reiniciar el contenedor | El servidor vuelve a recibir conexiones |
| Enviar un mensaje demasiado largo | El servidor rechaza el mensaje sin cerrarse |

---

## 22. Relación con las capas TCP/IP

El funcionamiento del protocolo se relaciona con las capas TCP/IP de la siguiente manera:

| Capa | Elemento del proyecto |
|---|---|
| Aplicación | Protocolo de telemetría definido en este documento |
| Transporte | TCP para consultas, UDP para telemetría y TCP para HTTP |
| Internet | Direccionamiento IP y enrutamiento hacia la nube |
| Acceso a la red | Ethernet o Wi-Fi utilizado por los equipos |

Wireshark debe permitir observar:

- Las direcciones IP de origen y destino.
- Los puertos de origen y destino.
- El protocolo de transporte.
- El establecimiento de las conexiones TCP.
- Los datagramas UDP.
- Los mensajes de texto definidos por este protocolo.
- La correspondencia entre las capas de aplicación, transporte y red.