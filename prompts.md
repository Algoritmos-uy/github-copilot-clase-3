
# Análisis y Mejora de Prompts para GitHub Copilot

## 📝 Prompts Originales (Ejemplos de lo que NO hacer)

### ❌ Prompt HTML Original
```
Crear un documento html que contenga header, main y footer.
header debe contener un tiulo h1 y una lista ul con 4 items numerados de 1 a 4.
dentro de main debe contener un titulo h1 generico y 4 divs
footer debe contener un texto con simbolo de copy algoritmos.uy  2025  
```

**Problemas identificados:**
- ❌ "tiulo" → Error ortográfico
- ❌ "titulo" → Sin tildes
- ❌ Falta especificación de estructura HTML5
- ❌ No indica vincular CSS
- ❌ Contenido vago e inespecífico
- ❌ Sin contexto del proyecto

### ❌ Prompt CSS Original
```
Crear los estilos css basicos para responsividad,
header para vew port grande que sea flex box, con direccin row, lo mismo para ul dentro de header.
heder con fondo negro y texto blaco, igual para el footer.
Main debe ser display grid, con 4 columnas y 4 lineas. 2 de losdv deben ocupar las 2 lineas superiores uno sobre la izquierda ocupando una columna y media, y el segundo sobre la derecha ocupando una columna y media.
los div inferiores ocuparan 2 lineas ocupanda cada uno una columna y media, dejando libre media columna sobre la izquierda y media columna sobre la derecha. debe tener gap de 0.75 rem.
los 4 div dben tener colores de fondo diferentes para distinguirlos, y main debe tener un fondo levemente diferenciado de body. En diseño responsivo, main debe ser flex box direccion en columna.
footer debe estar fijo abajo.
```

**Problemas identificados:**
- ❌ "Promt" → Error ortográfico
- ❌ "basicos" → Sin tildes
- ❌ "vew port" → "viewport"
- ❌ "direccin" → "dirección"
- ❌ "heder" → "header"
- ❌ "blaco" → "blanco"
- ❌ "losdv" → "los divs"
- ❌ "ocupanda" → "ocupando"
- ❌ "dben" → "deben"
- ❌ "lineas" → "líneas"
- ❌ Descripción confusa del grid layout
- ❌ Sin valores específicos de CSS

---

## ✅ Prompts Mejorados (Versiones Corregidas)

### ✅ Prompt HTML Mejorado
```
Crear un documento HTML5 completo que incluya:

ESTRUCTURA BASE:
- DOCTYPE html5 y meta tags esenciales (charset UTF-8, viewport)
- Title: "Mi Sitio Web"
- Vinculación al archivo CSS externo "styles.css"

HEADER:
- Elemento semántico <header>
- Título principal <h1> con texto "Mi Sitio Web"
- Lista de navegación <nav> con <ul> que contenga 4 elementos <li>
- Texto de navegación: "Inicio", "Acerca", "Servicios", "Contacto"

MAIN:
- Elemento semántico <main>
- Título secundario <h2> con texto "Contenido Principal"
- 4 elementos <div> con IDs únicos: "div1", "div2", "div3", "div4"
- Cada div debe contener texto placeholder descriptivo

FOOTER:
- Elemento semántico <footer>
- Texto: "© algoritmos.uy 2025 - Todos los derechos reservados"
```

### ✅ Prompt CSS Mejorado
```
Crear estilos CSS responsivos con las siguientes especificaciones:

RESET Y BASE:
- Reset universal: margin: 0, padding: 0, box-sizing: border-box
- Body: font-family sans-serif, min-height: 100vh

HEADER (Desktop):
- Display: flex, justify-content: space-between, align-items: center
- Background: #000000, color: #ffffff
- Padding: 1rem 2rem
- Nav ul: display flex, list-style: none, gap: 2rem

MAIN (Desktop):
- Display: CSS Grid
- Grid-template: 4 columnas (1fr 1fr 1fr 1fr) y 4 filas (1fr 1fr 1fr 1fr)
- Gap: 0.75rem
- Background: #f8f8f8
- Padding: 2rem
- Distribución específica:
  * #div1: grid-column: 1/3, grid-row: 1/3 (superior izquierda, 2x2)
  * #div2: grid-column: 3/5, grid-row: 1/3 (superior derecha, 2x2)
  * #div3: grid-column: 1/3, grid-row: 3/5 (inferior izquierda, 2x2)
  * #div4: grid-column: 3/5, grid-row: 3/5 (inferior derecha, 2x2)
- Colores de fondo: #e3f2fd, #fff3e0, #f3e5f5, #e8f5e8

FOOTER:
- Position: sticky, bottom: 0
- Mismo estilo que header (background: #000, color: #fff)
- Text-align: center, padding: 1rem

RESPONSIVE (max-width: 768px):
- Header: flex-direction: column, gap: 1rem
- Main: display: flex, flex-direction: column
- Padding reducido: 1rem en todos los elementos
```

---

## 📊 Comparación de Resultados

### Antes (Prompts Mal Redactados):
- 🔴 Copilot debe "adivinar" la intención
- 🔴 Resultados inconsistentes
- 🔴 Necesidad de múltiples correcciones
- 🔴 Código básico y poco estructurado

### Después (Prompts Mejorados):
- 🟢 Instrucciones claras y específicas
- 🟢 Resultados precisos y consistentes
- 🟢 Código profesional desde el primer intento
- 🟢 Estructura semántica y accesible
- 🟢 Valores CSS exactos y modernos

## 💡 Lecciones Aprendidas

### ✅ Buenas Prácticas para Prompts:
1. **Ortografía correcta:** Errores confunden a la IA
2. **Especificidad técnica:** Valores exactos > descripciones vagas
3. **Contexto claro:** Explicar el propósito del código
4. **Estructura organizada:** Secciones lógicas y jerarquía
5. **Términos técnicos precisos:** Usar nombres correctos de propiedades CSS
6. **Ejemplos concretos:** IDs, clases y valores específicos

### ❌ Errores Comunes a Evitar:
1. **Errores ortográficos:** Afectan la comprensión
2. **Ambigüedad:** "Genérico", "básico", "diferente"
3. **Falta de contexto:** No explicar el objetivo
4. **Descripciones vagas:** "Un poco", "algo diferente"
5. **Mezclar conceptos:** CSS Grid mal explicado
6. **Omitir detalles:** Valores, unidades, propiedades específicas
