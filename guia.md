# 🚀 Guía de Clase 3: Estrategias Avanzadas con GitHub Copilot

## 📋 Objetivos de la Clase
Al finalizar esta clase, los estudiantes podrán:
- ✅ Escribir prompts efectivos para obtener mejores sugerencias
- ✅ Identificar y corregir código problemático generado por IA
- ✅ Aplicar buenas prácticas al trabajar con GitHub Copilot
- ✅ Entender las limitaciones y responsabilidades del uso de IA

---

## 1. 🎯 Cómo Refinar Sugerencias (Mejores Prompts)

### ❌ **Prompt Vago (No Recomendado)**
```javascript
// Crear una función
```

### ✅ **Prompt Específico (Recomendado)**
```javascript
// Crear una función que valide si un email tiene formato correcto
// Debe retornar true si es válido, false si no
// Ejemplo: validarEmail("test@gmail.com") debe retornar true
```

### 🔧 **Estrategias para Mejorar Prompts:**

1. **Sé específico sobre el propósito:**
   ```javascript
   // ❌ Hacer una validación
   // ✅ Validar que una contraseña tenga al menos 8 caracteres, 1 mayúscula y 1 número
   ```

2. **Incluye ejemplos de uso:**
   ```javascript
   // Función que suma dos números y retorna el resultado
   // Ejemplo: sumar(5, 3) debe retornar 8
   ```

3. **Especifica el tipo de datos:**
   ```javascript
   // Función que recibe un array de strings y retorna el string más largo
   // Si hay empate, retorna el primero que aparece
   ```

### 🔄 **Pedir Alternativas y Refactorización**

**Comandos útiles en comentarios:**
```javascript
// Refactoriza esta función para que sea más legible
// Crea una versión más eficiente de este código
// Dame 3 alternativas diferentes para resolver esto
// Simplifica este código manteniendo la misma funcionalidad
```

---

## 2. 🔍 Validación del Código (¡CRÍTICO para Principiantes!)

### ⚠️ **Regla de Oro: NUNCA confíes ciegamente en el código generado**

### 📝 **Lista de Verificación (Checklist) para Principiantes:**

#### ✅ **Antes de usar el código, pregúntate:**
1. **¿Entiendo lo que hace cada línea?**
   - Si no entiendes algo, pregunta o investiga
   - Usa comentarios para explicarte a ti mismo

2. **¿El código hace lo que realmente necesito?**
   - Prueba con diferentes ejemplos
   - Verifica casos extremos (números negativos, strings vacíos, etc.)

3. **¿Está siguiendo buenas prácticas?**
   - ¿Los nombres de variables son descriptivos?
   - ¿El código está bien estructurado?
   - ¿Es fácil de leer y entender?

#### 🧪 **Cómo Probar tu Código (Testing Básico):**

```javascript
// Ejemplo: función para calcular el área de un círculo
function calcularAreaCirculo(radio) {
    return Math.PI * radio * radio;
}

// SIEMPRE prueba tu función:
console.log("Área con radio 1:", calcularAreaCirculo(1)); // Debería ser ~3.14
console.log("Área con radio 0:", calcularAreaCirculo(0)); // Debería ser 0
console.log("Área con radio -1:", calcularAreaCirculo(-1)); // ¿Qué debería pasar?
```

#### 🛠️ **Herramientas Simples para Principiantes:**
- **Console.log():** Tu mejor amigo para ver qué está pasando
- **Debugger del navegador:** F12 → Console para probar código
- **Extensiones de VS Code:** Prettier (formateo), ESLint (detecta errores)

---

## 3. ⚠️ Errores Comunes y Cómo Evitarlos

### 🚨 **Los 5 Errores Más Frecuentes en Principiantes:**

#### 1. **Código que "parece" correcto pero no funciona**
```javascript
// ❌ Copilot sugiere esto (INCORRECTO):
function esPar(numero) {
    return numero % 2; // Retorna 1 o 0, no true/false
}

// ✅ Versión corregida:
function esPar(numero) {
    return numero % 2 === 0; // Retorna true o false
}
```

#### 2. **Usar librerías o métodos desactualizados**
```javascript
// ❌ Copilot sugiere código viejo:
var xhr = new XMLHttpRequest(); // Forma antigua

// ✅ Versión moderna:
fetch('/api/datos') // Forma actual recomendada
    .then(response => response.json())
```

#### 3. **No manejar casos extremos**
```javascript
// ❌ Función sin validación:
function dividir(a, b) {
    return a / b; // ¿Qué pasa si b es 0?
}

// ✅ Función con validación:
function dividir(a, b) {
    if (b === 0) {
        return "Error: No se puede dividir por cero";
    }
    return a / b;
}
```

#### 4. **Nombres de variables poco descriptivos**
```javascript
// ❌ Nombres confusos:
function calc(x, y) {
    return x * 0.16 + y;
}

// ✅ Nombres descriptivos:
function calcularPrecioConImpuesto(precio, descuento) {
    const impuesto = 0.16;
    return precio * impuesto + descuento;
}
```

#### 5. **No documentar o comentar código complejo**
```javascript
// ❌ Sin explicación:
function mystery(arr) {
    return arr.filter((x, i) => arr.indexOf(x) === i);
}

// ✅ Con explicación clara:
function eliminarDuplicados(array) {
    // Filtra el array manteniendo solo la primera aparición de cada elemento
    // indexOf devuelve la primera posición, así eliminamos duplicados
    return array.filter((elemento, indice) => array.indexOf(elemento) === indice);
}
```

---

## 4. 🎯 Buenas Prácticas para Principiantes

### 🤝 **Recuerda: Copilot es tu Asistente, NO tu Jefe**

#### ✅ **Hábitos a Desarrollar:**

1. **Lee y entiende ANTES de aceptar sugerencias**
   ```javascript
   // Si Copilot sugiere esto y no entiendes qué hace:
   const result = arr.reduce((acc, val) => acc + val, 0);
   
   // Pregúntate: ¿Qué hace reduce? ¿Qué es acc? ¿Qué es val?
   // Investiga y aprende antes de usar
   ```

2. **Comienza con problemas simples**
   - Suma de dos números ✅
   - Validación de email ✅
   - Calculadora básica ✅
   - Algoritmos complejos ❌ (aún no)

3. **Practica escribir código sin Copilot también**
   - Dedica tiempo a programar sin asistencia
   - Esto fortalece tu comprensión fundamental

4. **Documenta tu aprendizaje**
   ```javascript
   // Función que aprendí hoy: filter()
   // filter() crea un nuevo array con elementos que cumplen una condición
   const numeros = [1, 2, 3, 4, 5];
   const pares = numeros.filter(num => num % 2 === 0); // [2, 4]
   ```

#### 🔒 **Uso Responsable de IA:**

- **No copies código que no entiendes:** Es como copiar en un examen, no aprendes
- **Verifica siempre el resultado:** La IA puede cometer errores
- **Respeta licencias y derechos de autor:** No uses código protegido
- **Desarrolla tu pensamiento crítico:** Cuestiona las sugerencias

### 📚 **Recursos Adicionales para Continuar Aprendiendo:**

1. **Documentación oficial:** MDN Web Docs para JavaScript
2. **Práctica:** Ejercicios en plataformas como Codewars, HackerRank
3. **Comunidad:** Stack Overflow para resolver dudas
4. **Libros recomendados:** "Eloquent JavaScript" para principiantes

---

## 🎉 **Resumen de la Clase**

### ✨ **Lo que DEBES recordar:**
1. **Prompts específicos = Mejor código**
2. **Siempre valida y prueba el código generado**
3. **Aprende de los errores comunes**
4. **Copilot es una herramienta, el programador eres TÚ**

### 🚀 **Próximos pasos:**
1. Practica escribiendo prompts específicos
2. Desarrolla tu lista de verificación personal
3. Experimenta con diferentes tipos de funciones
4. ¡Sigue aprendiendo y preguntando!

---

*💡 **Consejo final:** La programación se aprende practicando. Usa Copilot como apoyo, pero nunca dejes de pensar y aprender por ti mismo.*

