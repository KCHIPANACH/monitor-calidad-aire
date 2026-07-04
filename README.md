# Dashboard de Calidad del Aire (en vivo)

Tablero web que muestra en tiempo real la telemetría del monitor de calidad
del aire simulado en Wokwi. Se conecta por MQTT sobre WebSocket a un broker
público y actualiza los valores automáticamente.

**En vivo:** https://kchipanach.github.io/monitor-calidad-aire/

## Qué muestra

- Semáforo de calidad del aire (verde / amarillo / rojo)
- CO2 en ppm con barra de nivel
- Temperatura y humedad
- Estado de la ventana y del ventilador
- Gráfica del historial de CO2

Si no llega ningún dato, muestra un aviso para abrir el proyecto de Wokwi y
darle play. Gracias al flag *retain* del broker, al abrir el dashboard se ve
de inmediato el último valor publicado.

## Cómo se conecta

No hay conexión directa con Wokwi. Ambos se encuentran en un broker MQTT:

```
Wokwi (ESP32)  --publica-->  broker.emqx.io  --entrega-->  Dashboard
                     mismo topic (mismo "canal")
```

- **Broker:** `broker.emqx.io` (WebSocket seguro, puerto 8084)
- **Topic:** `colegio/kchipanach-04da04da/aire`

El topic debe coincidir exactamente con el del firmware del ESP32.

## Usarlo con tu propio Wokwi

En `index.html`, cambia estas dos constantes por las tuyas si usas otro topic:

```js
const TOPIC = 'colegio/kchipanach-04da04da/aire';
const BROKER_WSS = 'wss://broker.emqx.io:8084/mqtt';
```

## Publicado con GitHub Pages

El sitio se sirve desde la rama `main` (archivo `index.html`) mediante GitHub Pages.

## Proyecto del hardware

El firmware y el circuito de Wokwi están en:
[aire-colegio-wokwi](https://github.com/KCHIPANACH/aire-colegio-wokwi).
