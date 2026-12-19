# Galletas de la abuela María – FuzzyCLIPS

En esta práctica he utilizado lógica difusa para calcular la temperatura del horno a partir del color de las galletas. El caso que hay que resolver es un **índice cromático de 6**.

## Archivos

- `bc_galletas.clp`: base de conocimientos, con los conjuntos difusos y las tres reglas.
- `bh_galletas.clp`: base de hechos, con el índice cromático 6.
- `imagenes/indice_cromatico_y_temperatura_original.jpg`: gráficos hechos a mano.
- `imagenes/funciones_pertenencia_mejoradas.png`: gráficos pasados a limpio.
- `imagenes/ejecucion_fuzzyclips.webp`: captura con los resultados de FuzzyCLIPS.

## 1. Funciones de pertenencia

La **entrada** es el índice cromático (de 0 a 10) y la **salida** es la temperatura del horno (de 150 a 250 °C). Los grados de pertenencia van de 0 a 1.

**Gráficos originales:**

![Gráficos a mano](imagenes/indice_cromatico_y_temperatura_original.jpg)

**Gráficos mejorados:**

![Funciones de pertenencia](imagenes/funciones_pertenencia_mejoradas.png)

Las reglas son:

1. Si están **un poco crudas**, temperatura **media**.
2. Si están **medio hechas**, temperatura **alta**.
3. Si están **doraditas**, temperatura **baja**.

## 2. Cálculo manual para índice cromático = 6

### Difusificación

Mirando el gráfico del índice cromático, en `x = 6`:

- Un poco crudas: **0,5** (dato del enunciado).
- Medio hechas: **1** (dato del enunciado).
- Doraditas: **(6 - 5) / (7 - 5) = 0,5**.

### Inferencia y agregación

Aplicamos las tres reglas. Usamos **MIN** para recortar las temperaturas según la activación:

| Regla | Temperatura | Activación |
|---|---|---:|
| Un poco crudas | Media | 0,5 |
| Medio hechas | Alta | 1 |
| Doraditas | Baja | 0,5 |

Después las juntamos usando **MAX** (nos quedamos con el mayor grado de pertenencia en cada temperatura).

La función final tiene estos puntos:

`(150, 0), (155, 0,5), (215, 0,5), (220, 1), (240, 1), (250, 0)`

### Desdifusificación

**A) Media de los máximos (MOM)**

El máximo es 1, entre **220 y 240 °C**:

`MOM = (220 + 240) / 2 = 230 °C`

**B) Centro de gravedad (COG)**

Divido el área bajo la función final en cinco figuras y calculo sus áreas y centros:

| Figura | Área | Centro X | Área × centro |
|---|---:|---:|---:|
| Triángulo 150–155 | 1,25 | 153,33 | 191,67 |
| Rectángulo 155–215 | 30 | 185 | 5550 |
| Trapecio 215–220 | 3,75 | 217,78 | 816,67 |
| Rectángulo 220–240 | 20 | 230 | 4600 |
| Triángulo 240–250 | 5 | 243,33 | 1216,67 |
| **Total** | **60** | | **12375** |

Las áreas salen de las fórmulas habituales: triángulo `base × altura / 2`, rectángulo `base × altura` y trapecio `(altura 1 + altura 2) × base / 2`. Los centros son los puntos medios de los rectángulos y los centroides de los triángulos y el trapecio.

`COG = suma(área × centro) / suma(áreas)`

`COG = 12375 / 60 = 206,25 °C`

*Los valores de la tabla están redondeados; el total se ha calculado sin redondear.*

## 3. Comprobación en FuzzyCLIPS

He cargado las dos bases y ejecutado las reglas con:

```clips
(load "C:/Users/David/Desktop/galletas_abuela/bc_galletas.clp")
(load "C:/Users/David/Desktop/galletas_abuela/bh_galletas.clp")
(reset)
(run)
(facts)
```

En mi ejecución, la temperatura aparece como el hecho `f-4`. Para obtener los resultados:

```clips
(moment-defuzzify 4)
(maximum-defuzzify 4)
```

![Ejecución de FuzzyCLIPS](imagenes/ejecucion_fuzzyclips.webp)

| Método | Manual | FuzzyCLIPS |
|---|---:|---:|
| Centro de gravedad | 206,25 °C | 206,25 °C |
| Media de los máximos | 230 °C | 230 °C |

**Conclusión:** los dos resultados de FuzzyCLIPS coinciden con los cálculos manuales.
