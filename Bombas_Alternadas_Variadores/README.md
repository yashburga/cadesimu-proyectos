# Bombas alternadas con temporizadores y dos variadores

Dos bombas trifásicas, cada una con su **variador de frecuencia**, que se **turnan solas** mediante
dos temporizadores a la conexión:

- **SA2** elige el modo: **0** (apagado), **MAN** (cada bomba con su START/STOP) o **AUT** (alternancia).
- En AUT funciona **una sola bomba a la vez**. Al cumplirse el tiempo, para una y arranca la otra.
- Si un variador entra en falla, **la otra bomba toma el relevo** y funciona de forma continua.
- La emergencia **S0** corta todo y, al restablecerla, **ninguna bomba arranca sola**.

![Esquema eléctrico](esquema.png)

**Contenido:** [Archivos](#archivos) · [Componentes](#lista-de-componentes) ·
[Contactos por relé](#contactos-que-usa-cada-relé) · [Circuito de fuerza](#circuito-de-fuerza) ·
[Circuito de mando](#circuito-de-mando-220-v-entre-l-y-n) · [Funcionamiento](#funcionamiento) ·
[Tiempos](#ajuste-de-los-tiempos) · [Variador](#programación-del-variador-a-verificar-en-el-manual) ·
[Seguridad](#notas-de-seguridad) · [Simulación](#cómo-simularlo-en-cade_simu) · [Pruebas](#pruebas-hechas-en-la-simulación)

## Archivos

| Archivo | Disponibilidad |
|---|---|
| [`esquema.png`](esquema.png) | Público: imagen del esquema |
| `Bombas_Alternadas_Variadores.cad` | **Bajo autorización**: esquema para abrir y simular en CADe_SIMU |
| `generar_bombas_alternadas.py` | **Bajo autorización**: script que genera el `.cad` |

> **¿Quieres el archivo `.cad`?** Pídelo abriendo un
> [Issue](../../../issues/new?title=Solicitud%20de%20acceso%20al%20.cad%20-%20Bombas%20alternadas)
> con tu usuario de GitHub.

## Lista de componentes

### Fuerza

| Código | Cant. | Elemento | Característica | Función |
|---|:---:|---|---|---|
| X0 / PE | 1 | Bornera de entrada | L1, L2, L3 y tierra | Acometida trifásica |
| QF1 | 1 | Interruptor termomagnético | 3 polos | Protege la línea de los dos variadores |
| KM1 | 1 | Contactor tripolar | Bobina 220 V AC + auxiliares 3 NA + 1 NC | Alimenta los dos variadores |
| U1, U2 | 2 | Variador de frecuencia | Trifásico; el dibujo indica PowerFlex 525 | Arranque, paro con rampa y velocidad |
| M1, M2 | 2 | Motobomba trifásica | Según la instalación | Bombas 1 y 2 |

### Protección y mando (220 V AC)

| Código | Cant. | Elemento | Característica | Función |
|---|:---:|---|---|---|
| X2 | 1 | Bornera de mando | L y N | Alimentación del mando |
| QF2 | 1 | Llave termomagnética | 2 polos (L y N) | Corte y protección del mando |
| F2 | 1 | Portafusibles con fusibles | 2 polos (L y N) | Protección del mando |
| S0 | 1 | Pulsador de emergencia | 1 NC, con retención | Parada general |
| SA1 | 1 | Selector | 2 posiciones, 1 NA | Habilita el sistema |
| SA2 | 1 | Selector | 3 posiciones: 0 – MAN – AUT | Modo de funcionamiento |
| SB1, SB3 | 2 | Pulsador START | 1 NA | Marcha manual de la bomba 1 / 2 |
| SB2, SB4 | 2 | Pulsador STOP | 1 NC | Paro manual de la bomba 1 / 2 |
| SB5 | 1 | Pulsador START AUTO | 1 NA | Inicia la alternancia |
| SB6 | 1 | Pulsador STOP AUTO | 1 NC | Detiene la alternancia |

### Relés y temporizadores

| Código | Cant. | Elemento | Contactos necesarios | Función |
|---|:---:|---|---|---|
| KA0 | 1 | Contactor o relé auxiliar 220 V AC | 4 NA + 2 NC | Memoria de marcha automática |
| KA1, KA2 | 2 | Relé auxiliar 220 V AC | 2 NA + 1 NC (3 polos) | Orden de marcha de la bomba 1 / 2 |
| KA3 | 1 | Relé auxiliar 220 V AC | 2 NA + 1 NC (3 polos) | Repite KT1: decide qué bomba toca |
| KA4 | 1 | Relé auxiliar 220 V AC | 1 NC | Repite KT2: reinicia el ciclo |
| KF1, KF2 | 2 | Relé auxiliar 220 V AC | 1 NA + 2 NC (3 polos) | Repite el relé del variador 1 / 2 |
| KT1, KT2 | 2 | Temporizador a la **conexión** (TON), 220 V AC | 1 NA temporizado | Tiempo de la bomba 1 / 2 |

### Señalización (220 V AC)

| Código | Color | Se enciende cuando |
|---|---|---|
| HL0-G | Verde | KM1 está energizado (sistema habilitado) |
| HL0-R | Rojo | KM1 está desenergizado |
| HL1-G / HL2-G | Verde | Hay orden de marcha a la bomba 1 / 2 |
| HL1-R / HL2-R | Rojo | **Falla** del variador 1 / 2 |
| HL3 | Amarillo | La alternancia automática está en marcha |

> Las corrientes de QF1, KM1, los variadores y los conductores dependen de la potencia de las bombas:
> hay que dimensionarlas según la placa de los motores y el manual del variador.

## Contactos que usa cada relé

| Elemento | Contacto | Tipo | Dónde actúa |
|---|---|:---:|---|
| **KM1** | 1-2, 3-4, 5-6 | Fuerza | Alimentación de U1 y U2 |
| | 13-14 / 43-44 | NA | Pilotos de falla HL1-R / HL2-R |
| | 21-22 | NC | Piloto HL0-R |
| | 33-34 | NA | Alimenta el selector SA2 |
| **KA0** | 13-14 | NA | Autorretención |
| | 21-22 / 31-32 | NC | Bloquea el mando manual de la bomba 1 / 2 |
| | 43-44 | NA | Arranca el temporizador KT1 |
| | 53-54 / 63-64 | NA | Habilita la bomba 1 / 2 en AUT |
| **KA1 / KA2** | 1-3 | NA | Autorretención en manual |
| | 8-6 | NA, **contacto seco** | START del variador (bornes 11 → 02) |
| | 41-42 | NC | Impide que arranque la otra bomba en AUT |
| **KA3** | 21-22 | NC | Turno de la bomba 1 |
| | 33-34 | NA | Turno de la bomba 2 |
| | 13-14 | NA | Arranca el temporizador KT2 |
| **KA4** | 11-12 | NC | Reinicia KT1 y el ciclo |
| **KT1 / KT2** | 67-68 | NA temporizado | Bobina de KA3 / KA4 |
| **KF1 / KF2** | 11-12 | NC | Piloto de falla HL1-R / HL2-R |
| | 21-24 | NA | En serie con la bobina KA1 / KA2 |
| | 31-32 | NC | Respaldo: deja marchar a la **otra** bomba |

> ⚠️ **Relés para el montaje real.** KA1 y KA2 están numerados como un relé de 8 pines (bobina 2-7),
> pero ese relé solo tiene **2 polos** y aquí se necesitan **3**. Usar un relé de **11 pines (3 polos)**
> o añadir un relé auxiliar para el contacto 41-42, y renumerar los bornes según el relé elegido.
> KA0 necesita 6 contactos: un contactor auxiliar 4 NA + 2 NC, o dos relés en paralelo.

## Circuito de fuerza

```
L1-L2-L3 ─ QF1 ─ KM1 ─┬─ U1 variador (L1-L2-L3) ─ U-V-W ─ M1 (bomba 1)
                      └─ U2 variador (L1-L2-L3) ─ U-V-W ─ M2 (bomba 2)
PE ─ U1, U2, M1, M2
```

KM1 **no** arranca ni para las bombas en el trabajo normal: eso lo hace cada variador con su orden START.

## Circuito de mando (220 V entre L y N)

Todas las ramas empiezan en L (después de QF2 y F2) y terminan en N.

```
GENERAL
L ─ S0 ─ SA1 ─┬─ KM1 (A1-A2)
              └─ HL0-G
L ─ KM1 21-22 ── HL0-R

SELECTOR
L ─ KM1 33-34 ─ SA2 ─┬─ posición 0   : libre
                     ├─ posición MAN : L_MAN
                     └─ posición AUT : L_AUT

BOMBA 1
L_MAN ─ SB2 ─┬─ SB1 ──────┬─ KA0 21-22 ─────────────────┐
             └─ KA1 1-3 ──┘                             ├─ KF1 21-24 ─┬─ KA1 (2-7)
L_AUT ─ KA0 53-54 ─┬─ KA3 21-22 ─┬─ KA2 41-42 ──────────┘             └─ HL1-G
                   └─ KF2 31-32 ─┘

BOMBA 2
L_MAN ─ SB4 ─┬─ SB3 ──────┬─ KA0 31-32 ─────────────────┐
             └─ KA2 1-3 ──┘                             ├─ KF2 21-24 ─┬─ KA2 (2-7)
L_AUT ─ KA0 63-64 ─┬─ KA3 33-34 ─┬─ KA1 41-42 ──────────┘             └─ HL2-G
                   └─ KF1 31-32 ─┘

MARCHA AUTOMÁTICA
L_AUT ─ SB6 ─┬─ SB5 ────────┬─┬─ KA0 (A1-A2)
             └─ KA0 13-14 ──┘ └─ HL3

ALTERNANCIA
L_AUT ─ KA0 43-44 ─ KA4 11-12 ── KT1 (A1-A2)
L_AUT ─ KT1 67-68 ────────────── KA3 (A1-A2)
L_AUT ─ KA3 13-14 ────────────── KT2 (A1-A2)
L_AUT ─ KT2 67-68 ────────────── KA4 (A1-A2)

FALLA DE LOS VARIADORES
L ─ U1 R2-R1 ── KF1 (A1-A2)        L ─ KM1 13-14 ─ KF1 11-12 ── HL1-R
L ─ U2 R2-R1 ── KF2 (A1-A2)        L ─ KM1 43-44 ─ KF2 11-12 ── HL2-R
```

### Control de cada variador (bornes de baja tensión del variador)

```
11 (+24 V interno) ─┬─ KA1 o KA2 8-6 (contacto seco) ─ 02 START
                    ├─ 05 ┐ velocidad preseleccionada
                    └─ 06 ┘ (solo en la simulación)
```

> ⚠️ **Nunca llevar 220 V a las entradas digitales del variador.** El contacto 8-6 trabaja con los
> 24 V del variador y los demás contactos del mismo relé con 220 V: el relé debe tener aislamiento
> adecuado entre polos.

## Funcionamiento

### Puesta en servicio
Cerrar **QF1** y **QF2**, soltar **S0** y poner **SA1** en habilitar. Entra KM1 y enciende HL0-G.
Cuando los variadores están listos, cierran R2-R1 y se energizan KF1 y KF2.

### Modo manual (SA2 en MAN)
SB1 arranca la bomba 1 y SB2 la para; SB3 y SB4 hacen lo mismo con la bomba 2. Las dos son
independientes, así que en manual **pueden funcionar a la vez**.

### Modo automático (SA2 en AUT)
Al pulsar **SB5** se enclava KA0, enciende HL3 y comienza el ciclo:

| Etapa | KT1 | KA3 | KT2 | KA4 | Bomba en marcha |
|:---:|---|:---:|---|:---:|---|
| 1 | Contando T1 | 0 | En reposo | 0 | **Bomba 1** (por KA3 NC) |
| 2 | Cumplido | 1 | Contando T2 | 0 | **Bomba 2** (por KA3 NA) |
| 3 | Se repone | 0 | Cumplido, se repone | 1 → 0 | Vuelve a la etapa 1 |

**SB6** detiene la alternancia. También lo hacen S0, SA1 o pasar SA2 a otra posición.

### Falla de un variador
1. Se abre R2-R1 y cae su relé KF.
2. KF 21-24 se abre y para esa bomba. Se enciende su piloto rojo.
3. En AUT, KF 31-32 se cierra y **la otra bomba trabaja de forma continua**, sin esperar su turno.

> Cuando la falla desaparece, en **AUT la bomba vuelve al ciclo por sí sola**, porque KA0 sigue
> enclavado. En **manual** hay que volver a pulsar START. Si la instalación exige un rearme manual
> después de cada falla, hay que añadirlo.

### Emergencia
S0 desconecta KM1: se apagan los variadores, caen KA0, KA1 y KA2 y enciende HL0-R. Al restablecer S0
vuelve KM1, pero hay que pulsar de nuevo START o SB5.

## Ajuste de los tiempos

- **KT1** fija cuánto trabaja la **bomba 1** y **KT2** cuánto trabaja la **bomba 2**.
- En el archivo están a **10 s** para poder verlo en la simulación.
- En la instalación real se ajustan a **horas** (por ejemplo, 4 h cada uno). Elegir temporizadores con
  ese rango.

## Programación del variador (a verificar en el manual)

| Función | Ajuste orientativo |
|---|---|
| Fuente de arranque | Bornera, 2 hilos (orden por 02 mientras KA esté cerrado) |
| Borne 01 (Stop) | Mantener el puente de fábrica 01-11 |
| Salida de relé R1-R2 | *Ready/Fault*: cerrada con el variador listo, abierta con falla o sin tensión |
| Referencia de velocidad | Según la instalación: teclado, potenciómetro o velocidad preseleccionada |
| Rampas | Según la bomba; una rampa de paro larga hace que coincidan girando un momento |
| Datos del motor | Tensión, corriente, frecuencia y velocidad de placa |

> Los bornes corresponden al bloque genérico de CADe_SIMU. Comprobarlos en el manual del variador.

## Notas de seguridad

- **S0 no reemplaza la función STO** del variador ni un relé de seguridad.
- Tras cortar KM1, el bus DC del variador sigue cargado unos minutos: **esperar la descarga**.
- KA1 y KA2 no coinciden en AUT, pero la bomba saliente **sigue girando durante su rampa de paro**
  mientras arranca la otra. Tenerlo en cuenta en la hidráulica (válvulas de retención).
- El esquema **no incluye protección contra marcha en seco** ni control de nivel o presión.

## Cómo simularlo en CADe_SIMU

1. Abrir el `.cad` y pulsar ▶.
2. Clic en **QF1**, **QF2** y **SA1**: deben encenderse HL0-G, KF1 y KF2.
3. Clic en **SA2** para cambiar de posición (0 → MAN → AUT → 0).
4. En AUT, **mantener pulsado SB5 alrededor de 1 s** y observar la alternancia.

- Los pulsadores necesitan mantenerse cerca de 1 s: un clic muy rápido puede no registrarse.
- El reloj de la simulación puede ir más lento que el real. Con Wine en Linux, los 10 s
  de cada temporizador tardaron entre **50 y 57 s reales**.
- La hoja es más ancha que la pantalla: usar las barras de desplazamiento o alejar el zoom.

## Pruebas hechas en la simulación

CADe_SIMU V4.2, 11 de diciembre de 2026:

- [x] El archivo abre y simula sin errores.
- [x] Con QF1, QF2 y SA1 cerrados entran KM1, KF1 y KF2; HL1-R y HL2-R apagados.
- [x] Manual: SB1/SB2 y SB3/SB4 arrancan y paran cada bomba, con autorretención.
- [x] Automático: arranca la bomba 1 y se turna con la bomba 2 (bomba 1 → 2 → 1 → 2).
- [x] KA1 y KA2 nunca coincidieron activos en AUT (305 lecturas durante 200 s).
- [x] SB6 detiene la alternancia.
- [x] S0 para todo; 20 s después de restablecerla ninguna bomba había arrancado.
- [x] SA2 en 0 detiene la bomba en marcha y apaga el modo automático.
- [ ] Respaldo por falla: **no probado**. CADe_SIMU no permite provocar una falla del variador;
      está comprobado solo sobre el esquema.

## Derechos

Esquema y documentación © yashburga. El archivo `.cad` y el script se entregan solo con
autorización del autor.
