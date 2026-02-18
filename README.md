# 📊 Reporte de Pedidos Serviall

Sistema de visualización interactivo para el seguimiento de pedidos con análisis DIFOT (Delivery In Full On Time) y gestión de órdenes de compra.

## 🚀 Características Principales

### Módulo DIFOT
- **Indicador Mensual**: Gauge circular con porcentaje de cumplimiento
- **Year To Date (YTD)**: Acumulado desde enero hasta el mes actual
- **Separación Real vs Proyectado**: Diferenciación visual entre meses pasados y futuros
- **Modales de Detalle**: Click en estadísticas para ver líneas específicas
- **Cálculo Automático**: Basado en columna "Estatus Macro Vencimiento"

### Reporte de Semanas
Sistema de 5 semanas con 4 categorías de clasificación:
- ✅ **Cumplidos**: Pedidos con cumplimiento confirmado
- ⚠️ **Riesgo Medio**: >7 días hábiles hasta vencimiento
- 🚨 **Riesgo Alto**: ≤7 días hábiles hasta vencimiento
- ❌ **Perdida**: Líneas vencidas (no aparecen si la fecha está fuera del rango de semanas)

### Diseño
- Colores corporativos Serviall (#D50032)
- Interfaz responsive
- Modales interactivos
- Exportación a PDF

## 📋 Requisitos

- Navegador web moderno (Chrome, Firefox, Safari, Edge)
- Archivo Excel (.xlsx) con estructura específica

## 🗂️ Estructura del Excel Requerido

El archivo Excel debe tener **2 hojas**:

### Hoja 1: "Hoja1" (Datos de líneas)
Columnas requeridas:
- **Columna D (índice 3)**: Estatus Macro Vencimiento (`"Vencida"`, `"A Tiempo"`, `"Vence hoy"`)
- **Columna G (índice 6)**: CardName (Cliente)
- **Columna N (índice 13)**: ItemName (Nombre del producto)
- **Columna R (índice 17)**: Cumplimiento (`"Si"` / `"No"`)
- **Columna Z (índice 25)**: Fecha vencimiento linea (fecha de Excel)
- **Columna con "Total $OV Abierto"**: Monto (detectado automáticamente)

### Hoja 2: "total lineas" (Universo DIFOT)
Columnas requeridas:
- **Columna F (índice 5)**: AñoMes Nom Flujo Fin (formato: `"Ene2026"`, `"Feb2026"`, etc.)

## 🎯 Lógica de Negocio

### Cálculo DIFOT
```
DIFOT = ((Total líneas mes − Líneas "Vencida") ÷ Total líneas mes) × 100
```

**Universo**: Hoja "total lineas" (columna F)  
**Descuentan**: Líneas con col D = `"Vencida"` en Hoja1

### Clasificación de Semanas
Las líneas se clasifican según su fecha de vencimiento:

| Semana | Rango de Fechas | Clasificación |
|--------|----------------|---------------|
| 0 | 16-22 Feb 2026 | Por fecha de vencimiento |
| +1 | 23 Feb - 01 Mar 2026 | Por fecha de vencimiento |
| +2 | 02-08 Mar 2026 | Por fecha de vencimiento |
| +3 | 09-15 Mar 2026 | Por fecha de vencimiento |
| +4 | 16-22 Mar 2026 | Por fecha de vencimiento |

**Prioridad de clasificación**:
1. Si col D = `"Vencida"` → **Perdida** (solo si la fecha cae en el rango de la semana)
2. Si col R = `"Si"` → **Cumplido**
3. Si días hábiles > 7 → **Riesgo Medio**
4. Si días hábiles ≤ 7 → **Riesgo Alto**

**Nota**: Las líneas vencidas fuera del rango de semanas (antes del 16 Feb o después del 22 Mar) solo afectan el DIFOT mensual, no aparecen en ninguna tarjeta de semana.

## 💻 Uso

1. **Abrir el archivo**: Abre `reporte_pedidos_serviall.html` en tu navegador
2. **Cargar Excel**: Haz clic en "📊 Cargar Reporte de Pedidos" y selecciona tu archivo
3. **Explorar datos**:
   - Click en tarjetas de mes para ver detalle DIFOT
   - Click en estadísticas para ver líneas específicas
   - Click en categorías de semana para ver pedidos
4. **Exportar**: Usa el botón "📥 Descargar Reporte PDF" para guardar

## 🛠️ Tecnologías

- **HTML5/CSS3**: Interfaz y estilos
- **JavaScript Vanilla**: Lógica de negocio
- **SheetJS (xlsx.js)**: Lectura de archivos Excel
- **Sin dependencias de servidor**: Funciona 100% en el navegador

## 📸 Capturas de Pantalla

*(Agrega capturas de pantalla del dashboard aquí)*

## 🔄 Actualizaciones Recientes

- ✅ Módulo DIFOT con gauge mensual y YTD
- ✅ Separación Real vs Proyectado
- ✅ Categoría "Perdida" en semanas
- ✅ Modales de detalle clickeables
- ✅ Diseño corporativo Serviall (#D50032)
- ✅ Gauge circulares apilados (Mes + YTD)

## 📝 Notas Técnicas

### Mapeo de Fechas
- Excel almacena fechas como números seriales
- La conversión usa UTC para evitar desajustes de timezone
- Formato de mes: `"Ene2026"`, `"Feb2026"`, etc. (español)

### Días Hábiles
- Se calculan excluyendo sábados y domingos
- Desde fecha actual (16 Feb 2026) hasta fecha de vencimiento

### Responsive Design
- Desktop: Grid de 5 columnas para semanas
- Tablet: Grid de 3 columnas
- Mobile: 1 columna

## 🤝 Contribuciones

Este es un proyecto interno de Serviall. Para sugerencias o mejoras, contacta al equipo de desarrollo.

## 📄 Licencia

© 2021-2026 SERVIALL - Todos los derechos reservados

---

**Desarrollado para**: Serviall - Somos Disponibilidad en Faena  
**Contacto**: supply-chain@serviall.cl
