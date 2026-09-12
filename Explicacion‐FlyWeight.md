# Patrón Flyweight — El Ejército de Gunters del Rey Helado

## Contexto del problema

El Rey Helado necesita crear un ejército de 100 000 pingüinos Gunter para invadir Ooo. 
Si cada Gunter se crea como un objeto completo e independiente, el sistema consume 
memoria de forma innecesaria, ya que solo existen 2 variantes reales de Gunter 
(Normal y Con sombrero de mago), y lo único que cambia entre ellos es su posición 
en el iceberg.

## Identificación de estado intrínseco vs. extrínseco

- **Estado intrínseco** (compartido, no cambia entre instancias):
  - `tipo` (Normal / Con sombrero)
  - `sonido` (siempre "Wenk")
- **Estado extrínseco** (único por instancia, se pasa desde fuera):
  - Posición `(x, y)` de cada Gunter en el iceberg

## Implementación del patrón

- **`Gunter`** (Flyweight): almacena únicamente el estado intrínseco (`tipo`, `sonido`). 
  Su método `hacerSonido(int x, int y)` recibe la posición como parámetro en vez de 
  guardarla internamente.
- **`PosicionGunter`** (Contexto): guarda el estado extrínseco (`x`, `y`) junto con 
  una referencia al `Gunter` compartido. Su método `activar()` invoca `hacerSonido()` 
  pasando su propia posición.
- **`FabricaGunter`** (Fábrica): mantiene un `HashMap<String, Gunter>` como pool. 
  Cuando se solicita un Gunter de un tipo ya existente, se reutiliza la misma 
  instancia; solo se crea una nueva si el tipo no existe en el pool.
- **`Main`** (Cliente): genera 100 000 `PosicionGunter` con posiciones aleatorias, 
  alternando entre los 2 tipos, activa 500 de ellas y reporta cuántos objetos 
  `Gunter` (Flyweight) se crearon en total.

## Versión sin Flyweight (comparación)

Se implementó una segunda versión con la clase `GunterCompleto`, que almacena 
en cada instancia tanto el estado intrínseco como el extrínseco, sin ningún tipo 
de fábrica ni reutilización. Bajo las mismas condiciones (100 000 Gunters simulados), 
esta versión crea 100 000 objetos independientes, cada uno duplicando la información 
de tipo y sonido.

## Resultados

| | Con Flyweight | Sin Flyweight |
|---|---|---|
| Objetos de gran tamaño | 2 | 100000 |
| Memoria consumida (MB) | 1 | 2 |

La fábrica con Flyweight creó únicamente **2 objetos Gunter**, sin importar que se 
simularan 100 000 pingüinos, mientras que la versión sin el patrón creó 
**100 000 objetos completos**.

Aunque en teoría el ahorro de memoria del patrón Flyweight puede ser mucho más 
grande, la diferencia observada (1 MB vs 2 MB) es modesta porque `Runtime.totalMemory()` 
refleja la memoria total reservada por la JVM en bloques (no el tamaño exacto de los 
objetos creados), y `System.gc()` limpia el heap antes de cada medición. Aun así, el 
resultado confirma la tendencia esperada: la versión sin Flyweight consume más memoria, 
ya que crea 100 000 objetos independientes en lugar de reutilizar solo 2 instancias 
compartidas.

## Conclusión

El patrón Flyweight resuelve el problema del Rey Helado al separar el estado que 
puede compartirse (intrínseco) del que es único por instancia (extrínseco), 
permitiendo simular un ejército de 100 000 Gunters reutilizando solo 2 objetos 
en memoria, en lugar de crear 100 000 copias redundantes de la misma información.
