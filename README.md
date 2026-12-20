<div align="center">

# evren

**Terminalde çalışan, sesle de kullanılabilen yapay zekâ kodlama ajanı.**<br>
Projenizi okur, onayınızla düzenler, komut çalıştırır. Tek bir ikili dosya; Node, Python ya da başka bir CLI gerekmez.

[![Son sürüm](https://img.shields.io/github/v/release/evrencli/evrencli?include_prereleases&label=s%C3%BCr%C3%BCm&color=0ea5e9)](https://github.com/evrencli/evrencli/releases/latest)
[![Platformlar](https://img.shields.io/badge/platform-macOS%20Apple%20Silicon%20%7C%20Linux%20x86__64%20%7C%20Linux%20arm64-4b5563)](#kurulum)
[![Durum](https://img.shields.io/badge/durum-alfa-f59e0b)](#bilinen-sınırlar)
[![Lisans](https://img.shields.io/badge/lisans-%C3%BCcretsiz%20kullan%C4%B1m-9ca3af)](LICENSE.txt)

[Kurulum](#kurulum) · [Hızlı başlangıç](#hızlı-başlangıç) · [Sesli mod](#sesli-mod) · [Güvenlik](#güvenlik-ve-gizlilik) · [Sürümler](https://github.com/evrencli/evrencli/releases) · [English](README.en.md)

</div>

> [!NOTE]
> **EVREN CLI bağımsız bir topluluk projesidir; SSYZ veya EVREN tarafından yayımlanmış resmî bir istemci değildir.**
> Kendi EVREN API anahtarınızla çalışır. Kullandığınız model çağrıları hesabınızdan kredi harcar.

> [!IMPORTANT]
> Bu bir **alfa** sürümüdür (`0.2.0-alpha.9.2`). Temel sohbet ve araç akışı gerçek EVREN API ile sınırlı olarak denendi; bazı yeni özellikler
> henüz yalnız otomatik testlerle doğrulandı. Hangisinin hangi durumda olduğunu [Özellik durumu](#özellik-durumu) tablosunda bulabilirsiniz.

<div align="center">

https://github.com/user-attachments/assets/7185aac7-cefb-49b1-b0b5-9b9a8c279c68

▶ Yukarıdaki oynatıcıda izleyin (3 dk, Türkçe, altyazı videoya yakılı) · [1080p tam kalite indir](media/evren-tanitim.mp4) · [Altyazı dosyası (SRT)](media/evren-tanitim.srt)<br>
<sub>Videodaki kişi ve sesler yapay zekâ ile üretilmiştir; terminal ekran kayıtları gerçektir (macOS).</sub>

</div>

## İçindekiler

- [Neler yapar](#neler-yapar)
- [Özellik durumu](#özellik-durumu)
- [Kurulum](#kurulum)
- [Hızlı başlangıç](#hızlı-başlangıç)
- [Sesli mod](#sesli-mod)
- [Güvenlik ve gizlilik](#güvenlik-ve-gizlilik)
- [Sürümler](#sürümler)
- [Bilinen sınırlar](#bilinen-sınırlar)
- [Sık sorulan sorular](#sık-sorulan-sorular)
- [Lisans](#lisans)

## Neler yapar

evren, proje dizininizde açılan bir kodlama ajanıdır. İsteğinizi yazarsınız ya da söylersiniz; evren dosyaları okur, bir plan
çıkarır, değişiklikleri diff olarak gösterir ve sizin onayınızla uygular. Aşağıdaki görüntüler tanıtım videosundan alınmıştır.
GIF'lerde ses yoktur; her birinin altında duyulanların metni var.

### Sesle görev ver, sesle onayla

Mikrofona konuşursunuz, susunca istek gönderilir ve evren yanıtı sesli okur. Onay soruları da sesli sorulur; "evet", "hayır"
ya da "hep izin ver" demeniz yeterlidir. Sesli mod, ekran okuyucuyla çalışan **görme engelli geliştiriciler** düşünülerek
tasarlandı.

<table>
  <tr>
    <td width="50%"><img src="assets/sesli-gorev.gif" width="100%" alt="Terminalde evren sesli modda. Geliştirici görevi sesle veriyor; evren 'Çalışıyorum' diyor ve iki alt ajan başlıyor: Form düğmelerini tara ve Düğme etiketi testleri yaz."></td>
    <td width="50%"><img src="assets/sesli-onay.gif" width="100%" alt="Onay kartında bir test dosyasının yazılması soruluyor. Geliştirici 'Evet' diyor, evren 'Onaylandı' yanıtını veriyor ve alt ajan çalışmaya devam ediyor."></td>
  </tr>
  <tr>
    <td><sub><b>Duyulan:</b> Mert: “İki alt ajanla çalış: biri formu tarasın, diğeri test yazsın.” · evren: “Çalışıyorum.” · “Form düğmelerini tara ve Düğme etiketi testleri yaz ajanları başladı.”</sub></td>
    <td><sub><b>Duyulan:</b> evren: “Evet, hayır ya da hep izin ver deyin.” · Mert: “Evet.” · evren: “Onaylandı.”</sub></td>
  </tr>
</table>

### İşi paralel alt ajanlara böler

Büyük bir isteği alt ajanlara dağıtabilir: biri kodu tararken diğeri test yazar. Her alt ajanın durumu ekranda ayrı bir kartta
görünür; `/ps` hepsini düz metin olarak listeler. Alt ajan kolay iş için daha ucuz, zor iş için daha güçlü bir modelle
çalıştırılabilir; çok daha pahalı bir model seçilirse önce size sorulur.

<p align="center">
  <img src="assets/terminal.png" width="860" alt="evren terminal arayüzü: kullanıcının isteği, dört adımlı plan ve paralel çalışan iki alt ajan (explore#1 formu tarıyor, general#2 test yazıyor). Altta giriş kutusu ve model, izin modu, bağlam, sandbox ve sesli mod bilgisini gösteren durum satırı.">
</p>

### Önce test, sonra düzeltme

evren testi çalıştırır, kırmızıyı görür, kodu düzeltir ve testi yeniden çalıştırır. Dosya değişiklikleri onay kartında renkli
diff olarak gösterilir; beğenmezseniz `/undo` son turdaki dosya değişikliklerini geri alır.

<p align="center">
  <img src="assets/kirmizi-yesil.gif" width="860" alt="Önce kırmızı test sonucu: FAILED, üç düğmede erişilebilir ad yok. Sonra index.html dosyasında üç düğmeye aria-label ekleyen diff. Son olarak yeşil sonuç: 5 test geçti.">
</p>
<p align="center"><sub>Kırmızı: 3 düğmenin erişilebilir adı yok → <code>index.html</code> düzeltmesi → yeşil: 5 test geçti.</sub></p>

### Tehlikeli komutlar her modda sorulur

İzin modu ne olursa olsun (`bypass` dahil) `git push`, özyinelemeli silme, `sudo`, uzak `curl`/`ssh`, `… | sh` gibi tehlikeli
komutlar çalışmadan önce onayınızı bekler. Sesli modda tehlike uyarısı sorudan önce okunur.

<p align="center">
  <img src="assets/guvenlik.gif" width="860" alt="bypass modunda bile git push için onay kartı açılıyor ve 'Dikkat: uzak depoya gönderme' uyarısı görünüyor. Geliştirici 'Hayır' diyor; evren komutu reddediyor ve nasıl devam edeceğini soruyor.">
</p>
<p align="center"><sub><b>Duyulan:</b> evren: “Dikkat: uzak depoya gönderme. Komut çalıştırma.” · Mert: “Hayır.” · evren: “Reddedildi. Nasıl devam edeyim?”</sub></p>

### Sonuç: ekran okuyucu artık düğmenin adını söylüyor

<p align="center">
  <img src="assets/voiceover-oncesi-sonrasi.gif" width="860" alt="Önce: VoiceOver gönder düğmesinde yalnızca 'Düğme' diyor. Sonra: aynı form düzeltildikten sonra 'Şifreyi göster, aç veya kapat düğmesi' ve 'Kayıt ol, düğme' diyor.">
</p>
<p align="center"><sub><b>Önce</b> VoiceOver: “Aç veya kapat düğmesi.” · “Düğme.” — <b>Sonra</b> VoiceOver: “Şifreyi göster. Aç veya kapat düğmesi.” · “Kayıt ol. Düğme.”</sub></p>

### Diğer özellikler

- **Ekrana ve görsellere bakma** (`look`): “Ekranda ne var?”, “bu hata ne diyor?” dediğinizde ekran görüntüsü alır ya da
  verdiğiniz PNG/JPEG/WebP/GIF/PDF dosyasına bakar ve kısa, sesli okunabilir bir anlatım yazar. Terminale sürüklenen görseller
  giriş kutusunda `[Görsel #1]` etiketiyle görünür.
- **Web okuma** (`web_fetch`): yalnız https; alan adı başına onay; sayfadaki görünmez karakterler ve gizli öğeler modele
  gönderilmez. Web araması (`web_search`, SearXNG veya Brave) varsayılan olarak kapalıdır.
- **MCP**: yerel (stdio) ve uzak (HTTP, OAuth) MCP sunucuları; `evren mcp add | list | login`.
- **Oturumlar ve geri alma**: oturumlar kaydedilir, `evren -c` ile devam edilir; `/undo` dosya değişikliklerini tur tur geri alır.
- **Proje hafızası ve genişletmeler**: `EVREN.md`, skill'ler, özel slash komutları, hook'lar, özel alt ajan tanımları.
- **Başsız mod**: `evren -p "…"`, stdin borusu, `--output-format text | json | stream-json`; betik ve CI için.
- **Geliştirici izi** (`--dev`): API'ye giden ve gelen her isteği yerelde kaydeder, `evren trace` ile incelemenizi sağlar;
  `--dev-open` yalnız `127.0.0.1` üzerinde çalışan salt okunur bir web arayüzü açar.
- **Kredi takibi**: durum satırında tahmini harcama, `/cost`, `evren quota`, bütçe sınırları.
- **Bağlantı sorunlarına dayanıklılık**: sunucu yoğunken (503) bekleyip yeniden dener; yanıt yarıda kesilirse Enter ya da
  `devam` ile kaldığı yerden sürer (istek kendiliğinden yeniden gönderilmez, çift ücret riski olmaz).

## Özellik durumu

evren alfa aşamasında. Her özellik için dürüst durum:

| Özellik | Durum |
|---|---|
| Etkileşimli arayüz, dosya araçları, `bash`, yerel `git`, oturumlar, `/undo`, izin modları ve kurallar, tehlikeli komut onayı | **Kararlı**: kodda var ve otomatik testli |
| Başsız mod (`-p`, JSON çıktısı), skill'ler, hook'lar, özel komutlar | **Kararlı** |
| Alt ajanlar ve alt ajan modeli seçimi, MCP (stdio), `--dev` izi ve yerel arayüz, macOS sandbox | **Beta**: testli; arayüz ya da platform kapsamı değişebilir |
| Sesli mod (`--sesli`, sesli onay) | **Beta**: tanıtım videosu gerçek bir oturumda kaydedildi; geniş canlı doğrulama sürüyor |
| `look` (ekran/görsel), `web_fetch` / `web_search`, uzak MCP (HTTP, OAuth), akıllı yönlendirme | **Canlı doğrulanmadı**: yalnız sahte API ile testli |
| Linux sandbox (bubblewrap), Linux'ta ekran görüntüsü | **Gerçek makinede doğrulanmadı** |
| İngilizce arayüz | **Planlı**: altyapı var, bu sürümde arayüz Türkçe |

## Kurulum

Paketler [GitHub Releases](https://github.com/evrencli/evrencli/releases/latest) sayfasındadır.

| Sistem | Paket | Taşınabilir arşiv |
|---|---|---|
| macOS, Apple Silicon (M1 ve sonrası, macOS 11+) | [`evren-0.2.0-alpha.9.2-aarch64-apple-darwin.pkg`](https://github.com/evrencli/evrencli/releases/latest/download/evren-0.2.0-alpha.9.2-aarch64-apple-darwin.pkg) | [`evren-0.2.0-alpha.9.2-aarch64-apple-darwin.tar.gz`](https://github.com/evrencli/evrencli/releases/latest/download/evren-0.2.0-alpha.9.2-aarch64-apple-darwin.tar.gz) |
| Linux x86_64 (glibc 2.30+: Debian 11+, Ubuntu 20.04+ …) | [`evren-0.2.0-alpha.9.2-x86_64-unknown-linux-gnu.deb`](https://github.com/evrencli/evrencli/releases/latest/download/evren-0.2.0-alpha.9.2-x86_64-unknown-linux-gnu.deb) | [`evren-0.2.0-alpha.9.2-x86_64-unknown-linux-gnu.tar.gz`](https://github.com/evrencli/evrencli/releases/latest/download/evren-0.2.0-alpha.9.2-x86_64-unknown-linux-gnu.tar.gz) |
| Linux arm64 (aynı dağıtımlar) | [`evren-0.2.0-alpha.9.2-aarch64-unknown-linux-gnu.deb`](https://github.com/evrencli/evrencli/releases/latest/download/evren-0.2.0-alpha.9.2-aarch64-unknown-linux-gnu.deb) | [`evren-0.2.0-alpha.9.2-aarch64-unknown-linux-gnu.tar.gz`](https://github.com/evrencli/evrencli/releases/latest/download/evren-0.2.0-alpha.9.2-aarch64-unknown-linux-gnu.tar.gz) |
| macOS Intel, Windows | Bu sürümde yok | — |

### 1. İndirdiğiniz dosyayı doğrulayın

Her sürümde tüm dosyaların SHA256 özetlerini içeren `SHA256SUMS.txt` bulunur. Kurmadan önce indirdiğiniz dosyayı denetleyin:

```sh
# macOS
grep 'aarch64-apple-darwin.pkg$' SHA256SUMS.txt | shasum -a 256 -c

# Linux
grep 'x86_64-unknown-linux-gnu.deb$' SHA256SUMS.txt | sha256sum -c
```

Çıktıda `OK` görmelisiniz. Linux'ta indirdiğiniz tüm dosyaları birden denetlemek için:
`sha256sum -c --ignore-missing SHA256SUMS.txt`.

### 2a. macOS

**Paketle (önerilen):** `.pkg` dosyasını çift tıklayın ya da terminalden kurun:

```sh
sudo installer -pkg evren-0.2.0-alpha.9.2-aarch64-apple-darwin.pkg -target /
```

`evren`, `/usr/local/bin/evren` olarak kurulur.

> [!WARNING]
> Paketler henüz Apple tarafından imzalanmış ve onaylanmış (notarize) değildir. Tarayıcıyla indirdiğiniz `.pkg` dosyasını
> çift tıkladığınızda macOS “doğrulanamadı” uyarısı verirse Finder'da dosyaya **sağ tıklayıp Aç** deyin; macOS 15 ve
> sonrasında **Sistem Ayarları › Gizlilik ve Güvenlik** bölümündeki **Yine de Aç** düğmesini kullanın. Bunu yalnızca SHA256
> doğrulaması başarılıysa yapın. Yukarıdaki `installer` komutu bu uyarıyı göstermez.

**Arşivle (yönetici izni gerekmez):**

```sh
tar xzf evren-0.2.0-alpha.9.2-aarch64-apple-darwin.tar.gz
cd evren-0.2.0-alpha.9.2-aarch64-apple-darwin
sh install.sh            # ~/.local/bin/evren; PATH satırını kabuk dosyanıza bir kez ekler
```

### 2b. Linux

**Debian / Ubuntu paketi:**

```sh
sudo apt install ./evren-0.2.0-alpha.9.2-x86_64-unknown-linux-gnu.deb   # arm64 için aarch64 dosyası
```

`apt`, ses için gereken `libasound2` (Ubuntu 24.04 ve sonrasında `libasound2t64`) bağımlılığını kendisi kurar.

**Arşivle (diğer dağıtımlar, yönetici izni gerekmez):**

```sh
tar xzf evren-0.2.0-alpha.9.2-x86_64-unknown-linux-gnu.tar.gz
cd evren-0.2.0-alpha.9.2-x86_64-unknown-linux-gnu
sh install.sh            # ~/.local/bin/evren
```

Arşivle kurduğunuzda ALSA kitaplığının yüklü olması gerekir (`libasound2`; Fedora'da `alsa-lib`). Komut sandbox'ı için
`bubblewrap` paketini kurmanız önerilir.

### 3. Kurulumu denetleyin

**Yeni bir terminal açın** (PATH değişikliği yalnız yeni terminalde görünür):

```sh
evren --version          # evren 0.2.0-alpha.9.2
evren doctor             # ortam denetimi; ağa çıkmaz
```

`install.sh` seçenekleri: `--prefix DİZİN`, `--no-modify-path`, `--dry-run`, `--upgrade`, `--uninstall`.
Kaldırma: macOS paketinde `sudo sh /usr/local/share/evren/uninstall.sh`, Linux paketinde `sudo apt remove evren`,
arşivde `sh install.sh --uninstall`. `~/.evren` dizini silinmez;
önce `evren logout` çalıştırmanız önerilir.

## Hızlı başlangıç

Kişisel EVREN API anahtarınızı EVREN panelinden (<https://evren.ssyz.org.tr/api-keys>) alın.

```sh
evren login                              # anahtarı girin; ücretsiz bir çağrıyla doğrulanıp sistem kasasına yazılır
cd ~/projem
evren                                    # etkileşimli oturum
evren --sesli                            # eller serbest sesli oturum
evren -p "bu depodaki testleri özetle"   # başsız: çalıştır, yazdır, çık
evren -c                                 # bu projedeki son oturuma devam et
```

İlk açılışta anahtar yoksa evren bir kurulum sihirbazı açar: anahtar, varsayılan model ve izin modu sorulur.

Oturum içinde sık kullanılanlar:

| Komut / tuş | İşlev |
|---|---|
| <kbd>Shift</kbd>+<kbd>Tab</kbd> | İzin modunu değiştir: `default` → `accept-edits` → `plan` |
| `/model` | Modeli seç (varsayılan `deepseek-v4.1-flash`; `evren models` tüm listeyi fiyatlarıyla gösterir) |
| `/mode` | İzin modu: `default`, `accept-edits`, `plan`, `bypass` |
| `/undo` | Son turdaki dosya değişikliklerini geri al |
| `/ps` | Alt ajanlar ve arka plan süreçleri |
| `/sesli on`, `/oku on` | Sesli sohbeti ya da yalnız yanıtların sesli okunmasını aç |
| `/cost`, `/status` | Harcama ve oturum durumu |
| <kbd>Esc</kbd> | Çalışan işi iptal et |
| `/help` | Tüm komutlar |

| İzin modu | Dosya yazma | Komut |
|---|---|---|
| `default` | onay ister | onay ister |
| `accept-edits` | proje içinde otomatik | onay ister |
| `plan` | yalnız okur, değişiklik yapmaz | çalıştırmaz |
| `bypass` | otomatik | otomatik; **tehlikeli komutlar yine sorulur** |

## Sesli mod

Sesli mod, klavyeye ya da ekrana bakmadan çalışabilmek için tasarlandı: ekran okuyucuyla çalışan geliştiriciler, eller
serbest çalışmak isteyenler ve gözünü dinlendirmek isteyenler için.

```sh
evren --sesli            # ya da oturum içinde: /sesli on
```

1. evren dinlemeye başladığında kısa bir işaret sesi çalar. Konuşun; yaklaşık 1,2 saniye susunca isteğiniz gönderilir.
2. İş başlarken “Çalışıyorum” der; bittiğinde yanıtı okur. Kod blokları ve tablolar okunmaz, dosya yolları anlaşılır
   söylenir (`index.html` → “index HTML dosyası”).
3. Onay gerektiğinde soruyu okur. **“Evet”**, **“hayır”** ya da **“hep izin ver”** deyin. Tehlikeli işlemlerde uyarı sorudan
   önce okunur. Kalıcı izin yalnız açık bir cümleyle verilir (“hep izin ver”, “bir daha sorma”); tek başına “hep” demek ya da
   soru biçimli bir cümle izin sayılmaz.
4. <kbd>Ctrl</kbd>+<kbd>R</kbd> dinlemeyi duraklatır ya da sürdürür; <kbd>Esc</kbd> konuşan sesi keser. Klavye her an
   kullanılabilir.
5. Sesli modda arayüz sakin moda geçer: dönen simge ve animasyon olmaz, durum değişiklikleri tam cümleyle yazılır.

Sesi değiştirmek için `~/.evren/config.toml` dosyasına yazın (seçenekler: `default`, `deniz`, `ece`, `emre`, `kaan`;
tanıtım videosundaki evren sesi `kaan`):

```toml
[voice]
voice = "kaan"
```

Elle kullanım da mümkündür: tam arayüzde <kbd>Ctrl</kbd>+<kbd>R</kbd> ile konuşup metni giriş kutusuna aktarabilir, kontrol
edip <kbd>Enter</kbd> ile gönderebilirsiniz. `evren dinle` (sesten metne) ve `evren seslendir` (metinden sese) ayrı komutlar
olarak da vardır.

> [!NOTE]
> Her konuşma ses tanıma, her okunan yanıt seslendirme kredisi harcar (yaklaşık 0,011 ve 0,0023 CR/dk). macOS'ta terminal
> uygulamanıza **Sistem Ayarları › Gizlilik ve Güvenlik › Mikrofon** izni vermeniz gerekir.

## Güvenlik ve gizlilik

- **Anahtarınız işletim sisteminin kasasında saklanır** (macOS Anahtar Zinciri, Linux Secret Service); diske düz metin
  olarak yazılmaz, loglanmaz ve çalıştırılan komutlara aktarılmaz.
- **Onay olmadan değişiklik yok**: `default` modda her dosya yazımı ve komut bir onay kartıyla sorulur; diff, onaydan önce
  gösterilir.
- **Tehlikeli komutlar her modda sorulur**: özyinelemeli silme, `sudo`, `git push`, `git reset --hard`, uzak
  `curl`/`wget`/`ssh`, `… | sh`, `python -c` gibi satır içi kod, `~/.ssh` gibi gizli dosyalara dokunan komutlar ve dahası.
- **Komut sandbox'ı**: macOS'ta seatbelt, Linux'ta bubblewrap. Yazma yalnız proje dizinine ve geçici dizinlere açıktır;
  `~/.ssh`, `~/.aws`, `~/.gnupg` okunamaz; ağ varsayılan olarak kapalıdır.
- **Gizli bilgi maskeleme**: araç çıktılarındaki API anahtarları ve bilinen belirteç kalıpları modele gitmeden `[GİZLİ]`
  olarak maskelenir.
- **Telemetri yok.** İstemleriniz, okunan dosyalar ve komut çıktıları yalnız EVREN API'ye gider. Bunun dışında evren
  yalnız sizin tanımladığınız MCP sunucularına ve izin verdiğiniz web adreslerine bağlanır.
- **Geri alma**: `/undo` dosya değişikliklerini geri alır. `bash` ile yapılan değişiklikler geri alınamaz; bu yüzden
  komutlar varsayılan olarak onaya tabidir.

Güvenlik açığı bildirmek için [SECURITY.md](SECURITY.md) dosyasına bakın.

## Sürümler

Tüm sürümler, değişiklik notları ve SHA256 özetleri [Releases](https://github.com/evrencli/evrencli/releases) sayfasındadır.
Son sürüm `0.2.0-alpha.9.2`: sunucu yoğunken daha sabırlı yeniden deneme, yarıda kesilen yanıtı Enter ile sürdürme, uzun
oturumlarda daha erken özetleme ve `/model`'de sohbet edemeyen modellerin reddedilmesi.

## Bilinen sınırlar

- **Alfa sürüm.** Komutlar, ayarlar ve davranışlar sonraki sürümlerde değişebilir.
- **Platformlar.** Yalnız macOS Apple Silicon ve Linux (x86_64, arm64) paketleri var. Intel Mac ve Windows paketleri bu
  sürümde yok.
- **İmzasız paketler.** macOS paketleri Apple tarafından imzalanmamış ve onaylanmamış; Linux paketleri imzasız. SHA256
  doğrulaması yapın.
- **Canlı doğrulama.** `look`, web araçları, uzak MCP ve akıllı yönlendirme yalnız sahte API ile test edildi. Linux'ta
  sandbox ve ekran görüntüsü gerçek makinede denenmedi.
- **Görseller** doğrudan ana modele verilmez ve panodan yapıştırma (Ctrl+V) yoktur; görseller `look` aracıyla metne
  çevrilerek kullanılır.
- **Arayüz dili** bu sürümde yalnız Türkçe.
- **Otomatik güncelleme** henüz yok; yeni sürümü Releases sayfasından indirip kurun (arşivde `sh install.sh --upgrade`).

## Sık sorulan sorular

<details>
<summary><b>evren'i kullanmak ücretli mi?</b></summary>

evren'in kendisi ücretsiz indirilir. Model çağrıları kendi EVREN API hesabınızdan kredi harcar. Tahmini harcama durum
satırında görünür; `/cost` oturumun, `evren quota` hesabın durumunu gösterir.
</details>

<details>
<summary><b>Kodum nereye gönderiliyor?</b></summary>

Yalnız EVREN API'ye: istemleriniz, evren'in okuduğu dosyalar ve komut çıktıları. Telemetri yoktur. Oturum kayıtları
bilgisayarınızda, `~/.evren/sessions/` altında durur.
</details>

<details>
<summary><b>Bypass modunda bile neden onay soruyor?</b></summary>

`git push`, özyinelemeli silme, `sudo` ya da uzak sunucuya bağlanma gibi geri dönüşü zor komutlar bilerek her modda sorulur.
Bypass yalnız sıradan dosya düzenlemelerini ve güvenli komutları onaysız çalıştırır.
</details>

<details>
<summary><b>Ekran okuyucuyla kullanabilir miyim?</b></summary>

Evet, sesli mod bunun için tasarlandı: istekler, onaylar ve yanıtlar sesle yürür, arayüz sakin modda animasyonsuz çalışır,
`/ps` görev panosu simge yerine sözcüklerle düz metin yazar. Sorun yaşarsanız lütfen bir Issue açın; erişilebilirlik
geri bildirimleri önceliklidir.
</details>

<details>
<summary><b>Bu depoda kaynak kod neden yok?</b></summary>

Bu depo, derlenmiş sürümleri, belgeleri ve tanıtım materyallerini dağıtmak içindir. Hata bildirimi ve öneriler için
Issues bölümünü kullanabilirsiniz.
</details>

## Lisans

EVREN CLI'nin derlenmiş sürümleri **ücretsiz kullanım, tüm hakları saklıdır** lisansıyla dağıtılır: kişisel ve ticari amaçla ücretsiz indirip kullanabilirsiniz; değiştirme, tersine mühendislik ve yeniden dağıtım izni yoktur. Ayrıntılar: [LICENSE.txt](LICENSE.txt). Üçüncü taraf bileşenlerin lisansları her sürüm paketindeki
`THIRD_PARTY_LICENSES.md` dosyasındadır.

---

<div align="center">
<sub>EVREN CLI bağımsız bir topluluk projesidir; SSYZ veya EVREN tarafından yayımlanmış resmî bir istemci değildir.<br>
“EVREN” adı ve ilgili markalar sahiplerine aittir.</sub>
</div>
