# Bitácora de Requerimientos y Auditoría IA — Sesión 35
**Materia:** Lenguajes y Autómatas II (SCD-1016)  
**Tema:** Paso de Argumentos por Registro  
**Docente Titular:** MCC. Iván Márquez Larios (`ijmarquezl`)  
**Estudiante:** [Blanca Janet Homa May]  
**Matrícula:** [24531351]  
**Track:** C (el harness evalúa C; la versión en Rust es opcional y no se califica con este harness)  

---

## 1. Fase 1: El Artesano (Dificultad Manual)
*Reto:* Mapeo a registros RDI, RSI, RDX, RCX, R8, R9  
*Describe qué problema o restricción de memoria/sintaxis identificaste al codificar a mano:*
> Al realizar manualmente este ejercicio, identifiqué que la principal dificultad era comprender cómo se asignan los argumentos de una función a los registros del procesador siguiendo la convención ABI System V AMD64.

Tuve que distinguir entre los argumentos enteros y los flotantes, porque utilizan grupos de registros diferentes. Los enteros y punteros utilizan seis registros: %rdi, %rsi, %rdx, %rcx, %r8 y %r9; mientras que los flotantes utilizan ocho registros: %xmm0 hasta %xmm7.

También identifiqué que ambos grupos tienen contadores independientes. Esto significa que utilizar todos los registros enteros no impide utilizar los registros flotantes.

Otra dificultad fue calcular correctamente cuántos argumentos deben enviarse a la pila cuando se supera la cantidad de registros disponibles. Para solucionarlo, separé los argumentos enteros de los flotantes y calculé sus excedentes por separado.

Finalmente, agregué validaciones para evitar índices negativos, tipos desconocidos y cantidades de argumentos inválidas.

---

## 2. Fase 2: El Científico (Ingeniería de Requerimientos C-R-E-O)

### 2.1 Matriz de Especificación Formal
| Elemento C-R-E-O | Definición Técnica |
| :--- | :--- |
| **Contexto (C)** | C99 / GCC o Rust 2021 sin bibliotecas no estándar |
| **Rol (R)** | Ingeniero de software de sistemas y compiladores |
| **Especificación (E)** | Alineación de pila a 16 bytes |
| **Output (O)** | Solo código modular y análisis de complejidad |

### 2.2 Prompt Estructurado
```text
CONTRATO C-R-E-O

Contexto (C): Estoy desarrollando la Sesión 35 de Lenguajes y Autómatas II (SCD-1016). Necesito implementar el paso de parámetros por registros siguiendo la convención System V AMD64. El código debe ser compatible con C11 y GCC, utilizando -Wall -Wextra -Werror.

Rol (R): Actúa como un ingeniero experto en programación de sistemas, compiladores y convenciones de llamada.

Especificación (E): Implementa exactamente estas funciones:

const char *registro_argumento(int indice, char tipo); int en_pila(int total, int flotantes);

Requisitos:

1. Los argumentos enteros y punteros utilizan, en orden, los registros %rdi, %rsi, %rdx, %rcx, %r8 y %r9.

2. Los argumentos flotantes utilizan, en orden, %xmm0 hasta %xmm7.

3. Los dos grupos de registros tienen contadores independientes.

4. Si un argumento excede los registros disponibles, devolver la cadena "pila".

5. Si el índice es negativo o el tipo no es reconocido, devolver "pila".

6. en_pila() debe calcular los argumentos enteros como total - flotantes.

7. Debe contar los enteros que exceden los seis registros y los flotantes que exceden los ocho registros.

8. Si los parámetros de en_pila() son negativos o flotantes es mayor que total, devolver -1.

9. Respetar exactamente las firmas originales.

10. No incluir main(), porque el harness proporciona su propia función principal.

Output (O): Entrega el código completo en C, con comentarios, validaciones, explicación de cada función y análisis de complejidad temporal y espacial.

No modifiques api_sesion35.h ni utilices bibliotecas externas.
```

---

## 3. Código Devuelto por el Modelo
```c
/* ia_sesion35_c.c
 * Fase 2: El Cientifico
 * Sesion 35 - Paso de parametros por registro
 */

#include "api_sesion35.h"

/* Asigna el registro correspondiente a cada argumento */
const char *registro_argumento(int indice, char tipo) {

    static const char *const registros_enteros[] = {
        "%rdi", "%rsi", "%rdx",
        "%rcx", "%r8", "%r9"
    };

    static const char *const registros_float[] = {
        "%xmm0", "%xmm1", "%xmm2", "%xmm3",
        "%xmm4", "%xmm5", "%xmm6", "%xmm7"
    };

    /* Validar el indice */
    if (indice < 0) {
        return "pila";
    }

    /* Asignacion de argumentos enteros */
    if (tipo == 'e') {
        if (indice < 6) {
            return registros_enteros[indice];
        }
        return "pila";
    }

    /* Asignacion de argumentos flotantes */
    if (tipo == 'f') {
        if (indice < 8) {
            return registros_float[indice];
        }
        return "pila";
    }

    /* Tipo desconocido */
    return "pila";
}

/* Calcula cuantos argumentos deben enviarse a la pila */
int en_pila(int total, int flotantes) {

    int enteros;
    int enteros_en_pila;
    int flotantes_en_pila;

    /* Validar los parametros */
    if (total < 0 || flotantes < 0 || flotantes > total) {
        return -1;
    }

    /* Separar los argumentos por tipo */
    enteros = total - flotantes;

    /* Contar los enteros que exceden seis registros */
    enteros_en_pila = (enteros > 6) ? enteros - 6 : 0;

    /* Contar los flotantes que exceden ocho registros */
    flotantes_en_pila = (flotantes > 8) ? flotantes - 8 : 0;

    return enteros_en_pila + flotantes_en_pila;
}

```

---

## 4. Fase 3: El Auditor (Resultados del Test Harness)
*Pruebas ejecutadas:* Funciones con múltiples parámetros

### Salida del harness
```text
=== AUDITORIA SESION 35 - Mapeo a registros RDI, RSI, RDX, RCX, R8, R9 ===
Caso                               esperado:              obtenido:              resultado
[ 1] registro_argumento(0, 'e')         esperado: %rdi         obtenido: %rdi         OK
[ 2] registro_argumento(5, 'e')         esperado: %r9          obtenido: %r9          OK
[ 3] registro_argumento(3, 'f')         esperado: %xmm3        obtenido: %xmm3        OK
[ 4] registro_argumento(6, 'e')         esperado: pila         obtenido: pila         OK
[ 5] en_pila(8, 0)                      esperado: 2            obtenido: 2            OK
[ 6] en_pila(7, 3)                      esperado: 0            obtenido: 0            OK

RESULTADO: 6/6 pruebas superadas
TODO EN VERDE. Documenta tu auditoria en auditorias/auditoria_sesion35.md
```

* [✓] Caso base y límites superados sin *Crash*.
* [✓] No existen accesos fuera de límites ni *Memory Leaks*.
* [✓] La complejidad teórica coincide con la implementada.

### Reporte Crítico
*¿Qué caso borde o problema omitió la IA y cómo lo solucionaste?*
> Al revisar el código generado por la IA, identifiqué que era importante comprobar los casos en los que los argumentos superan la cantidad de registros disponibles y también cuando se reciben parámetros inválidos.

Una situación importante es cuando existen más de seis argumentos enteros o más de ocho flotantes. Para resolverla, utilicé contadores independientes, ya que ambos tipos utilizan bancos de registros diferentes.

También comprobé que la función no intentara acceder a posiciones fuera de los arreglos cuando el índice fuera negativo o superara el límite permitido. Agregué validaciones para devolver "pila" en esos casos.

En la función en_pila() revisé que la cantidad de flotantes no fuera mayor que el total de argumentos, porque esa situación produciría una cantidad negativa de enteros. Para solucionarlo, agregué una validación que devuelve -1 cuando los parámetros no son válidos.

Finalmente, comprobé que los cálculos de argumentos enteros y flotantes se realizaran por separado antes de sumarlos.

---
**Firma digital:** [BlancaHoma14]
