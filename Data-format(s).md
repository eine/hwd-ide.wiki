Data formats which are commonly used to interchange data between tools are explained here. Since ELIDE aims to be a modular framework, no specific file format is expected. Therefore, data types are explained first and, then, multiple implementation formats are shown.

# Data types

## Definition

All of them include a field named `type [string]`, which is filled with any of the five keywords. On top of that, a second one named `version [x.y.z]` relates to the version of the data format itself. The remaining content depends on the type:

- `project`
    - `main [hash]`: id del package que hace de top entity/module
    - `board [string]`: tarjeta en la que se quiere implementar el diseño
- `block`
    - `id [hash]`: único global (si se implementan librerías, único en la librería)
    - `ref [string]`: `package`, `library.identifier` or `#identifier`.
    - `data [struct]`: depends on `ref`.
        - case `#identifier`: `[empty]` es una copia exacta de un bloque ya definido. data no tiene contenido.
        - case `package` | `library.identifier`:
            - `version [x.y.z]`:
            - `description [string]`:
            - `author [string]`:
            - `devices [comma separated string]`: devices, not boards
        - case `package`:
            - `name [string]`:
            - `blocks [list of hashes]`: listado de identificadores de bloques
            - `wires [list of [2]string]`: `["outfromblock.port","intoblck.port"]`
            - `dependencies [list of hases|strings]`: list of unique identifiers or libraries (not `#`)
        - case `library.identifier`: further content depends on the type of block.
- `view`
    - `id [hash]`: unique identifier of the block if belongs to
    - If the block it belongs to is of type `package`:
        - `wires [list uint]`: number of bits (word-length) of each of the wires
        - `vertices [list of structs]`: an structure for each wire which needs additional points to be drawn. The structure tells the number corresponding to the position of the wire, and a list of points in the same order they are to be drawn.
        - `image [string]`
        - `state [string]`
    - If not belonging to a `package`:
        - `position [list of [3]integer]`
        - `size [[3]integer]`
- `code [list of strings]`: link to HDL sources (in compilation order)
- `ucf`
    - `id [hash]`: unique identifier of the top-level block if belongs to
    - `boards [list of strings]`: list of boards, not devices
    - `pins [list of structs]`: each struct is of type `["blockidentifier","port(bit)",name,value]`

## Motivation

There are five different data types/structures: `project`, `block`, `view`, `code` and `ucf`.

> Evitar por completo cualquier lista es una fuente de ineficiencia. Por ejemplo,

> - Para un listado de puntos en ejes cartesianos, añadir 'x', 'y' y/o 'z' es duplicar o triplicar el espacio requerido (y tiempo de parseo/acceso). Las dimensiones, idem.
> - En los puertos el nombre es un string y el rango es un rango, por lo que se puede identificar inequívocamente cuál de los se quiere, aunque no se dieran ordenados en la lista.
> - Dependiendo de la implementación, una lectura secuencial de los elementos de una lista es una lectura secuencial en memoria, lo que provecha la localidad de los datos. Utilizando hash maps (parejas llave-valor) normalmente perdemos la referencia, ya que se dispersan.
> - Hay datos que se pueden calcular en tiempo de lectura, si es útil tenerlos precomputados, pero no tiene sentido guardarlos en el fichero. Por ejemplo, la longitud de los puertos, si ya existe el campo range.
> - Listas sólo están en los níveles más profundos del árbol, o cuando efectivamente la posición de los elementos es irrelevante.


>- Todas las partes de un proyecto pueden estar en uno o en tantos ficheros como se quiera. Todo estructuras JSON debidamente identificadas para que puedan juntarse en una sola lista.
>    - Se pueden procesar en paralelo y/o añadir el contenido de forma incremental.
>- Sólo con los fichero block, se puede generar una netlist, ignorando view, code y ucf. Se puede pasar esa netlist a una librería para obtener posicionamientos para los nodos.
>    - Opcionalmente, se puede consultar parte de la información en view para conocer el tamaño de los nodos.
>    - Se pueden expandir los packages recursivamente y en paralelo.
>- La conversión del UCF en JSON a un UCF "real" es directa.
>- Para utilizar directamente verilog sólo hay que parsear los puertos de los ficheros .v y se obtiene un bloque tipo basic.code. Mientras no se modifiquen los puertos, al resto de la aplicación le da igual qué se haga dentro.
>- La visualización (grosor de cables, tamaño de cajas, imágenes, etc.) está completamente desligada del resto de información, lo que facilita el desarrollo de vistas diferentes, incluso a nivel de bloque.
>    - Si se opta por CSS, no es necesario incluir el tipo 'view', ya que se puede asociar la extensión.
>    - No lo he añadido, pero creo que sería interesante poder posicionar los puertos libremente en cualquiera de los lados de una caja.
>- Desde una entidad superior, se pueden intercambiar los bloques libreria.identificador por los de tipo package semidirectamente: los package no tienen un listado explícito de puertos, pero tienen un listado de bloques y otro de cables, por lo que se puede deducir cuáles están sin conectar.
>    - La utilidad principal es sustituir un basic.code, que es verilog directamente, por un package que incluya una representación gráfica. Puede ser útil especialmente al empezar el paso del diseño exclusivamente visual a escribir verilog, ya que permite tener dos bloques en paralelo y comparar el comportamiento.
>- Quien quiera colaborar sólo en alguna de las áreas, tiene una referencia clara sobre qué tiene que mirar.


> Cualquier módulo que no requiera toda la información, tiene que cargar menos información en memoria y tiene que perder menos tiempo recorriendo el árbol para buscar lo que le interesa. Por lo que es menos compleja para estas tareas.

# Diagrams

- Smart block diagrams
- Bus view (system integration)
- FSM diagrams
- Class diagrams

# File formats

## Binary (golang)

## JSON

## XML

XML explorer to rapidly tweak the structure. Import/export functions and parsers for fast conversion. Separated directory structure to facilitate the interaction with tools which are external to the framework.

# Sources

 + VHDL
 + Verilog
 + SystemVeriog
 + MyHDL
 + HLS
 + OpenCL
 + OpenMP
 + IP-XACT
 + MPD
 + C/C++
