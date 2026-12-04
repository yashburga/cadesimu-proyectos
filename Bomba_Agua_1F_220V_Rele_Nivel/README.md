# Bomba de agua monofásica 220 V – Selector 1-2-3 con relé de nivel

Variante del proyecto [Bomba_Agua_1F_220V](../Bomba_Agua_1F_220V/). Es el mismo arranque directo
con selector **1 APAGADO / 2 MANUAL / 3 AUTOMÁTICO**, pero en automático la boya de la cisterna se
sustituye por un **relé de nivel** con sondas (electrodos E1-E2-E3):

- Al poner el selector en **3 AUTOMÁTICO**, la tensión de mando va **directo a A1** del relé de
  nivel (A2 al neutro) y el relé se energiza.
- Las sondas **E1 (máximo), E2 (mínimo) y E3 (común)** van **solo a los bornes de sondas del relé**.
  Nunca se conectan a 220 V: el relé les da su propia tensión interna de baja tensión.
- El contacto **RN 11-14** (NA) va en serie con la boya del tanque elevado **B1**.

> ⚠️ **No conectar la salida del selector a E1/E2/E3.** Llevar 220 V a los bornes de sondas
> quema el relé de nivel. El selector solo alimenta A1.

![Esquema eléctrico](esquema.png)

## Archivos

| Archivo | Disponibilidad |
|---|---|
| [`esquema.png`](esquema.png) | Público: imagen del esquema |
| `Bomba_Agua_1F_220V_Rele_Nivel.cad` | **Bajo autorización**: esquema para abrir y simular en CADe_SIMU |
| `generar_bomba_rele_nivel.py` | **Bajo autorización**: script que genera el `.cad` |

> **¿Quieres el archivo `.cad`?** Pídelo abriendo un
> [Issue](../../../issues/new?title=Solicitud%20de%20acceso%20al%20.cad%20-%20Bomba%20con%20rele%20de%20nivel)
> con tu usuario de GitHub.

## Lista de materiales

| Código | Elemento | Función |
|---|---|---|
| QF1 | Interruptor termomagnético | Protección del circuito de potencia |
| KM1 | Contactor, bobina 220 V AC | Maniobra de la bomba |
| F1 | Relé térmico (95-96 NC, 97-98 NA) | Protección por sobrecarga |
| M1 | Motor monofásico (bomba) | Electrobomba de agua |
| QF2 | Llave termomagnética **bipolar** (L y N) | Corte y protección del mando |
| F2 | Portafusibles bipolar (L y N) | Fusibles del mando |
| SA1 | Selector de 3 posiciones | 1 Apagado / 2 Manual / 3 Automático |
| S0 / S1 | Pulsadores paro (NC) / marcha (NA) | Modo manual |
| B1 | Boya del **tanque elevado** | Abre cuando el tanque está lleno |
| RN | **Relé de nivel** 220 V AC (A1-A2, sondas E1-E2-E3, contactos 11-12-14) | Control de nivel de la cisterna |
| E1 / E2 / E3 | Sondas (electrodos) de la cisterna | Nivel máximo / nivel mínimo / común |
| H1 | Piloto verde | Bomba en marcha |
| H2 | Piloto rojo | Falla (disparo del térmico) |

## Circuito de mando (220 V entre L y N)

```
L ─ QF2 ─ F2 ─┬─ F1 95-96 ─ SA1 ─┬─ (pos. 2) ─ S0 ─┬─ S1 ──────┬───────────┬─ KM1 (A1-A2) ─┐
              │                  │                  └─ KM1 13-14 ┘           └─ H1 verde ────┤
              │                  └─ (pos. 3) ─┬─ B1 tanque ─ RN 11-14 ──────┘                │
              │                               └─ RN (A1-A2) bobina del relé de nivel ───────┤
              └─ F1 97-98 ─ H2 rojo ─────────────────────────────────────────────────────────┤
N ─ QF2 ─ F2 ─────────────────────────────────────────────────────────────────────────────── ┘
```

## Funcionamiento

### Posición 1 – APAGADO
Nada se alimenta: ni la bomba ni el relé de nivel.

### Posición 2 – MANUAL
S1 arranca, KM1 13-14 retiene y S0 para. El relé de nivel **no** se alimenta en manual.

### Posición 3 – AUTOMÁTICO (sin retención)
- El selector alimenta **directo A1** del relé de nivel RN (A2 va al neutro) y el relé queda en servicio.
- El contacto **RN 11-14** va en serie con la boya del tanque **B1** hacia la bobina de KM1.
- La bomba funciona solo si **el tanque pide agua (B1 cerrada)** y **la cisterna tiene agua
  (RN 11-14 cerrado)**.

| Tanque elevado (B1) | Cisterna (relé de nivel) | Bomba |
|---|---|---|
| Bajo → B1 cerrada | Con agua → RN 11-14 cerrado | **Funciona** |
| Lleno → B1 abierta | Con agua | Parada |
| Bajo | Sin agua → RN 11-14 abierto | Parada (protección contra marcha en seco) |

## Relé de nivel: conexión y funcionamiento

En el esquema solo aparecen la **bobina A1-A2** y el **contacto 11-14** del relé de nivel. Las sondas
se conectan aparte, directamente en los bornes del relé.

| Borne del relé | Se conecta a |
|---|---|
| **A1** | Salida de SA1 posición 3 (AUTOMÁTICO), 220 V |
| **A2** | Neutro del mando |
| **E1** | Sonda de **nivel máximo** en la cisterna |
| **E2** | Sonda de **nivel mínimo** en la cisterna |
| **E3** | Sonda **común** (la más baja, o la carcasa metálica del tanque) |
| **11-14** | Contacto NA en serie con B1 hacia la bobina de KM1 |

> ⚠️ **E1, E2 y E3 van solo a las sondas.** Nunca se les conecta la salida del selector ni ningún
> cable de 220 V: el relé alimenta las sondas con su propia tensión interna baja. Llevar 220 V a
> esos bornes quema el relé.

**Funcionamiento** (relé de nivel en modo vaciado, protección contra marcha en seco):

1. Al poner SA1 en **3 AUTOMÁTICO**, A1-A2 recibe 220 V y el relé empieza a vigilar las sondas.
2. Cuando el agua de la cisterna toca **E1 (máximo)**, el relé **cierra 11-14** y la bomba puede
   arrancar (si B1 está cerrada).
3. Mientras la bomba saca agua, el nivel baja de E1 pero sigue tocando **E2 (mínimo)**: el relé
   **mantiene 11-14 cerrado**.
4. Cuando el agua baja de **E2**, el relé **abre 11-14** y la bomba para antes de trabajar en seco.
5. No vuelve a cerrar hasta que el agua llega otra vez a **E1**. La diferencia entre E1 y E2 evita
   que la bomba arranque y pare seguido.
6. En las posiciones 1 y 2 el relé de nivel no recibe tensión y 11-14 queda abierto.

### Señalización
- **H1 verde**: en paralelo con KM1, encendido con la bomba en marcha.
- **H2 rojo**: a través de F1 97-98, solo con falla del térmico.

## Cómo simularlo en CADe_SIMU

1. Abrir el `.cad` y pulsar ▶.
2. Cerrar **QF1** y **QF2** con un clic.
3. Clic en **SA1** para cambiar de posición (I → II → III).
4. **Manual**: S1 marcha, S0 paro.
5. **Automático**: se energiza la bobina del relé de nivel RN, cierra 11-14 y arranca la bomba.
   Clic en **B1** = tanque lleno. (CADe_SIMU no simula sondas: en la simulación RN 11-14 se cierra
   en cuanto la bobina recibe tensión, como si la cisterna tuviera agua.)
6. **Falla**: clic en el relé térmico F1 del circuito de potencia.

Pruebas hechas en la simulación:

- [x] Manual: marcha, autorretención y paro; RN no se energiza.
- [x] Automático: al seleccionar la posición 3, SA1 alimenta directo A1, cierra RN 11-14 y arranca la bomba.
- [x] Automático: tanque lleno (B1 abierta) → la bomba para.
- [x] Falla del térmico: KM1 cae, el verde se apaga y se enciende solo el rojo.

## Derechos

Esquema y documentación © yashburga. El archivo `.cad` y el script se entregan solo con
autorización del autor.
