# Bomba de agua monofásica 220 V – Selector 1-2-3 con relé de nivel

Variante del proyecto [Bomba_Agua_1F_220V](../Bomba_Agua_1F_220V/). Es el mismo arranque directo
con selector **1 APAGADO / 2 MANUAL / 3 AUTOMÁTICO**, pero en automático la boya de la cisterna se
sustituye por un **relé de nivel** con sondas (electrodos E1-E2-E3):

- Al poner el selector en **3 AUTOMÁTICO**, se **energiza el relé de nivel RN**.
- El contacto **RN 11-14** (NA) va en serie con la boya del tanque elevado **B1**.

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
| RN | **Relé de nivel** 220 V AC (bobina A1-A2, contacto 11-14) | Control de nivel de la cisterna |
| SN | Sondas de la cisterna (E1-E2-E3) | Detectan si hay agua |
| H1 | Piloto verde | Bomba en marcha |
| H2 | Piloto rojo | Falla (disparo del térmico) |

## Circuito de mando (220 V entre L y N)

```
L ─ QF2 ─ F2 ─┬─ F1 95-96 ─ SA1 ─┬─ (pos. 2) ─ S0 ─┬─ S1 ──────┬───────────┬─ KM1 (A1-A2) ─┐
              │                  │                  └─ KM1 13-14 ┘           └─ H1 verde ────┤
              │                  └─ (pos. 3) ─┬─ B1 tanque ─ RN 11-14 ──────┘                │
              │                               └─ SN sondas ─ RN (A1-A2) ────────────────────┤
              └─ F1 97-98 ─ H2 rojo ─────────────────────────────────────────────────────────┤
N ─ QF2 ─ F2 ─────────────────────────────────────────────────────────────────────────────── ┘
```

## Funcionamiento

### Posición 1 – APAGADO
Nada se alimenta: ni la bomba ni el relé de nivel.

### Posición 2 – MANUAL
S1 arranca, KM1 13-14 retiene y S0 para. El relé de nivel **no** se alimenta en manual.

### Posición 3 – AUTOMÁTICO (sin retención)
Al pasar a automático se energiza el relé de nivel RN. Mientras las sondas detectan agua, cierra
su contacto 11-14.

| Tanque elevado (B1) | Cisterna (relé de nivel) | Bomba |
|---|---|---|
| Bajo → B1 cerrada | Con agua → RN 11-14 cerrado | **Funciona** |
| Lleno → B1 abierta | Con agua | Parada |
| Bajo | Sin agua → RN 11-14 abierto | Parada (protección contra marcha en seco) |

> En CADe_SIMU las sondas se representan con un contacto SN en serie con la bobina de RN: cerrado
> hay agua y abierto la cisterna está seca. En un relé de nivel real, los electrodos E1-E2-E3 van a
> los bornes de sondas del relé y la alimentación A1-A2 sale de la posición 3 del selector.

### Señalización
- **H1 verde**: en paralelo con KM1, encendido con la bomba en marcha.
- **H2 rojo**: a través de F1 97-98, solo con falla del térmico.

## Cómo simularlo en CADe_SIMU

1. Abrir el `.cad` y pulsar ▶.
2. Cerrar **QF1** y **QF2** con un clic.
3. Clic en **SA1** para cambiar de posición (I → II → III).
4. **Manual**: S1 marcha, S0 paro.
5. **Automático**: RN se energiza y arranca la bomba. Clic en **SN** = cisterna seca; clic en **B1** = tanque lleno.
6. **Falla**: clic en el relé térmico F1 del circuito de potencia.

Pruebas hechas en la simulación:

- [x] Manual: marcha, autorretención y paro; RN no se energiza.
- [x] Automático: al seleccionar la posición 3 se energiza RN, cierra 11-14 y arranca la bomba.
- [x] Automático: cisterna seca (SN abierto) → RN cae y la bomba para.
- [x] Automático: tanque lleno (B1 abierta) → la bomba para y RN sigue energizado.
- [x] Falla del térmico: KM1 cae, el verde se apaga y se enciende solo el rojo.

## Derechos

Esquema y documentación © yashburga. El archivo `.cad` y el script se entregan solo con
autorización del autor.
