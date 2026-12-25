# Documentación de Reaslity

Guías para publicar en Reaslity y usar su API desde cualquier web.

[English](README.en.md) · https://docs.reaslity.com

## Publicar

Plantillas, IA o tu código desde GitHub.

Crea tu página con plantillas o con inteligencia artificial, o conecta un repositorio de GitHub con un sitio o app estática ya compilada. Cada uno queda en nombre.apps.reaslity.com con HTTPS.

Límites de publicación desde GitHub: 30 MB comprimidos, 2.000 archivos y 10 MB por archivo.

## Dominios y certificados

Tu dirección propia, con certificado automático.

Al conectar un dominio, la app te dice el único cambio necesario en tu registrador y el certificado se emite solo. En los planes de pago puedes pasar tu dominio a los dos nameservers que muestra el panel y todo se configura solo.

Subdominios: en el dominio, pestaña Resumen, escribe la parte de delante y elige el sitio. Cada uno recibe su certificado en la primera visita. Los planes de pago tienen un nivel (tienda.tudominio.com); Business permite hasta tres (promo.tienda.tudominio.com). Si tu DNS está en otra empresa, crea allí el registro A.

## Reaslity Verify

CAPTCHA sin cookies, invisible o con casilla.

Protege formularios contra robots sin cookies. Modo automático (invisible, data-mode="auto") o con casilla (data-mode="box"). Funciona en cualquier hosting. En las páginas creadas en Reaslity ya viene puesto.

Cómo decide: tres capas. Una prueba de cálculo que encarece los envíos masivos; una puntuación de riesgo según señales del navegador (automatización declarada, navegador sin pantalla, datos que se contradicen, ninguna interacción, demasiados intentos); y un desafío manual para quien parezca automatizado: tocar el círculo abierto y tocar el círculo que se mueve distinto, que no se ve en una captura de pantalla. Pruébalo en reaslity.com/verify/demo.

Puedes pedir el desafío manual a todos: en API y Verify, por sitio o por clave. Se decide en nuestro servidor, así que un robot no puede saltárselo cambiando la página. La respuesta de siteverify incluye score (0 a 100) y manual.

Qué no hace: un robot hecho para imitar a una persona o para resolver este desafío puede pasar. El desafío se puede usar con teclado, pero todavía no tiene alternativa para personas ciegas.

1. Crea una clave en tu panel, sección API y Verify. 2. Pega esto en tu página:

```
<form action="/contacto" method="post">
  <input name="email" type="email" required>
  <div class="reaslity-verify" data-sitekey="rv_pk_..." data-mode="auto"></div>
  <button>Enviar</button>
</form>
<script src="https://api.reaslity.com/verify.js" async defer></script>
```

3. Tu servidor confirma el token con la clave secreta. Cada token sirve una vez y dura 5 minutos. Los nombres de los campos y la respuesta siguen el formato de Turnstile.

```
// "reaslity-verify-response" arrives with the form
const r = await fetch("https://api.reaslity.com/v1/siteverify", {
  method: "POST",
  body: new URLSearchParams({
    secret: process.env.REASLITY_SECRET,
    response: form["reaslity-verify-response"],
  }),
});
const result = await r.json(); // { success, hostname, challenge_ts, action, "error-codes" }
if (!result.success) return reject();
```

```
curl -X POST https://api.reaslity.com/v1/siteverify \
  -d "secret=$REASLITY_SECRET" \
  -d "response=$TOKEN"
```

```
{ "success": true, "hostname": "example.com", "action": "",
  "challenge_ts": "2026-12-22T15:00:00.000Z", "error-codes": [] }
```

Alcance: frena robots sencillos y encarece el envío masivo con una prueba de trabajo. No distingue a una persona de un robot sofisticado.

## Migrar a Verify

Cambia de Turnstile o reCAPTCHA en tres pasos.

1. Crea una clave en API y Verify, con tus dominios. 2. En tu página cambia la dirección del script y la clave pública; tus etiquetas cf-turnstile o g-recaptcha y sus funciones siguen igual:

```
<!-- Turnstile -->
<script src="https://api.reaslity.com/verify.js?compat=turnstile" async defer></script>
<div class="cf-turnstile" data-sitekey="rv_pk_..."></div>

<!-- reCAPTCHA v2 -->
<script src="https://api.reaslity.com/verify.js?compat=recaptcha" async defer></script>
<div class="g-recaptcha" data-sitekey="rv_pk_..."></div>
```

3. En tu servidor cambia la dirección de verificación por https://api.reaslity.com/v1/siteverify y usa tu clave secreta. Los campos (secret, response) y la respuesta (success, error-codes, hostname, action, challenge_ts) son los mismos.

No está incluido: reCAPTCHA v3 (grecaptcha.execute), los temas oscuro y compacto, ni cData.

## Modo bajo ataque

Una comprobación antes de entrar al sitio.

En API y Verify, pulsa «Activar modo bajo ataque». En los sitios alojados en Reaslity nada se entrega hasta que el navegador pasa la comprobación; lo decide el servidor y el pase dura una hora.

En un sitio alojado en otra parte, pega esta línea. Cubre la página hasta pasar la comprobación, pero corre en el navegador: frena visitas de navegadores automatizados, no a un programa que solo descarga el HTML. Para eso, verifica el token en tu servidor o aloja el sitio aquí.

```
<script src="https://api.reaslity.com/verify.js" data-gate="rv_pk_..." async></script>
```

## API: formularios

Recibe formularios sin tener servidor.

Recibe formularios desde cualquier web, sin servidor propio. Los envíos aparecen en tu panel. Hasta 20 campos de 2.000 caracteres.

```
<form id="contact">
  <input name="nombre" required>
  <textarea name="mensaje" required></textarea>
  <div class="reaslity-verify" data-sitekey="rv_pk_..."></div>
  <button>Enviar</button>
</form>
<script src="https://api.reaslity.com/verify.js" async defer></script>
<script>
  const form = document.getElementById("contact");
  form.addEventListener("submit", async (e) => {
    e.preventDefault();
    const data = new URLSearchParams(new FormData(form));
    data.set("sitekey", "rv_pk_...");
    const r = await fetch("https://api.reaslity.com/v1/forms", { method: "POST", body: data });
    if (r.ok) form.reset();
    ReaslityVerify.reset();
  });
</script>
```

## API: diagnóstico de dominios

Revisa DNS, certificado y correo de un dominio.

Devuelve registro, DNS, certificado y recomendaciones (SPF, DMARC, correo) de cualquier dominio.

```
curl "https://api.reaslity.com/v1/domains?name=example.com" \
  -H "Authorization: Bearer $REASLITY_SECRET"
```

## Errores y límites

Códigos de error y límites.

Las respuestas fallidas traen success:false y error-codes: missing-input-secret, invalid-input-secret, missing-input-response, invalid-input-response, timeout-or-duplicate, invalid-sitekey, domain-not-allowed, quota-exceeded, rate-limited.

Los límites mensuales dependen del plan y se ven en tu panel.

## Código abierto

Por qué publicamos el código que corre en tu sitio.

Creemos en el código abierto porque la confianza se gana dejando revisar, no pidiendo que nos crean. Si un código corre en el navegador de tus visitantes, debes poder ver qué hace y qué datos lee.

Además, más ojos encuentran antes los fallos, cualquiera puede aprender de él y usar estándares abiertos te permite irte cuando quieras sin rehacer tu sitio.

Por eso publicamos en GitHub (github.com/reaslity) el widget de Reaslity Verify, la documentación de la API y la plantilla de conexión de dominios, para que cualquiera los audite. El código interno de la plataforma no está publicado. Si encuentras un fallo en lo publicado, escríbenos a hola@reaslity.com.

## Neutralidad de la red

Por qué tratamos igual a todos los sitios.

Creemos en la neutralidad de la red: quien entra a internet decide qué ver y qué usar, y ningún intermediario debería decidirlo por él. Así un negocio pequeño o una persona con una idea compite en las mismas condiciones que una empresa grande. En Colombia este principio está en la ley (artículo 56 de la Ley 1450 de 2011).

En Reaslity esto significa que no frenamos, priorizamos ni bloqueamos sitios por lo que opinan, por quién los publica ni porque compitan con nosotros. Los límites de cada plan se aplican igual a todos los que lo tienen. Solo actuamos ante lo que prohíbe la política de hospedaje y uso aceptable, una orden de autoridad competente o un ataque que afecte al servicio.
