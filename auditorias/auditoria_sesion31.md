# Bitácora de Requerimientos y Auditoría IA — Sesión 31
**Materia:** Lenguajes y Autómatas II (SCD-1016)  
**Tema:** Introducción a Ensamblador x86-64  
**Docente Titular:** MCC. Iván Márquez Larios (`ijmarquezl`)  
**Estudiante:** [Blanca Janet Homa May]  
**Matrícula:** [24531351]  
**Track:** C (el harness evalúa C; la versión en Rust es opcional y no se califica con este harness)  

---

## 1. Fase 1: El Artesano (Dificultad Manual)
*Reto:* Mapeo de TAC a instrucciones mov/add/sub  
*Describe qué problema o restricción de memoria/sintaxis identificaste al codificar a mano:*
> Al realizar manualmente el código identifiqué que la principal dificultad era interpretar correctamente las instrucciones TAC, debido a que los operandos y operadores se encuentran dentro de una cadena de caracteres.

También tuve que considerar que los números podían ser negativos y que era necesario identificar correctamente cada operador para devolver su mnemónico correspondiente.

Para resolverlo utilicé switch() para identificar los operadores y sscanf() para extraer los operandos de la instrucción.

---

## 2. Fase 2: El Científico (Ingeniería de Requerimientos C-R-E-O)

### 2.1 Matriz de Especificación Formal
| Elemento C-R-E-O | Definición Técnica |
| :--- | :--- |
| **Contexto (C)** | C99 / GCC o Rust 2021 sin bibliotecas no estándar |
| **Rol (R)** | Ingeniero de software de sistemas y compiladores |
| **Especificación (E)** | Sintaxis estándar de ensamblador GNU |
| **Output (O)** | Solo código modular y análisis de complejidad |

### 2.2 Prompt Estructurado
```text
CONTRATO C-R-E-O

Contexto (C): Estoy trabajando en Lenguajes y Autómatas II (SCD-1016). Necesito implementar dos funciones en lenguaje C99 utilizando GCC, sin bibliotecas externas ni funciones main(). La interfaz está definida en api_sesion31.h.

Rol (R): Actúa como un ingeniero de software especializado en compiladores, arquitectura x86-64 y traducción de código intermedio TAC a instrucciones ensamblador.

Especificación (E): Implementa las siguientes funciones respetando exactamente sus firmas:

const char *mnemonico(char op); long ejecutar_tac(const char *tac);

Requisitos:

mnemonico() debe convertir + en addq, - en subq y * en imulq. Para cualquier otro operador debe devolver nop.

ejecutar_tac() debe interpretar instrucciones con el formato tN = A op B.

Los operandos deben ser números enteros decimales con signo.

Debe ejecutar suma, resta y multiplicación.

Una cadena NULL o una instrucción mal formada debe devolver cero.

Debe rechazar caracteres sobrantes y entradas incompletas.

Debe controlar posibles desbordamientos aritméticos.

Debe conservar el orden y las firmas de la API.

El código debe compilar con -std=c11 -Wall -Wextra -Werror.

Output (O): Entrega el código completo de ia_sesion31_c.c, sin main(), con comentarios explicativos y un análisis de complejidad temporal y espacial. No modifiques api_sesion31.h ni el harness.
```

---

## 3. Código Devuelto por el Modelo
```c
%%writefile artesano_sesion31_c.c

/*
 * artesano_sesion31_c.c
 * Fase 1: El Artesano (sin IA)
 */

#include "api_sesion31.h"
#include <stdio.h>

const char *mnemonico(char op) {

    if (op == '+') {
        return "addq";
    }

    if (op == '-') {
        return "subq";
    }

    if (op == '*') {
        return "imulq";
    }

    return "nop";
}

long ejecutar_tac(const char *tac) {

    long a, b, resultado;
    char operador;
    char extra;

    if (tac == NULL) {
        return 0;
    }

    /*
     * Extraemos los operandos y el operador.
     * El cuarto campo detecta texto sobrante.
     */
    int campos = sscanf(
        tac,
        " t%*d = %ld %c %ld %c",
        &a,
        &operador,
        &b,
        &extra
    );

    if (campos != 3) {
        return 0;
    }

    switch (operador) {

        case '+':
            resultado = a + b;
            break;

        case '-':
            resultado = a - b;
            break;

        case '*':
            resultado = a * b;
            break;

        default:
            return 0;
    }

    return resultado;
}


```

---

## 4. Fase 3: El Auditor (Resultados del Test Harness)
*Pruebas ejecutadas:* Ejecución de operaciones aritméticas en CPU

### Salida del harness
```text
=== AUDITORIA SESION 31 - Mapeo de TAC a instrucciones mov/add/sub ===
Caso                               esperado:              obtenido:              resultado
[ 1] mnemonico('+')                     esperado: addq         obtenido: addq         OK
[ 2] mnemonico('*')                     esperado: imulq        obtenido: imulq        OK
[ 3] mnemonico('?')                     esperado: nop          obtenido: nop          OK
[ 4] ejecutar_tac("t0 = 4 + 5")         esperado: 9            obtenido: 9            OK
[ 5] ejecutar_tac("t1 = 10 - 25")       esperado: -15          obtenido: -15          OK
[ 6] ejecutar_tac("t2 = 7 * 6")         esperado: 42           obtenido: 42           OK

RESULTADO: 6/6 pruebas superadas
TODO EN VERDE. Documenta tu auditoria en auditorias/auditoria_sesion31.md
```

* [✓] Caso base y límites superados sin *Crash*.
* [✓] No existen accesos fuera de límites ni *Memory Leaks*.
* [✓] La complejidad teórica coincide con la implementada.

### Reporte Crítico
*¿Qué caso borde o problema omitió la IA y cómo lo solucionaste?*
> Un problema que podía omitirse era la presencia de caracteres adicionales en una instrucción aparentemente válida, por ejemplo, t0 = 4 + 5abc.

Para solucionarlo agregué una validación que comprueba que después del segundo operando solamente existan espacios o el final de la cadena.

También incorporé controles para evitar desbordamientos aritméticos y validaciones para números fuera del rango de tipo long.

Mejoras realizadas

Se mejoró la lectura de los operandos mediante strtol().

Se agregó validación de la estructura TAC.

Se contemplaron números positivos y negativos.

Se controlaron los desbordamientos.

Se organizó el código mediante funciones auxiliares.

Complejidad: O(1) para mnemonico() y O(n) para ejecutar_tac().

---
**Firma digital:** [BlancaHoma14]
