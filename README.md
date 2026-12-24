# ConnectaTel: Análisis de uso y segmentación de clientes

Análisis exploratorio de datos de una empresa de telecomunicaciones (ConnectaTel) para entender cómo usan sus servicios los clientes, cómo se distribuyen por plan y edad, y qué oportunidades comerciales existen para mejorar la oferta de planes.

## Objetivo del proyecto

- Evaluar la calidad de los datos y corregir problemas básicos de limpieza.
- Describir el comportamiento de uso (mensajes, llamadas y minutos) por usuario.
- Segmentar a los clientes por nivel de uso y por edad.
- Traducir los hallazgos en recomendaciones para mejorar los planes actuales o crear nuevos.

## Datasets

El proyecto usa tres tablas en formato CSV:

**`users`** (4,000 registros): información de cada cliente.

| Columna | Descripción |
|---|---|
| `user_id` | Identificador del usuario |
| `first_name`, `last_name` | Nombre y apellido |
| `age` | Edad |
| `city` | Ciudad de residencia |
| `reg_date` | Fecha de registro |
| `plan` | Plan contratado (Basico o Premium) |
| `churn_date` | Fecha de cancelación (vacía si sigue activo) |

**`usage`** (40,000 registros): cada mensaje o llamada realizada.

| Columna | Descripción |
|---|---|
| `id` | Identificador del registro de uso |
| `user_id` | Usuario que generó el uso |
| `type` | Tipo de servicio: `text` (mensaje) o `call` (llamada) |
| `date` | Fecha del uso |
| `duration` | Duración en minutos (solo llamadas) |
| `length` | Longitud del mensaje (solo mensajes) |

**`plans`** (2 registros): características y precios de cada plan, como mensajes, GB y minutos incluidos, y el costo de excedentes.

## Etapas del análisis

1. **Carga de datos:** lectura de los tres datasets e inspección con `.info()` y `.head()`.
2. **Exploración:** resumen estadístico de las variables numéricas y revisión de los valores únicos de las categóricas.
3. **Limpieza básica:**
   - Reemplazo del sentinel `-999` en `age` por la mediana.
   - Conversión del marcador `?` en `city` a valores nulos.
   - Conversión de fechas (`reg_date`, `date`, `churn_date`) y marcado como nulas de las fechas fuera de rango (posteriores a 2024).
   - Diagnóstico de nulos en `duration` y `length`, que dependen del tipo de servicio.
4. **Resumen de uso por usuario:** agregación de mensajes, llamadas y minutos por `user_id`, y unión con la tabla de usuarios.
5. **Visualización y outliers:** histogramas por plan, boxplots y cálculo de límites con el método IQR. Los outliers se mantuvieron porque corresponden a uso real e intenso.
6. **Segmentación:**
   - Grupo de uso (`Bajo uso`, `Uso medio`, `Alto uso`) según llamadas y mensajes.
   - Grupo de edad (`Joven`, `Adulto`, `Adulto Mayor`).
   - Gráficas de distribución de cada segmento.
7. **Análisis ejecutivo:** problemas de datos, comportamiento por segmento y recomendaciones de negocio.

## Cómo ejecutar el notebook

### Abrir en Google Colab

1. Haz clic en el siguiente enlace: [https://colab.research.google.com/drive/19drJnPeemui5AWezuAChcU1wk6t_IIIC?usp=sharing]

## Guía de reproducción

1. Verifica que los archivos `users.csv`, `plans.csv` y `usage.csv` estén en la misma carpeta que el notebook, o ajusta las rutas en la celda de carga.
2. Ejecuta todas las celdas en orden. Algunas celdas dependen de variables creadas antes, como `user_profile`, así que no conviene saltarse pasos.
3. Revisa que los conteos coincidan con los reportados:
   - `usage`: 22,092 mensajes y 17,908 llamadas.
   - `user_profile['grupo_uso']`: Uso medio 2,943, Bajo uso 778, Alto uso 279.
   - `user_profile['grupo_edad']`: Adulto 2,018, Adulto Mayor 1,222, Joven 760.
## Principales hallazgos

- **Calidad de datos:** 14.1% de los usuarios no tiene ciudad válida, 40 usuarios tienen fecha de registro posterior a los datos disponibles y `duration` y `length` tienen nulos estructurales por tipo de servicio.
- **Segmentos:** el 73.6% de los clientes está en uso medio, el 19.5% en bajo uso y solo el 7.0% en alto uso. Por edad, el grupo Adulto es el más grande (50.5%).
- **Oportunidad:** los usuarios con mayor consumo de minutos, sobre todo los de plan Básico que superan sus minutos incluidos, son candidatos para un plan intermedio o para campañas de migración a Premium.
## Estructura del repositorio

```
├── README.md
├── [nombre_del_notebook].ipynb
└── data/
    ├── users.csv
    ├── plans.csv
    └── usage.csv
```
## Autor

Camila Montero Álvarez · 24-12-2026 
