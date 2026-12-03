# Bitácora de Requerimientos y Auditoría IA — Sesión 32
**Materia:** Lenguajes y Autómatas II (SCD-1016)  
**Tema:** Asignación Ingenua de Registros  
**Docente Titular:** MCC. Iván Márquez Larios (`ijmarquezl`)  
**Estudiante:** [Blanca Janet Homa May]  
**Matrícula:** [24531351]  
**Track:** C (el harness evalúa C; la versión en Rust es opcional y no se califica con este harness)  

---

## 1. Fase 1: El Artesano (Dificultad Manual)
*Reto:* Asignador directo de temporales a registros  
*Describe qué problema o restricción de memoria/sintaxis identificaste al codificar a mano:*
> Al realizar manualmente el código, identifiqué que la principal dificultad era convertir correctamente el nombre de cada temporal en un desplazamiento de memoria dentro de la pila.

Tuve que comprender que cada temporal ocupa 8 bytes, por lo que debía aplicar la fórmula -8 * (N + 1). Por ejemplo, t0 corresponde a -8, mientras que t7 corresponde a -64.

También identifiqué que era necesario validar los nombres recibidos para evitar aceptar cadenas incorrectas, como x, t, t-2 o nombres que no contienen números válidos.

Otra dificultad fue controlar los índices de los registros de trabajo, porque solamente existen cuatro registros disponibles en el ejercicio: %rax, %rbx, %r10 y %r11. Si se recibe un índice fuera del rango, se debe devolver "ninguno".

Finalmente, comprendí que era importante respetar las firmas de las funciones y evitar agregar un main(), porque el programa principal ya está implementado en el harness.

---

## 2. Fase 2: El Científico (Ingeniería de Requerimientos C-R-E-O)

### 2.1 Matriz de Especificación Formal
| Elemento C-R-E-O | Definición Técnica |
| :--- | :--- |
| **Contexto (C)** | C99 / GCC o Rust 2021 sin bibliotecas no estándar |
| **Rol (R)** | Ingeniero de software de sistemas y compiladores |
| **Especificación (E)** | Uso de registros de propósito general |
| **Output (O)** | Solo código modular y análisis de complejidad |

### 2.2 Prompt Estructurado
```text
CONTRATO C-R-E-O

Contexto (C): Estoy desarrollando la Sesión 32 de la materia Lenguajes y Autómatas II (SCD-1016), utilizando lenguaje C99 y el compilador GCC. El ejercicio consiste en implementar una asignación ingenua de registros y posiciones de pila.

Rol (R): Actúa como un ingeniero de software especializado en compiladores, arquitectura de computadoras y programación en C.

Especificación (E): Implementa las funciones siguientes respetando exactamente las firmas de api_sesion32.h:

int slot_temporal(const char *temporal);

const char *registro_de_trabajo(int indice);

La función slot_temporal() debe:

Reconocer nombres con el formato tN, donde N contiene uno o más dígitos.

Calcular el desplazamiento mediante la fórmula -8 * (N + 1).

Devolver cero cuando el nombre sea NULL, esté vacío, tenga caracteres inválidos o produzca un desbordamiento.

La función registro_de_trabajo() debe:

Devolver %rax para el índice 0.

Devolver %rbx para el índice 1.

Devolver %r10 para el índice 2.

Devolver %r11 para el índice 3.

Devolver ninguno para índices negativos o mayores o iguales a 4.

Utiliza validaciones de memoria y límites. No agregues main(). El código debe compilar con -std=c11 -Wall -Wextra -Werror.

Output (O): Entrega el código C completo, modular, comentado y listo para integrarse con el harness. Explica la complejidad temporal y espacial de ambas funciones y las mejoras realizadas respecto a una implementación básica.
```

---

## 3. Código Devuelto por el Modelo
```c
%%writefile ia_sesion32_c.c

/* ia_sesion32_c.c - Fase 2: El Cientifico */

#include "api_sesion32.h"
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <errno.h>
#include <limits.h>

int slot_temporal(const char *temporal) {

    char *fin;
    long numero;
    long long desplazamiento;
    const char *p;

    /* Validar el puntero y el prefijo */
    if (temporal == NULL || temporal[0] != 't') {
        return 0;
    }

    /* Debe existir al menos un digito */
    if (temporal[1] == '\0') {
        return 0;
    }

    /* Comprobar que todos los caracteres sean digitos */
    for (p = temporal + 1; *p != '\0'; p++) {
        if (*p < '0' || *p > '9') {
            return 0;
        }
    }

    /* Convertir el numero y detectar desbordamientos */
    errno = 0;
    numero = strtol(temporal + 1, &fin, 10);

    if (errno == ERANGE || *fin != '\0') {
        return 0;
    }

    /* Evitar desbordamiento al calcular el desplazamiento */
    if ((long long)numero >
        (-(long long)INT_MIN / 8) - 1) {
        return 0;
    }

    desplazamiento = -8LL * ((long long)numero + 1LL);

    if (desplazamiento < INT_MIN ||
        desplazamiento > INT_MAX) {
        return 0;
    }

    return (int)desplazamiento;
}

const char *registro_de_trabajo(int indice) {

    static const char *const registros[] = {
        "%rax",
        "%rbx",
        "%r10",
        "%r11"
    };

    /* Validar los limites del arreglo */
    if (indice < 0 ||
        indice >= (int)(sizeof(registros) / sizeof(registros[0]))) {
        return "ninguno";
    }

    return registros[indice];
}

```

---

## 4. Fase 3: El Auditor (Resultados del Test Harness)
*Pruebas ejecutadas:* Mapeo eficiente de registros RAX, RBX

### Salida del harness
```text
=== AUDITORIA SESION 32 - Asignador directo de temporales a registros ===
Caso                               esperado:              obtenido:              resultado
[ 1] slot_temporal("t0")                esperado: -8           obtenido: -8           OK
[ 2] slot_temporal("t7")                esperado: -64          obtenido: -64          OK
[ 3] slot_temporal("x")                 esperado: 0            obtenido: 0            OK
[ 4] registro_de_trabajo(0)             esperado: %rax         obtenido: %rax         OK
[ 5] registro_de_trabajo(3)             esperado: %r11         obtenido: %r11         OK
[ 6] registro_de_trabajo(4)             esperado: ninguno      obtenido: ninguno      OK

RESULTADO: 6/6 pruebas superadas
TODO EN VERDE. Documenta tu auditoria en auditorias/auditoria_sesion32.md
```

* [✓] Caso base y límites superados sin *Crash*.
* [✓] No existen accesos fuera de límites ni *Memory Leaks*.
* [✓] La complejidad teórica coincide con la implementada.

### Reporte Crítico
*¿Qué caso borde o problema omitió la IA y cómo lo solucionaste?*
> Durante la revisión del código identifiqué que uno de los principales problemas que podía presentarse era recibir un temporal con un número demasiado grande, por ejemplo t999999999999999999999.

Si el programa intentaba calcular directamente el desplazamiento, podía producirse un desbordamiento numérico y obtener un resultado incorrecto.

También consideré otros casos especiales, como recibir un puntero NULL, una cadena vacía, t-2 o t3a.

Para solucionar estos problemas mejoré la validación del código, agregando comprobaciones carácter por carácter y verificando los límites numéricos antes de realizar la operación.

Con estas mejoras conseguí que el programa rechazara las entradas incorrectas, mantuviera los desplazamientos correctos y seleccionara los registros de trabajo de acuerdo con el índice recibido.

---
**Firma digital:** [BlancaHoma14]
