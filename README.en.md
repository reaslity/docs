# Reaslity documentation

Guides to publish on Reaslity and use its API from any website.

[Español](README.md) · https://docs.reaslity.com

## Publishing

Templates, AI or your code from GitHub.

Create your page with templates or AI, or connect a GitHub repository holding a built static site or app. Each one lives at name.apps.reaslity.com over HTTPS.

Limits when publishing from GitHub: 30 MB compressed, 2,000 files and 10 MB per file.

## Domains and certificates

Your own address, with an automatic certificate.

When you connect a domain, the app tells you the single change to make at your registrar and the certificate is issued by itself. On paid plans you can move your domain to the two nameservers the panel shows and everything is set up by itself.

Subdomains: open the domain, Overview tab, write the first part and choose the website. Each one gets its certificate on the first visit. Paid plans have one level (shop.yourdomain.com); Business allows up to three (promo.shop.yourdomain.com). If your DNS is elsewhere, create the A record there.

## Reaslity Verify

Cookie-free CAPTCHA, invisible or checkbox.

Protects forms against bots without cookies. Automatic (invisible, data-mode="auto") or checkbox (data-mode="box"). Works on any host. Pages made on Reaslity have it built in.

How it decides, in three layers: a proof of work that makes mass submissions expensive; a risk score from browser signals (declared automation, headless browser, contradicting details, no interaction, too many attempts); and a manual challenge for whoever looks automated: tap the open circle, then tap the circle that moves differently, which no screenshot shows. Try it at reaslity.com/verify/demo.

You can ask everyone for the manual challenge, per website or per key, under API & Verify. Our server decides it, so a robot cannot skip it by editing the page. The siteverify answer includes score (0 to 100) and manual.

What it does not do: a robot built to imitate a person, or to solve this challenge, can get through. The challenge works with a keyboard, but has no alternative yet for blind people.

1. Create a key in your dashboard, API & Verify. 2. Paste this into your page:

```
<form action="/contacto" method="post">
  <input name="email" type="email" required>
  <div class="reaslity-verify" data-sitekey="rv_pk_..." data-mode="auto"></div>
  <button>Enviar</button>
</form>
<script src="https://api.reaslity.com/verify.js" async defer></script>
```

3. Your server confirms the token with the secret key. A token works once and lasts 5 minutes. Field names and the answer follow the Turnstile format.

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

Scope: it stops simple bots and makes mass submission expensive with proof of work. It cannot tell a person from a sophisticated bot.

## Move to Verify

Move from Turnstile or reCAPTCHA in three steps.

1. Create a key in API & Verify with your domains. 2. In your page change the script address and the site key; your cf-turnstile or g-recaptcha tags and calls stay as they are:

```
<!-- Turnstile -->
<script src="https://api.reaslity.com/verify.js?compat=turnstile" async defer></script>
<div class="cf-turnstile" data-sitekey="rv_pk_..."></div>

<!-- reCAPTCHA v2 -->
<script src="https://api.reaslity.com/verify.js?compat=recaptcha" async defer></script>
<div class="g-recaptcha" data-sitekey="rv_pk_..."></div>
```

3. On your server change the verification address to https://api.reaslity.com/v1/siteverify and use your secret key. The fields (secret, response) and the answer (success, error-codes, hostname, action, challenge_ts) are the same.

Not included: reCAPTCHA v3 (grecaptcha.execute), dark and compact themes, and cData.

## Under-attack mode

A check before anyone gets into the website.

In API & Verify, press “Switch on under-attack mode”. On websites hosted on Reaslity nothing is served until the browser passes the check; the server decides it and the pass lasts one hour.

On a website hosted elsewhere, paste this line. It covers the page until the check passes, but it runs in the browser: it stops automated browsers, not a program that only downloads the HTML. For that, verify the token on your server or host the website here.

```
<script src="https://api.reaslity.com/verify.js" data-gate="rv_pk_..." async></script>
```

## API: forms

Receive forms without a server.

Receive forms from any website with no server of your own. Submissions show up in your dashboard. Up to 20 fields of 2,000 characters.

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

## API: domain diagnosis

Check a domain's DNS, certificate and mail.

Returns registration, DNS, certificate and recommendations (SPF, DMARC, mail) for any domain.

```
curl "https://api.reaslity.com/v1/domains?name=example.com" \
  -H "Authorization: Bearer $REASLITY_SECRET"
```

## Errors and limits

Error codes and limits.

Failed answers carry success:false and error-codes: missing-input-secret, invalid-input-secret, missing-input-response, invalid-input-response, timeout-or-duplicate, invalid-sitekey, domain-not-allowed, quota-exceeded, rate-limited.

Monthly limits depend on the plan and are shown in your dashboard.

## Open source

Why we publish the code that runs on your website.

We believe in open source because trust is earned by letting people check, not by asking them to take our word. If code runs in your visitors' browsers, you should be able to see what it does and what data it reads.

More eyes also find flaws sooner, anyone can learn from it, and open standards let you leave whenever you want without rebuilding your website.

That is why we publish on GitHub (github.com/reaslity) the Reaslity Verify widget, the API documentation and the domain connection template, so that anyone can audit them. The platform's internal code is not published. If you find a flaw in what is published, write to hola@reaslity.com.

## Net neutrality

Why we treat every website the same.

We believe in net neutrality: the person using the internet decides what to see and use, and no intermediary should decide it for them. That is how a small business or a person with an idea competes on the same terms as a large company. In Colombia this principle is law (article 56 of Law 1450 of 2011).

At Reaslity this means we do not slow down, prioritise or block websites because of their opinions, who publishes them or because they compete with us. The limits of each plan apply equally to everyone on it. We only act on what the hosting and acceptable use policy forbids, an order from a competent authority or an attack that affects the service.
