# Bitácora de Requerimientos y Auditoría IA — Sesión 33
**Materia:** Lenguajes y Autómatas II (SCD-1016)  
**Tema:** Derramamiento a Memoria (Spilling)  
**Docente Titular:** MCC. Iván Márquez Larios (`ijmarquezl`)  
**Estudiante:** [Blanca Janet Homa May]  
**Matrícula:** [24531351]  
**Track:** C (el harness evalúa C; la versión en Rust es opcional y no se califica con este harness)  

---

## 1. Fase 1: El Artesano (Dificultad Manual)
*Reto:* Manejo de pila ante agotamiento de registros  
*Describe qué problema o restricción de memoria/sintaxis identificaste al codificar a mano:*
> Como estudiante, al realizar manualmente este ejercicio identifiqué que el principal problema consiste en determinar cuántos valores temporales no pueden permanecer en los registros de la CPU y necesitan almacenarse en la memoria mediante la pila.

También tuve dificultad para identificar correctamente qué valor debía seleccionarse para el derramamiento. Comprendí que debía elegir el valor cuyo próximo uso estuviera más lejano, porque así se libera un registro sin afectar inmediatamente las operaciones siguientes.

Otro problema fue controlar los casos especiales, como cuando no existen valores activos, cuando el arreglo es NULL o cuando varios valores tienen el mismo próximo uso.

Para resolverlo utilicé operaciones aritméticas sencillas, ciclos y condiciones if, evitando acceder a posiciones inválidas del arreglo.

---

## 2. Fase 2: El Científico (Ingeniería de Requerimientos C-R-E-O)

### 2.1 Matriz de Especificación Formal
| Elemento C-R-E-O | Definición Técnica |
| :--- | :--- |
| **Contexto (C)** | C99 / GCC o Rust 2021 sin bibliotecas no estándar |
| **Rol (R)** | Ingeniero de software de sistemas y compiladores |
| **Especificación (E)** | Instrucciones push/pop hacia stack frame |
| **Output (O)** | Solo código modular y análisis de complejidad |

### 2.2 Prompt Estructurado
```text
CONTRATO C-R-E-O

CONTEXTO: Estoy desarrollando la Sesión 33 de Lenguajes y Autómatas II. El programa utiliza C99 y GCC, y debe compilar con las opciones -Wall -Wextra -Werror.

ROL: Actúa como un programador experto en administración de registros, memoria y técnicas de Register Spilling.

ESPECIFICACIÓN: Implementa las siguientes funciones respetando exactamente sus firmas:

int ranuras_derrame(int vivas, int registros); int victima_desalojo(const int *proximos, int n);

ranuras_derrame():

Recibe la cantidad de valores vivos y registros disponibles.

Si los valores vivos caben en los registros, devuelve 0.

Si los valores vivos superan los registros, devuelve la diferencia.

Evita resultados incorrectos ante cantidades negativas.

victima_desalojo():

Recibe un arreglo con los próximos usos y su cantidad de elementos.

Selecciona el índice cuyo próximo uso sea el más lejano.

En caso de empate, selecciona el índice menor.

Si el arreglo es NULL o n es menor o igual a cero, devuelve -1.

No modifica el arreglo original.

RESTRICCIONES:

No modificar las firmas de las funciones.

No agregar main().

Utilizar C99 y bibliotecas estándar.

Evitar desbordamientos numéricos.

Mantener compatibilidad con el harness.

Utilizar código modular, claro y eficiente.

OUTPUT: Entrega el código completo para ia_sesion33_c.c, explica las mejoras realizadas y proporciona el análisis de complejidad temporal y espacial.
```

---

## 3. Código Devuelto por el Modelo
```c
%%writefile ia_sesion33_c.c


/* ia_sesion33_c.c - Fase 2: El Cientifico */

#include "api_sesion33.h"
#include <stddef.h>

int ranuras_derrame(int vivas, int registros) {

    /* Validar cantidades */
    if (vivas < 0 || registros < 0) {
        return 0;
    }

    /* Comprobar si los valores caben */
    if (vivas <= registros) {
        return 0;
    }

    /* Calcular las ranuras sobrantes */
    return vivas - registros;
}

int victima_desalojo(const int *proximos, int n) {

    int indice_victima;
    int mayor_uso;
    int i;

    /* Validar el arreglo */
    if (proximos == NULL || n <= 0) {
        return -1;
    }

    indice_victima = 0;
    mayor_uso = proximos[0];

    /* Buscar el próximo uso más lejano */
    for (i = 1; i < n; i++) {

        if (proximos[i] > mayor_uso) {
            mayor_uso = proximos[i];
            indice_victima = i;
        }
    }

    return indice_victima;
}

```

---

## 4. Fase 3: El Auditor (Resultados del Test Harness)
*Pruebas ejecutadas:* Estrés con más de 10 variables activas

### Salida del harness
```text
=== AUDITORIA SESION 33 - Manejo de pila ante agotamiento de registros ===
Caso                               esperado:              obtenido:              resultado
[ 1] ranuras_derrame(12, 8)             esperado: 4            obtenido: 4            OK
[ 2] ranuras_derrame(10, 8)             esperado: 2            obtenido: 2            OK
[ 3] ranuras_derrame(3, 8)              esperado: 0            obtenido: 0            OK
[ 4] victima_desalojo({1,9,4}, 3)       esperado: 1            obtenido: 1            OK
[ 5] victima_desalojo({2,2,2}, 3)       esperado: 0            obtenido: 0            OK
[ 6] victima_desalojo(NULL, 0)          esperado: -1           obtenido: -1           OK

RESULTADO: 6/6 pruebas superadas
TODO EN VERDE. Documenta tu auditoria en auditorias/auditoria_sesion33.md
```

* [✓] Caso base y límites superados sin *Crash*.
* [✓] No existen accesos fuera de límites ni *Memory Leaks*.
* [✓] La complejidad teórica coincide con la implementada.

### Reporte Crítico
*¿Qué caso borde o problema omitió la IA y cómo lo solucionaste?*
> La principal situación que tuve que revisar fue el manejo de los empates al seleccionar la víctima del derramamiento. Una implementación que solamente busca el valor máximo podría seleccionar una posición incorrecta si no controla adecuadamente los empates.

Para solucionarlo, utilicé una condición que únicamente actualiza la víctima cuando encuentra un valor estrictamente mayor (>). De esta manera, cuando existen dos o más valores con el mismo próximo uso, se conserva automáticamente el índice menor.

También agregué validaciones para evitar procesar arreglos nulos o tamaños menores o iguales a cero. Con esto, la función devuelve -1 cuando no existe una víctima válida.

Finalmente, comprobé que el cálculo de ranuras no reserve memoria innecesariamente cuando los valores vivos caben en los registros disponibles.

---
**Firma digital:** [BlancaHoma14]
