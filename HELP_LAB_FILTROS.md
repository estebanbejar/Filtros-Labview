HELP - LABORATORIO DE FILTROS
-------------------------------------

Este archivo describe el funcionamiento completo del panel interactivo
desarrollado en LabVIEW para el análisis práctico de filtros analógicos
clásicos: Butterworth, Chebyshev, Elípticos y Bessel.

El objetivo del laboratorio es permitir al usuario:
- Escuchar el efecto real del filtrado sobre ruido blanco.
- Analizar la señal temporal.
- Visualizar espectros de frecuencia.
- Examinar la función de transferencia del filtro seleccionado.

------------------------------------------------------------
1. PARÁMETROS DE MUESTREO
------------------------------------------------------------

El bloque "Muestreo" permite configurar los parámetros fundamentales de
adquisición y reproducción:

- Frecuencia de muestreo (sample rate)
- Número de canales (1 = mono, 2 = estéreo)
- Bits por muestra
- Muestras acumuladas (información de estado)

Estos valores deben establecerse antes de iniciar cualquier experimento.
Los parámetros afectan directamente a la generación del ruido blanco y
a la señal filtrada reproducida por el equipo.

------------------------------------------------------------
2. SELECCIÓN DE LA FAMILIA DE FILTROS
------------------------------------------------------------

El usuario puede seleccionar una de las cuatro familias disponibles:

- Butterworth
- Chebyshev
- Elípticos (Cauer)
- Bessel

Dentro de cada familia se pueden configurar:
- Tipo de filtro: pasa-bajo, pasa-alto, pasa-banda o rechaza-banda.
- Orden del filtro.
- Frecuencias de corte (inferior y superior según el tipo).

El botón REINICIAR regenera el filtro con los parámetros especificados y
debe usarse cada vez que se cambia la configuración.

------------------------------------------------------------
3. SALIDA DE AUDIO
------------------------------------------------------------

El panel permite escuchar dos señales:

1. Señal original: ruido blanco sin procesar.
2. Señal filtrada: ruido blanco pasado por el filtro seleccionado.

El control "Amplitud" ajusta el nivel de salida para evitar saturación
y mantener un volumen adecuado para la comparación auditiva.

------------------------------------------------------------
4. GRÁFICAS DISPONIBLES
------------------------------------------------------------

El laboratorio incluye cuatro representaciones visuales:

A) Señal temporal  
   Muestra la evolución temporal de la señal seleccionada (original o filtrada).
   Permite observar la morfología general y los cambios introducidos por el filtrado.

B) Función de transferencia del filtro  
   Representa la magnitud del filtro en dB.
   Permite identificar:
   - Banda de paso
   - Banda de rechazo
   - Pendiente
   - Rizado (si existe)

C) Espectro del ruido (FFT)  
   Muestra la distribución espectral del ruido blanco antes del filtrado.

D) Espectro de la señal filtrada  
   Indica qué componentes frecuenciales permanecen o han sido eliminadas por el filtro.

------------------------------------------------------------
5. OPCIONES DE REPRESENTACIÓN
------------------------------------------------------------

El usuario puede configurar:

- Escala de frecuencia: Lineal o logarítmica.
- Tipo de ventana para la FFT: Hanning (recomendada), Rectangular, etc.

La ventana afecta a la resolución espectral y al nivel de fugas (leakage).

------------------------------------------------------------
6. SECUENCIA DE TRABAJO RECOMENDADA
------------------------------------------------------------

1. Configurar los parámetros de muestreo.
2. Seleccionar la familia de filtro y su tipo.
3. Ajustar el orden y las frecuencias de corte.
4. Pulsar REINICIAR si se modifica algún parámetro.
5. Elegir entre escucha de señal original o filtrada.
6. Analizar las gráficas:
   - Señal temporal
   - Función de transferencia
   - Espectro del ruido
   - Espectro filtrado

------------------------------------------------------------
7. FUNDAMENTO DE LAS FAMILIAS DE FILTROS
------------------------------------------------------------

BUTTERWORTH:
Filtro con banda de paso plana (sin rizado). Transición suave y pendiente
proporcional al orden. Uso general cuando se desea mínima distorsión en
amplitud dentro de la banda útil.

CHEBYSHEV TIPO I:
Mayor selectividad gracias a un rizado controlado en la banda de paso.
Transición más abrupta que Butterworth. Adecuado cuando se tolera cierto
rizado a cambio de una mayor discriminación espectral.

ELÍPTICOS (CAUER):
Máxima selectividad para un orden dado. Rizado en banda de paso y rechazo.
Transición extremadamente estrecha. Introducen mayor distorsión temporal
y de fase. Adecuados cuando la prioridad absoluta es la selectividad.

BESSEL:
Optimización temporal. Fase casi lineal y retardo de grupo uniforme.
Mínima distorsión de forma de onda. Menor selectividad en frecuencia.
Recomendados cuando se quiere preservar la forma temporal de la señal.

------------------------------------------------------------
8. OBSERVACIONES FINALES
------------------------------------------------------------

El laboratorio permite experimentar de forma intuitiva el efecto de las
distintas familias de filtros, tanto escuchando como visualizando los
resultados. La combinación de audio, espectros y función de transferencia
facilita la comprensión del comportamiento real de cada tipo de filtro.

------------------------------------------------------------
FIN DEL DOCUMENTO
