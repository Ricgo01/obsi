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