# Fish Audio precios: cuánto cuesta cada plan, cuántos minutos incluye y cuándo la API sale más barata (tabla comparativa)

Fish Audio cuesta 0 USD en el plan Free, 15 USD al mes en Plus, 100 USD en Pro y 999 USD en Max; pagando el año completo, Plus baja a 11 USD al mes (132 USD al año), Pro a 75 USD (900 USD) y Max a 749 USD (8.988 USD). Para alguien que publica vídeo, podcast o cursos y necesita licencia comercial, Plus anual a 132 USD con 200 minutos mensuales cubre la mayoría de los casos. Lo que sigue son las cuentas que la página de precios no hace: el coste real por minuto, cuándo la API sale bastante más barata que cualquier plan y cuatro límites que solo aparecen en el FAQ y en los términos de servicio.

> **Resumen para decidir rápido:** uso personal por debajo de 7 minutos al mes → Free (0 USD). Uso comercial normal, hasta 200 minutos → Plus anual (132 USD/año). Tres personas o guiones de hasta 30.000 caracteres → Pro anual (900 USD/año). Diez personas o más de 1.620 minutos → Max anual (8.988 USD/año). Si escribes código, la API se paga aparte y suele salir mucho más barata.
>
> 👉 [Ver los planes de Fish Audio y comparar el precio anual](https://fish.audio/plan?fpr=updths)

## Todos los planes de Fish Audio, con precio mensual y anual

Los cinco niveles que muestra hoy la página de precios, sin omitir ninguno. El Enterprise no publica tarifa y se negocia con el equipo de ventas.

| Plan | Mensual | Anual (mes / total) | Créditos y minutos al mes | Qué añade | Contratar |
| --- | --- | --- | --- | --- | --- |
| Free | 0 USD | 0 USD | 8.000 créditos · hasta 7 min | 500 caracteres por generación, 3 espacios de voces públicas, velocidad estándar | [Empezar gratis](https://fish.audio/plan?fpr=updths) |
| Plus | 15 USD | 11 USD / 132 USD | 250.000 créditos · hasta 200 min | 15.000 caracteres, voces públicas ilimitadas + 10 privadas, 1 voz profesional, Voice Design, prioridad en los modelos nuevos, licencia comercial | [Ver el plan Plus](https://fish.audio/plan?fpr=updths) |
| Pro | 100 USD | 75 USD / 900 USD | 2.000.000 créditos · hasta 1.620 min | 3 puestos de equipo, 30.000 caracteres, voces ilimitadas, 5 voces profesionales | [Ver el plan Pro](https://fish.audio/plan?fpr=updths) |
| Max | 999 USD | 749 USD / 8.988 USD | 25.000.000 créditos · hasta 20.000 min | 10 puestos de equipo, 15 voces profesionales | [Ver el plan Max](https://fish.audio/plan?fpr=updths) |
| Enterprise | No publicado | No publicado | No publicado | VPC propio, on-premise, air-gapped, SOC 2, retención cero de datos | [Consultar Enterprise](https://fish.audio/plan?fpr=updths) |

Dos detalles de la facturación anual: el descuento se anuncia como "3 meses de descuento" y equivale a pagar los 12 meses de una vez, con un ahorro mínimo del 25 % frente al mensual. Puedes cambiar entre mensual y anual cuando quieras; el cambio entra en vigor en el siguiente ciclo de facturación, no de inmediato.

## Qué incluye cada plan en la práctica

**Free** sirve para probar el motor, no para mantener un canal. Los 8.000 créditos dan unos 7 minutos de voz al mes, con un techo de 500 caracteres por generación, lo que en la práctica son dos o tres párrafos cortos. Solo permite 3 espacios de voces públicas y velocidad estándar.

**Plus** es donde aterriza la mayoría de creadores individuales. Los 250.000 créditos cubren 200 minutos, el límite por generación sube a 15.000 caracteres (guiones de varios minutos de una sola pasada), y entran la licencia comercial, Voice Design, la prioridad en los modelos más recientes y 1 voz profesional. Es el plan marcado como "Most Popular" en la página.

**Pro** no destaca por el precio del minuto, que solo baja de 0,075 a 0,062 USD frente a Plus. Lo que compras son los 3 puestos de equipo, los 30.000 caracteres por generación y las 5 voces profesionales. Si trabajas solo y no haces guiones largos, ese salto de 132 a 900 USD al año no se justifica por minutos.

**Max** tiene sentido con diez personas dentro o con más de 1.620 minutos al mes. Repartido entre los 10 puestos, sale a 74,90 USD por persona al mes, pero solo si de verdad se sientan diez.

**Enterprise** no aparece con cifras en la página. Las comparativas publicadas hablan de una cuota de plataforma única desde 10.000 USD más un mínimo mensual de 10.000 USD, con compromiso de 12 meses, y de despliegue en VPC propia, on-premise, air-gapped o nube soberana. Es un contrato de compliance, no un plan de creador.

## Cuánto cuesta un minuto de voz, con la cuenta hecha

El FAQ oficial explica la conversión: 1 crédito equivale a 1 byte UTF-8 de texto y un minuto de voz en inglés ronda los 1.250 bytes. Es decir, unos 1.250 créditos por minuto. Con esa base, y suponiendo que agotas la cuota entera, el precio por minuto queda así:

| Plan | Por minuto (mensual) | Por minuto (anual) |
| --- | --- | --- |
| Plus | 0,075 USD | 0,055 USD |
| Pro | 0,062 USD | 0,046 USD |
| Max | 0,050 USD | 0,0375 USD |

Son valores aritméticos, no mediciones: si usas 60 de los 200 minutos de Plus, el minuto real que has consumido te sale a 0,18 USD, porque los otros 140 se pierden. Los créditos se reponen cada mes en la fecha de facturación y no se acumulan; la propia página avisa de que los minutos no utilizados no pasan al mes siguiente.

Hay un matiz que afecta a quien trabaja en español. En UTF-8, las vocales acentuadas y la ñ ocupan 2 bytes, así que un texto en español gasta algo más de byte por carácter que el mismo texto en inglés. El resultado probable es que tus minutos reales sean algo menos de los que indica la tabla. La página no publica una medición para español, así que tómalo como una precaución al calcular, no como una cifra cerrada.

## La API cuesta una fracción de lo que cuesta el plan

La API se factura aparte de la suscripción, sin mínimo mensual, a 15 USD por millón de bytes UTF-8 en el modelo recomendado `s3-pro`. La documentación traduce esa cifra: un millón de bytes son unas 180.000 palabras en inglés o unas 12 horas de voz, lo que deja el coste en torno a 1,25 USD por hora, unos 0,0208 USD por minuto.

Comparado con los planes, la diferencia es grande en cualquier volumen:

- 1.000 minutos al mes: Pro anual cuesta 75 USD al mes; la misma cantidad por API sale alrededor de 20,80 USD.
- 6.000 minutos al mes: Max anual cuesta 749 USD al mes; por API, unos 124,80 USD.

La conclusión práctica es que el plan no te vende minutos baratos, te vende la aplicación web, los puestos de equipo, los espacios de voz y Voice Design integrado. Si vas a generar voz desde tu propio producto y sabes montarlo, la API gana en casi todos los escenarios.

Hay un modelo gratuito, `s3-pro-free`, a 0 USD por millón de bytes, pero bajo fair use y limitado a pruebas, prototipos y desarrollo: no admite `latency: "low"` y no está pensado para producción.

Fechas que conviene apuntar si vas por la API:

- **Drama 3** está a 10 USD por millón de bytes (en lugar de 50 USD) hasta el 15 de diciembre de 2026 a las 00:00 PT, 08:00 UTC.
- **`s1` se retira el 31 de diciembre de 2026.** Después de esa fecha, las peticiones que lo especifiquen se sirven con `s3-pro` y se facturan igual.
- **Transcripción:** `transcribe-2-pro` está a 0,06 USD por hora de audio hasta el 31 de diciembre de 2026; luego vuelve a 0,16 USD. `transcribe-stream-2` está a 0,12 USD por hora de sesión hasta la misma fecha, y después 0,26 USD.

Los límites de concurrencia dependen del plan de desarrollador, no del plan de la aplicación: 5 peticiones simultáneas en pago por uso, 10 con Starter (20 USD/mes), 15 con Growth (100 USD/mes) y 50 con Scale (500 USD/mes). La cuota mensual de esos planes se convierte en crédito de suscripción del mismo importe, se consume antes que tu saldo de API y dura el ciclo en curso más dos. Recargar saldo no sube la concurrencia, y al llegar al límite la API devuelve un 429 sin cabecera `Retry-After`.

👉 [Calcular la API antes de decidir si necesitas un plan](https://fish.audio/developers/?fpr=updths)

## Cuatro letras pequeñas que cambian la decisión

**1. Los créditos no se acumulan.** Se reinician cada ciclo. Si produces 60 minutos al mes con Plus, estás pagando por 140 que desaparecen. Ajusta el plan a tu mes más cargado, no al más flojo.

**2. No hay ampliación de puestos.** Pro incluye 3 y Max incluye 10, y la página de precios no publica ningún precio de asiento adicional. Si entra una cuarta persona en Pro, la única vía que muestra la página es saltar a Max: de 75 a 749 USD al mes en anual.

**3. El reembolso está en disputa.** La tarjeta de Pro promete 7 días de garantía de devolución. Los términos de servicio dicen que las cantidades ya pagadas no se reembolsan salvo que el acuerdo lo prevea expresamente, y el centro de ayuda califica todas las compras como no reembolsables, incluidos los errores de compra, con una comisión de gestión de alrededor del 15 % cuando el caso pasa a revisión. Antes de pagar 900 USD, pide por escrito qué se aplica.

**4. La licencia comercial de Free se contradice.** La tarjeta del plan Free incluye "Commercial use" en su lista de funciones, mientras el FAQ de la misma página y el centro de ayuda dicen que los usuarios gratuitos solo pueden usar el contenido en proyectos personales y no comerciales. Si vas a monetizar algo generado con Free, confirma la licencia con soporte y guarda la respuesta.

A eso se suman dos cosas que no están en la tabla: la página no aclara si los precios incluyen impuestos, y los términos permiten a Fish Audio usar contenido y datos de uso para entrenar modelos, con la salvedad de que las peticiones al modelo gratuito pueden usarse para mejorar el modelo. La retención cero de datos es una función de Enterprise.

👉 [Revisar los planes y las condiciones antes de pagar](https://fish.audio/plan?fpr=updths)

## Quién no debería pagar un plan

Si publicas menos de 7 minutos al mes y no monetizas, Free es suficiente y no hay motivo para subir. Si sabes programar y tu volumen es alto, la API a 15 USD por millón de bytes deja los planes en mal lugar para producción propia. Y si lo que necesitas es despliegue privado o cumplimiento tipo SOC 2, el camino es Enterprise, no Max: Max da puestos y minutos, no aislamiento de datos.

## Preguntas frecuentes

**¿Cuánto cuesta Fish Audio al mes?**
Depende del plan: 0 USD (Free), 15 USD (Plus), 100 USD (Pro) o 999 USD (Max) en facturación mensual. En anual, 11, 75 y 749 USD al mes respectivamente, pagando el año completo.

**¿Hay plan gratis?**
Sí, sin tarjeta: 8.000 créditos al mes, unos 7 minutos de generación, 500 caracteres por generación y 3 espacios de voces públicas.

**¿Los créditos se acumulan de un mes a otro?**
No. Se reponen y se reinician en cada ciclo de facturación, y los minutos no usados se pierden.

**¿Puedo usar el plan Free comercialmente?**
La página se contradice: la tarjeta del plan lista uso comercial, pero el FAQ y el centro de ayuda lo limitan a proyectos personales no comerciales. Confírmalo con soporte antes de publicar nada monetizado.

**¿La API está incluida en el plan?**
No. Se factura aparte, por uso, y no requiere suscripción. Los planes de desarrollador (Starter, Growth, Scale) solo cambian el límite de peticiones simultáneas.

**¿Hay devolución?**
La tarjeta de Pro anuncia 7 días de garantía, mientras los términos y el centro de ayuda describen las compras como no reembolsables. Pide confirmación por escrito antes de contratar el plan anual.

## La regla, un perfil por línea

Hasta 7 minutos al mes y sin ánimo comercial: Free. Hasta 200 minutos con uso comercial: Plus anual, 132 USD. Tres personas o guiones de 30.000 caracteres: Pro anual, 900 USD. Diez personas o más de 1.620 minutos: Max anual, 8.988 USD. Código en producción: API `s3-pro`, sin plan.

Antes de introducir la tarjeta, confirma tres cosas: si el precio lleva impuestos, si puedes emitir factura con tus datos fiscales y qué cubre exactamente la licencia comercial en el plan que elijas. Y si vas a clonar una voz, hazlo solo con la tuya o con permiso explícito del titular.

👉 [Abrir la página de precios y elegir el plan que te toca](https://fish.audio/plan?fpr=updths)
