# Bitácora de Requerimientos y Auditoría IA — Sesión 37
**Materia:** Lenguajes y Autómatas II (SCD-1016)  
**Tema:** Integración de Pipeline del Compilador  
**Docente Titular:** MCC. Iván Márquez Larios (`ijmarquezl`)  
**Estudiante:** [Blanca Janet Homa May]  
**Matrícula:** [24531351]  
**Track:** C (el harness evalúa C; la versión en Rust es opcional y no se califica con este harness)  

---

## 1. Fase 1: El Artesano (Dificultad Manual)
*Reto:* Conexión de Frontend, TAC y Backend  
*Describe qué problema o restricción de memoria/sintaxis identificaste al codificar a mano:*
> Al realizar manualmente este ejercicio, identifiqué que la principal dificultad era generar correctamente el código ensamblador dentro de un buffer de memoria, respetando el orden de las instrucciones y el formato que necesita el ensamblador x86-64.

Tuve que organizar las diferentes partes que conforman una función: la sección .text, la declaración del símbolo global, la etiqueta, el prólogo, el cuerpo y el epílogo.

Otra dificultad fue controlar el tamaño del buffer para evitar escribir más caracteres de los permitidos. Para solucionar este problema utilicé snprintf() para calcular previamente el espacio necesario antes de generar el ensamblador.

También tuve que considerar que las instrucciones contienen el símbolo %, por lo que al utilizar funciones de formato como snprintf() debía escribirlo como %% para que apareciera correctamente en la salida.

Finalmente, agregué validaciones para comprobar que los punteros no fueran NULL y que la capacidad del buffer fuera suficiente. Esto permite evitar errores de memoria y generar una salida completa.

---

## 2. Fase 2: El Científico (Ingeniería de Requerimientos C-R-E-O)

### 2.1 Matriz de Especificación Formal
| Elemento C-R-E-O | Definición Técnica |
| :--- | :--- |
| **Contexto (C)** | C99 / GCC o Rust 2021 sin bibliotecas no estándar |
| **Rol (R)** | Ingeniero de software de sistemas y compiladores |
| **Especificación (E)** | Flujo modular completo sin fisuras |
| **Output (O)** | Solo código modular y análisis de complejidad |

### 2.2 Prompt Estructurado
```text
**CONTRATO C-R-E-O**

**Contexto (C):** Estoy desarrollando la Sesión 37 de Lenguajes y Autómatas II (SCD-1016). Necesito generar código ensamblador AT&T a partir del nombre de una función y de un valor entero de retorno. El programa debe ser compatible con C11 y GCC, utilizando las opciones -Wall -Wextra -Werror.

**Rol (R):** Actúa como un ingeniero experto en programación de sistemas, compiladores y generación de código ensamblador.

**Especificación (E):** Implementa exactamente la siguiente función:

int emitir_funcion(const char *nombre, int retorno, char *salida, int cap);

Requisitos:

1. La función debe generar un ensamblador que comience con .text.

2. Debe declarar el símbolo global mediante .globl nombre.

3. Debe escribir la etiqueta nombre:.

4. Debe generar el prólogo:

pushq %rbp

movq %rsp, %rbp

5. Debe cargar el valor de retorno mediante movq $retorno, %rax.

6. Debe generar el epílogo:

leave

ret

7. Cada instrucción debe terminar con un salto de línea.

8. Si nombre o salida son NULL, devolver -1 sin escribir nada.

9. Si la capacidad del buffer es insuficiente o no es positiva, devolver -1 sin escribir nada.

10. Comprobar el tamaño necesario antes de escribir en el buffer, incluyendo el carácter nulo final.

11. Devolver 0 cuando la generación sea correcta.

12. Respetar exactamente la firma original.

13. No incluir main(), porque el harness proporciona su propia función principal.

14. No modificar api_sesion37.h ni utilizar bibliotecas externas.

**Output (O):** Entrega el código completo para ia_sesion37_c.c, con comentarios, validaciones y explicación de cada parte. Incluye el análisis de complejidad temporal y espacial. Asegúrate de que compile con GCC y las opciones -std=c11 -Wall -Wextra -Werror.

```

---

## 3. Código Devuelto por el Modelo
```c
/* ia_sesion37_c.c
 * Fase 2: El Cientifico
 * Sesion 37 - Integracion del pipeline del compilador
 */

#include "api_sesion37.h"
#include <stdio.h>

int emitir_funcion(const char *nombre, int retorno, char *salida, int cap) {

    int necesario;
    int escrito;

    /* Validar los parametros de entrada */
    if (nombre == NULL || salida == NULL || cap <= 0) {
        return -1;
    }

    /*
     * Calcular el espacio necesario sin modificar
     * el contenido del buffer de salida.
     */
    necesario = snprintf(
        NULL,
        0,
        ".text\n"
        ".globl %s\n"
        "%s:\n"
        "pushq %%rbp\n"
        "movq %%rsp, %%rbp\n"
        "movq $%d, %%rax\n"
        "leave\n"
        "ret\n",
        nombre,
        nombre,
        retorno
    );

    /* Verificar errores y capacidad disponible */
    if (necesario < 0 || necesario >= cap) {
        return -1;
    }

    /*
     * Generar todo el ensamblador en una sola operacion.
     * snprintf garantiza la terminacion nula.
     */
    escrito = snprintf(
        salida,
        (size_t)cap,
        ".text\n"
        ".globl %s\n"
        "%s:\n"
        "pushq %%rbp\n"
        "movq %%rsp, %%rbp\n"
        "movq $%d, %%rax\n"
        "leave\n"
        "ret\n",
        nombre,
        nombre,
        retorno
    );

    /* Confirmar que se escribio la cantidad esperada */
    if (escrito < 0 || escrito != necesario) {
        return -1;
    }

    return 0;
}


```

---

## 4. Fase 3: El Auditor (Resultados del Test Harness)
*Pruebas ejecutadas:* Compilación de código fuente a ASM

### Salida del harness
```text
=== AUDITORIA SESION 37 - Conexion de Frontend, TAC y Backend ===
Caso                               esperado:              obtenido:              resultado
[ 1] emitir_funcion("main", 7)          esperado: 0            obtenido: 0            OK
[ 2] salida .globl main                 esperado: 1            obtenido: 1            OK
[ 3] salida pushq %rbp                  esperado: 1            obtenido: 1            OK
[ 4] salida movq $7, %rax               esperado: 1            obtenido: 1            OK
[ 5] emitir_funcion(NULL)               esperado: -1           obtenido: -1           OK
[ 6] buffer de 16 bytes                 esperado: -1           obtenido: -1           OK

RESULTADO: 6/6 pruebas superadas
TODO EN VERDE. Documenta tu auditoria en auditorias/auditoria_sesion37.md
```

* [✓] Caso base y límites superados sin *Crash*.
* [✓] No existen accesos fuera de límites ni *Memory Leaks*.
* [✓] La complejidad teórica coincide con la implementada.

### Reporte Crítico
*¿Qué caso borde o problema omitió la IA y cómo lo solucionaste?*
> Al revisar el código generado por la IA, identifiqué que el harness oficial comprueba solamente un nombre de función (main), un valor de retorno (7) y un buffer pequeño de 16 bytes.

Sin embargo, no comprueba todos los casos límite, como cuando el buffer tiene exactamente la capacidad necesaria, cuando la capacidad es cero o negativa, o cuando el puntero de salida es NULL.

Para solucionar esta limitación, reforcé las validaciones de los parámetros y utilicé snprintf(NULL, 0, ...) para calcular previamente el tamaño requerido antes de escribir en el buffer.

También identifiqué que era importante comprobar que la cantidad de caracteres escritos coincidiera con la cantidad calculada. De esta manera, puedo detectar errores durante la generación del ensamblador.

Finalmente, comprendí que el nombre de la función debe ser un símbolo válido para el ensamblador, ya que la implementación no valida ni transforma nombres que contengan caracteres no permitidos.

---
**Firma digital:** [BlancaHoma14]
