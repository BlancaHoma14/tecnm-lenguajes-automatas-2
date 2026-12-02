# Bitácora de Requerimientos y Auditoría IA — Sesión 39
**Materia:** Lenguajes y Autómatas II (SCD-1016)  
**Tema:** Auditoría de Rendimiento y Memoria  
**Docente Titular:** MCC. Iván Márquez Larios (`ijmarquezl`)  
**Estudiante:** [Blanca Janet Homa May]  
**Matrícula:** [24531351]  
**Track:** C (el harness evalúa C; la versión en Rust es opcional y no se califica con este harness)  

---

## 1. Fase 1: El Artesano (Dificultad Manual)
*Reto:* Inspección de tiempos y fugas de memoria  
*Describe qué problema o restricción de memoria/sintaxis identificaste al codificar a mano:*
> Al realizar manualmente los ejercicios de esta sesión, identifiqué que debía tener cuidado con el cálculo del espacio de memoria necesario para almacenar los objetos en bloques de arena. Mi principal dificultad fue realizar la división correctamente, ya que cuando el espacio total no es múltiplo del tamaño del bloque, es necesario redondear hacia arriba para reservar un bloque completo adicional.

También tuve que considerar el posible desbordamiento al multiplicar la cantidad de objetos por su tamaño. Para evitarlo utilicé el tipo long long en el cálculo y comprobé que el resultado final pudiera almacenarse en un tipo int.

En la función fugas_en_log() tuve que analizar cuidadosamente la cadena de texto para identificar las operaciones de reserva (m) y liberación (f). Implementé un contador que aumenta cuando se reserva memoria y disminuye cuando se libera. También agregué validaciones para evitar que existan más liberaciones que reservas o que aparezcan tokens desconocidos.

Comprendí que es importante validar las entradas y controlar los límites de los contadores para evitar resultados incorrectos. Además, aprendí que recorrer una cadena una sola vez permite realizar el análisis de forma eficiente, sin necesitar estructuras de datos adicionales.

---

## 2. Fase 2: El Científico (Ingeniería de Requerimientos C-R-E-O)

### 2.1 Matriz de Especificación Formal
| Elemento C-R-E-O | Definición Técnica |
| :--- | :--- |
| **Contexto (C)** | C99 / GCC o Rust 2021 sin bibliotecas no estándar |
| **Rol (R)** | Ingeniero de software de sistemas y compiladores |
| **Especificación (E)** | Compilador sin memory leaks en Heap |
| **Output (O)** | Solo código modular y análisis de complejidad |

### 2.2 Prompt Estructurado
```text
**CONTRATO C-R-E-O**

**CONTEXTO (C):** Estoy trabajando en la Sesión 39 de Lenguajes y Autómatas II
(SCD-1016). Necesito implementar dos funciones en lenguaje C
para medir bloques de memoria de arena y detectar reservas
que no han sido liberadas. El código debe compilar con GCC
utilizando -std=c11 -Wall -Wextra -Werror.

**ROL (R):** Actúa como un ingeniero de software especializado en C,
administración de memoria, sistemas operativos y compiladores.

**ESPECIFICACIÓN (E):** Implementa exactamente las siguientes funciones:

int bloques_arena(int objetos, int tamano, int bloque);
int fugas_en_log(const char *log);

La función bloques_arena debe calcular cuántos bloques
completos se necesitan para almacenar todos los objetos.
Debe redondear hacia arriba, devolver 0 cuando no existan
objetos y devolver -1 cuando los parámetros sean inválidos
o el resultado no pueda representarse como int.

La función fugas_en_log debe procesar tokens separados por
espacios en una bitácora:
- m representa una reserva.
- f representa una liberación.
- Debe devolver la cantidad de reservas que siguen vivas.
- Si hay más liberaciones que reservas, debe devolver -1.
- Si encuentra un token distinto de m o f, debe devolver -1.
- Debe manejar NULL de forma segura.

Evita desbordamientos, accesos fuera de límites y errores
de compilación. Utiliza bibliotecas estándar de C.
No agregues main(), porque el harness proporciona esa función.
No cambies las firmas ni el archivo api_sesion39.h.

**OUTPUT (O): **Entrega el código completo para ia_sesion39_c.c, con
comentarios, validaciones y explicación de complejidad
temporal y espacial.
```

---

## 3. Código Devuelto por el Modelo
```c
#include "api_sesion39.h"
#include <stddef.h>
#include <limits.h>
#include <ctype.h>

/* Calcula los bloques necesarios para almacenar los objetos */
int bloques_arena(int objetos, int tamano, int bloque) {
    long long total;
    long long cantidad;

    /* Validar parámetros */
    if (objetos < 0 || tamano <= 0 || bloque <= 0) {
        return -1;
    }

    if (objetos == 0) {
        return 0;
    }

    /* Multiplicación segura usando un tipo de mayor capacidad */
    total = (long long)objetos * (long long)tamano;

    /* División entera con redondeo hacia arriba */
    cantidad = total / bloque;

    if (total % bloque != 0) {
        cantidad++;
    }

    /* Comprobar que el resultado cabe en un int */
    if (cantidad > INT_MAX) {
        return -1;
    }

    return (int)cantidad;
}

/* Cuenta las reservas que permanecen sin liberar */
int fugas_en_log(const char *log) {
    int vivas = 0;
    const char *actual;

    if (log == NULL) {
        return -1;
    }

    actual = log;

    while (*actual != '\0') {

        /* Ignorar espacios, tabulaciones y saltos de línea */
        while (*actual != '\0' &&
               isspace((unsigned char)*actual)) {
            actual++;
        }

        if (*actual == '\0') {
            break;
        }

        /* Cada token debe contener exactamente un carácter */
        if (actual[1] != '\0' &&
            !isspace((unsigned char)actual[1])) {
            return -1;
        }

        if (*actual == 'm') {
            if (vivas == INT_MAX) {
                return -1;
            }

            vivas++;
        }
        else if (*actual == 'f') {
            if (vivas == 0) {
                return -1;
            }

            vivas--;
        }
        else {
            return -1;
        }

        actual++;
    }

    return vivas;
}


```

---

## 4. Fase 3: El Auditor (Resultados del Test Harness)
*Pruebas ejecutadas:* Compilación de programas largos

### Salida del harness
```text
=== AUDITORIA SESION 39 - Inspeccion de tiempos y fugas de memoria ===
Caso                               esperado:              obtenido:              resultado
[ 1] bloques_arena(1000, 32, 4096)      esperado: 8            obtenido: 8            OK
[ 2] bloques_arena(10, 32, 1024)        esperado: 1            obtenido: 1            OK
[ 3] bloques_arena(0, 32, 4096)         esperado: 0            obtenido: 0            OK
[ 4] fugas_en_log("m f")                esperado: 0            obtenido: 0            OK
[ 5] fugas_en_log("m m f")              esperado: 1            obtenido: 1            OK
[ 6] fugas_en_log("f")                  esperado: -1           obtenido: -1           OK

RESULTADO: 6/6 pruebas superadas
TODO EN VERDE. Documenta tu auditoria en auditorias/auditoria_sesion39.md
```

* [✓] Caso base y límites superados sin *Crash*.
* [✓] No existen accesos fuera de límites ni *Memory Leaks*.
* [✓] La complejidad teórica coincide con la implementada.

### Reporte Crítico
*¿Qué caso borde o problema omitió la IA y cómo lo solucionaste?*
> Durante la auditoría identifiqué que el harness proporcionado por el docente contiene solamente seis pruebas. Aunque comprueba los casos principales, no incluye algunas entradas especiales que pueden provocar errores si no se validan correctamente.

Entre los casos adicionales que consideré están las cadenas vacías, las entradas NULL, los tokens desconocidos como x o mm, las liberaciones consecutivas sin reservas suficientes y los separadores mediante tabulaciones.

La solución mejorada contempla estos escenarios mediante validaciones. Por ejemplo, fugas_en_log() devuelve -1 cuando recibe NULL, encuentra un token inválido o intenta liberar una reserva que no existe. También utiliza isspace() para reconocer diferentes separadores.

Otra observación es que el harness comprueba el conteo de reservas y liberaciones, pero no realiza una medición directa de fugas reales en el Heap. Las funciones desarrolladas no realizan llamadas a malloc() ni a free(), sino que analizan una bitácora de eventos. Por eso, para demostrar que un compilador completo no tiene fugas reales, sería necesario complementar estas pruebas con herramientas de análisis de memoria.

---
**Firma digital:** [BlancaHoma14]
