<p align="center">
  <img src="docs/banner.svg" alt="Simulador de sistema operativo en C" width="100%" />
</p>

[English](README.md) | **Español**

# Simulador de sistema operativo

Simulación en C del corazón de un sistema operativo: cómo se crean, planifican, ejecutan, bloquean y terminan los procesos, cómo se reparte la memoria y cómo se distribuye el trabajo entre varias computadoras. Corre en la terminal de Linux y muestra en vivo el estado del sistema ciclo a ciclo.

## Qué simula

**Procesos y planificación**
- 250 procesos, cada uno con su **bloque de control (BCP)** de 25 campos: tiempos de llegada, espera, respuesta y retorno, ráfagas, cambios de contexto, fallos de página, etc.
- Estados **listo → ejecutando → espera de E/S → terminado**, con cola de listos y colas de E/S.
- Dos algoritmos intercambiables en caliente: **FCFS** y **Round Robin**, con ajuste automático del *quantum*.
- Procesos **apropiativos** y procesos **privilegiados** que pasan al frente de la cola.
- Detección de **envejecimiento** (los 5 procesos más rezagados) y de los que más CPU desperdician.

**Entrada/salida y bloqueos**
- Cuatro dispositivos con distinta velocidad (disco, pantalla, teclado, impresora). Los procesos se bloquean al pedir E/S y vuelven a la cola de listos al terminar.

**Memoria**
- Asignación con el **sistema Buddy** sobre 8 MB, midiendo el desperdicio interno.
- **Paginación** con reemplazo **NRU** (bits de referencia y modificación) y área de **SWAP**.

**Concurrencia y procesamiento distribuido**
- Hilos con `pthread` y exclusión mutua para el estado compartido.
- Modelo **maestro–esclavo con PVM**: el maestro reparte los procesos entre esclavos en otras máquinas de la red, que calculan estadísticas y la simulación de Round Robin en paralelo.

**Registro**
- Guarda los BCP y las 20 variables globales del sistema en `bcps.log` y `variables.log`.

## Controles

| Tecla | Acción |
|---|---|
| `X` | Cambiar entre FCFS y Round Robin (pide el *quantum*) |
| `A` | Ver los procesos más rezagados y privilegiar uno |
| `Q` | Salir |

## Cómo compilar y ejecutar

Requiere Linux, `gcc` y [PVM 3](https://www.netlib.org/pvm3/) instalado (ajusta las rutas de `-I` y `-L` a tu instalación).

```bash
cd proyecto_cpu_2

# Esclavo (se copia a ~/pvm3/bin/LINUX64 en cada máquina del clúster)
gcc slave.c -o slave -lpvm3 -I$HOME/pvm3/include -L$HOME/pvm3/lib/LINUX64
cp -f slave ~/pvm3/bin/LINUX64/

# Simulador
gcc modelo.c controlador.c vista.c master.c main.c -o simulador -lpthread -lpvm3 \
    -I$HOME/pvm3/include -L$HOME/pvm3/lib/LINUX64
./simulador
```

## Estructura

El código sigue un esquema modelo–vista–controlador:

| Archivo | Responsabilidad |
|---|---|
| `modelo.c/.h` | Procesos, BCP, colas, memoria Buddy, paginación y SWAP |
| `controlador.c/.h` | Planificación (FCFS, RR), E/S, teclado y registro |
| `vista.c/.h` | Salida en la terminal |
| `master.c/.h`, `slave.c/.h` | Reparto del trabajo con PVM |
| `main.c` | Ciclo principal de la simulación |

## Contexto

Proyecto académico del curso de Sistemas Operativos, desarrollado en equipo durante mis estudios de Ingeniería en Sistemas (ya graduado del diplomado).

**Equipo**
- [Denilson Quesada Chaves](https://github.com/DenilsonCR)
- [Andrés](https://github.com/baltodanoandres18-create)
- [Junior Rivas](https://github.com/juniorrivas08)
