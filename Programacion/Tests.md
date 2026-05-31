

El flujo básico de un test es: preparar un estado conocido, ejecutar el código, y verificar que el resultado coincide con el esperado. Si la verificación **falla**, el lenguaje muestra una excepción en pantalla.

## Los dos tipos principales

### Unit Test (Prueba unitaria)
Prueban **una sola función o método en aislamiento**. Si falla, sabes exactamente dónde está el bug.

### End to End (E2E)
Prueban **el flujo completo** como lo haría un usuario real. No importa cómo funciona por dentro, solo que el resultado final sea correcto.

## Cómo se ejecutan

No les pasamos parámetros manualmente — el lenguaje detecta la etiqueta `test_` (u otra convención) y los ejecuta automáticamente.

## El ciclo setUp / test / tearDown

Muchos tests necesitan el mismo estado inicial. En vez de repetir código, se usa `setUp` para preparar ese estado antes de cada test, y `tearDown` para limpiarlo después.

## ¿Qué es el `patch` (mocking)?

Sirve para controlar **dependencias externas** que no queremos que sean aleatorias en un test. Por ejemplo, reemplazar `random.random()` para que siempre devuelva `0.0`, haciendo el test **determinista**.

## Frameworks por lenguaje

| Lenguaje | Unit Tests | E2E / Integración |
| --- | --- | --- |
| [[Python]] | `unittest`, `pytest` | `pytest` + fixtures |
| [[JavaScript]] | `Jest`, `Vitest` | `Cypress`, `Playwright` |
| [[Go]] | `testing` (built-in) | `testify` |
| [[Java]] | `JUnit` | `Selenium`, `RestAssured` |
| [[Rust]] | `#[test]` (built-in) | `cargo test` |

## Diferencias entre lenguajes

### Cómo se descubren los tests
- [[Python]] / [[JavaScript]]: función empieza con `test_` o `test`
- [[Go]]: función empieza con `Test` y recibe `*testing.T`
- [[Java]]: anotación `@Test`
- [[Rust]]: anotación `#[test]`

### Cómo se hace el mocking
- [[Python]]: `unittest.mock.patch`
- [[JavaScript]]: `jest.spyOn()` / `jest.mock()`
- [[Go]]: inyección de dependencias (pasas la función como parámetro)
- [[Java]]: `$this->createMock()`

### Las aserciones

```python
self.assertEqual(a, b)    # Python
expect(a).toBe(b)         # Jest (JavaScript)
assert.Equal(t, a, b)     # Go
assertEquals(a, b)        # JUnit (Java)
```

Todas hacen lo mismo: si `a != b`, el test falla.

## Ver también

- [[Funciones Privadas]]
