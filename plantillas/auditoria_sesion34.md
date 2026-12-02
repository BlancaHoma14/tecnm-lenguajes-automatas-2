# Bitácora de Requerimientos y Auditoría IA — Sesión 34
**Materia:** Lenguajes y Autómatas II (SCD-1016)  
**Tema:** Marco de Pila y Prólogo/Epílogo  
**Docente Titular:** MCC. Iván Márquez Larios (`ijmarquezl`)  
**Estudiante:** [Blanca Janet Homa May]  
**Matrícula:** [24531351]  
**Track:** C (el harness evalúa C; la versión en Rust es opcional y no se califica con este harness)  

---

## 1. Fase 1: El Artesano (Dificultad Manual)
*Reto:* Configuración de punteros RBP y RSP  
*Describe qué problema o restricción de memoria/sintaxis identificaste al codificar a mano:*
> Al realizar manualmente este ejercicio, identifiqué que la principal dificultad era calcular correctamente el espacio que debía reservarse en la pila para las variables locales, respetando la alineación de 16 bytes establecida por la convención de llamada ABI System V.

También tuve dificultad para comprender cómo influye la cantidad de registros callee-saved que se guardan previamente. Comprendí que cada registro ocupa 8 bytes y que, dependiendo de si la cantidad de registros guardados es par o impar, cambia el residuo que debe tener el tamaño del marco al dividirse entre 16.

Inicialmente pensé en utilizar un ciclo while para incrementar el tamaño del marco hasta conseguir la alineación correcta. También tuve que considerar que los parámetros negativos debían rechazarse y que no debía producirse un desbordamiento de enteros.

Finalmente, comprendí que la función epilogo() debía devolver exactamente la cadena leave; ret, sin agregar instrucciones o caracteres adicionales.

---

## 2. Fase 2: El Científico (Ingeniería de Requerimientos C-R-E-O)

### 2.1 Matriz de Especificación Formal
| Elemento C-R-E-O | Definición Técnica |
| :--- | :--- |
| **Contexto (C)** | C99 / GCC o Rust 2021 sin bibliotecas no estándar |
| **Rol (R)** | Ingeniero de software de sistemas y compiladores |
| **Especificación (E)** | Convención de llamada ABI System V |
| **Output (O)** | Solo código modular y análisis de complejidad |

### 2.2 Prompt Estructurado
```text
CONTRATO C-R-E-O

Contexto (C): Estoy desarrollando la Sesión 34 de Lenguajes y Autómatas II (SCD-1016), cuyo tema es Marco de Pila (Stack Frame) y Prólogo/Epílogo. El programa debe ser compatible con C11 y GCC, utilizando las opciones -Wall -Wextra -Werror.

Rol (R): Actúa como un ingeniero experto en sistemas, compiladores y arquitectura x86-64.

Especificación (E): Implementa exactamente las siguientes funciones:

int marco_alineado(int locales, int callee_saved); const char *epilogo(void);

Requisitos:

1. marco_alineado() debe devolver el menor tamaño de marco que cubra los bytes de variables locales y mantenga la alineación de la pila a 16 bytes.

2. Antes de reservar el marco, el prólogo ya guardó %rbp y los registros callee-saved.

3. Cada registro guardado ocupa 8 bytes.

4. Si locales o callee_saved son negativos, devolver -1.

6. Si no se necesita reservar espacio y la pila ya está alineada, devolver 0.

7. Evitar desbordamientos de enteros.

8. epilogo() debe devolver exactamente la cadena "leave; ret".

9. No modificar las firmas de las funciones.

10. No incluir main(), porque el harness proporciona su propia función principal.

Evitar advertencias con -Wall -Wextra -Werror.

Output (O): Entrega el código completo en C, una explicación de cada función, el análisis de complejidad temporal y espacial y la explicación de cómo se mantiene la alineación de 16 bytes.

No utilices bibliotecas externas ni modifiques api_sesion34.h.
```

---

## 3. Código Devuelto por el Modelo
```c
%%writefile ia_sesion34_c.c

/* ia_sesion34_c.c
 * Fase 2: El Cientifico
 * Sesion 34 - Marco de pila y epilogo
 */

#include "api_sesion34.h"
#include <limits.h>

int marco_alineado(int locales, int callee_saved) {

    int alineacion;
    int residuo;
    int ajuste;

    /* Validar los parametros */
    if (locales < 0 || callee_saved < 0) {
        return -1;
    }

    /*
     * Despues de guardar RBP, la pila esta alineada.
     * Cada registro callee-saved agrega 8 bytes.
     */
    alineacion = (callee_saved % 2 == 0) ? 0 : 8;

    /* Calcular el residuo del espacio de locales */
    residuo = locales % 16;

    /* Calcular el ajuste minimo necesario */
    ajuste = (alineacion - residuo + 16) % 16;

    /* Evitar desbordamiento de enteros */
    if (locales > INT_MAX - ajuste) {
        return -1;
    }

    return locales + ajuste;
}

const char *epilogo(void) {

    return "leave; ret";
}

```

---

## 4. Fase 3: El Auditor (Resultados del Test Harness)
*Pruebas ejecutadas:* Preservación de registros Callee-Saved

### Salida del harness
```text
=== AUDITORIA SESION 34 - Configuracion de punteros RBP y RSP ===
Caso                               esperado:              obtenido:              resultado
[ 1] marco_alineado(0, 0)               esperado: 0            obtenido: 0            OK
[ 2] marco_alineado(8, 0)               esperado: 16           obtenido: 16           OK
[ 3] marco_alineado(24, 0)              esperado: 32           obtenido: 32           OK
[ 4] marco_alineado(8, 1)               esperado: 8            obtenido: 8            OK
[ 5] marco_alineado(-1, 0)              esperado: -1           obtenido: -1           OK
[ 6] epilogo()                          esperado: leave; ret   obtenido: leave; ret   OK

RESULTADO: 6/6 pruebas superadas
TODO EN VERDE. Documenta tu auditoria en auditorias/auditoria_sesion34.md
```

* [✓] Caso base y límites superados sin *Crash*.
* [✓] No existen accesos fuera de límites ni *Memory Leaks*.
* [✓] La complejidad teórica coincide con la implementada.

### Reporte Crítico
*¿Qué caso borde o problema omitió la IA y cómo lo solucionaste?*
> Al revisar la solución generada por la IA, identifiqué que era importante comprobar el posible desbordamiento de enteros al calcular el tamaño final del marco de pila.

Si la cantidad de bytes de variables locales se encuentra cerca del límite máximo de un entero, agregar los bytes necesarios para completar la alineación podría producir un resultado incorrecto. Para solucionarlo, agregué la biblioteca limits.h y una condición que verifica que la suma no supere INT_MAX.

También revisé los casos en los que la cantidad de registros callee-saved es impar, porque cada registro ocupa 8 bytes y modifica la alineación de la pila. Para resolverlo, utilicé una condición que determina si se necesita un marco múltiplo de 16 o uno cuyo residuo sea 8.

Finalmente, comprobé que la función epilogo() devolviera exactamente leave; ret, ya que el harness compara literalmente el texto obtenido con el esperado.

---
**Firma digital:** [BlancaHoma14]
