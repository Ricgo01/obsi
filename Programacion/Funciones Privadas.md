

Una función privada solo puede ser llamada desde dentro de su "unidad de encapsulamiento". Lo que varía entre lenguajes es qué tan grande es esa unidad.

## Visibilidad por lenguaje

| Lenguaje | Sin visibilidad explícita | Unidad privada |
| --- | --- | --- |
| [[Rust]] | `fn foo()` (sin `pub`) | El módulo (= el archivo `.rs`) |
| [[Python]] | `_foo()` (convención, no forzado) | Nada lo impide realmente — es solo un "aviso" |
| [[Java]] | `private void foo()` | La clase solamente |
| [[C]] | `static void foo()` | El archivo `.c` solamente |
| [[JavaScript]] | `const foo = () => {}` sin `export` | El módulo (el archivo `.js`) |
| [[Go]] | `func foo()` (minúscula) | El paquete (puede ser varios archivos) |

## ¿Para qué sirven?

Las funciones privadas sirven para **dividir código interno en piezas más pequeñas** sin exponer esa complejidad al resto del programa.

La idea central es: **separar la interfaz pública de los detalles de implementación**.

**1. Puedes cambiarla sin romper nada externo** — si mañana cambias cómo funciona una función interna, nadie más depende de ella, así que nada se rompe.

**2. La API queda limpia** — quien use tu módulo solo ve las funciones relevantes, no 20 funciones auxiliares que no le importan.

**3. Documentación implícita** — si es pública, el usuario asume que debe usarla. Si es privada, queda claro que es un detalle interno.

**4. Evitas que otros dependan de algo que puede cambiar** — si expones algo como público, la gente lo usa, y ya no puedes cambiarlo fácilmente.

> Las públicas son el **contrato** con el mundo exterior; las privadas son la **implementación** de ese contrato.

## Ver también

- [[Tests]]
