# Bitácora de Requerimientos y Auditoría IA — Sesión 38
**Materia:** Lenguajes y Autómatas II (SCD-1016)  
**Tema:** Enlace y Creación de Binarios ELF  
**Docente Titular:** MCC. Iván Márquez Larios (`ijmarquezl`)  
**Estudiante:** [Blnaca Janet Homa May]  
**Matrícula:** [24531351]  
**Track:** C (el harness evalúa C; la versión en Rust es opcional y no se califica con este harness)  

---

## 1. Fase 1: El Artesano (Dificultad Manual)
*Reto:* Llamada a ensamblador as y enlazador gcc  
*Describe qué problema o restricción de memoria/sintaxis identificaste al codificar a mano:*
> Al realizar manualmente los ejercicios de esta sesión, identifiqué que debía comprender cómo se manejan los símbolos durante el proceso de enlace y cómo se obtiene el código de salida de un programa. Mi primera dificultad fue recorrer correctamente una cadena de texto para identificar cada símbolo y comprobar si terminaba exactamente con el sufijo :U, sin confundirlo con otros sufijos como :T.

También tuve que cuidar los límites de la cadena para evitar acceder a posiciones inválidas al revisar los últimos caracteres de cada token. Otra dificultad fue aplicar la máscara 0xFF para conservar únicamente los 8 bits inferiores del valor de retorno de main.

Durante la compilación encontré un error porque utilicé NULL sin incluir la biblioteca <stddef.h>. Lo solucioné agregando #include <stddef.h> al inicio del archivo artesano_sesion38_c.c.

Comprendí que el ensamblador as genera archivos objeto y que posteriormente el enlazador, mediante herramientas como gcc o ld, combina los archivos y resuelve las referencias a símbolos para producir un ejecutable ELF.

---

## 2. Fase 2: El Científico (Ingeniería de Requerimientos C-R-E-O)

### 2.1 Matriz de Especificación Formal
| Elemento C-R-E-O | Definición Técnica |
| :--- | :--- |
| **Contexto (C)** | C99 / GCC o Rust 2021 sin bibliotecas no estándar |
| **Rol (R)** | Ingeniero de software de sistemas y compiladores |
| **Especificación (E)** | Generación de binario ejecutable nativo |
| **Output (O)** | Solo código modular y análisis de complejidad |

### 2.2 Prompt Estructurado
```text
**CONTRATO C-R-E-O**

**Contexto (C):** Estoy desarrollando la Sesión 38 de Lenguajes y Autómatas II (SCD-1016). El programa debe implementarse en C11 y compilar con GCC utilizando -Wall -Wextra -Werror.

**Rol (R):** Actúa como un ingeniero experto en C, arquitectura de sistemas operativos Linux y herramientas de enlace.

**Especificación (E):** Implementa exactamente las siguientes funciones:

int codigo_salida(int retorno_main);
int simbolos_sin_resolver(const char *tabla);

Requisitos:

1. codigo_salida() debe devolver los 8 bits inferiores del valor recibido, aplicando la máscara 0xFF.

2. Debe manejar valores positivos, negativos y mayores que 255.

3. simbolos_sin_resolver() debe recorrer una tabla de símbolos formada por tokens separados por espacios.

4. Cada token terminado exactamente en :U debe contarse como indefinido.

5. Los tokens terminados en :T u otros caracteres no deben contarse.

6. Una cadena vacía debe devolver 0.

7. Un puntero NULL debe manejarse de forma segura y devolver 0.

8. No debe incluir main(), porque el harness proporciona esa función.

9. Debe respetar exactamente las firmas declaradas en api_sesion38.h.

10. No debe modificar la cabecera ni utilizar bibliotecas externas.

11. Debe compilar sin advertencias con GCC y las opciones -std=c11 -Wall -Wextra -Werror.

**Output (O):** Entrega el código completo para ia_sesion38_c.c, con comentarios, validaciones, explicación de cada función y análisis de complejidad temporal y espacial. Prioriza la seguridad de memoria y el recorrido correcto de cadenas.
```

---

## 3. Código Devuelto por el Modelo
```c
%%writefile ia_sesion38_c.c
/*
 * ia_sesion38_c.c
 * Fase 2: El Cientifico
 * Sesion 38 - Linking y archivos ELF
 */

#include "api_sesion38.h"
#include <ctype.h>
#include <stddef.h>

/* Calcula el codigo de salida de 8 bits */
int codigo_salida(int retorno_main) {
    return (int)((unsigned int)retorno_main & 0xFFu);
}

/* Cuenta los simbolos que permanecen indefinidos */
int simbolos_sin_resolver(const char *tabla) {
    int contador = 0;
    const char *actual;

    if (tabla == NULL) {
        return 0;
    }

    actual = tabla;

    while (*actual != '\0') {

        /* Ignorar espacios, tabulaciones y otros blancos */
        while (*actual != '\0' &&
               isspace((unsigned char)*actual)) {
            actual++;
        }

        if (*actual == '\0') {
            break;
        }

        /* Identificar el inicio del token */
        {
            const char *inicio = actual;
            size_t longitud;

            /* Avanzar hasta encontrar el separador */
            while (*actual != '\0' &&
                   !isspace((unsigned char)*actual)) {
                actual++;
            }

            longitud = (size_t)(actual - inicio);

            /* Comprobar si termina exactamente en :U */
            if (longitud >= 2 &&
                inicio[longitud - 2] == ':' &&
                inicio[longitud - 1] == 'U') {
                contador++;
            }
        }
    }

    return contador;
}
```

---

## 4. Fase 3: El Auditor (Resultados del Test Harness)
*Pruebas ejecutadas:* Comprobación de código de salida ($?)

### Salida del harness
```text
=== AUDITORIA SESION 38 - Llamada a ensamblador as y enlazador gcc ===
Caso                               esperado:              obtenido:              resultado
[ 1] codigo_salida(42)                  esperado: 42           obtenido: 42           OK
[ 2] codigo_salida(256)                 esperado: 0            obtenido: 0            OK
[ 3] codigo_salida(-1)                  esperado: 255          obtenido: 255          OK
[ 4] simbolos_sin_resolver("printf:U malloc:U main:T") esperado: 2            obtenido: 2            OK
[ 5] simbolos_sin_resolver("")          esperado: 0            obtenido: 0            OK
[ 6] simbolos_sin_resolver("main:T")    esperado: 0            obtenido: 0            OK

RESULTADO: 6/6 pruebas superadas
TODO EN VERDE. Documenta tu auditoria en auditorias/auditoria_sesion38.md
```

* [✓] Caso base y límites superados sin *Crash*.
* [✓] No existen accesos fuera de límites ni *Memory Leaks*.
* [✓] La complejidad teórica coincide con la implementada.

### Reporte Crítico
*¿Qué caso borde o problema omitió la IA y cómo lo solucionaste?*
> Durante la revisión encontré que una versión inicial del código manual no incluía la biblioteca <stddef.h>, por lo que el compilador no reconocía NULL. También se presentaron errores relacionados con el tipo size_t en el código de la versión mejorada cuando faltaba dicha biblioteca. Para solucionarlo, agregué #include <stddef.h> en ambos archivos.

Además, identifiqué que las pruebas originales del harness no contemplaban algunos casos adicionales, como una cadena recibida como NULL, tokens separados por tabulaciones, varios espacios consecutivos y tokens con sufijos parecidos a :U, por ejemplo abc:UX.

Para mejorar la solución, la versión IA utiliza isspace() y convierte el carácter a unsigned char antes de evaluarlo. Esto permite reconocer espacios, tabulaciones y otros separadores de manera segura. También comprueba que cada token tenga al menos dos caracteres antes de revisar el sufijo.

---
**Firma digital:** [BlancaHoma14]
