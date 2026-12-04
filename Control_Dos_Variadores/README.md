# Control de dos variadores

Mando y señalización de **dos variadores de frecuencia**, cada uno con su motor
trifásico:

- **KM1** es el contactor general: alimenta los dos variadores al mismo tiempo. Se habilita con la
  emergencia **S0** y el selector **SA1**.
- Cada variador tiene su propio START/STOP con relé auxiliar de 8 pines (**KA1** y **KA2**), que
  envía la orden de marcha al variador mediante un **contacto seco**.
- Los pilotos verdes indican la orden de marcha. Los rojos **HL1-R / HL2-R** se encienden **solo con
  falla del variador**, nunca por estar en STOP.

![Esquema eléctrico](esquema.png)

## Archivos

| Archivo | Disponibilidad |
|---|---|
| [`esquema.png`](esquema.png) | Público: imagen del esquema |
| `Control_Dos_Variadores.cad` | **Bajo autorización**: esquema para abrir y simular en CADe_SIMU |
| `generar_control_dos_variadores.py` | **Bajo autorización**: script que genera el `.cad` |

> **¿Quieres el archivo `.cad`?** Pídelo abriendo un
> [Issue](../../../issues/new?title=Solicitud%20de%20acceso%20al%20.cad%20-%20Control%20de%20dos%20variadores)
> con tu usuario de GitHub.

## Lista de materiales

| Código | Elemento | Función |
|---|---|---|
| QF1 | Interruptor termomagnético 3P | Protección de la línea de fuerza |
| KM1 | Contactor, bobina 220 V AC, con contactos auxiliares | Conecta la alimentación de los dos variadores |
| U1 / U2 | Variador de frecuencia | Mando de velocidad de M1 / M2 |
| M1 / M2 | Motor trifásico | Cargas |
| QF2 | Llave termomagnética **bipolar** (L y N) | Corte y protección del mando 220 V |
| F2 | Portafusibles bipolar (L y N) | Fusibles del mando |
| S0 | Pulsador de emergencia (NC, con retención) | Parada de emergencia general |
| SA1 | Selector de 2 posiciones | Habilita / deshabilita el sistema |
| SB1 / SB3 | Pulsadores START (NA) | Marcha del variador 1 / 2 |
| SB2 / SB4 | Pulsadores STOP (NC) | Paro del variador 1 / 2 |
| KA1 / KA2 | Relé auxiliar 8 pines, 220 V AC, con base | Orden de marcha del variador 1 / 2 |
| KF1 / KF2 | Relé intermedio 220 V AC (contactos 11-12 NC y 21-24 NA) | Repite la salida de relé de cada variador |
| HL0-G / HL0-R | Pilotos verde / rojo | KM1 energizado / sistema deshabilitado |
| HL1-G / HL2-G | Pilotos verdes | Orden de marcha al variador 1 / 2 |
| HL1-R / HL2-R | Pilotos rojos | **Falla** del variador 1 / 2 |

## Circuito de fuerza

```
L1-L2-L3 ─ QF1 ─ KM1 ─┬─ U1 variador (L1-L2-L3) ─ U-V-W ─ M1
                      └─ U2 variador (L1-L2-L3) ─ U-V-W ─ M2
PE ─ U1, U2, M1, M2
```

KM1 alimenta las entradas de los dos variadores en paralelo. **No** se usa para arrancar y parar los
motores en el trabajo normal: eso lo hacen los variadores con su orden START.

## Circuito de mando (220 V entre L y N)

```
L ─ QF2 ─ F2 ─┬─ S0 ─ SA1 ─┬─ KM1 (A1-A2)                                  ─┐
              │            └─ HL0-G verde                                  ─┤
              ├─ KM1 21-22 ─ HL0-R rojo                                    ─┤
              ├─ SB2 ─┬─ SB1 ───────┬─ KF1 21-24 ─ KA1 (2-7)               ─┤
              │       └─ KA1 1-3 ───┤                                       │
              │                     └─ HL1-G verde                         ─┤
              ├─ SB4 ─┬─ SB3 ───────┬─ KF2 21-24 ─ KA2 (2-7)               ─┤
              │       └─ KA2 1-3 ───┤                                       │
              │                     └─ HL2-G verde                         ─┤
              ├─ U1 R2-R1 (relé del variador) ─ KF1 (A1-A2)                ─┤
              ├─ U2 R2-R1 (relé del variador) ─ KF2 (A1-A2)                ─┤
              ├─ KM1 13-14 ─ KF1 11-12 ─ HL1-R rojo                        ─┤
              └─ KM1 43-44 ─ KF2 11-12 ─ HL2-R rojo                        ─┤
N ─ QF2 ─ F2 ───────────────────────────────────────────────────────────────┘
```

### Control de cada variador (bornes de baja tensión del variador)

```
11 (+24 V interno) ─┬─ KA 8-6 (contacto seco) ─ 02 START
                    ├─ 05 ┐ velocidad preseleccionada
                    └─ 06 ┘ (solo en la simulación, ver nota)
```

> ⚠️ **Nunca llevar 220 V a las entradas digitales del variador.** La orden de marcha se da
> con el contacto seco **KA 8-6** entre el **+24 V interno (11)** y la entrada **02**. El polo 1
> del relé (1-3) hace la autorretención y el polo 2 (8-6) va al variador: son circuitos separados.

## Funcionamiento

### Mando general (KM1)
1. Con la emergencia **S0** restablecida y **SA1** en habilitar, se energiza **KM1**: los dos
   variadores reciben alimentación. **HL0-G** enciende y **HL0-R** se apaga.
2. Al pulsar la emergencia o abrir SA1, KM1 cae y corta la alimentación de los dos variadores.
   **HL0-R** enciende.

### Marcha y paro de cada variador
1. **START (SB1)** energiza **KA1**. KA1 1-3 queda en paralelo con SB1 y retiene la bobina.
2. **KA1 8-6** cierra 11 → 02 y el variador U1 arranca con su rampa. **HL1-G** indica la orden de
   marcha (no confirma que el motor esté girando).
3. **STOP (SB2)** abre el circuito, KA1 cae, se abre 02 y el variador para con su rampa.
4. El variador 2 funciona igual y de forma independiente con SB3, SB4 y KA2.

### Señalización de falla (HL1-R / HL2-R) con relé intermedio KF
La salida de relé del variador (**R1-R2**) está **cerrada con el variador alimentado y sin falla**
(función *Ready/Fault*). Esa salida alimenta la bobina del relé intermedio **KF1 / KF2**:

| Situación | KF | HL-R |
|---|---|---|
| KM1 desenergizado (sistema apagado) | Cae | Apagado: KM1 13-14 / 43-44 abierto |
| Variador alimentado, sin falla | Energizado | Apagado: KF 11-12 abierto |
| Variador alimentado, **con falla** | Cae | **Encendido**: KM1 NA cerrado y KF 11-12 cerrado |

Así el rojo indica **solo falla**: no se enciende en STOP ni con el sistema deshabilitado.
El relé intermedio separa además la salida del variador de los pilotos, protegiendo su contacto.

### Sin rearranque automático (KF 21-24 en serie con KA)
El contacto **KF 21-24 (NA)** está en serie con la bobina de cada KA. Si cae KM1 (emergencia o SA1)
o el variador entra en falla, KF cae y **desenclava KA**. Al restablecer, los motores **no arrancan
solos**: hay que volver a pulsar START.

## Programación del variador (a verificar en el manual)

| Función | Ajuste orientativo |
|---|---|
| Fuente de arranque | Bornera, 2 hilos (orden por 02 mientras KA esté cerrado) |
| Borne 01 (Stop) | Mantener el puente de fábrica **01-11** (o cablear un paro NC adicional) |
| Salida de relé R1-R2 | *Ready/Fault*: cerrada con variador listo, abierta con falla o sin tensión |
| Referencia de velocidad | Según la instalación: teclado, potenciómetro o velocidades preseleccionadas |
| Datos del motor | Tensión, corriente, frecuencia y velocidad nominales de placa |

> Los números de borne, los parámetros y la capacidad del contacto de relé deben comprobarse en el
> manual del variador antes de cablear el equipo real.

## Notas de seguridad
- **S0 no reemplaza la función STO** del variador ni un relé de seguridad. Si el riesgo de la
  máquina lo exige, usar el STO del variador con un relé de seguridad.
- Al cortar KM1 el bus DC del variador sigue cargado unos minutos: **esperar la descarga** antes de
  intervenir.
- Dimensionar QF1, KM1 y los conductores según la corriente de entrada de los dos variadores.

## Cómo simularlo en CADe_SIMU

1. Abrir el `.cad` y pulsar ▶.
2. Cerrar **QF1** y **QF2** con un clic y poner **SA1** en habilitar: KM1 y HL0-G se encienden,
   los variadores arrancan, KF1 y KF2 se energizan y los rojos HL1-R / HL2-R quedan apagados.
3. Mantener pulsado **SB1** (o **SB3**): KA1 (o KA2) se enclava y el motor acelera hasta 50 Hz.
4. **SB2 / SB4** paran cada variador. **S0** es la emergencia (clic para enclavar/soltar).

Particularidades del bloque de variador de CADe_SIMU:

- Es **genérico**, no un modelo real. Su contacto R2-R1 cierra cuando el variador está alimentado
  y listo. No se puede provocar una falla del variador, así que la indicación de HL-R solo se
  comprueba por la lógica.
- Su primera velocidad preseleccionada usa la entrada analógica (0 Hz sin potenciómetro). Por eso
  en la simulación **05 y 06 van puenteados a +24 V**, que selecciona la 4.ª velocidad (50 Hz). En el
  equipo real la referencia se define en la programación del variador.
- Al energizar KM1, los rojos pueden destellar un instante mientras el variador arranca.

Pruebas hechas en la simulación:

- [x] SA1 habilita KM1: HL0-G encendido, HL0-R apagado, KF1 y KF2 energizados, HL1-R y HL2-R apagados.
- [x] SB1 enclava KA1, KA1 8-6 da START por 11 → 02 y M1 acelera hasta 50 Hz. HL1-G encendido.
- [x] SB3 enclava KA2 y M2 gira, independiente de M1.
- [x] Emergencia S0: KM1 cae, los variadores se apagan, KF1/KF2 caen y desenclavan KA1/KA2, se
      enciende HL0-R.
- [x] Al restablecer S0, KM1 vuelve pero los motores **no** arrancan solos.

## Derechos

Esquema y documentación © yashburga. El archivo `.cad` y el script se entregan solo con
autorización del autor.
