# ELTICA - Kotlin Essentials

Material introductorio de [Kotlin](https://kotlinlang.org/) creado para el Máster de ELTICA. El repositorio ofrece ejemplos breves, organizados por temas, y tres proyectos integradores inspirados en sistemas de vehículos eléctricos.

Los programas están escritos en un estilo didáctico y utilizan comentarios y salida por consola para explicar conceptos básicos paso a paso.

## Objetivos de aprendizaje

Al completar el contenido se aprenderá a:

- Crear y utilizar variables y constantes.
- Controlar el flujo de un programa con `if`, `else` y `when`.
- Organizar el código mediante funciones.
- Trabajar con cadenas de texto y secuencias de escape.
- Utilizar listas, mapas y operaciones funcionales.
- Gestionar valores opcionales sin errores de ejecución.
- Modelar datos y comportamiento con clases, objetos, `enum` y `data class`.
- Resolver ejercicios pequeños y proyectos integradores en consola.

## Contenido del curso

### Fundamentos

| Archivo | Conceptos principales |
| --- | --- |
| [`KotlinVariables.kt`](KotlinVariables.kt) | `val`, `var`, tipos básicos, inferencia de tipos y plantillas de cadenas |
| [`KotlinSecuenciasEscape.kt`](KotlinSecuenciasEscape.kt) | Caracteres especiales, Unicode, formato y cadenas sin escapes |
| [`KotlinCondicionales.kt`](KotlinCondicionales.kt) | `if`, `else if`, `else`, expresiones condicionales y `when` |
| [`KotlinFunciones.kt`](KotlinFunciones.kt) | Funciones con y sin retorno, valores por defecto y argumentos nombrados |
| [`KotlinColecciones.kt`](KotlinColecciones.kt) | `List`, `MutableList`, `Map`, recorridos, filtros y transformaciones |
| [`KotlinNullSafety.kt`](KotlinNullSafety.kt) | Tipos nullable, safe call, Elvis operator, `let` y uso de `!!` |
| [`KotlinClasesObjetos.kt`](KotlinClasesObjetos.kt) | Clases, propiedades, métodos, objetos y `data class` |

### Proyectos integradores

Los proyectos del directorio [`Proyectos/`](Proyectos/) combinan varios conceptos en ejemplos más completos.

| Proyecto | Descripción | Conceptos destacados |
| --- | --- | --- |
| [`KotlinProjectExample_1.kt`](Proyectos/KotlinProjectExample_1.kt) | Sistema de navegación y localización de puntos de carga | Colecciones, filtros, `enum`, `data class` y clases |
| [`KotlinProjectExample_2.kt`](Proyectos/KotlinProjectExample_2.kt) | Dashboard de control de un vehículo eléctrico | Estado interno, sistemas asociados y simulación de viajes |
| [`KotlinProjectExample_3.kt`](Proyectos/KotlinProjectExample_3.kt) | Sistema de mantenimiento y diagnóstico | Componentes, sensores, incidencias e historial |

## Ruta de estudio recomendada

1. Lee el código de cada tema y ejecuta el archivo sin modificarlo.
2. Observa la salida por consola e identifica las líneas relacionadas con cada concepto.
3. Añade impresiones con `println()` para comprobar cómo cambian los valores.
4. Modifica los datos de ejemplo y vuelve a ejecutar el programa.
5. Descomenta los casos marcados como incorrectos para observar el comportamiento del compilador.
6. Completa los ejercicios propuestos y, finalmente, analiza los proyectos integradores.

## Cómo ejecutar los ejemplos

Los ejemplos pueden ejecutarse directamente en [Kotlin Playground](https://play.kotlinlang.org/), sin necesidad de instalar Kotlin o configurar el ordenador.

1. Abre el archivo `.kt` que quieras estudiar en este repositorio.
2. Copia todo el contenido del archivo.
3. Entra en [Kotlin Playground](https://play.kotlinlang.org/).
4. Pega el código en el editor.
5. Pulsa **Run** para ver el resultado en la consola.

Para los proyectos integradores, copia también el archivo completo de [`Proyectos/`](Proyectos/). Cada proyecto debe ejecutarse en un editor independiente porque contiene su propia función `main()`.

## Ejercicios sugeridos

Después de estudiar cada tema, prueba a:

- Calcular el porcentaje de batería restante después de recorrer una distancia.
- Clasificar el estado de un cargador según su potencia y disponibilidad.
- Crear una lista mutable de destinos y eliminar o añadir destinos.
- Filtrar los puntos de carga disponibles y ordenarlos por distancia.
- Crear una función que devuelva `null` cuando no exista una ruta válida.
- Modelar una estación de carga mediante una `data class`.
- Añadir un nuevo sistema al dashboard del vehículo eléctrico.
- Diseñar un plan de mantenimiento a partir de sensores y componentes.

## Convenciones del repositorio

- Los nombres de archivos se mantienen en español y reflejan el tema que explican.
- Los ejemplos deben tener una única función `main()` cuando se ejecutan de forma independiente.
- Las variables inmutables se representan con `val` y las mutables con `var`.
- Se evita introducir librerías externas para mantener el material sencillo y portable.
- Los proyectos utilizan temas de movilidad eléctrica como contexto cotidiano de los conceptos.

## Contribuciones

Las sugerencias para mejorar explicaciones, corregir ejemplos o añadir ejercicios son bienvenidas. Antes de enviar cambios:

1. Comprueba que el archivo continúa dentro del nivel introductorio del repositorio.
2. Añade comentarios breves solo cuando expliquen una idea que no resulte evidente.
3. Ejecuta el ejemplo con el compilador antes de entregar el cambio.
