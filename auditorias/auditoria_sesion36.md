# Bitácora de Requerimientos y Auditoría IA — Sesión 36
**Materia:** Lenguajes y Autómatas II (SCD-1016)  
**Tema:** Traducción de Comparaciones y Saltos  
**Docente Titular:** MCC. Iván Márquez Larios (`ijmarquezl`)  
**Estudiante:** [Blanca Janet Homa May]  
**Matrícula:** [24531351]  
**Track:** C (el harness evalúa C; la versión en Rust es opcional y no se califica con este harness)  

---

## 1. Fase 1: El Artesano (Dificultad Manual)
*Reto:* Instrucciones cmp, jmp y saltos condicionales  
*Describe qué problema o restricción de memoria/sintaxis identificaste al codificar a mano:*
> Al realizar manualmente este ejercicio, identifiqué que la principal dificultad era comprender cómo se relacionan los operadores de comparación con las instrucciones de salto condicional del procesador.

Tuve que distinguir entre las comparaciones con signo y sin signo, porque utilizan instrucciones diferentes. Por ejemplo, para representar el operador menor que (<), cuando la comparación es con signo se utiliza jl, mientras que cuando es sin signo se utiliza jb.

También tuve que utilizar la función strcmp() de la biblioteca string.h para comparar correctamente los operadores recibidos como cadenas de caracteres.

Otra dificultad fue asegurarme de que la función devolviera el resultado correcto de cada comparación. Para ello, implementé condiciones que devuelven 1 cuando la comparación es verdadera y 0 cuando es falsa.

Finalmente, agregué validaciones para evitar problemas cuando el operador recibido es NULL o no pertenece a los operadores permitidos.

---

## 2. Fase 2: El Científico (Ingeniería de Requerimientos C-R-E-O)

### 2.1 Matriz de Especificación Formal
| Elemento C-R-E-O | Definición Técnica |
| :--- | :--- |
| **Contexto (C)** | C99 / GCC o Rust 2021 sin bibliotecas no estándar |
| **Rol (R)** | Ingeniero de software de sistemas y compiladores |
| **Especificación (E)** | Mapeo de banderas de estado de CPU |
| **Output (O)** | Solo código modular y análisis de complejidad |

### 2.2 Prompt Estructurado
```text
**CONTRATO C-R-E-O**

**Contexto (C):** Estoy desarrollando la Sesión 36 de Lenguajes y Autómatas II (SCD-1016). Necesito implementar la traducción de operadores relacionales a instrucciones de salto condicional y evaluar comparaciones. El código debe ser compatible con C11 y GCC, utilizando las opciones -Wall -Wextra -Werror.

**Rol (R):** Actúa como un ingeniero experto en programación de sistemas, compiladores y arquitectura de procesadores.

**Especificación (E):** Implementa exactamente las siguientes funciones:

const char *salto_para(const char *operador, int con_signo);
int evaluar_salto(const char *operador, long a, long b);

Requisitos:

1. Los operadores válidos son <, <=, >, >=, == y !=.

2. Para comparaciones con signo:

< devuelve jl.

<= devuelve jle.

> devuelve jg.

>= devuelve jge.

3. Para comparaciones sin signo:

< devuelve jb.

<= devuelve jbe.

> devuelve ja.

>= devuelve jae.

4. Los operadores == y != devuelven je y jne, respectivamente, independientemente del signo.

5. Un operador desconocido o un puntero NULL debe devolver nop en salto_para().

6. La función evaluar_salto() debe comparar los valores long utilizando comparaciones con signo, porque su firma no recibe una bandera de signo.

7. evaluar_salto() debe devolver 1 si la comparación es verdadera y 0 si es falsa o el operador es desconocido.

8. Validar punteros NULL para evitar accesos inválidos.

9. No modificar las firmas de las funciones.

10. No incluir main(), porque el harness proporciona su propia función principal.

11. Incluir api_sesion36.h y utilizar únicamente bibliotecas estándar.

**Output (O):** Entrega el código completo para ia_sesion36_c.c, explica cada función, identifica posibles casos límite y presenta el análisis de complejidad temporal y espacial. El código debe compilar sin advertencias con GCC y las opciones -std=c11 -Wall -Wextra -Werror.
```

---

## 3. Código Devuelto por el Modelo
```c
/* ia_sesion36_c.c
 * Fase 2: El Cientifico
 * Sesion 36 - Traduccion de comparaciones y saltos
 */

#include "api_sesion36.h"
#include <string.h>

/*
 * Traduce un operador relacional a su salto condicional.
 * con_signo distinto de cero: comparacion con signo.
 * con_signo igual a cero: comparacion sin signo.
 */
const char *salto_para(const char *operador, int con_signo) {

    if (operador == NULL) {
        return "nop";
    }

    if (strcmp(operador, "==") == 0) {
        return "je";
    }

    if (strcmp(operador, "!=") == 0) {
        return "jne";
    }

    if (con_signo != 0) {

        if (strcmp(operador, "<") == 0) {
            return "jl";
        }

        if (strcmp(operador, "<=") == 0) {
            return "jle";
        }

        if (strcmp(operador, ">") == 0) {
            return "jg";
        }

        if (strcmp(operador, ">=") == 0) {
            return "jge";
        }

    } else {

        if (strcmp(operador, "<") == 0) {
            return "jb";
        }

        if (strcmp(operador, "<=") == 0) {
            return "jbe";
        }

        if (strcmp(operador, ">") == 0) {
            return "ja";
        }

        if (strcmp(operador, ">=") == 0) {
            return "jae";
        }
    }

    return "nop";
}

/*
 * Evalua una comparacion entre dos valores long.
 * La firma no incluye una bandera de signo,
 * por lo que se utilizan comparaciones con signo.
 */
int evaluar_salto(const char *operador, long a, long b) {

    if (operador == NULL) {
        return 0;
    }

    if (strcmp(operador, "<") == 0) {
        return (a < b) ? 1 : 0;
    }

    if (strcmp(operador, "<=") == 0) {
        return (a <= b) ? 1 : 0;
    }

    if (strcmp(operador, ">") == 0) {
        return (a > b) ? 1 : 0;
    }

    if (strcmp(operador, ">=") == 0) {
        return (a >= b) ? 1 : 0;
    }

    if (strcmp(operador, "==") == 0) {
        return (a == b) ? 1 : 0;
    }

    if (strcmp(operador, "!=") == 0) {
        return (a != b) ? 1 : 0;
    }

    return 0;
}

```

---

## 4. Fase 3: El Auditor (Resultados del Test Harness)
*Pruebas ejecutadas:* Estructuras if y ciclos en ensamblador

### Salida del harness
```text
=== AUDITORIA SESION 36 - Instrucciones cmp, jmp y saltos condicionales ===
Caso                               esperado:              obtenido:              resultado
[ 1] salto_para("<", 1)                 esperado: jl           obtenido: jl           OK
[ 2] salto_para("<", 0)                 esperado: jb           obtenido: jb           OK
[ 3] salto_para("==", 0)                esperado: je           obtenido: je           OK
[ 4] evaluar_salto("<", 3, 5)           esperado: 1            obtenido: 1            OK
[ 5] evaluar_salto(">=", 5, 5)          esperado: 1            obtenido: 1            OK
[ 6] evaluar_salto("!=", 7, 7)          esperado: 0            obtenido: 0            OK

RESULTADO: 6/6 pruebas superadas
TODO EN VERDE. Documenta tu auditoria en auditorias/auditoria_sesion36.md
```

* [✓] Caso base y límites superados sin *Crash*.
* [✓] No existen accesos fuera de límites ni *Memory Leaks*.
* [✓] La complejidad teórica coincide con la implementada.

### Reporte Crítico
*¿Qué caso borde o problema omitió la IA y cómo lo solucionaste?*
> Al revisar la implementación generada por la IA, identifiqué que el harness oficial solamente comprueba seis casos y no verifica todos los operadores relacionales ni todas las combinaciones de comparación con signo y sin signo.

Por ejemplo, no comprueba directamente los operadores <=, >, >= ni != dentro de la función salto_para() para ambas modalidades de signo.

Para solucionar esta limitación, propuse pruebas adicionales para comprobar que cada operador devuelva la instrucción de salto correspondiente.

También identifiqué que la función evaluar_salto() no recibe un parámetro para indicar si la comparación debe ser con signo o sin signo. Por eso, mantuve las comparaciones con signo utilizando los valores long, respetando el contrato original.

Además, comprobé que los punteros nulos y los operadores desconocidos se manejaran de manera segura: salto_para() devuelve "nop" y evaluar_salto() devuelve 0.

---
**Firma digital:** [BlancaHoma14]
