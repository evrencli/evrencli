# Güvenlik politikası · Security policy

## Desteklenen sürümler

Güvenlik düzeltmeleri yalnız [en son sürüme](https://github.com/evrencli/evrencli/releases) gelir. Lütfen bildirmeden önce
son sürümü kullandığınızı doğrulayın (`evren --version`).

## Güvenlik açığı bildirme

**Güvenlik açıklarını herkese açık Issue olarak yazmayın.**

1. Bu deponun **Security** sekmesinden **Report a vulnerability** ile özel bir bildirim açın
   (GitHub Security Advisories: <https://github.com/evrencli/evrencli/security/advisories/new>).
2. Bildirimde şunları yazın: etkilenen sürüm ve platform, sorunun kısa açıklaması, yeniden üretme adımları ve olası etkisi.
3. Bildiriminize mümkün olan en kısa sürede yanıt verilir; düzeltme yayımlanana kadar ayrıntıları gizli tutmanızı rica ederiz.

Özel bildirim seçeneği görünmüyorsa, **ayrıntı vermeden** yalnız bir güvenlik sorunu bildirmek istediğinizi belirten bir
Issue açın; size özel bir iletişim yolu sunulur.

**Bildirmeyin:** API anahtarınızı, belirteçlerinizi ya da kişisel verilerinizi hiçbir bildirime eklemeyin. Bir anahtarın
sızdığını düşünüyorsanız onu hemen EVREN panelinden iptal edin.

Kapsam: `evren` ikilisi ve bu depodaki sürüm paketleri. EVREN API ya da EVREN paneliyle ilgili sorunlar bu projenin
kapsamında değildir; EVREN CLI, SSYZ veya EVREN tarafından yayımlanmış resmî bir istemci değildir.

---

## Reporting a vulnerability (English)

Please **do not open a public issue** for security problems. Use **Security › Report a vulnerability**
(GitHub Security Advisories: <https://github.com/evrencli/evrencli/security/advisories/new>) and include the affected
version and platform, a description, reproduction steps and the potential impact. If private reporting is unavailable,
open an issue **without details** saying you have a security report, and a private channel will be arranged. Never include
API keys, tokens or personal data in a report. Only the latest release receives security fixes.
