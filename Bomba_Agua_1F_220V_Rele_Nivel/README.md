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
              │                               └─ RN A1 ══ relé de nivel ══ A2 ──────────────┤
              │                                         E1 E2 E3 → sondas (baja tensión interna)

              └─ F1 97-98 ─ H2 rojo ─────────────────────────────────────────────────────────┤
N ─ QF2 ─ F2 ─────────────────────────────────────────────────────────────────────────────── ┘
```

## Funcionamiento

### Posición 1 – APAGADO
Nada se alimenta: ni la bomba ni el relé de nivel.

### Posición 2 – MANUAL
S1 arranca, KM1 13-14 retiene y S0 para. El relé de nivel **no** se alimenta en manual.

### Posición 3 – AUTOMÁTICO (sin retención)
Al pasar a automático se alimenta A1-A2 y el relé de nivel queda en servicio. Su lógica con las
sondas es la de un relé de nivel de vaciado (protección contra marcha en seco):

- El agua llega a **E1 (máximo)** → el relé **cierra 11-14**.
- El agua baja de E1 pero sigue tocando **E2 (mínimo)** → **se mantiene** cerrado.
- El agua baja de **E2** → **abre 11-14** y la bomba para.
- Vuelve a cerrar solo cuando el agua llega otra vez a E1. Esta histéresis evita que la bomba
  arranque y pare seguido.

| Tanque elevado (B1) | Cisterna (relé de nivel) | Bomba |
|---|---|---|
| Bajo → B1 cerrada | Con agua → RN 11-14 cerrado | **Funciona** |
| Lleno → B1 abierta | Con agua | Parada |
| Bajo | Sin agua → RN 11-14 abierto | Parada (protección contra marcha en seco) |

### Cómo se representa en CADe_SIMU
CADe_SIMU no tiene un relé de nivel, así que en el esquema se dibuja su **circuito interno
equivalente** (solo para poder simularlo):

| Elemento del esquema | Qué representa |
|---|---|
| RNA (A1-A2) | Alimentación del relé de nivel, directa desde SA1 posición 3 |
| RNA 13-14 | Tensión interna que el relé aplica a las sondas (en el relé real es baja tensión) |
| SN1 (E3-E1) | Agua tocando la sonda de **máximo** E1 |
| SN2 (E3-E2) | Agua tocando la sonda de **mínimo** E2 |
| RN 13-14 | Mantenimiento interno (histéresis entre E1 y E2) |
| RN (bobina) + RN 11-14 | Relé de salida del relé de nivel |

En la instalación real solo se cablean los bornes A1, A2, E1, E2, E3, 11 y 14 del relé.

### Señalización
- **H1 verde**: en paralelo con KM1, encendido con la bomba en marcha.
- **H2 rojo**: a través de F1 97-98, solo con falla del térmico.

## Cómo simularlo en CADe_SIMU

1. Abrir el `.cad` y pulsar ▶.
2. Cerrar **QF1** y **QF2** con un clic.
3. Clic en **SA1** para cambiar de posición (I → II → III).
4. **Manual**: S1 marcha, S0 paro.
5. **Automático**: se energiza el relé de nivel y arranca la bomba. Clic en **SN1** = el agua baja
   de E1; clic en **SN2** = el agua baja de E2; clic en **B1** = tanque lleno.
6. **Falla**: clic en el relé térmico F1 del circuito de potencia.

Pruebas hechas en la simulación:

- [x] Manual: marcha, autorretención y paro; RN no se energiza.
- [x] Automático: al seleccionar la posición 3 se alimenta A1-A2, cierra RN 11-14 y arranca la bomba.
- [x] El agua baja de E1 (SN1 abierto): RN se mantiene por E2 y la bomba sigue.
- [x] El agua baja de E2 (SN2 abierto): RN abre 11-14 y la bomba para.
- [x] El agua sube a E2: RN sigue abierto; sube a E1: RN cierra y la bomba arranca.
- [x] Automático: tanque lleno (B1 abierta) → la bomba para.
- [x] Falla del térmico: KM1 cae, el verde se apaga y se enciende solo el rojo.

## Derechos

Esquema y documentación © yashburga. El archivo `.cad` y el script se entregan solo con
autorización del autor.
