# Bitácora de Requerimientos y Auditoría IA — Sesión 40
**Materia:** Lenguajes y Autómatas II (SCD-1016)  
**Tema:** Hito 4: Demostración Final del Compilador  
**Docente Titular:** MCC. Iván Márquez Larios (`ijmarquezl`)  
**Estudiante:** [Blanca Janet Homa May]  
**Matrícula:** [24531351]  
**Track:** C (el harness evalúa C; la versión en Rust es opcional y no se califica con este harness)  

---

## 1. Fase 1: El Artesano (Dificultad Manual)
*Reto:* Compilador Modular Funcional Completo  
*Describe qué problema o restricción de memoria/sintaxis identificaste al codificar a mano:*
> Durante el desarrollo manual de la función ejecutar_programa() identifiqué algunas restricciones relacionadas con el almacenamiento de variables y la interpretación de las instrucciones del lenguaje.

> La primera restricción fue la capacidad de memoria destinada a guardar los nombres de las variables. La estructura Variable contiene un arreglo de 16 caracteres, por lo que permite almacenar nombres de hasta 15 caracteres, reservando una posición para el carácter terminador \0.

> Otra restricción fue la cantidad de variables disponibles, ya que el programa utiliza una tabla de máximo 16 elementos.

> También identifiqué restricciones de sintaxis, porque el lenguaje solamente permite asignaciones, instrucciones return y operaciones matemáticas básicas como suma, resta y multiplicación. Cada expresión admite como máximo un operador entre dos átomos.

> Para resolver estas restricciones utilicé una tabla de variables, funciones auxiliares para recorrer el texto fuente y validaciones para controlar el almacenamiento y la interpretación de las instrucciones.

---

## 2. Fase 2: El Científico (Ingeniería de Requerimientos C-R-E-O)

### 2.1 Matriz de Especificación Formal
| Elemento C-R-E-O | Definición Técnica |
| :--- | :--- |
| **Contexto (C)** | C99 / GCC o Rust 2021 sin bibliotecas no estándar |
| **Rol (R)** | Ingeniero de software de sistemas y compiladores |
| **Especificación (E)** | Reporte Final de Arquitectura y Pruebas |
| **Output (O)** | Solo código modular y análisis de complejidad |

### 2.2 Prompt Estructurado
```text
CONTRATO C-R-E-O**

C – Contexto:** Estoy desarrollando un compilador en lenguaje C para la materia Lenguajes y Autómatas II. Necesito completar la función ejecutar_programa() del archivo artesano_sesion40_c.c. El programa interpreta un pequeño lenguaje que permite realizar asignaciones de variables y operaciones matemáticas.

R – Rol:** Actúa como un desarrollador experto en lenguaje C, compiladores e intérpretes. Analiza el código existente y propón una implementación clara, organizada y eficiente.

E – Especificación:** Implementa la función long ejecutar_programa(const char *fuente) respetando las siguientes condiciones:

    1. No modificar la firma de la función.

    2. No incluir una función main().

    3. Utilizar la estructura Variable definida en api_sesion40.h.

    4. Recorrer las instrucciones separadas por punto y coma.

    5. Reconocer asignaciones de variables.

    6. Permitir las operaciones +, - y *.

    7. Actualizar las variables cuando se les asigne un nuevo valor.

    8. Permitir un máximo de 16 variables.

    9. Reconocer la instrucción return y finalizar la ejecución al encontrarla.

    10. Las variables no declaradas deben devolver cero.

    11. Si no existe return, el programa está vacío o la fuente es NULL, devolver cero.

    12. Utilizar los ayudantes proporcionados: saltar, es_letra, leer_nombre, buscar y evaluar.

    13. Mejorar la validación de las instrucciones y evitar accesos fuera de los límites de la tabla.

    14. El código debe compilar con gcc -std=c11 -Wall -Wextra -Werror.

O – Output:** Entrega el código completo de la función ejecutar_programa(), explica su funcionamiento, identifica las mejoras respecto a una solución manual y verifica que supere los seis casos del harness proporcionado.
```

---

## 3. Código Devuelto por el Modelo
```c
%%writefile ia_sesion40_c.c

/* ia_sesion40_c.c
 * Fase 2: El Cientifico (con IA)
 * Sesion 40 - Compilador Modular Funcional Completo
 */

#include "api_sesion40.h"

#include <stdio.h>
#include <string.h>
#include <ctype.h>
#include <stddef.h>

/* Saltar espacios */
const char *saltar(const char *p) {
    while (*p == ' ' || *p == '\t' ||
           *p == '\n' || *p == '\r') {
        p++;
    }
    return p;
}

/* Comprobar letras */
int es_letra(char c) {
    return isalpha((unsigned char)c) || c == '_';
}

/* Comprobar letras, numeros y guion bajo */
int es_alnum(char c) {
    return isalnum((unsigned char)c) || c == '_';
}

/* Leer nombre de variable */
const char *leer_nombre(const char *p,
                        char *destino, int cap) {
    int len = 0;

    while (es_alnum(*p)) {
        if (len < cap - 1) {
            destino[len++] = *p;
        }
        p++;
    }

    destino[len] = '\0';
    return p;
}

/* Buscar variable */
long buscar(const Variable *vars, int n,
            const char *nombre) {
    for (int i = 0; i < n; i++) {
        if (strcmp(vars[i].nombre, nombre) == 0) {
            return vars[i].valor;
        }
    }

    return 0;
}

/* Leer numero o variable */
const char *leer_atomo(const char *p,
                       const Variable *vars, int n,
                       long *valor) {
    p = saltar(p);

    int signo = 1;

    if (*p == '+' || *p == '-') {
        if (*p == '-') {
            signo = -1;
        }

        p++;
        p = saltar(p);
    }

    if (*p >= '0' && *p <= '9') {
        long v = 0;

        while (*p >= '0' && *p <= '9') {
            v = v * 10 + (*p - '0');
            p++;
        }

        *valor = signo * v;
        return p;
    }

    if (es_letra(*p)) {
        char nombre[16];

        p = leer_nombre(p, nombre, 16);

        *valor = signo * buscar(vars, n, nombre);
        return p;
    }

    *valor = 0;
    return p;
}

/* Evaluar expresiones matematicas */
long evaluar(const char *p, const Variable *vars,
             int n, const char **fin) {
    long a = 0;
    long b = 0;

    p = leer_atomo(p, vars, n, &a);
    p = saltar(p);

    if (*p == '+' || *p == '-' || *p == '*') {
        char op = *p;

        p++;

        p = leer_atomo(p, vars, n, &b);

        if (op == '+') {
            a += b;
        }
        else if (op == '-') {
            a -= b;
        }
        else if (op == '*') {
            a *= b;
        }
    }

    *fin = p;

    return a;
}

/* Funcion mejorada con IA */
long ejecutar_programa(const char *fuente) {

    Variable vars[16];
    int n = 0;

    const char *p;
    const char *fin;
    const char *inicio;

    long valor;

    /* 1. Validar fuente */
    if (fuente == NULL) {
        return 0;
    }

    p = saltar(fuente);

    /* 2. Recorrer instrucciones */
    while (*p != '\0') {

        p = saltar(p);

        if (*p == '\0') {
            break;
        }

        /* 3. Detectar RETURN */
        if (strncmp(p, "return", 6) == 0 &&
            (p[6] == '\0' || p[6] == ' ' ||
             p[6] == '\t' || p[6] == '\n' ||
             p[6] == '\r' || p[6] == ';')) {

            inicio = saltar(p + 6);

            valor = evaluar(inicio, vars, n, &fin);

            /* Validar expresion */
            if (fin == inicio) {
                return 0;
            }

            fin = saltar(fin);

            if (*fin != '\0' && *fin != ';') {
                return 0;
            }

            return valor;
        }

        /* 4. Validar nombre */
        if (!es_letra(*p)) {
            return 0;
        }

        char nombre[16];

        const char *inicio_nombre = p;

        p = leer_nombre(p, nombre, 16);

        /* 5. Validar longitud */
        if (p - inicio_nombre >= 16) {
            return 0;
        }

        p = saltar(p);

        /* 6. Validar asignacion */
        if (*p != '=') {
            return 0;
        }

        p++;
        p = saltar(p);

        inicio = p;

        /* 7. Evaluar expresion */
        valor = evaluar(p, vars, n, &fin);

        if (fin == inicio) {
            return 0;
        }

        p = saltar(fin);

        /* 8. Validar final */
        if (*p != ';' && *p != '\0') {
            return 0;
        }

        /* 9. Buscar variable existente */
        int posicion = -1;

        for (int i = 0; i < n; i++) {

            if (strcmp(vars[i].nombre, nombre) == 0) {
                posicion = i;
                break;
            }
        }

        /* 10. Registrar variable nueva */
        if (posicion == -1) {

            if (n >= 16) {
                return 0;
            }

            posicion = n;

            strcpy(vars[posicion].nombre, nombre);

            n++;
        }

        /* 11. Guardar o actualizar valor */
        vars[posicion].valor = valor;

        /* 12. Continuar */
        if (*p == ';') {
            p++;
        }
    }

    /* No existe RETURN */
    return 0;
}


```

---

## 4. Fase 3: El Auditor (Resultados del Test Harness)
*Pruebas ejecutadas:* Seis programas representativos (la batería de 10 va en el proyecto)

### Salida del harness
```text
=== AUDITORIA SESION 40 - Compilador Modular Funcional Completo ===
Caso                               esperado:              obtenido:              resultado
[ 1] x = 5; return x + 3                esperado: 8            obtenido: 8            OK
[ 2] x = 2; y = x * 3; return y - 1     esperado: 5            obtenido: 5            OK
[ 3] a = 4; b = a * a; return b         esperado: 16           obtenido: 16           OK
[ 4] return 7                           esperado: 7            obtenido: 7            OK
[ 5] x = 0; return x                    esperado: 0            obtenido: 0            OK
[ 6] return z                           esperado: 0            obtenido: 0            OK

RESULTADO: 6/6 pruebas superadas
TODO EN VERDE. Documenta tu auditoria en auditorias/auditoria_sesion40.md
```

* [x] Caso base y límites superados sin *Crash*.
* [x] No existen accesos fuera de límites ni *Memory Leaks*.
* [x] La complejidad teórica coincide con la implementada.

### Reporte Crítico
*¿Qué caso borde o problema omitió la IA y cómo lo solucionaste?*
> Durante la revisión de la implementación generada por inteligencia artificial identifiqué un caso borde relacionado con los nombres de variables demasiado largos.

> La función leer_nombre() utiliza un arreglo de 16 caracteres. Cuando encuentra un identificador más largo de lo permitido, puede guardar únicamente los primeros 15 caracteres y descartar el resto del nombre.

> Esto puede provocar que dos identificadores diferentes sean interpretados como si fueran el mismo.

> Por ejemplo:

> abcdefghijklmno = 9;
return abcdefghijklmnop;

> El primer identificador tiene 15 caracteres y el segundo tiene 16.

> El problema se encuentra en que el ayudante leer_atomo() no valida explícitamente la longitud completa del identificador antes de buscarlo en la tabla de variables.

> Solución propuesta:

> Revisé la función encargada de leer los identificadores y determiné que es necesario incorporar una validación de longitud también dentro de leer_atomo().

> La corrección debe detectar los nombres que superen los 15 caracteres y rechazarlos como identificadores inválidos, evitando que sean interpretados mediante nombres truncados.

> Este análisis me permitió comprender que las pruebas proporcionadas por el harness comprueban los casos principales, pero no garantizan que el programa esté libre de todos los errores posibles.

---
**Firma digital:** [BlancaHoma14]
