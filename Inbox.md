# 📥 Inbox
*Captura todo aquí sin pensar. Limpia y procesa el fin de semana.*

---
## 📝 Tareas / Recordatorios
- [ ] 

## 🔗 Enlaces / Recursos por revisar
- 

## 💡 Ideas Rápidas / Fragmentos de Código
- 

propiedades vs metodos
.algo → solo accede a un dato guardado. No guarda, no procesa.
.algo() → ejecuta código. Puede modificar cosas, calcular, devolver un valor, o las tres a la vez.

El que guarda es el =:

  self.config = list(config_inicial)   # el = es el que guarda

  Si no hay =, solo estás leyendo:

  self.config   # solo lee, no guarda nada

  Entonces más preciso sería:

  ┌───────────┬───────────────────────────────────────────┐
  │ Sintaxis  │                 Qué hace                  │
  ├───────────┼───────────────────────────────────────────┤
  │ .algo     │ accede a un dato                          │
  ├───────────┼───────────────────────────────────────────┤
  │ .algo = x │ guarda un dato                            │
  ├───────────┼───────────────────────────────────────────┤
  │ .algo()   │ ejecuta código (puede devolver algo o no) │
  └───────────┴───────────────────────────────────────────┘

en la mayoría que son orientados a objetos:

  - Java, C#, C++, JavaScript, TypeScript, Kotlin, Swift, Ruby, PHP...

  Todos usan el punto para acceder a atributos y métodos, y los paréntesis para indicar que es una llamada a función/método.

  

El analisis de comnplejidad responde a la pregunta de como escala el costo cuando crece el tamano de la entrada n a nuestros algoritmos.

Las tres nostaciones O, Ω, Θ

**Big-O — O(g(n))** es una _cota superior_., Decir que es Big O de algo es no crece mas rapido que ese n. Salvo por una constante apartir de cierto n, 

### La definición Formal

> f(n) es O(g(n)) si existen constantes c > 0 y n₀ tales que f(n) ≤ c·g(n) para todo n ≥ n₀.

Traducción a español normal:

> "Mi función f nunca supera a g (multiplicada por algún número), una vez que n es suficientemente grande."

**Big-Omega — Ω(g(n))** es una _cota inferior_. Es la promesa de piso: el algoritmo crece _al menos_ tan rápido como g(n).

**Ω (piso):** en vez de f(n) ≤ c·g(n), es f(n) ≥ c·g(n). "Mi función se queda _por encima_ de g·c a partir de n₀." Es la garantía mínima.

**Big-Theta — Θ(g(n))** es una _cota ajustada_: cuando O y Ω coinciden. Decir Θ(n²) significa que el algoritmo crece _exactamente_ como n², ni más ni menos (asintóticamente).

**Θ (ajustado):** cumples _las dos_ a la vez. Necesitas dos constantes, c₁ y c₂, tal que c₁·g(n) ≤ f(n) ≤ c₂·g(n). O sea, f queda _encajada entre_ dos copias de g. Eso significa que f y g crecen exactamente igual.

La frase para recordar todo: **"a partir de cierto punto, mi función cabe dentro de g multiplicada por una constante."** Techo (O), piso (Ω), o sándwich entre ambos (Θ).

Vale la pena internalizar la jerarquía de las clases comunes, de más rápida a más lenta:

O(1) constante — no depende de n. Acceder a un elemento de un array. 
O(log n) logarítmica — divide el problema a la mitad cada paso. Búsqueda binaria. 
O(n) lineal — toca cada elemento una vez. Recorrer una lista. 
O(n log n) — el costo de los buenos algoritmos de ordenamiento por comparación.
O(n²) cuadrática — dos loops anidados sobre los datos. Ordenamientos ingenuos. 
O(2ⁿ) exponencial — explora todos los subconjuntos. Fuerza bruta sobre combinaciones. 
O(n!) factorial — todas las permutaciones. El viajante de comercio por fuerza bruta.


Patrones de framework frontend

App/
- Es lo que ve el usuario o las paginas, devuelve ya sea la pagina renderizda para mostrar a los usuarios o puede devolver los datos en json y estos se pueden usari para apps moviles etc

Lib/
- Es basicamente el cerebro del programa, lo que hace es consultar los datos de las apis externas, las transforma para que estas puedan hablar un mismo idioma y crea los endpoints, luego en, luego en data son los datos estaticos quer sirven para tenerlos disponibles en todo momento, luego en services es basicamente las reglas del negocio negocio, con el endpint resuelve lo que tiene que ahcer el programa, con esto transformalo agrupalo devuelvelo de cierta forma etc, y luego los utils que son helpers, luego hay cosas como types que son el diccionario que vamos a hablar en nuestro programa


CHEETSHEET programacion 

Normalmente para cosas comunes como contar letras, ordenar, etc la libreria estandar de python o de los lenguajes ya tienen funciones por default para este tipo de escenarios comunes: por ejemplo en **python** 

```
contar ocurrencias de cosas      → dict con if in/else, o collections.Counter(lista)
los N más frecuentes             → Counter(lista).most_common(N)
top N por algún criterio         → lista.sort(key=..., reverse=True) y luego lista[:N]
ordenar tuplas/dicts por campo   → lista.sort(key=lambda par: par[1])
ordenar de mayor a menor         → agregar reverse=True
pares (llave, valor) de un dict  → dict.items()  (devuelve tuplas → posición 0=llave, 1=valor)
limpiar puntuación de una palabra→ palabra.strip(",.?!")  (solo quita de los EXTREMOS)
pasar todo a minúsculas          → s.lower()
separar string en palabras       → s.split()  (ya quita los espacios)
valor de dict con default        → dict.get(llave, default)  # pendiente de usar en D2
```


---

## Trampas que ya me mordieron (⚠️ revisar antes de entregar código)

```
=+ NO incrementa (asigna). Incrementar es +=
métodos de string devuelven un string NUEVO → capturar: x = i.strip(",.?")
   (los strings son inmutables, NUNCA se modifican in-place)
lista.sort() MUTA la lista y devuelve None → NO capturar: va sola en su línea
sorted(lista) devuelve lista NUEVA → SÍ capturar
   Regla general: ¿muta o devuelve? Saberlo ANTES de escribir la línea.
acceder a posición es con corchetes: par[0], par[1] — nunca par:0
lambda se escribe con b: lambda (lamda = SyntaxError)
no arrastrar piezas del problema anterior ([:3] era del top 3, no siempre aplica)
```

---

## Conceptos

**lambda** = función anónima de UNA expresión, para pasarla como argumento a otra función.

python

```python
estudiantes.sort(key=lambda par: par[1])
# equivale a:
def criterio(par): return par[1]
estudiantes.sort(key=criterio)
```

- Cuándo lambda: una expresión, un solo uso, se pasa como argumento.
- Cuándo def: varias líneas, se reutiliza, o merece nombre.
- El mismo concepto en otros lenguajes:
    - JavaScript: arrow function → `par => par[1]`
    - Rust: closure → `|par| par.1`

**cómo funciona key en sort/sorted**: sort recorre la lista por mí, le pasa cada elemento a mi función key, y usa lo que ella DEVUELVE como criterio de comparación. Reacomoda los elementos completos, no los transforma.

**leer la forma de los datos ANTES de codear**:

```
[...]  → lista
(...)  → tupla
{a: b} → diccionario
{a, b} → set
[(..),(..)] → lista de tuplas  (lo que devuelve dict.items())
```


---

## Historial de problemas

- **D1 contador de palabras** (dic → sort con key → top 3). Bugs: =+, retorno de strip tirado, retorno de sort capturado. Versión pro: Counter + most_common.

Estoy Creando algo o llamando/accediendo a algo??

( ) 

1. Crean tuplas

2. sirve como boton de encendido de los metodos o funciones, le podemos pasar parametros y aunnque no les pasemos nada sirve para que arranque

[ ] 
1. Crean lista
2. Sirven para acceder a CUALQUIER cosa indexable, para acceder a algo en especifico o asi accedo no es el el boton es la puerta, no son parametros lo que se le pasa, se pasa un indice o una llave.

{ }

1. Crean diccionarios
2. Crean Sets