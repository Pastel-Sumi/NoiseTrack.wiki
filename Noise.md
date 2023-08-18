Para detectar el ruido se utiliza [sounddevice](https://python-sounddevice.readthedocs.io/en/0.4.6/).

Para calcular los decibelios se utiliza la siguiente fórmula:
* dB = 20 x Log10 (V1/V2)

Donde V1 y V2 son las amplitudes que deben compararse. V1 corresponde a las amplitudes que detecta el programa y V2 es la amplitud de referencia.

## Decibeles y alertas de ruido

Según el [artículo 74](https://www.bcn.cl/leychile/navegar?idNorma=167766) estos son los tiempos máximos de exposición al ruido en horas que puede estar una persona en un día. Si no se tiene Equipo de Protección Auditiva (EPA) el tiempo de exposición corresponde a la cantidad de decibeles, en cambio, si se cuenta con el equipo y este tiene una reducción de 10[dB], se le debe restar 10[dB] a los decibeles detectados para calcular el tiempo de exposición máximo.

| Decibeles | Tiempo de exposición [hh:mm]| 
|----------|----------|
| 85 | 8:00 |
| 86 | 6:21 |
| 87 | 5:02 |
| 88 | 4:00 |
| 89 | 3:10 |
| 90 | 2:31 |
| 91 | 2:00 |
| 92 | 1:35 |
| 93 | 1:15 |
| 94 | 1:00 |
| 95 | 00:47 |
| 96 | 00:37 |
| 97 | 00:30 |
| 98 | 00:23 |
| 99 | 00:18 |
| 100 | 00:15 |
| 101 | 00:11 |
| 102 | 00:09 |
| 103 | 00:07 |
| 104 | 00:05 |
| 105 | 00:04 |
| 106 | 00:03 |
| 107 | 00:02 |
| 108 | 00:02 |
| 109 | 00:01 |
| 110 | 00:01 |
| 111 | 00:01 |
| 112 | 00:00 |