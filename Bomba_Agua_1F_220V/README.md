# Bomba de agua monofásica 220 V – Arranque directo con selector 1-2-3

Esquema eléctrico para **CADe_SIMU V4.2** de una electrobomba monofásica de 220 V que llena un
**tanque elevado** desde una **cisterna**. Tiene un selector de tres posiciones
(**1 APAGADO / 2 MANUAL / 3 AUTOMÁTICO**), funcionamiento automático con **dos boyas**
y pilotos de señalización **verde (marcha)** y **rojo (falla)**.

![Esquema eléctrico](esquema.png)

## Archivos

| Archivo | Disponibilidad |
|---|---|
| [`esquema.png`](esquema.png) | Público: imagen del esquema exportada desde CADe_SIMU |
| `Bomba_Agua_1F_220V.cad` | **Bajo autorización**: esquema listo para abrir y simular en CADe_SIMU |
| `generar_bomba_1f.py` | **Bajo autorización**: script que genera el `.cad` |

> **¿Quieres el archivo `.cad` para simularlo?**
> El archivo de CADe_SIMU no es de descarga libre. Pídelo abriendo un
> [Issue en este repositorio](../../issues/new?title=Solicitud%20de%20acceso%20al%20.cad%20-%20Bomba%20de%20agua%201F)
> con tu usuario de GitHub, y el autor te dará acceso al repositorio privado donde está.

## Lista de materiales

| Código | Elemento | Función |
|---|---|---|
| X1 | Bornera L – N | Entrada de red 220 V para potencia |
| PE | Borne de tierra | Puesta a tierra del motor |
| QF1 | Interruptor termomagnético | Protección del circuito de potencia |
| KM1 | Contactor, bobina 220 V AC | Maniobra de la bomba |
| F1 | Relé térmico (95-96 NC, 97-98 NA) | Protección por sobrecarga del motor |
| M1 | Motor monofásico (bomba) | Electrobomba de agua |
| X2 | Bornera L – N | Entrada de red 220 V para mando |
| QF2 | Llave termomagnética **bipolar** (L y N) | Corte y protección del circuito de mando |
| F2 | Portafusibles **bipolar** (L y N) | Fusibles del circuito de mando |
| SA1 | Selector de 3 posiciones (I-II-III) | 1 Apagado / 2 Manual / 3 Automático |
| S0 | Pulsador NC (rojo) | Paro en modo manual |
| S1 | Pulsador NA (verde) | Marcha en modo manual |
| B1 | Boya / flotador del **tanque elevado** | Abre cuando el tanque está lleno |
| B2 | Boya / flotador de la **cisterna** | Abre cuando la cisterna se queda sin agua |
| H1 | Piloto **verde** | Bomba en marcha |
| H2 | Piloto **rojo** | Falla (disparo del relé térmico) |

## Circuito de potencia

```
L ─ QF1 ─ KM1 (1-2) ─ F1 (1-2) ─ U1 ┐
                                    M1 (bomba 1~)
N ─ QF1 ─ KM1 (5-6) ─ F1 (5-6) ─ V1 ┘
PE ─────────────────────────────── PE
```

El polo central del relé térmico va puenteado en serie para que el bimetal de los tres polos
reciba corriente, que es lo habitual al usar un térmico trifásico con un motor monofásico.

## Circuito de mando (220 V entre L y N)

```
L ─ QF2 ─ F2 ─┬─ F1 95-96 ─ SA1 ─┬─ (pos. 2 MANUAL) ─ S0 ─┬─ S1 ──────┬─┬─ KM1 (A1-A2) ─┐
              │                  │                        └─ KM1 13-14 ┘ └─ H1 verde ────┤
              │                  └─ (pos. 3 AUTO) ─ B1 tanque ─ B2 cisterna ┘            │
              └─ F1 97-98 ─ H2 rojo ───────────────────────────────────────────────────── ┤
N ─ QF2 ─ F2 ───────────────────────────────────────────────────────────────────────────── ┘
```

- **QF2 bipolar + fusibles F2 en L y N**: al abrir la llave se cortan la fase y el neutro del
  mando, y cada línea tiene su propio fusible.
- **F1 95-96** (NC) va en serie con todo el mando: si dispara el térmico, la bomba se para en
  cualquier modo.

## Funcionamiento

### Posición 1 – APAGADO
El selector no alimenta ninguna rama y la bomba no puede arrancar.

### Posición 2 – MANUAL
- **S1 (marcha)** energiza la bobina de KM1.
- El contacto auxiliar **KM1 13-14** queda en paralelo con S1 y la mantiene enganchada (**autorretención**).
- **S0 (paro)** corta la retención y detiene la bomba.

### Posición 3 – AUTOMÁTICO (dos boyas en serie, **sin retención**)
| Tanque elevado (B1) | Cisterna (B2) | Bomba |
|---|---|---|
| Bajo → B1 cerrada | Con agua → B2 cerrada | **Funciona** |
| Lleno → B1 abierta | Con agua | Parada |
| Bajo | Sin agua → B2 abierta | Parada (protección contra marcha en seco) |

La diferencia de nivel entre arranque y parada la da la propia boya del tanque, así que no se usa
contacto de retención. En cuanto el tanque baja, la bomba vuelve a arrancar sola.

### Señalización
- **H1 verde**: en paralelo con la bobina de KM1, encendido mientras la bomba trabaja.
- **H2 rojo**: alimentado a través de **F1 97-98** (NA), se enciende **solo cuando hay falla**
  (disparo del relé térmico). Con el térmico disparado, KM1 cae y el verde se apaga.

## Cómo simularlo en CADe_SIMU

1. Abrir `Bomba_Agua_1F_220V.cad` (se entrega bajo autorización) en CADe_SIMU V4.2.
2. Pulsar ▶ (simulación).
3. Hacer clic en **QF1** y **QF2** para cerrarlos.
4. Hacer clic en **SA1** para cambiar de posición (I → II → III).
5. **Manual**: clic en S1 para arrancar y en S0 para parar.
6. **Automático**: clic en B1 (tanque lleno) o en B2 (cisterna vacía) para abrir la boya.
7. **Falla**: clic en el relé térmico F1 del circuito de potencia: se apaga el verde y se enciende el rojo.

Pruebas hechas en la simulación:

- [x] Manual: marcha, autorretención y paro.
- [x] Automático: arranca con las dos boyas cerradas, para con el tanque lleno y vuelve a arrancar solo.
- [x] Automático: para cuando la cisterna se queda sin agua.
- [x] Falla del térmico: KM1 cae, el verde se apaga y se enciende solo el rojo.
- [x] Mando alimentado a través de la llave bipolar y los fusibles en L y N.

## Derechos

Esquema y documentación © yashburga. Puedes consultar la documentación y la imagen del
esquema. El archivo `.cad` y el script se entregan solo con autorización del autor.
