# Exportación de chipa congelada a Paraguay

**Examen final piloto · Informática aplicada a los negocios**
**Instituto Alfa · Tecnicatura en Comercio Exterior**
**Estudiante:** Yesica Marquez

---

## 1. De qué trata este trabajo

Este repositorio contiene el módulo de **Comercio Exterior** del caso *Chipería Tierra Colorada*, una pyme de Misiones que evalúa vender chipa congelada en Paraguay.

El trabajo responde una pregunta:

> **¿Qué requisitos y condiciones rigen para exportar chipa congelada a Paraguay?**

Para responderla se investigaron tres temas (requisitos sanitarios y documentales, cadena de frío en el transporte terrestre y cruce fronterizo Posadas–Encarnación), se comparó el transporte refrigerado y se llegó a una recomendación final.

## 2. Qué contiene el repositorio

```
├── README.md                              Esta explicación
├── 00-estudiante.md                       Datos de la estudiante
├── caso/
│   ├── enunciado.md                       Descripción del caso
│   └── datos_base.md                      Datos de la empresa
├── consignas/
│   └── comercio-exterior.md               Consigna de la tecnicatura
├── 01-investigacion/
│   ├── fuentes.md                         Enlace de Perplexity, 3 búsquedas y fuentes
│   ├── sintesis.md                        Indicaciones de la síntesis
│   └── sintesis-comercio-exterior.docx    Síntesis (2 páginas)
├── informe/
│   ├── estructura-informe.md              Estructura pedida para el informe
│   └── informe-comercio-exterior.docx     Informe con gráfico y recomendación
└── 04-presentacion/
    └── enlace-gamma.md                    Enlace de la presentación y texto de las 5 láminas
```

## 3. Enlaces

- **Investigación en Perplexity:** https://www.perplexity.ai/session/6b9c814e-eaee-484e-9bfa-9ce716401371
- **Presentación en Gamma (5 láminas):** https://gamma.app/docs/Exportar-chipa-congelada-a-Paraguay-rhkiaur4tqrq4hj

## 4. Cómo se hizo

### Etapa 0 · Datos del estudiante
Se completó `00-estudiante.md` con el nombre, la tecnicatura, la fecha y el enlace del repositorio.

### Etapa 1 · Investigación con Perplexity
En un único hilo de Perplexity se hicieron las tres búsquedas de la consigna, una a continuación de la otra:
1. Requisitos sanitarios y documentación para exportar alimentos congelados desde Argentina a Paraguay.
2. Condiciones de la cadena de frío en el transporte terrestre de alimentos congelados.
3. Cruce fronterizo Posadas–Encarnación para cargas: pasos y tiempos.

En `01-investigacion/fuentes.md` se anotó, en cada búsqueda, la pregunta y el dato obtenido. La respuesta de Perplexity se contrastó con fuentes oficiales y de prensa (SENASA, Argentina.gob.ar, Cancillería, Ministerio de Salud de Paraguay, Codex y medios regionales).

### Etapa 2 · Síntesis
Con la investigación y los datos del caso se redactó una síntesis de 2 páginas (`sintesis-comercio-exterior.docx`) siguiendo las indicaciones de `sintesis.md`: requisitos, cadena de frío, cruce fronterizo y datos del caso que condicionan la decisión.

### Etapa 3 · Informe
Se escribió el informe (`informe-comercio-exterior.docx`) con la estructura de `estructura-informe.md`: introducción, hallazgo 1, hallazgo 2 con gráfico, recomendación final y fuentes.

### Etapa 4 · Presentación en Gamma
Se generó en Gamma una presentación de 5 láminas a partir del informe: título y pregunta, el caso, hallazgo 1, hallazgo 2 con el gráfico de transporte y recomendación final.

### Herramientas utilizadas
GitHub, Perplexity, Gamma y Word. Como apoyo para ordenar la información, redactar los documentos y armar el gráfico se utilizó también un asistente de inteligencia artificial (Claude). Los datos y las conclusiones fueron revisados por la estudiante.

## 5. Hallazgos principales

**Hallazgo 1 · Requisitos sanitarios y documentales**
- En Argentina, el establecimiento debe estar habilitado y, si el producto lleva insumos de origen animal (como queso), se tramita el Certificado Sanitario de Exportación ante SENASA.
- En Paraguay, el importador necesita el Registro Sanitario de Producto Alimenticio (RSPA, vigencia de 5 años); sin él, Aduana no da curso a la importación.
- La etiqueta lleva productor, importador, número de RSPA y alérgenos. Se aplica una tasa estadística del 0,5 %.

**Hallazgo 2 · Transporte refrigerado (con gráfico)**
- La chipa debe mantenerse a -18 °C o menos durante todo el trayecto, con registro de temperatura.
- Se compararon cuatro modalidades por costo y tiempo: camión frigorífico completo, camión consolidado, utilitario con equipo de frío y contenedor reefer fluvial.
- El cruce se hace por el Puente San Roque González de Santa Cruz; las cargas se atienden de 7:00 a 19:00 h.

**Recomendación final**
Conviene exportar, pero de forma gradual: conseguir un importador paraguayo con RSPA vigente, empezar con envíos chicos o consolidados con registro de temperatura, evitar los picos de tránsito en el puente y calcular el margen con cotizaciones reales.

## 6. Aspectos a confirmar

- Los valores de costo y tiempo del gráfico son **ilustrativos** y deben reemplazarse por cotizaciones reales de transportistas.
- Los datos de `caso/datos_base.md` son valores de ejemplo.
- A confirmar con un despachante de aduana: qué documentos deben ir legalizados, el uso del MIC/DTA en lugar del conocimiento de embarque, y qué controles se hacen de cada lado del puente.
- Algunas noticias sobre demoras en el puente son de 2023.

## 7. Evaluación

| Criterio | Puntos |
| --- | --- |
| Investigación en Perplexity (3 búsquedas pertinentes y enlace compartido que abre) | 15 |
| Síntesis (archivo .docx en `01-investigacion`) | 20 |
| Informe (archivo .docx en `informe`, con la estructura pedida) | 25 |
| Presentación en Gamma (5 láminas, gráfico en la lámina 4 y enlace público) | 25 |
| Coherencia entre investigación, síntesis, informe y presentación, y orden del repositorio | 15 |
| **Total** | **100** |
