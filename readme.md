# 📊 Proyecto de Testing y Análisis de APIs y JMeter

Este repositorio contiene pruebas automatizadas para APIs (**JSONPlaceholder** y **GoRest**) y análisis de rendimiento mediante **JMeter**. Incluye scripts de prueba, reportes y métricas clave.

---

## 🗂 Estructura del Proyecto

```
└── 📁Analisis Jmeter    
    └── 📁Metricas
        ├── Métricas.md
    └── 📁Reportes
        ├── Análisis Gráfico.html
    └── 📁scripts
        ├── prueba1_20250820.jmx
    └── readme.md
```
---

## 📋 Métricas JMeter

### Escenario 1: GET Masivo (DATOS CORREGIDOS)

| Usuarios | Endpoint | Avg (ms) | P90 (ms) | P95 (ms) | P99 (ms) | Throughput (req/s) | Error % |
|----------|----------|----------|----------|----------|----------|-------------------|---------|
| 10       | Users    | 75       | 133      | 138      | 148      | 21.0              | 0.00%   |
| 10       | Posts    | 76       | 138      | 144      | 149      | 21.0              | 0.00%   |
| 50       | Users    | 59       | 127      | 134      | 256      | 112.5             | 0.01%   |
| 50       | Posts    | 61       | 129      | 141      | 273      | 112.9             | 0.00%   |
| 100      | Users    | 78       | 230      | 245      | 265      | 202.5             | 0.00%   |
| 100      | Posts    | 81       | 236      | 259      | 289      | 202.4             | 0.00%   |

### Escenario 2: POST Masivo

| Usuarios | Endpoint | Avg (ms) | P90 (ms) | P95 (ms) | P99 (ms) | Throughput (req/s) | Error % |
|----------|----------|----------|----------|----------|----------|-------------------|---------|
| 10       | Posts    | 189      | 203      | 308      | 315      | 26.1              | 0.00%   |
| 50       | Posts    | 195      | 270      | 319      | 329      | 124.7             | 0.04%   |
| 100      | Posts    | 195      | 234      | 328      | 340      | 249.6             | 0.05%   |

### Escenario 3: GET+POST Combinado

| Usuarios | Endpoint | Avg (ms) | P90 (ms) | P95 (ms) | P99 (ms) | Throughput (req/s) | Error % |
|----------|----------|----------|----------|----------|----------|-------------------|---------|
| 10       | Users    | 110      | 255      | 263      | 271      | 10.0              | 0.00%   |
| 10       | Posts    | 111      | 262      | 296      | 311      | 10.0              | 0.00%   |
| 10       | POST     | 232      | 330      | 340      | 354      | 10.0              | 0.00%   |
| 50       | Users    | 96       | 248      | 255      | 263      | 51.5              | 0.00%   |
| 50       | Posts    | 97       | 266      | 277      | 294      | 52.0              | 0.00%   |
| 50       | POST     | 222      | 333      | 341      | 353      | 51.9              | 0.00%   |
| 100      | Users    | 95       | 243      | 251      | 272      | 103.9             | 0.00%   |
| 100      | Posts    | 99       | 261      | 280      | 304      | 103.9             | 0.00%   |
| 100      | POST     | 213      | 324      | 332      | 347      | 103.3             | 0.00%   |

---

## 📋 Tests de APIs

### JSONPlaceholder API

| Método | Endpoint | Código Esperado | Validaciones |
|--------|----------|----------------|--------------|
| GET    | /posts   | 200            | Array no vacío, campos: id, title, body |
| POST   | /posts   | 201            | Título y cuerpo correctos, ID generado |
| GET    | /users   | 200            | Array no vacío, campos: id, name, email |
| GET    | /posts/1 | 200            | ID = 1, título y cuerpo no nulos |

### GoRest API

| Método | Endpoint | Código Esperado | Autenticación | Validaciones |
|--------|----------|----------------|---------------|--------------|
| POST   | /public/v2/users | 201 | Bearer Token ✅ | Nombre correcto, email único, género, status activo |
| PATCH  | /public/v2/users/{id} | 200 | Bearer Token ✅ | Nombre actualizado, status cambiado |
| POST   | /public/v2/users | 401 | Token inválido ❌ | Error unauthorized |
| DELETE | /public/v2/users/123 | 404 | Sin Token ❌ | Error de acceso |

---

## 🔧 Cómo Ejecutar

1. Clonar el repositorio:
```bash
git clone https://github.com/LilianaCedeno/Analisis-Jmeter.git
cd Analisis-Jmeter
Abrir el proyecto en tu IDE (IntelliJ/VSCode).
Ejecutar los scripts de JMeter (.jmx) desde JMeter.
```
---

## 📸 Reportes y Evidencias  
  Los reportes generados permiten visualizar los resultados con detalles completos y evidencia visual.

## 👥 Autores

|       Nombre     | GitHub                 |
|:---------------:|:---------------------: |
| Samuel Millelche| [@Millelche](https://github.com/Millelche) |
| Claudio Carrasco| [@claudio-hcn](https://github.com/claudio-hcn) |
| Lili Cedeño     | [@LilianaCedeno](https://github.com/LilianaCedeno) |

## 📄 Licencia  

Este proyecto está bajo la Licencia MIT. Consulta el archivo LICENSE para más información.
