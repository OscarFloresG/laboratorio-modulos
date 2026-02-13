# Laboratorio de Módulos JavaScript

## Datos del Estudiante
- **Nombre:** Flores Garcia Oscar Eduardo
- **Fecha:** 12 de febrero de 2026
- **Tiempo de desarrollo:** 2 horas

## 1. Comparativa CommonJS vs ES6

| Característica | CommonJS (CJS) | ES6 Modules (ESM) |
| :--- | :--- | :--- |
| **Sintaxis de importación** | require() | import |
| **Sintaxis de exportación** | module.exports | export |
| **Carga** | Síncrona porque bloquea la ejecución hasta que el módulo carga. | Asíncrona ya que no bloquea el hilo principal. |
| **Soporte en Node.js** | Predeterminado, asi fue creado. | Se pone "type": "module" en el archivo json. |
| **Soporte en navegador** | Se requieren herramientas externas. | solo se indica en el html como `<script type="module" src="app.js"></script>` |
| **Importación dinámica** | se usa require() dentro de condicionales. | Usando la funcion import(). |
| **Alcance (Scope)** | Todo se queda en el archivo al menos que se exporte manualmente. | Nada de lo que se haga dentro de un módulo afecta a los demás, al menos que se exporte. |
| **Cacheo de módulos** | Se cachea el objeto exportado en tiempo de ejecución. | Se cachea la instancia del módulo tras el análisis del grafo. |

## 2. Análisis de Errores

### Error 1: `const { sumar } = require('./calc.js');`
* **Causa:** Se esta intentando usar `require` en un entorno para ES Modules o de lo contrario se esta intentando importar un archivo que usa `export` con sintaxis de CommonJS.
* **Solución:** Cambiar a la sintaxis moderna: `import { sumar } from './calc.js';`.

### Error 2: `export function miFuncion() {}` `module.exports = { miFuncion };`
* **Causa:** No se pueden mezclar exportaciones de ES6 y CommonJS en el mismo archivo.
* **Solución:** Eliminar `module.exports` y mantener solo `export function miFuncion() {}`.

### Error 3: `<script src="app.js"></script>` 
* **Causa:** El navegador trata el script como "clásico" y no permite la palabra clave `import` fuera de un módulo.
* **Solución:** Añadir el atributo de tipo: `<script type="module" src="app.js"></script>`.

### Error 4: `import * from './modulo.js';`
* **Causa:** La importación total (`*`) requiere obligatoriamente un alias.
* **Solución:** Utilizar la palabra clave `as`: `import * as miModulo from './modulo.js';`.

## 3. Respuestas a Reflexión

1.  **¿Por qué CommonJS es síncrono y ES6 asíncrono?**
    CommonJS nació para servidores donde los archivos están en el disco local, mientras que ES6 se diseñó para la web, donde los módulos se descargan por red y que sea asincrono evita que la interfaz del usuario se congele mientras se espera la descarga.

2.  **¿Qué ventajas tiene usar "type": "module" en Node.js?**
    Permite el uso de sintaxis estándar `import/export`.

3.  **¿Cómo afecta el hoisting a las importaciones ES6?**
    Las importaciones en ES6 tienen hoisting total. El motor de JavaScript las mueve al inicio del archivo antes de ejecutar cualquier código, lo que garantiza que las dependencias estén listas antes de usarlas.

4.  **¿En qué casos usarías import default vs import named?**
    Se usa Default cuando el módulo exporta una sola cosa principal. Se usa Named cuando el módulo es una librería con múltiples funciones.

5.  **¿Por qué los navegadores requieren type="module" en los scripts?**
    Para activar un comportamiento especial, el script se carga de forma diferida (`defer`), se ejecuta en modo estricto por defecto y permite el uso de la palabra clave `import` para gestionar dependencias.

## 4. Conclusiones

 El uso de ES6 Modules representa el estándar oficial de JavaScript, unificando el desarrollo entre el navegador y el servidor. Esto simplifica el mantenimiento a largo plazo. 
 Gracias a la estructura estática de ES6, las herramientas de construcción pueden realizar Tree Shaking, eliminando funciones que no se utilizan y reduciendo drásticamente el peso de los archivos finales en aplicaciones web. 
 El aislamiento de alcance nativo y el modo estricto obligatorio de los módulos evitan errores comunes, permitiendo crear aplicaciones más robustas, escalables y fáciles de depurar.

## 5. Referencias
* [MDN Web Docs - JavaScript Modules](https://developer.mozilla.org/es/docs/Web/JavaScript/Guide/Modules)
* [Node.js Documentation - Modules: ECMAScript modules](https://nodejs.org/api/esm.html)
* [V8 Dev - JavaScript Modules](https://v8.dev/features/modules)