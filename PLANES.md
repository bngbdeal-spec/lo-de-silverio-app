# Planes a futuro (ideas anotadas, todavía no implementadas)

## Plan "solo delivery" (locales chicos sin mozo/mesas)

Idea de Nahuel (11/12/2026): ofrecer un plan más chico y más barato para
restaurantes chicos que solo hacen pedidos de delivery (pizzerías,
rotiserías, etc.) y que hoy reciben pedidos por WhatsApp a mano.

**Qué incluiría:**
- Solo la app de cliente para delivery (registro, puntos, cupones) +
  el panel de pedidos de delivery + la cocina.
- **Sin** mozo, sin mesas, sin NFC (se saca todo lo que no aplica a un
  local sin atención en mesa).
- El local comparte un link (en redes, WhatsApp, etc.) con sus clientes:
  "Entrá acá, registrate, sumá puntos y pedí".
- Botón de WhatsApp flotante en la app de delivery para consultas directas
  si el cliente se traba con algo (ya implementado, ver abajo).

**Para pensar más adelante:**
- Hoy no hay cobro online: el cliente elige efectivo/tarjeta y, si es
  efectivo, dice con cuánto paga (para que el delivery lleve el cambio).
  Para un local 100% delivery, en algún momento puede convenir sumar un
  medio de pago en línea (Mercado Pago u otro) en vez de cobrar en la
  puerta.
- Cómo se vende/empaqueta este plan más chico frente al plan completo
  (con mesas, mozo y NFC) dentro de la plataforma multi-local ("Pediak").

## Botón de WhatsApp en delivery.html

Implementado el 11/12/2026: botón flotante circular (ícono de WhatsApp,
abajo a la derecha) en `delivery.html`, siempre visible. Al tocarlo abre
WhatsApp (o wa.me en el navegador) con un mensaje precargado.

**Importante:** el número está hardcodeado como placeholder
(`WHATSAPP_NUMERO_LOCAL` en el script de `delivery.html`, justo debajo de
`RESTAURANTE_ID`). Hay que cambiarlo por el número real del local antes de
usarlo en producción (formato: código de país + número, sin espacios ni
signos, ej: `59899123456`).

El botón queda **solo en `delivery.html`** (la app de pedidos a domicilio).
No va en `cliente-mesa.html` (ahí el cliente tiene al mozo), ni en la
pantalla de registro. Si en algún momento se quiere sumar ahí también,
queda como posible extra, pero no está pedido.

---

## Roadmap grande: plataforma multi-local ("Pediak")

Charlado el 11/12/2026. Esto es lo que falta para poder vender el sistema
a varios locales (no solo "Lo de Silverio"), con Nahuel como dueño de la
plataforma cobrándole una mensualidad a cada local. **Se arma en este
orden, uno depende del anterior:**

1. **Base de datos multi-local.** Hoy el menú, los colores, etc. están
   escritos directo en el código de cada HTML (sirve para un solo local).
   Hay que mover todo eso a Firestore: menú, paleta, cupones, zona de
   entrega, etc., todo con un campo que diga de qué restaurante es. Así
   un mismo archivo HTML sirve para cualquier local, solo cambia el dato.
2. **Login por rol.** Login real para mozo, cocina, encargado — y un rol
   más arriba: superadministrador (Nahuel). Hoy el "login" de encargado
   es simple; hay que reforzarlo con reglas de seguridad de Firestore que
   impidan que un local toque datos de otro, o cosas que no le
   corresponden (como su propia fecha de vencimiento, ver punto 5).
3. **Panel de superadministrador (solo para Nahuel).** Un panel al que
   solo él entra, con la lista de todos sus clientes (locales). Tocando
   uno, entra a gestionar ese local puntualmente: editar menú (agregar y
   sacar platos, cambiar precios), ver sus pedidos, y activar/suspender
   su servicio.
4. **Alta de un local nuevo.** Desde ese panel, cargar nombre, logo,
   paleta y menú de un local nuevo, y que el sistema le genere
   automáticamente sus links (app de cliente, delivery, paneles de mozo/
   cocina/encargado), con el plan completo o el plan "solo delivery".
5. **Vencimiento / corte por falta de pago.** Cada local tiene guardada
   una fecha de vencimiento de su servicio. El encargado, al entrar a su
   panel, ve un aviso si está por vencer ("tu servicio vence el [fecha]")
   y si ya venció, el panel se bloquea con un cartel de "servicio
   suspendido, contactá a tu proveedor". Nahuel cambia esa fecha desde su
   panel de superadministrador cuando el local le paga — sin tocar
   código. Depende del login por rol (punto 2) para que el propio local
   no pueda tocar su fecha de vencimiento.
6. **Página de presentación / venta.** Sumar el plan "solo delivery" (ver
   arriba) como un servicio más ofrecido ahí, junto al plan completo.

**Nota para Nahuel:** el día que digas "vamos a pasarlo para la web" (o
algo así), avisame y repasamos este roadmap paso a paso desde acá — no
hace falta que vos te acuerdes los detalles de cada charla, quedan
anotados acá.

---

## Costos de hosting / infraestructura (charlado 11/12/2026, por voz)

Números aproximados, no confirmados contra las páginas de precios oficiales
en el momento de anotarlos — repasar antes de decidir en base a esto.

- **Dominio** (`pediak.com`, con k): ~15 USD el primer año, ~18 USD/año las
  renovaciones. Lo que se compra es solo el nombre; el alojamiento lo sigue
  haciendo Netlify. Pendiente: Nahuel lo compra en estos días y avisa para
  conectarlo.
- **Netlify:** los créditos NO se gastan por cada pedido que llega (eso va
  directo a Firebase). Se gastan por publicar versiones nuevas del sitio
  (deploys) y por el tráfico de visitas a la página. Con pocos deploys y ~20
  locales de tráfico normal, probablemente alcance el plan Personal (~9
  USD/mes); con mucho volumen simultáneo podría hacer falta el plan Pro
  (desde ~20 USD/mes). Conviene medir el consumo real de "Lo de Silverio"
  durante un mes antes de decidir para 20 locales.
- **Firebase:** el plan pago es "Blaze", pago por uso (lecturas, escrituras,
  datos movidos) — no tiene cuota fija ni mínimo obligatorio, incluye una
  cuota gratis diaria. Para 1-2 locales probablemente 0-5 USD/mes. Para ~20
  locales, estimado grueso: 20-60 USD/mes según movimiento (estimación más
  incierta de todas, medir con uso real).
- **Estimado total para arrancar:** ~10-15 USD/mes + el dominio una vez al
  año. Para 20 locales: ~40-80 USD/mes estimado. Cobrando 10-15 USD/mes por
  local, 3-4 locales ya cubrirían el gasto de infraestructura.
- **Alerta de presupuesto en Firebase/Google Cloud:** se puede (y conviene)
  poner un presupuesto con alerta por mail (ej. a los 5 USD, avisando al
  50%/90%/100%) desde Google Cloud Console → Facturación. Importante: la
  alerta solo avisa, no corta el servicio automáticamente si se pasa — para
  un corte automático real hace falta algo más técnico (tema para charlar
  con el programador más adelante).
- **Pendiente para más adelante (no urgente, anotado para cuando llegue el
  momento):** una forma de ver, dentro de Firebase/Google Cloud, qué
  restaurante específico es el que más tráfico/consumo genera (para
  detectar si un local en particular está disparando el gasto). Firebase no
  separa esto por restaurante de forma automática out-of-the-box — hay que
  armar un desglose de uso por restaurante (lecturas/escrituras por
  `restauranteId`), posiblemente ligado al panel de superadministrador
  (punto 3 del roadmap de arriba) una vez que la base esté migrada a
  multi-local (punto 1).
