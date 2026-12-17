---
title: 'Qué es la paridad tarifaria hotelera y cómo comprobarla'
image: 'https://raw.githubusercontent.com/lgzarturo/arthurolg-blog-posts/refs/heads/main/articles/images/paridad-tarifaria-hotelera-como-comprobarla.svg'
description: 'Comprueba la paridad tarifaria hotelera con un ejemplo en MXN: compara el total de la estancia, impuestos, cargos y condiciones entre la web del hotel y una OTA.'
author: 'Arturo López'
date: '2026-12-17'
label: 'Marketing'
---

Un hotel muestra 4,000 MXN en su web y una agencia de viajes en línea muestra 4,300 MXN. La diferencia aparente es de 300 pesos. Pero si una opción cobra una cuota obligatoria al llegar y la otra no, esa resta no te dice cuánto ahorra el huésped. Y si una oferta permite cancelar y la otra no, quizá ni siquiera estás comparando lo mismo.

## Qué significa paridad tarifaria hotelera

Para una revisión operativa, **hay paridad tarifaria cuando dos canales muestran el mismo precio total por una oferta equivalente**, en el mismo momento y para el mismo público. El canal directo es la web del hotel; una OTA es una agencia de viajes en línea. La comparación tiene sentido cuando se mantienen constantes las fechas, la ocupación, la habitación y las condiciones de reserva. Esta guía trata de comprobar lo que ve el huésped, no de interpretar acuerdos entre canales.

La documentación de [precios de Google Hotels](https://developers.google.com/hotels/hotel-prices/dev-guide/updating-prices?hl=es-419) distingue tarifa base, impuestos y cargos para el itinerario. Sus [especificaciones ARI](https://developers.google.com/hotels/hotel-prices/dev-guide/ari-rate-message) también contemplan cargos obligatorios que pueden pagarse en el hotel. Es una referencia técnica para esas integraciones y un recordatorio útil al revisar el precio final.

## Qué debes igualar antes de comparar

| Campo | Qué comprobar |
| --- | --- |
| Estancia y ocupación | Mismo hotel, entrada y salida, número de habitaciones, adultos y menores; edades si afectan el precio. |
| Habitación y plan | Misma categoría real, régimen de alimentos e inclusiones. Si los nombres no coinciden, revisa las características. |
| Condiciones | Misma ventana de cancelación, hora límite, penalización y momento de cobro. |
| Elegibilidad | Misma moneda, mercado y segmento. Compara público con público; registra por separado tarifas de socio, app o cupón. |
| Precio final | Total por toda la estancia, incluidos impuestos y cargos obligatorios, aunque una parte se pague en el hotel. No sumes conceptos ya incluidos. |

Si no puedes confirmar una condición o un cargo, deja el resultado **pendiente de verificación**. Si tienes la certeza de que una condición difiere, marca la oferta **no comparable**. Conviene conservar ambos estados separados de los resultados con diferencia de precio.

## Ejemplo: de 300 a 98 pesos de diferencia

Hotel, ofertas e importes ficticios. Supongamos dos noches, dos adultos, habitación estándar, sin desayuno y con las mismas condiciones de pago y cancelación. Los importes son en MXN por la estancia completa; no representan una tasa de impuestos aplicable en un destino real.

| Concepto | Web del hotel | OTA |
| --- | ---: | ---: |
| Tarifa base | 4,000 MXN | 4,300 MXN |
| Impuestos del ejemplo | 640 MXN | 688 MXN |
| Cuota obligatoria pagadera en el hotel | 250 MXN | 0 MXN |
| **Total de la estancia** | **4,890 MXN** | **4,988 MXN** |

La OTA cuesta **98 MXN más**, aproximadamente **2.0 %** respecto al canal directo: `(4,988 − 4,890) ÷ 4,890 × 100`. No hay paridad exacta; el canal directo es más barato en esta observación. Si el equipo aplica un margen operativo para evitar alertas por redondeos, conviene fijarlo de antemano y mostrar también la diferencia sin ese filtro.

Ahora aparece una segunda oferta de la OTA a **4,700 MXN**, pero es no reembolsable y la directa permite cancelar. Aunque sea menor, **no es comparable** con la primera tarifa. Para medir esa segunda oferta, buscaría una tarifa directa no reembolsable con el mismo régimen y las mismas condiciones de pago.

## Cómo comprobarla sin hacer una reserva

1. **Fija el escenario.** Empieza por una fecha y ocupación. Abre el canal directo y la OTA con el mismo mercado, moneda y perfil público, sin cupones ni sesión iniciada. Registra fecha, hora y zona horaria de la consulta.
2. **Avanza hasta ver el desglose.** Hazlo antes de confirmar o pagar. Anota qué se cobra ahora, qué se cobra en el hotel y qué condiciones acompañan cada precio. Si el canal no ofrece la misma habitación o no tiene disponibilidad, regístralo aparte.
3. **Guarda evidencia y emite un resultado.** Conserva URL o captura sin datos personales, total de cada oferta, términos, diferencia en dinero y porcentaje. Clasifica como paridad, directo más barato, OTA más barata, no comparable o pendiente. Una hoja de cálculo basta para empezar.
4. **Repite antes de escalar una discrepancia.** Verifica el mismo escenario en ambos canales y toma otra muestra. Si se confirma, revisa primero si se trata de un cargo omitido, una promoción o una diferencia de producto. Una observación aislada no identifica la causa.

**Regla práctica:** compara lo que una persona realmente tendría que pagar por la misma reserva. Si no puedes demostrar que las ofertas son equivalentes, no conviertas la diferencia en una alerta de precio.

## Siguiente paso

Si quieres llevar esta comprobación a un flujo de ingeniería, en mi [caso de estudio de producto hotelero](https://lgzarturo.com/casos-de-estudio/revenatium/) muestro cómo encaja el análisis tarifario en el canal directo y una demostración con datos sintéticos.
