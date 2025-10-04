# Cloudflare Turnstile for vBulletin 4.2.x (PHP 7.1–7.4)

Adds Cloudflare **Turnstile** as a Human Verification method for **vBulletin 4.2.x** on **PHP 7.1–7.4**.

**Doküman & Blog yazısı:**  
https://kerimcandan.com/cloudflare-turnstile-fuer-vbulletin-4-2-x-php-7-1-7-4/

## Installation
1. **Backup** your forum.
2. Upload the contents of `upload/` to your vBulletin root (places `includes/class_humanverify_turnstile.php`).
3. In **AdminCP → Products & Plugins → Manage Products → Add/Import Product**, import `product/product-turnstile_vb4_v2.xml`.
4. Go to **vBulletin Options → Human Verification Options** and select **Cloudflare Turnstile** (hv_type).
5. Go to **vBulletin Options → Turnstile Settings** and set your **Site Key** & **Secret Key** from Cloudflare.
6. Test on registration, lost password, contact-us, etc.

## Compatibility
- vBulletin **4.2.x**
- PHP **7.1–7.4**
- Cloudflare Turnstile verification endpoint: `https://challenges.cloudflare.com/turnstile/v0/siteverify`
- Expected POST field: `cf-turnstile-response`

## Server file layout (generic)
- Repo → `upload/includes/class_humanverify_turnstile.php`  
  vB Root → `includes/class_humanverify_turnstile.php`

- Repo → `product/product-turnstile_vb4_v2.xml`  
  Import from AdminCP (optionally keep a copy under `includes/xml/` on your server)

## Notes
- No API keys are stored in the repo; configure keys via vBulletin Options.
- If your skin/template uses custom HV blocks, ensure hooks/output placement is reachable.

## License
MIT (see LICENSE)
