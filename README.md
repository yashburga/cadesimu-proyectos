# Proyectos CADe_SIMU

Esquemas eléctricos de automatismos industriales para **CADe_SIMU V4.2**, documentados y probados en la simulación.

| Proyecto | Descripción |
|---|---|
| [Bomba_Agua_1F_220V](Bomba_Agua_1F_220V/) | Arranque directo de electrobomba monofásica 220 V con selector 1-2-3 (apagado / manual / automático), dos boyas (tanque elevado y cisterna), llave bipolar con fusibles en L y N para el mando, y pilotos verde (marcha) y rojo (falla) |
| [Bomba_Agua_1F_220V_Rele_Nivel](Bomba_Agua_1F_220V_Rele_Nivel/) | Variante con **relé de nivel**: en automático la boya de la cisterna se reemplaza por el contacto 11-14 de un relé de nivel con sondas E1-E2-E3; el selector (posición 3) alimenta directo A1 |
| [Control de dos variadores](Control_Dos_Variadores/) | Dos variadores de frecuencia con mando 220 V: contactor general KM1 con emergencia y selector, START/STOP por relés de 8 pines con contacto seco a la entrada 02, y pilotos rojos solo de falla mediante relé intermedio de la salida de relé del variador |
| [Bombas alternadas con dos variadores](Bombas_Alternadas_Variadores/) | Dos bombas con variador que se turnan mediante dos temporizadores: selector 0-MAN-AUT, enclavamiento para que en automático funcione una sola bomba, relevo si falla un variador, lista de componentes y pruebas |

## Acceso a los archivos `.cad`

Aquí se publican la documentación y la imagen de cada esquema. Los archivos `.cad` para
simular en CADe_SIMU están en un repositorio privado y se entregan **solo con autorización**.
Para pedir acceso, abre un [Issue](../../issues/new?title=Solicitud%20de%20acceso%20a%20archivos%20.cad)
indicando tu usuario de GitHub y el proyecto que te interesa.

## Requisitos

- [CADe_SIMU](https://cade-simu.com/) V4.2 para abrir y simular los `.cad`. En Linux funciona con Wine.
