# Bitácora de Requerimientos y Auditoría IA — Sesión 30
**Materia:** Lenguajes y Autómatas II (SCD-1016)  
**Tema:** Hito 3: Generador de TAC End-to-End  
**Docente Titular:** MCC. Iván Márquez Larios (`ijmarquezl`)  
**Estudiante:** [Blanca Janet Homa May]  
**Matrícula:** [24531351]  
**Track:** C (el harness evalúa C; la versión en Rust es opcional y no se califica con este harness)  

---

## 1. Fase 1: El Artesano (Dificultad Manual)
*Reto:* Traductor completo de AST a TAC  
*Describe qué problema o restricción de memoria/sintaxis identificaste al codificar a mano:*
> Las principales dificultades que encontré fueron:
- Recorrido recursivo: tuve que procesar primero el hijo izquierdo y después el derecho para respetar el orden de las operaciones.
- Identificación de nodos: fue necesario distinguir entre nodos numéricos (N), variables (V) y operaciones binarias (B).
- Plegado de constantes: cuando ambos operandos eran números, debía calcular el resultado sin generar una instrucción TAC.
- Identidades algebraicas: tuve que reconocer expresiones como x + 0, x * 1 y x * 0 para evitar operaciones innecesarias.
- Control de temporales: necesitaba generar nombres consecutivos como _t0, _t1 y _t2, sin alterar el orden de las instrucciones.
- Restricciones de memoria: cada instrucción debía caber en un arreglo de 64 caracteres y el resultado final debía respetar la capacidad de resultado.
- División entre cero: no debía calcular una división cuyo divisor fuera cero; debía conservar la operación para que llegara al backend.
Para resolverlo utilicé una estructura auxiliar que guarda el lugar del resultado, indica si es una constante y almacena su valor numérico cuando corresponde.

---

## 2. Fase 2: El Científico (Ingeniería de Requerimientos C-R-E-O)

### 2.1 Matriz de Especificación Formal
| Elemento C-R-E-O | Definición Técnica |
| :--- | :--- |
| **Contexto (C)** | C99 / GCC o Rust 2021 sin bibliotecas no estándar |
| **Rol (R)** | Ingeniero de software de sistemas y compiladores |
| **Especificación (E)** | Contrato de Emisión Lineal Optimizada |
| **Output (O)** | Solo código modular y análisis de complejidad |

### 2.2 Prompt Estructurado
```text
CONTRATO C-R-E-O

CONTEXTO (C): Estoy desarrollando la Sesión 30 de la materia Lenguajes y Autómatas II (SCD-1016). Necesito implementar un generador de código intermedio TAC que reciba un árbol AST y aplique optimizaciones durante la traducción. Trabajo con C11 y GCC.

ROL (R): Actúa como ingeniero de software especializado en compiladores, árboles sintácticos abstractos, generación de código de tres direcciones y optimización de código intermedio.

ESPECIFICACIÓN (E): Implementa exactamente la siguiente función:

                int generar_tac_opt(const Nodo *raiz, char lineas[][64],

                             int max, char *resultado, int cap);
La estructura Nodo está definida en api_sesion30.h:

typedef struct Nodo {

char tipo;

char op;

char valor[16];

struct Nodo *izq;

struct Nodo *der;
} Nodo; Los tipos de nodo son:

N: número constante.
V: variable.
B: operación binaria. Requisitos:
Recorrer el AST de manera recursiva, primero el hijo izquierdo y después el derecho.
Plegar subárboles que contengan únicamente constantes.
Aplicar las identidades x + 0 = x, 0 + x = x, x * 1 = x, 1 * x = x, x * 0 = 0 y 0 * x = 0.
No plegar una división entre cero; generar la instrucción TAC correspondiente.
Emitir temporales consecutivos: _t0, _t1, _t2, etc.
No emitir instrucciones para subárboles constantes ni para identidades resueltas.
Guardar en resultado el literal final o el último temporal generado.
Mantener la firma exacta de la función y no incluir main().
Validar los apuntadores, la capacidad de las líneas y el tamaño de resultado.
Validar que las cadenas numéricas sean enteros completos.
Evitar desbordamientos en las operaciones aritméticas antes de plegar constantes.
Si no se puede plegar una operación de forma segura, conservarla como instrucción TAC.
Respetar la compilación con -std=c11 -Wall -Wextra -Werror.
OUTPUT (O):

Entrega: Código completo y modular para ia_sesion30_c.c.
Funciones auxiliares con responsabilidades claras.
Sin función main().
Explicación de las mejoras respecto a una solución manual.
Análisis de complejidad temporal y espacial.
Código que pueda compilar junto al harness proporcionado.

```

---

## 3. Código Devuelto por el Modelo
```c
%%writefile ia_sesion30_c.c
/* ia_sesion30_c.c - Fase 2: El Cientifico */
#include "api_sesion30.h"
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <errno.h>
#include <limits.h>

typedef struct {
    char lugar[64];
    int constante;
    long long valor;
} ValorIA;

typedef struct {
    char (*lineas)[64];
    int max;
    int usados;
} EstadoIA;

/* Convierte una cadena en entero solo si es completamente válida. */
static int leer_entero(const char *texto, long long *valor) {
    char *fin;
    long long numero;

    if (texto == NULL || texto[0] == '\0' || valor == NULL) {
        return 0;
    }

    errno = 0;
    numero = strtoll(texto, &fin, 10);

    if (errno == ERANGE || fin == texto || *fin != '\0') {
        return 0;
    }

    *valor = numero;
    return 1;
}

/* Suma con comprobación de desbordamiento. */
static int sumar_seguro(long long a, long long b, long long *r) {
    if ((b > 0 && a > LLONG_MAX - b) ||
        (b < 0 && a < LLONG_MIN - b)) {
        return 0;
    }

    *r = a + b;
    return 1;
}

/* Resta con comprobación de desbordamiento. */
static int restar_seguro(long long a, long long b, long long *r) {
    if ((b < 0 && a > LLONG_MAX + b) ||
        (b > 0 && a < LLONG_MIN + b)) {
        return 0;
    }

    *r = a - b;
    return 1;
}

/* Multiplicación con comprobación de desbordamiento. */
static int multiplicar_seguro(long long a, long long b,
                              long long *r) {
    if (a == 0 || b == 0) {
        *r = 0;
        return 1;
    }

    if ((a == -1 && b == LLONG_MIN) ||
        (b == -1 && a == LLONG_MIN)) {
        return 0;
    }

    if (a > 0) {
        if ((b > 0 && a > LLONG_MAX / b) ||
            (b < 0 && b < LLONG_MIN / a)) {
            return 0;
        }
    } else {
        if ((b > 0 && a < LLONG_MIN / b) ||
            (b < 0 && a < LLONG_MAX / b)) {
            return 0;
        }
    }

    *r = a * b;
    return 1;
}

/* Intenta calcular una operación constante de forma segura. */
static int calcular(char op, long long a, long long b,
                    long long *r) {
    switch (op) {
        case '+':
            return sumar_seguro(a, b, r);

        case '-':
            return restar_seguro(a, b, r);

        case '*':
            return multiplicar_seguro(a, b, r);

        case '/':
            if (b == 0 || (a == LLONG_MIN && b == -1)) {
                return 0;
            }
            *r = a / b;
            return 1;

        default:
            return 0;
    }
}

/* Traduce recursivamente un nodo del AST. */
static int traducir_ia(const Nodo *n, EstadoIA *estado,
                       ValorIA *salida) {
    ValorIA izq, der;
    long long calculado;
    int escritos;

    if (n == NULL || estado == NULL || salida == NULL) {
        return 0;
    }

    /* Nodo numérico */
    if (n->tipo == 'N') {
        if (!leer_entero(n->valor, &salida->valor)) {
            return 0;
        }

        salida->constante = 1;
        escritos = snprintf(salida->lugar, sizeof(salida->lugar),
                            "%lld", salida->valor);

        return escritos >= 0 &&
               (size_t)escritos < sizeof(salida->lugar);
    }

    /* Nodo variable */
    if (n->tipo == 'V') {
        if (n->valor[0] == '\0') {
            return 0;
        }

        salida->constante = 0;
        escritos = snprintf(salida->lugar, sizeof(salida->lugar),
                            "%s", n->valor);

        return escritos >= 0 &&
               (size_t)escritos < sizeof(salida->lugar);
    }

    if (n->tipo != 'B') {
        return 0;
    }

    /* Primero se procesa el hijo izquierdo y luego el derecho. */
    if (!traducir_ia(n->izq, estado, &izq) ||
        !traducir_ia(n->der, estado, &der)) {
        return 0;
    }

    /* Plegado de subárboles completamente constantes. */
    if (izq.constante && der.constante &&
        calcular(n->op, izq.valor, der.valor, &calculado)) {

        salida->constante = 1;
        salida->valor = calculado;

        escritos = snprintf(salida->lugar, sizeof(salida->lugar),
                            "%lld", calculado);

        return escritos >= 0 &&
               (size_t)escritos < sizeof(salida->lugar);
    }

    /* Identidades algebraicas. */
    if (n->op == '+' && izq.constante && izq.valor == 0) {
        *salida = der;
        return 1;
    }

    if (n->op == '+' && der.constante && der.valor == 0) {
        *salida = izq;
        return 1;
    }

    if (n->op == '*' && izq.constante && izq.valor == 1) {
        *salida = der;
        return 1;
    }

    if (n->op == '*' && der.constante && der.valor == 1) {
        *salida = izq;
        return 1;
    }

    if (n->op == '*' &&
        ((izq.constante && izq.valor == 0) ||
         (der.constante && der.valor == 0))) {
        salida->constante = 1;
        salida->valor = 0;
        strcpy(salida->lugar, "0");
        return 1;
    }

    /* Si no se puede plegar, se genera una instrucción TAC. */
    if (estado->usados >= estado->max ||
        estado->lineas == NULL) {
        return 0;
    }

    escritos = snprintf(estado->lineas[estado->usados], 64,
                        "_t%d = %s %c %s",
                        estado->usados, izq.lugar, n->op, der.lugar);

    if (escritos < 0 || escritos >= 64) {
        return 0;
    }

    escritos = snprintf(salida->lugar, sizeof(salida->lugar),
                        "_t%d", estado->usados);

    if (escritos < 0 ||
        (size_t)escritos >= sizeof(salida->lugar)) {
        return 0;
    }

    estado->usados++;
    salida->constante = 0;
    salida->valor = 0;

    return 1;
}

int generar_tac_opt(const Nodo *raiz, char lineas[][64],
                    int max, char *resultado, int cap) {
    EstadoIA estado;
    ValorIA final;
    int escritos;

    if (raiz == NULL || resultado == NULL || cap <= 0 ||
        max < 0 || (max > 0 && lineas == NULL)) {
        return -1;
    }

    estado.lineas = lineas;
    estado.max = max;
    estado.usados = 0;

    if (!traducir_ia(raiz, &estado, &final)) {
        return -1;
    }

    escritos = snprintf(resultado, (size_t)cap, "%s", final.lugar);

    if (escritos < 0 || escritos >= cap) {
        return -1;
    }

    return estado.usados;
}
```

---

## 4. Fase 3: El Auditor (Resultados del Test Harness)
*Pruebas ejecutadas:* Suite de 5 programas complejos

### Salida del harness
```text
=== AUDITORIA SESION 30 - AST a TAC optimizado de punta a punta ===
Caso                               esperado:              obtenido:              resultado
[ 1] x + 2 * 3 (linea)                  esperado: _t0 = x + 6  obtenido: _t0 = x + 6  OK
[ 2] x + 2 * 3 (resultado)              esperado: _t0          obtenido: _t0          OK
[ 3] x * y + 2 * 3
     esperado: _t1 = _t0 + 6
     obtenido: _t1 = _t0 + 6
     -> OK
[ 4] todo constante: sin lineas         esperado: 0            obtenido: 0            OK
[ 5] todo constante: resultado          esperado: 45           obtenido: 45           OK
[ 6] x + 0 (identidad)                  esperado: x            obtenido: x            OK

RESULTADO: 6/6 pruebas superadas
TODO EN VERDE. Documenta tu auditoria en auditorias/auditoria_sesion30.md
```

* [✓] Caso base y límites superados sin *Crash*.
* [✓] No existen accesos fuera de límites ni *Memory Leaks*.
* [✓] La complejidad teórica coincide con la implementada.

### Reporte Crítico
*¿Qué caso borde o problema omitió la IA y cómo lo solucionaste?*
>Durante la revisión de la implementación identifiqué que, aunque la IA incorporó validaciones para los números y las operaciones aritméticas, todavía era necesario comprobar algunos casos que no aparecen en las pruebas principales del harness.

Uno de los casos importantes es una cadena numérica que contiene caracteres adicionales, por ejemplo 12abc. No debe interpretarse como el número 12, porque no representa un entero completo. Para resolverlo, se utiliza strtoll() junto con la comprobación del apuntador fin y del indicador errno.

También consideré el caso de una multiplicación cuyo resultado excede el límite de long long, así como la división entre cero. En esos casos no se debe realizar un plegado que produzca un valor incorrecto. 

Otro aspecto que revisé fue el límite de memoria: cada instrucción debe ocupar menos de 64 caracteres y el resultado debe caber dentro de la capacidad indicada por cap.

---
**Firma digital:** BlancaHoma14]
