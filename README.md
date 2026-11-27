# DN32 Live Converter

La Klark Teknik DN32-LIVE divide cada grabación en varios WAV. Esta aplicación une los tramos y guarda un WAV mono por canal. Si grabaste 32 canales, tendrás 32 pistas completas para importar en tu DAW.

[Descargar para Windows de 64 bits](https://github.com/ibaiezkaba/DN32-Live---Converter/releases/latest)

## Uso

1. Descomprime el ZIP y abre el ejecutable.
2. Selecciona la **carpeta de la tarjeta** que contiene `SE_LOG.BIN` y los WAV numerados.
3. Elige la **carpeta de destino** de las pistas y confirma la exportación. Revisa el número de canales, la frecuencia de muestreo y la duración que aparecen en el resumen. Pulsa **Sí** para exportar.

En el DAW, importa cada WAV en una pista distinta y alinéalos al inicio del proyecto.


## ¿Por qué hay varios WAV en la tarjeta?

La DN32-LIVE guarda la grabación en **tramos consecutivos**. Cada tramo contiene todos los canales grabados durante ese intervalo. Por ejemplo, en una sesión de 32 canales, tanto `00000001.WAV` como `00000002.WAV` contienen los canales del 1 al 32. El segundo archivo continúa donde termina el primero.

La numeración es hexadecimal. Después de `00000009.WAV` vienen `0000000A.WAV` y `0000000B.WAV`. La aplicación lee los tramos en ese orden y reúne todas las muestras de cada canal en un único archivo.

### Ejemplo de una sesión de 32 canales

| Carpeta de la tarjeta · `5C99B088` | Carpeta de salida · `5C99B088 - Pistas` |
| --- | --- |
| `SE_LOG.BIN` — datos de la sesión | `Canal_01.wav` — canal 1 completo |
| `00000001.WAV` — primer tramo, 32 canales | `Canal_02.wav` — canal 2 completo |
| `00000002.WAV` — segundo tramo, 32 canales | … |
| … hasta `0000000B.WAV` — último tramo | `Canal_32.wav` — canal 32 completo |

El número de cada pista corresponde al **canal enviado a la tarjeta**. Si en la mesa enviaste el bombo al canal 1 de grabación, tendrás el bombo en `Canal_01.wav` durante todo el concierto.

## Formato y grabaciones largas

- **Audio.** Admite sesiones de 8, 16 o 32 canales en PCM de 32 bits a 44,1 o 48 kHz. Conserva las muestras y la frecuencia de la grabación original.
- **Memoria.** Lee y separa el audio por bloques. El consumo de memoria se mantiene acotado aunque la sesión dure varias horas.
- **Espacio.** Las pistas juntas ocupan aproximadamente lo mismo que el audio de origen. Una sesión de 32 canales a 48 kHz de **2 h 00 min 44 s** necesita unos **44,5 GB** de salida, alrededor de **1,39 GB por canal**.
- **Archivos grandes.** Si una pista individual supera el límite del WAV clásico, la aplicación utiliza RF64. Para abrir esa pista, el DAW debe admitir RF64.
- **Comprobaciones.** Antes de exportar, revisa la secuencia de tramos, el formato y el espacio disponible. Si encuentra `SE_LOG.BIN`, también contrasta el número de tramos, los canales, la frecuencia y la duración.

> **Si aparece un aviso de tramo ausente**, comprueba que has seleccionado la carpeta de una sola sesión y que contiene todos sus WAV con los nombres originales.
