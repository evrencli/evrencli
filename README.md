<div align="center">

<h1>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/site/evren-logo-koyu.svg">
    <img alt="EVREN CLI" src="assets/site/evren-logo-acik.svg" width="420">
  </picture>
</h1>

<sub><b>TERMİNAL İÇİN YAPAY ZEKÂ KODLAMA AJANI</b></sub>

### Kodunuz. Terminaliniz. Sesiniz.

Terminalde çalışan yapay zekâ kodlama ajanı. **Söyleyin, onaylayın, dinleyin.**<br>
evren, projenizi okuyan, düzenleyen ve komut çalıştıran tek bir ikili. Kurulum için Node, Python ya da başka bir CLI gerekmez.

[![Son sürüm](https://img.shields.io/github/v/release/evrencli/evrencli?include_prereleases&label=s%C3%BCr%C3%BCm&color=0ea5e9)](https://github.com/evrencli/evrencli/releases/latest)
[![Platformlar](https://img.shields.io/badge/platform-macOS%20Apple%20Silicon%20%7C%20Linux%20x86__64%20%7C%20Linux%20arm64-4b5563)](#kurulum)
[![Durum](https://img.shields.io/badge/durum-alfa-f59e0b)](#bilinen-sınırlar)
[![Lisans](https://img.shields.io/badge/lisans-%C3%BCcretsiz%20kullan%C4%B1m-9ca3af)](LICENSE.txt)

[Dört adımda](#dört-adımda) · [Özellikler](#özellikler) · [Nasıl çalışır](#nasıl-çalışır) · [Kurulum](#kurulum) · [SSS](#sık-sorulan-sorular) · [Sürümler](https://github.com/evrencli/evrencli/releases) · [English](README.en.md)

</div>

> [!NOTE]
> **EVREN CLI bağımsız bir topluluk projesidir; SSYZ veya EVREN tarafından yayımlanmış resmî bir istemci değildir.**
> Kendi EVREN API anahtarınızla çalışır. Kullandığınız model çağrıları hesabınızdan kredi harcar.

> [!IMPORTANT]
> Bu bir **alfa** sürümüdür (`0.2.0-alpha.9.3`). Komutlar, ayarlar ve davranışlar sonraki sürümlerde değişebilir;
> ayrıntılar [Bilinen sınırlar](#bilinen-sınırlar) bölümünde.

<div align="center">

https://github.com/user-attachments/assets/7185aac7-cefb-49b1-b0b5-9b9a8c279c68

▶ Yukarıdaki oynatıcıda izleyin (3 dk, Türkçe, altyazı videoya yakılı) · [1080p tam kalite indir](media/evren-tanitim.mp4) · [Altyazı dosyası (SRT)](media/evren-tanitim.srt)<br>
<sub>Videodaki kişi ve sesler yapay zekâ ile üretilmiştir; terminal ekran kayıtları gerçektir (macOS).</sub>

</div>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/site/hero-koyu.png">
    <img src="assets/site/hero-acik.png" width="100%" alt="evren terminal penceresi, başlık çubuğunda ‘evren — ~/projeler/site’. Kabukta evren yazılmış; karşılama kartında sürüm 0.2.0-alpha.9.2, model deepseek-v4.1-flash, izin modu accept-edits (düzenlemeler otomatik, komutlar onaylı), proje ~/projeler/site ve ‘anahtar: sistem kasası’ yazıyor. İstek: ‘SEO, GEO ve zengin sonuç denetimi yap, sonra testleri çalıştır.’ Üç alt ajan bitmiş olarak listeleniyor: general#1 SEO denetimi, 7 araç, 48 saniye; general#2 GEO denetimi, 5 araç, 1 dakika 2 saniye; general#3 Rich sonuçlar, 4 araç, 39 saniye. Ardından ‘Çalıştır npm test, çıkış 0’ satırı ve evren’in özeti: eksik meta açıklamaları eklendi, JSON-LD şeması düzeltildi, testler geçti. En altta giriş kutusu ve durum satırı: model, izin modu, bağlam yüzde 18, tahmini 0,0123 kredi, sandbox seatbelt.">
  </picture>
</p>
<p align="center"><sub>Gerçek arayüz metinleri; sahne temsilidir.</sub></p>

## Dört adımda

### Klavyesiz de olur. Yalnız da değil.

Söyle, böl, onayla, geri al. Aşağıdaki terminal sahneleri evren'in gerçek arayüz metinleriyle çizilmiştir; yanlarındaki
hareketli görüntüler tanıtım videosundaki gerçek oturumdan alınmıştır. GIF'lerde ses yoktur; duyulanlar altlarında yazılı.

### 01 · Söyle — Konuşun. evren dinler.

Sesli modda evren boştayken dinler; siz susunca isteği kendiliğinden gönderir ve yanıtı konuşma diline uygun biçimde
seslendirir. Görme güçlüğü olan kullanıcılar için tasarlandı.

`evren --sesli` · Dinliyor → Konuşma algılandı → Çözümleniyor → “Çalışıyorum.”

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/site/hikaye-1-soyle-koyu.png">
    <img src="assets/site/hikaye-1-soyle-acik.png" width="720" alt="Söyle sahnesi: evren terminalinin üstünde bir ses dalgası göstergesi. Karşılama kartında model deepseek-v4.1-flash ve default izin modu. Kullanıcının söylediği istek yazıya dökülmüş: ‘README başlığını düzelt, sonra testleri çalıştır.’ Altında ‘düşünüyor, 1 saniye, esc iptal’ ve giriş kutusunda ‘konuşuyor, esc keser’. Durum satırının sonunda ‘sesli’ yazıyor. Pencerenin altındaki baloncukta ‘EVREN SESLENDİRİR: Çalışıyorum.’">
  </picture>
</p>
<p align="center"><sub>Sahne: istek sesle verilir, evren “Çalışıyorum.” diye yanıtlar.</sub></p>
<p align="center">
    <img src="assets/sesli-gorev.gif" width="720" alt="Gerçek oturumdan kayıt: terminalde evren sesli modda. Geliştirici görevi sesle veriyor; evren ‘Çalışıyorum’ diyor ve iki alt ajan başlıyor: Form düğmelerini tara ve Düğme etiketi testleri yaz.">
</p>
<p align="center"><sub><b>Duyulan:</b> Mert: “İki alt ajanla çalış: biri formu tarasın, diğeri test yazsın.” · evren: “Çalışıyorum.” · “Form düğmelerini tara ve Düğme etiketi testleri yaz ajanları başladı.”</sub></p>

### 02 · Böl — Büyük işi böler. Paralel yürütür.

Model işi task aracıyla kendi bağlamı olan alt ajanlara devreder; aynı yanıttaki görevler paralel çalışır. Her alt ajanın
adımları ana ekrana canlı akar, onay bekleyen hemen öne çıkar. `/ps` hepsini düz metin olarak listeler.

İş bölünür → 2 çalışıyor · 1 sırada → 1 onay bekliyor → Hepsi bitti

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/site/hikaye-2-bol-koyu.png">
    <img src="assets/site/hikaye-2-bol-acik.png" width="720" alt="Böl sahnesi: istek ‘Sitenin SEO, GEO ve zengin sonuç denetimini yap.’ Üç alt ajan satırı: general#1 SEO denetimi çalışıyor, 14 saniye, 5 araç, altında ‘Oku index.html’, ‘Ara meta src’ ve ‘Oku robots.txt çalışıyor’ adımları; general#2 GEO denetimi onay bekliyor; general#3 Rich sonuçlar çalışıyor, ‘Ara application/ld+json src’. Etkinlik satırı: ‘3 alt ajan: 2 çalışıyor, 1 onay bekliyor’.">
  </picture>
</p>
<p align="center"><sub>Sahne: üç alt ajan, biri onay bekliyor.</sub></p>
<p align="center">
    <img src="assets/terminal.png" width="720" alt="Gerçek evren arayüzü: kullanıcının isteği, dört adımlı plan ve paralel çalışan iki alt ajan (explore#1 formu tarıyor, general#2 test yazıyor). Altta giriş kutusu ve model, izin modu, bağlam, sandbox ve sesli mod bilgisini gösteren durum satırı.">
</p>
<p align="center"><sub>Gerçek oturum: dört adımlı plan ve iki paralel alt ajan.</sub></p>

Alt ajan kolay iş için daha ucuz, zor iş için daha güçlü bir modelle çalıştırılabilir; çok daha pahalı bir model seçilirse
önce size sorulur.

### 03 · Onayla — Sizden habersiz hiçbir şey olmaz.

Onay gereken araç çağrısında giriş kutusunun yerine dört seçenekli kart açılır; dosya değişikliğinde diff görürsünüz.
`git push` gibi tehlikeli komutlar her modda sorulur. Komutlar sandbox'ta çalışır: macOS'ta seatbelt, Linux'ta bubblewrap (Windows'ta sandbox yok).

`evren --mode plan` · Diff önizlemesi → Evet → düzenlendi → Tehlikeli komut: git push → Hayır, dur

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/site/hikaye-3-onayla-koyu.png">
    <img src="assets/site/hikaye-3-onayla-acik.png" width="720" alt="Onayla sahnesi: istek ‘README başlığını düzelt ve değişikliği gönder.’ README.md düzenlenmiş, artı 1 eksi 1. Ardından kırmızı çerçeveli onay kartı: ‘Komut çalıştırma: git push origin main’, ‘sandbox: yalnız proje dizinine ve geçici dizinlere yazabilir’ ve kırmızı uyarı ‘Dikkat: uzak depoya gönderme’. Seçenekler: 1. Evet, 2. Evet, hep: bash(git push*), 3. Hayır, dur (seçili), 4. Hayır, modele not yaz. Kartın altında ‘EVREN SESLENDİRİR: Komut çalıştırma. Çalıştır: git push origin main. Onaylıyor musunuz? Evet, hayır ya da hep izin ver deyin.’ baloncuğu.">
  </picture>
</p>
<p align="center"><sub>Sahne: <code>git push</code> her modda sorulur, soru sesli okunur.</sub></p>
<p align="center">
    <img src="assets/sesli-onay.gif" width="720" alt="Gerçek oturumdan kayıt: onay kartında bir test dosyasının yazılması soruluyor. Geliştirici ‘Evet’ diyor, evren ‘Onaylandı’ yanıtını veriyor ve alt ajan çalışmaya devam ediyor.">
</p>
<p align="center"><sub><b>Duyulan:</b> evren: “Evet, hayır ya da hep izin ver deyin.” · Mert: “Evet.” · evren: “Onaylandı.”</sub></p>

İzin modu ne olursa olsun (`bypass` dahil) `git push`, özyinelemeli silme, `sudo`, uzak `curl`/`ssh`, `… | sh` gibi tehlikeli
komutlar çalışmadan önce onayınızı bekler. Sesli modda tehlike uyarısı sorudan önce okunur.

<p align="center">
  <img src="assets/guvenlik.gif" width="720" alt="Gerçek oturumdan kayıt: bypass modunda bile git push için onay kartı açılıyor ve ‘Dikkat: uzak depoya gönderme’ uyarısı görünüyor. Geliştirici ‘Hayır’ diyor; evren komutu reddediyor ve nasıl devam edeceğini soruyor.">
</p>
<p align="center"><sub><b>Duyulan:</b> evren: “Dikkat: uzak depoya gönderme. Komut çalıştırma.” · Mert: “Hayır.” · evren: “Reddedildi. Nasıl devam edeyim?”</sub></p>

### 04 · Geri al — Fikrinizi değiştirmek serbest.

Her turdan önce dosyaların tur başındaki hâli saklanır; `/undo` son değişiklik yapılan turu geri yükler. Oturumu kapatsanız
bile `evren -c` bu projedeki son oturuma kaldığı yerden devam eder.

`/undo` → Dosyalar geri yüklendi → Oturumdan çıkış → `evren -c` ile devam

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/site/hikaye-4-geri-al-koyu.png">
    <img src="assets/site/hikaye-4-geri-al-acik.png" width="720" alt="Geri al sahnesi: üstte /undo çıktısından kalan ‘src/seo.ts’ satırı geri alma simgesiyle. Ardından kabukta ‘evren -c’ yazılmış; karşılama kartı (model deepseek-v4.1-flash, default mod, proje ~/projeler/site, anahtar sistem kasası) ve yeşil ‘Oturum devam ettirildi (24 mesaj).’ satırı. Son istek yeniden çizilmiş: ‘README başlığını düzelt, SEO meta etiketlerini ekle.’ Altta boş giriş kutusu ve durum satırı.">
  </picture>
</p>

#### Sonuç: ekran okuyucu artık düğmenin adını söylüyor

<p align="center">
  <img src="assets/voiceover-oncesi-sonrasi.gif" width="720" alt="Önce: VoiceOver gönder düğmesinde yalnızca ‘Düğme’ diyor. Sonra: aynı form düzeltildikten sonra ‘Şifreyi göster, aç veya kapat düğmesi’ ve ‘Kayıt ol, düğme’ diyor.">
</p>
<p align="center"><sub><b>Önce</b> VoiceOver: “Aç veya kapat düğmesi.” · “Düğme.” — <b>Sonra</b> VoiceOver: “Şifreyi göster. Aç veya kapat düğmesi.” · “Kayıt ol. Düğme.”</sub></p>

## Özellikler

### Bir ajanın ihtiyaç duyduğu her şey, tek ikilide.

Kurulumdan sesli kullanıma, bir kodlama ajanının ihtiyacı olan her şey.

#### Öne çıkanlar

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/site/one-cikanlar-koyu.png">
    <img src="assets/site/one-cikanlar-acik.png" width="100%" alt="Altı öne çıkan özellik kartı, her birinde kısa açıklama ve küçük bir terminal örneği. 1) Tek ikili. Başka hiçbir şey: Node, Python ya da başka bir CLI gerekmez; örnek ‘sh install.sh’, ‘evren doctor’ (ağsız ortam denetimi). 2) Türkçe konuşun. evren dinler: susunca isteğiniz gönderilir, yanıt sesli okunur; örnek ‘evren --sesli’ ve onay sözcükleri evet, hayır, hep izin ver. 3) Size sormadan dokunmaz: dosya yazmadan, komut çalıştırmadan önce onay kartı açılır; örnek diff ‘let limit = 10’ yerine ‘40’ ve dört seçenek. 4) Bir tur geri. Tek komutla: /undo son turun değişikliklerini geri yükler; örnek src/lib.rs ve tests/api.rs geri alındı. 5) Telemetri yok. Anahtar kasada: çıktılardaki bilinen sırlar maskelenir; örnek ‘token: [GİZLİ]’. 6) Harcamayı her an görün: durum satırı tahmini krediyi gösterir, /cost token, önbellek ve kota ayrıntısını verir.">
  </picture>
</p>

#### Ayrıntıda

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/site/ozellikler-koyu.png">
    <img src="assets/site/ozellikler-acik.png" width="100%" alt="Sekiz özellik kartından oluşan ızgara. Türkçe ve sesli kullanım: arayüz, komutlar ve yanıtlar Türkçe; evren --sesli ile eller serbest, onay sesle; tam arayüzde Ctrl+R ile sesle yazma. Paralel alt ajanlar: iş kendi bağlamı olan alt ajanlara bölünür; yerleşik general ve salt okunur explore; /agents. İzin modları ve sandbox: default, accept-edits, plan, bypass; tehlikeli komutlar her modda sorulur; komutlar macOS seatbelt ya da Linux bubblewrap içinde, ağ kapalı. Oturum, devam ve geri alma: evren -c, /resume, /undo, /diff. MCP, hook ve skill: MCP sunucularının araçları, olaylara hook, Markdown ile skill; proje tanımları yalnız evren trust sonrası çalışır. Başsız mod ve JSON: evren -p ve --output-format json ya da stream-json. Web okuma: web_fetch her alan adı için izin sorar, içeriği güvenilmeyen veri olarak işaretler; web araması varsayılan kapalı. Geliştirici izi: evren --dev API trafiğini yalnız sizin okuyabildiğiniz dosyaya yazar, anahtar maskelenir; evren trace list, diff, check.">
  </picture>
</p>

Ayrıca: **ekrana ve görsellere bakma** (`look`: “ekranda ne var?”, “bu hata ne diyor?”; PNG/JPEG/WebP/GIF/PDF), **bağlantı
sorunlarına dayanıklılık** (sunucu yoğunken bekleyip yeniden dener; yarıda kalan yanıt Enter ya da `devam` ile sürer, istek
kendiliğinden yeniden gönderilmez), **proje hafızası** (`EVREN.md`, `#not`), **akıllı yönlendirme** ve **kredi takibi**.
Hepsi aşağıdaki katalogda.

## Nasıl çalışır

### Kurulumdan ilk göreve.

Kurun, anahtarınızı girin, isteğinizi yazın ya da söyleyin.

1. **Kurun.** Tek ikili; paketle ya da taşınabilir arşivle kurulur. Node, Python ya da başka bir CLI gerekmez.<br>`sh install.sh` · `evren --version`
2. **evren yazın.** Proje dizininizde açın. Anahtar bulunamazsa üç adımlı sihirbaz başlar: API anahtarı, varsayılan model, izin modu. Anahtar işletim sistemi kasasına yazılır, diske değil.<br>`evren`
3. **İsteğinizi yazın ya da söyleyin.** Türkçe yazın. Ya da sesli sohbet modunu açın: susunca isteğiniz gönderilir, yanıt sesli okunur. Tam arayüzde <kbd>Ctrl</kbd>+<kbd>R</kbd> ile sesle yazabilirsiniz.<br>`evren "testleri düzelt"` · `evren --sesli`
4. **Planlar, işi alt ajanlara böler.** Çok adımlı işlerde görev planı tutar. Bağımsız parçaları kendi bağlamı olan alt ajanlara verir; aynı yanıttaki görevler paralel çalışır. Uzun komutlar arka planda sürer.<br>`/todos` · `/agents` · `/ps`
5. **Siz onaylarsınız.** Dosya yazmadan ya da komut çalıştırmadan önce onay kartı açılır ve değişikliği diff olarak gösterir. Ne kadar serbest bırakacağınızı izin modu belirler; <kbd>Shift</kbd>+<kbd>Tab</kbd> ile de geçilir.<br>`/mode plan` · `/mode accept-edits`
6. **Test eder, özetler.** Testleri çalıştırır ve ne yaptığını özetler. Farkı inceleyin; beğenmezseniz son tur tek komutla geri alınır. Yarın kaldığınız yerden sürdürün.<br>`/diff` · `/undo` · `evren -c`

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/site/nasil-calisir-koyu.png">
    <img src="assets/site/nasil-calisir-acik.png" width="720" alt="Nasıl çalışır zaman çizelgesi: dikey bir çizgi üzerinde 1'den 6'ya numaralı adımlar; solda adım başlığı ve açıklaması, sağda kopyalanabilir komut kutuları. Adım 1 Kurun: sh install.sh, evren --version. Adım 2 evren yazın: evren. Adım 3 İsteğinizi yazın ya da söyleyin: evren &quot;testleri düzelt&quot;, evren --sesli. Adım 4 Planlar, işi alt ajanlara böler: /todos, /agents, /ps. Adım 5 Siz onaylarsınız: /mode plan, /mode accept-edits. Adım 6 Test eder, özetler: /diff, /undo, evren -c.">
  </picture>
</p>

**Örnek — test eder, düzeltir, yeniden test eder:** evren testi çalıştırır, kırmızıyı görür, kodu düzeltir ve testi yeniden
çalıştırır. Dosya değişiklikleri onay kartında renkli diff olarak gösterilir.

<p align="center">
  <img src="assets/kirmizi-yesil.gif" width="720" alt="Gerçek oturumdan kayıt: önce kırmızı test sonucu: FAILED, üç düğmede erişilebilir ad yok. Sonra index.html dosyasında üç düğmeye aria-label ekleyen diff. Son olarak yeşil sonuç: 5 test geçti.">
</p>
<p align="center"><sub>Kırmızı: 3 düğmenin erişilebilir adı yok → <code>index.html</code> düzeltmesi → yeşil: 5 test geçti.</sub></p>

## Özellik kataloğu

**Hepsi tek katalogda.** 23 kategoride 96 özellik; her biri tek satırlık özet ve ilgili komut ya da
kısayolla. Açmak için kategori adına tıklayın.

<details>
<summary><b>Kurulum ve kaldırma</b> · 3</summary>

_Tek ikili evren. Paketle ya da taşınabilir arşivle kurulur; Node, Python ya da başka bir CLI gerekmez._

- **Paketle veya arşivle kurulum**: macOS `.pkg`, Debian/Ubuntu `.deb`, Windows `.msi` ya da taşınabilir arşivdeki kurucuyla kurulur.
- **Kaldırma**: Kurulum yöntemine göre kaldırıcı; ~/.evren dizinine dokunulmaz. — `evren logout`
- **Sürüm ve yardım**: evren --version sürümü, evren --help ve evren &lt;alt komut&gt; --help kullanımı gösterir. — `evren help` `--version` `-V` `--help` `-h`

</details>

<details>
<summary><b>İlk kurulum sihirbazı ve anahtar yönetimi</b> · 2</summary>

_İlk açılışta anahtar, model ve izin modu sorulur. Anahtar işletim sistemi kasasında tutulur, diske düz metin yazılmaz._

- **İlk açılış sihirbazı**: Anahtar bulunamazsa evren açılırken üç adımlı sihirbaz çalışır: API anahtarı, varsayılan model, izin modu.
- **Giriş ve çıkış (login / logout)**: evren login anahtarı doğrulayıp kasaya yazar; evren logout kasa kaydını siler. Oturum içinde /login ve /logout aynı işi görür. — `/login` `/logout` `evren login` `evren logout`

</details>

<details>
<summary><b>Etkileşimli arayüz (TUI)</b> · 13</summary>

_Terminalin içinde açılan, sabit giriş kutusu ve durum çubuğu olan satır içi arayüz. Terminal yoksa veya EVREN_SIMPLE_UI=1 ise satır moduna düşer._

- **Etkileşimli oturum başlatma**: evren argümansız çalıştırılınca oturum açılır; evren "istem" ilk istemle açar. — `-m` `--mode` `-C`
- **Ekran düzeni ve durum çubuğu**: Tamamlanan çıktı terminal geçmişine yazılır; altta canlı bölüm, çok satırlı giriş kutusu (veya onay kartı) ve durum çubuğu durur. — `/status`
- **Klavye kısayolları (tam arayüz)**: Giriş kutusunda düzenleme, geçmiş, iptal, çıkış ve ses kısayolları. — `/help` <kbd>Enter</kbd> <kbd>Shift</kbd>+<kbd>Enter</kbd> <kbd>Alt</kbd>+<kbd>Enter</kbd>
- **Shift+Tab ile izin modu geçişi**: Shift+Tab izin modunu default → accept-edits → plan → default sırasıyla değiştirir. Oturum bypass ile açıldıysa döngü plan → bypass → default olur. — `/mode` `--mode` `--bypass` <kbd>Shift</kbd>+<kbd>Tab</kbd>
- **Slash komut menüsü**: Giriş '/' ile başlayınca eşleşen yerleşik komutlar, özel komutlar ve skill'ler menüde listelenir. — `/help` <kbd>Tab</kbd> <kbd>↑</kbd> <kbd>↓</kbd>
- **Onay kartı**: Onay gereken araç çağrısında giriş kutusunun yerine dört seçenekli kart açılır; dosya değişikliklerinde diff önizlemesi gösterilir. — <kbd>PgUp</kbd> <kbd>PgDn</kbd> <kbd>Esc</kbd>
- **İptal, çıkış ve mesaj kuyruğu**: Esc veya Ctrl+C çalışan yanıtı iptal eder; meşgulken Enter mesajı sıraya ekler. — `/exit` <kbd>Esc</kbd> <kbd>Ctrl</kbd>+<kbd>C</kbd> <kbd>Ctrl</kbd>+<kbd>D</kbd>
- **Yarıda kalan yanıtı sürdürme (Enter / devam)**: Yanıt akış ortasında bağlantı kopması ya da akış durması yüzünden yarıda kalırsa istek otomatik yeniden gönderilmez; boş Enter, yazılı ya da sesli "devam" kaldığı yerden tek adımda sürdürür. — `/compact` <kbd>Enter</kbd>
- **!komut ve #not girişleri**: !komut kabukta çalışır ve çıktısı bir sonraki isteğe eklenir; #not proje EVREN.md dosyasına not ekler. — `/memory`
- **Satır modu (basit arayüz)**: EVREN_SIMPLE_UI=1, TERM=dumb veya tam terminal yoksa klasik satır düzenleyici kullanılır. — <kbd>Shift</kbd>+<kbd>Tab</kbd> <kbd>Tab</kbd> <kbd>Ctrl</kbd>+<kbd>R</kbd>
- **Canlı araç ve alt ajan etkinliği**: Araç argümanı hazırlanırken gösterge, araç başlangıç/bitiş kartları ve alt ajan adımlarının ana ekrana canlı aktarımı. — `/agents`
- **Alt ajan kartları, durum rozetleri ve görev panosu (/ps)**: Her alt ajan, task çağrısının call_id'siyle eşlenen bir kartta açık bir durum rozetiyle görünür. /ps (eş adı /gorevler) model çalışırken bile görev panosunu anında basar. — `/ps` `/gorevler`
- **Option / AltGr tuşuyla yazılan karakterler**: macOS'ta terminalin “Option tuşunu Meta olarak kullan” ayarı açıkken Option+tuş birleşimleri (Türkçe-Q klavyede Option+3 = #) doğru karakteri yazar. — `/hafiza` <kbd>Alt</kbd>+<kbd>B</kbd> <kbd>Alt</kbd>+<kbd>F</kbd>

</details>

<details>
<summary><b>Alt komutlar ve genel bayraklar</b> · 3</summary>

_evren 15 alt komut (ve help) ile kök bayraklarla çalışır. -m, --mode, --bypass, -C, -v ve --dev her alt komutla birlikte kullanılabilir._

- **Alt komut özeti**: login, logout, doctor, models, quota, sessions, trust, init, update, ask, dinle, seslendir, mcp, karar, trace ve help. — `evren login` `evren logout` `evren doctor` `evren models` `evren quota`
- **Genel bayraklar**: -m/--model, --mode (eş adı --permission-mode), --bypass (eş adı --yolo), -C/--cd, -v/--verbose ve --dev alt komuttan önce veya sonra yazılabilir. — `-m` `--model` `--mode` `--permission-mode` `--bypass`
- **Alt komut adının istem sanılmasına karşı koruma**: evren -- models gibi tek kelimelik istem bir alt komut adıysa ücretli istek gönderilmez, açıklayıcı hata verilir. — `-p`

</details>

<details>
<summary><b>Slash komutları</b> · 6</summary>

_Etkileşimli oturumda / ile başlayan 35 yerleşik komut; özel komutlar ve skill'ler de / ile çağrılır. Tam liste: `/help`._

- **Oturum komutları**: /help, /clear, /compact, /resume, /sessions, /export, /exit. — `/help` `/clear` `/compact` `/resume` `/sessions`
- **Model ve mod komutları**: /model, /mode, /effort, /reasoning. — `/model` `/mode` `/effort` `/reasoning`
- **Dosya, geri alma ve güvenlik komutları**: /diff, /undo, /init, /memory, /hafiza, /todos, /ps, /gorevler, /permissions, /allow, /sandbox. — `/diff` `/undo` `/init` `/memory` `/hafiza`
- **Genişletme komutları**: /skills, /agents, /mcp, /hooks tanımlı genişletmeleri listeler. — `/skills` `/agents` `/mcp` `/hooks`
- **Ses ve yönlendirme komutları**: /oku [on|off] yanıtları sesli okur; /sesli [on|off] sesli sohbet modunu açar/kapatır; /routing [on|off] akıllı yönlendirmeyi bu oturumda açar/kapatır. — `/oku` `/sesli` `/routing`
- **Hesap ve durum komutları**: /status, /cost, /login, /logout, /doctor. — `/status` `/cost` `/login` `/logout` `/doctor`

</details>

<details>
<summary><b>Modeller ve model seçimi</b> · 4</summary>

_Yerleşik katalog ağsız çalışır; canlı liste ücretsiz /models ucundan alınır. Model komut satırı, ortam, ayar veya /model ile seçilir._

- **Model kataloğu**: evren models ajan olarak kullanılabilen sohbet modellerini bağlam penceresi ve fiyatla listeler. — `/model` `evren models` `--refresh` `--all`
- **Model seçimi ve önceliği**: Öncelik: -m &gt; EVREN_MODEL &gt; config.toml model &gt; deepseek-v4.1-flash. Devam ettirilen oturum kendi modeliyle sürer. — `/model` `-m` `--model`
- **Yedek modeller**: fallback_models yalnız açıkça tanımlanırsa, ana model 503/429/5xx/akış durması/model bulunamadı hatası verdiğinde sırayla denenir.
- **Akıl yürütme düzeyi ve düşünme metni**: /effort veya reasoning_effort ile low/medium/high; desteklemeyen modelde parametre gönderilmez. /reasoning düşünme metnini gösterir. — `/effort` `/reasoning`

</details>

<details>
<summary><b>İzin modları ve kurallar</b> · 5</summary>

_Dört izin modu ve allow/ask/deny kuralları. Tehlikeli komutlar her modda sorulur._

- **İzin modları**: default: yazma ve komut onaylı. accept-edits: proje içi düzenleme otomatik, komut onaylı. plan: yalnız okuma. bypass: her şey onaysız (tehlikeli komutlar hariç). — `/mode` `/permissions` `--mode` `--permission-mode` `--bypass` <kbd>Shift</kbd>+<kbd>Tab</kbd>
- **allow / ask / deny kuralları**: Kural biçimi araç veya araç(desen); * ve ? joker. Karar sırası: deny → plan kısıtı → ask/tehlikeli → allow ve oturum izinleri → mod varsayılanı. — `/allow` `/permissions` `--allow` `--deny`
- **Tehlikeli komut denetimi**: Özyinelemeli silme, sudo, iç içe kabuk (bash -c), kabuğa boru (… | sh, base64 -d … | bash), eval/source, satır içi kod (python -c, perl -e, ruby -e, node -e, php -r, deno eval, osascript -e), xargs, find -delete / find -exec rm, ev dizinindeki gizli dosya ve dizinlere (~/.ssh, ~/.gnupg, ~/.aws, ~/.config, ~/.zshrc…) dokunan mv/cp/rm/truncate/tee/sed -i ya da &gt; / &gt;&gt; yönlendirmesi, fork bombası, uzak curl/wget/ssh/scp/rsync/nc, git push/reset --hard/clean, paket yayınlama, disk işlemleri, launchctl/systemctl, crontab ve dinamik komut adları her modda onay ister.
- **Bileşik ve çözümlenemeyen komutlar**: ; && || | & ile bağlı komutlarda allow için her parça ayrı eşleşmelidir; | tail, | grep gibi zararsız filtreler muaftır.
- **Oturum içi 'hep izin ver'**: Onayda 'Evet, hep' seçilince dar bir oturum kuralı eklenir ve kartta önizlenir. — `/permissions`

</details>

<details>
<summary><b>Komut sandbox'ı</b> · 2</summary>

_bash aracı ve !komut işletim sistemi sandbox'ında çalışır: macOS seatbelt, Linux bubblewrap. Ağ varsayılan kapalı._

- **Sandbox modları**: auto: varsa sandbox, yoksa sandbox'sız. strict: sandbox yoksa komut reddedilir. off: sandbox yok. — `/sandbox` `/status`
- **/sandbox ile oturum içi kontrol**: /sandbox off bu oturumda yalıtımı kapatır, /sandbox on yeniden açar, /sandbox status arka ucu, ağ durumunu ve yazılabilir yolları gösterir. — `/sandbox`

</details>

<details>
<summary><b>Model araçları</b> · 10</summary>

_Modelin çağırabildiği yerleşik araçlar: dosya, arama, kabuk, arka plan, git, görev planı, web okuma ve arama, skill ve alt ajan. MCP araçları ayrıca eklenir._

- **Dosya okuma ve listeleme (read_file, list_dir)**: read_file satır numaralı okur (varsayılan 2000 satır, offset/limit ile sayfalama); list_dir .gitignore'a uyarak en çok 5 derinlik ve 500 girdi listeler.
- **Dosya yazma ve düzenleme (write_file, edit_file, multi_edit)**: write_file dosya oluşturur/değiştirir, edit_file tam metin eşleşmesiyle değiştirir, multi_edit çok dosyayı atomik değiştirir. — `/undo` `/diff`
- **Arama (grep, glob)**: grep Rust regex ile içerik arar (content / files_with_matches / count, bağlam satırı, büyük/küçük harf); glob ad desenleriyle dosya bulur (en çok 200, en yeni önce).
- **Kabuk (bash)**: Proje kökünde bash/sh ile komut çalıştırır; stdout+stderr ve çıkış kodu döner.
- **Arka plan süreçleri (run_in_background, bash_output, kill_bash, /ps)**: Uzun süren komutlar (dev sunucusu, izleyici) arka planda başlatılır; çıktısı bash_output ile okunur, kill_bash ile durdurulur. — `/ps`
- **Git araçları (git_status, git_diff, git_log, git_commit)**: Durum, fark, geçmiş ve yerel commit. Push yoktur. — `/diff`
- **Görev planı (todo_write, /todos)**: Model çok adımlı işlerde pending / in_progress / completed listesini tutar; ekranda ve /todos ile görünür. — `/todos`
- **Web sayfası okuma (web_fetch)**: Model, verilen adresteki sayfayı okunur metne çevirip okur. Her alan adı için onay sorulur; 'hep izin ver' yalnız o alan adına izin verir.
- **Web araması (web_search)**: Ayarlanan arama sağlayıcısından (kendi SearXNG'niz veya Brave Search API) başlık, adres ve kısa özet döndürür. Varsayılan kapalıdır: sağlayıcı ayarlanmadıkça sorgu hiçbir yere gitmez.
- **Görme aracı (look): ekrana ve görsellere bakma**: Model, "ekranda ne var", "bu hata ne diyor", "şu düğme nerede", "şu resme bak" gibi isteklerde ekran görüntüsü alır ya da verilen görsel/PDF dosyasına bakar ve kısa, sesli okunabilir Türkçe anlatım döndürür. Komut yoktur; araç doğal dilden kendiliğinden çağrılır.

</details>

<details>
<summary><b>Diff, geri alma ve checkpoint</b> · 2</summary>

_Her turun dosya değişiklikleri önceden saklanır; /undo son turu geri alır, /diff farkı gösterir._

- **Tur bazlı checkpoint ve /undo**: write_file, edit_file ve multi_edit öncesi dosyanın tur başındaki hâli saklanır; /undo son değişiklik yapılan turu geri yükler. — `/undo`
- **Diff önizleme ve /diff**: Onay kartında renkli birleşik diff; /diff git deposunda git diff HEAD, değilse oturumda değişen dosyaları gösterir. — `/diff`

</details>

<details>
<summary><b>Oturumlar ve devam ettirme</b> · 3</summary>

_Her oturum ~/.evren/sessions altında eklemeli JSONL olarak saklanır; -c, -r ve /resume ile devam edilir._

- **Kalıcı oturum kaydı**: Mesajlar, kullanım, sıkıştırma ve başlık satır satır JSONL'e yazılır; --no-session kaydetmez. — `--no-session`
- **Devam ettirme (-c, -r, /resume)**: -c bu projedeki son oturuma, -r &lt;kimlik&gt; belirli oturuma (benzersiz önek yeterli), argümansız -r son oturuma devam eder. Son 30 mesaj ekrana yeniden çizilir. — `/resume` `/sessions` `evren sessions` `-c` `--continue`
- **Dışa aktarma ve yeni oturum**: /export [dosya] konuşmayı proje içine markdown kaydeder; /clear aynı ayarlarla yeni oturum açar. — `/export` `/clear`

</details>

<details>
<summary><b>Bağlam yönetimi ve sıkıştırma</b> · 3</summary>

_Bağlam doluluğu izlenir; eşikte önce eski araç çıktıları kısaltılır, yetmezse model özet çıkarır._

- **Otomatik sıkıştırma**: Doluluk compact_threshold oranına (varsayılan 0.8) ulaşınca otomatik sıkıştırma yapılır; sunucu bağlam aşımı bildirirse bir kez sıkıştırıp tekrar denenir. — `/status`
- **Elle sıkıştırma (/compact)**: /compact [odak] konuşmayı özetler; isteğe bağlı odak metni özette nelerin korunacağını belirtir. — `/compact`
- **İstem önbelleği**: Sistem istemi ve araç sırası bayt düzeyinde sabit tutulur, geçmiş yalnız eklenir; böylece sunucu önbelleği yüksek isabet verir. — `/cost`

</details>

<details>
<summary><b>EVREN.md ve proje hafızası</b> · 3</summary>

_EVREN.md dosyaları her oturumda sistem istemine yüklenir; #not ile not eklenir._

- **EVREN.md yükleme sırası**: ~/.evren/EVREN.md → üst dizinlerdeki EVREN.md'ler (git köküne kadar) → &lt;kök&gt;/EVREN.md → &lt;kök&gt;/.evren/EVREN.md → &lt;kök&gt;/EVREN.local.md. — `/memory`
- **Not ekleme (#not, /memory add, /hafiza)**: #not, /memory add &lt;not&gt; veya /hafiza &lt;not&gt; proje kökündeki EVREN.md'nin ## Notlar bölümüne madde ekler. — `/memory` `/hafiza`
- **EVREN.md oluşturma (evren init, /init)**: evren init ağsız bir şablon yazar; /init modelden kod tabanını inceleyip dosyayı hazırlamasını ister. — `/init` `evren init`

</details>

<details>
<summary><b>Yapılandırma ve güven modeli</b> · 4</summary>

_Katmanlı ayarlar: varsayılan → ~/.evren/config.toml → (güvenilen) .evren/config.toml → EVREN_MODEL → komut satırı. Başka araçların ayarları okunmaz._

- **Kullanıcı dizini (~/.evren)**: config.toml, EVREN.md, trusted.json, history.txt, models.json, sessions/, skills/, commands/, agents/, updates/, traces/ (yalnız geliştirici izi açıkken). EVREN_HOME ile değiştirilebilir.
- **config.toml katmanları ve kuralları**: Tekil değerlerde üst katman kazanır; permissions, hooks ve mcp_servers birleştirilir; bilinmeyen anahtar hatadır. — `evren doctor`
- **Güven modeli (evren trust)**: Proje .evren/config.toml dosyası, proje evren trust ile güvenilir işaretlenene kadar kısıtlı okunur. — `evren trust` `-C`
- **Ortam değişkenleri**: EVREN_LLM_API_KEY, EVREN_MODEL, EVREN_HOME, EVREN_CREDENTIAL_STORE, EVREN_SIMPLE_UI, EVREN_UPDATE_MANIFEST, EVREN_DEV, NO_COLOR; test ve kayıt için EVREN_VOICE_INPUT, EVREN_TTS_SAVE_DIR.

</details>

<details>
<summary><b>Skill'ler, özel komutlar, alt ajanlar, hook'lar ve MCP</b> · 8</summary>

_Markdown dosyalarıyla skill, slash komutu ve alt ajan; config.toml ile hook tanımlanır. MCP sunucuları (yerel stdio veya uzak HTTP) config.toml'a elle ya da evren mcp ile eklenir._

- **Skill'ler**: ~/.evren/skills/&lt;ad&gt;/SKILL.md veya .evren/skills/&lt;ad&gt;/SKILL.md; model uygun istekte skill aracıyla yükler, kullanıcı /&lt;ad&gt; ile çağırır. — `/skills`
- **Özel slash komutları**: ~/.evren/commands/*.md veya .evren/commands/*.md; bir alt dizin dizin:ad olur. $ARGUMENTS ve $1…$9 yer tutucuları doldurulur. — `/help`
- **Alt ajanlar (task aracı)**: Model task aracıyla işi kendi bağlamı olan alt ajana devreder. Yerleşik: general (tüm araçlar) ve explore (salt okuma). Aynı yanıttaki birden çok task paralel çalışır. — `/agents`
- **Alt ajan modeli seçimi (task model alanı)**: Model task aracının isteğe bağlı model alanıyla alt ajanı başka bir modelde çalıştırır: mekanik iş için ucuz model, zor tasarım için pahalı model, görsel iş için görsel model.
- **Hook'lar**: session_start, user_prompt_submit, pre_tool_use, post_tool_use, stop olaylarında program çalıştırır; kabuk yorumlanmaz. — `/hooks`
- **MCP sunucuları (stdio ve uzak HTTP)**: [mcp_servers.&lt;ad&gt;] ile tanımlanan yerel (stdio) veya uzak (Streamable HTTP) sunucuların araçları mcp__&lt;sunucu&gt;__&lt;araç&gt; adıyla sunulur. — `/mcp`
- **Uzak MCP sunucuları (Streamable HTTP, OAuth)**: transport = "http" ile https adresindeki MCP sunucusuna bağlanılır; statik başlıkla (örn. Authorization = "Bearer ${TOKEN}") veya evren mcp login ile OAuth 2.1 girişiyle yetkilendirilir.
- **evren mcp (add, list, get, remove, login, logout)**: MCP sunucularını ayar dosyasını elle düzenlemeden ekler, listeler, gösterir ve kaldırır; uzak sunucular için OAuth girişi yapar. — `evren mcp` `-t` `--transport` `-s` `--scope`

</details>

<details>
<summary><b>Başsız mod ve JSON çıktısı</b> · 4</summary>

_Betik ve CI için evren -p, stdin borusu ve evren ask; çıktı metin, JSON veya satır satır JSON._

- **Başsız çalıştırma (-p ve stdin)**: evren -p "istem" çalıştırır, yazdırır ve çıkar. stdin terminal değilse başsız mod kendiliğinden açılır. — `-p` `--print` `--max-turns` `-v` `--verbose`
- **JSON ve stream-json çıktısı**: --output-format json tek sonuç nesnesi, stream-json her olay için bir satır JSON ve en sonda result nesnesi yazar. — `--output-format`
- **evren ask**: Tek soru sorar; başsız, yalnız metin çıktı, oturum kaydedilmez. — `evren ask` `-m` `--mode`
- **Çıkış kodları**: 0 tamamlandı; 1 hata, bütçe/tur sınırı/watchdog durdurması, eksik anahtar, boş istem; 2 geçersiz argüman; 130 Ctrl+C iptali.

</details>

<details>
<summary><b>Kredi takibi, bütçe ve kota</b> · 3</summary>

_Token ve tahmini kredi canlı izlenir; görev ve oturum bütçesi tanımlanabilir; hesap kotası ücretsiz sorgulanır._

- **Kredi ve token takibi (/cost)**: Durum çubuğunda tahmini kredi; /cost istek sayısı, girdi/çıktı/düşünme tokenları, önbellek oranı, model kırılımı ve hesap kotası. — `/cost`
- **Bütçe sınırları**: [budget] ile görev başına token, görev başına kredi ve oturum başına kredi sınırı.
- **Hesap kotası (evren quota)**: evren quota hesap kotasını ve kalan krediyi JSON olarak yazar (ücretsiz istek). — `/cost` `evren quota`

</details>

<details>
<summary><b>Akıllı yönlendirme (laya)</b> · 2</summary>

_Görev başında karar modeli laya isteği sınıflandırır (soru, küçük düzenleme, çok dosyalı, mimari, görsel) ve gerekirse modeli seçer. Varsayılan kapalı._

- **Görev başında yönlendirme**: [routing] mode = "auto" veya /routing on ile açılır; her kullanıcı isteğinin başında karar ve güven ekranda '↳ laya: tür · güven → model' olarak gösterilir. — `/routing`
- **evren karar**: Bir isteğin yönlendirme kararını (tür, model, araç gereksinimi, güven, gerekçe, maliyet) gösterir; ayardan bağımsızdır. — `evren karar` `--gorsel` `--json`

</details>

<details>
<summary><b>Ses: sesle yazma ve sesli yanıt</b> · 6</summary>

_Eller serbest sesli sohbet ve mikrofonla konuşup metne çevirme (qwen3-asr, ~0.011 CR/dk) ve yanıtları seslendirme (voxcpm2, ~0.0023 CR/dk)._

- **Sesli sohbet modu (--sesli, /sesli)**: Boştayken dinler, konuşma bitince (sessizlik algılanınca) metni kendiliğinden gönderir, yanıtı konuşma diline uygun biçimde seslendirir. Görme güçlüğü olan kullanıcılar için tasarlandı. — `/sesli` `/oku` `--sesli` `--voice` <kbd>Ctrl</kbd>+<kbd>R</kbd> <kbd>Esc</kbd>
- **Ctrl+R ile sesle yazma**: Tam arayüzde Ctrl+R kaydı başlatır; tekrar Ctrl+R veya Enter bitirir, Esc iptal eder. Çözümlenen metin giriş kutusuna eklenir, düzenleyip Enter ile gönderilir. — <kbd>Ctrl</kbd>+<kbd>R</kbd> <kbd>Enter</kbd> <kbd>Esc</kbd>
- **evren dinle**: Mikrofonla konuşur veya ses dosyasını çevirir, metni stdout'a yazar. — `evren dinle` `--sure` `--dosya` `--dil` `--ipucu`
- **/oku ile sesli yanıt**: /oku on görev bitince yanıtı seslendirir; kod blokları, tablolar, URL ve markdown işaretleri okunmaz. — `/oku` <kbd>Esc</kbd>
- **evren seslendir**: Metni seslendirir; -o yoksa çalar, -o ile .wav veya .mp3 dosyasına yazar. — `evren seslendir` `-o` `--cikti` `--hiz` `--ses`
- **Sesli mod test ve kayıt kancaları (EVREN_VOICE_INPUT, EVREN_TTS_SAVE_DIR)**: Yalnız test ve kayıt içindir: sesli sohbette mikrofon yerine WAV dosyalarını dinletir ve seslendirilen her sesi bir dizine kaydeder. Yalnız ortam değişkeniyle açılır; son kullanıcıya gerekmez. — `--sesli`

</details>

<details>
<summary><b>Güncelleme ve imza doğrulama</b> · 2</summary>

_evren update imzalı manifestle sürüm denetler ve taşınabilir kurulumu atomik günceller. Bu derlemede güncelleme kanalı yapılandırılmamıştır._

- **evren update**: --check yalnız denetler; argümansız denetleyip onayla kurar. — `evren update` `--check`
- **İmza ve bütünlük doğrulaması**: Manifest minisign imzasıyla, ikili boyut ve SHA256 ile doğrulanır; yeni ikili --version ile denenip atomik değiştirilir. — `evren update`

</details>

<details>
<summary><b>Ortam denetimi (doctor)</b> · 1</summary>

_evren doctor ağsız denetim yapar; --online ücretsiz API uçlarını da sorgular._

- **evren doctor**: Sürüm/platform, ev dizini, yapılandırma, model, anahtar, sandbox, git, proje ve güven durumu, yok sayılan proje ayarları, hatalı tanımlar, EVREN.md sayısı ve MCP sunucu sayısı. — `/doctor` `evren doctor` `--online`

</details>

<details>
<summary><b>Geliştirici izi (--dev ve evren trace)</b> · 3</summary>

_Hata ayıklama için API'ye giden ve gelen her isteği yerel diske kaydeder ve ağsız inceler. Varsayılan kapalıdır; yalnız kullanıcı açar._

- **Geliştirici izi kaydı (--dev, EVREN_DEV, [dev])**: evren --dev (veya EVREN_DEV=1, ya da kullanıcı ayarında [dev] trace = true) API'ye giden/gelen her HTTP denemesini ~/.evren/traces/&lt;tarih&gt;/&lt;saat&gt;-&lt;pid&gt;.jsonl dosyasına yazar. — `/dev` `--dev`
- **evren trace (list, show, diff, check, export, oturumlar, serve)**: Kaydedilmiş izleri ağsız inceler: anahtar istemez, kredi harcamaz, yalnız ~/.evren/traces okunur. — `evren trace` `-n` `--sayi` `--oturum` `--session`
- **Yerel dev arayüzü (--dev-open, evren trace serve)**: Geliştirici izini tarayıcıda gösteren, yalnız 127.0.0.1'de dinleyen, erişim belirteçli ve salt okunur küçük web arayüzü. --dev ile canlı, evren trace serve ile kayıtlı izler için açılır. — `/dev` `evren trace` `--dev` `--dev-open` `--port`

</details>

<details>
<summary><b>Gizlilik ve güvenlik</b> · 4</summary>

_Anahtar diske yazılmaz, gizli değerler maskelenir, telemetri yoktur; model ve araç çıktıları güvenilmeyen girdi sayılır._

- **Gizli bilgi maskeleme**: Araç ve !komut çıktılarında API anahtarı ve bilinen sır kalıpları (GitHub, AWS, Slack, GitLab belirteçleri, sk- anahtarları, özel anahtar blokları) [GİZLİ] ile değiştirilir.
- **Anahtar ve ortam güvenliği**: Anahtar düz metin yazılmaz, loglanmaz; bash, hook ve MCP süreçlerine aktarılmaz. Gizli adlı ortam değişkenleri alt süreçlerden temizlenir.
- **Çalışma alanı yol politikası**: Kök dışına çıkış, sembolik bağlantı kaçışı, kontrol karakterleri ve hassas dosyalar (.env, *.pem, *.key, id_rsa*, .npmrc, .netrc…) reddedilir.
- **Veri akışı ve telemetri**: Telemetri yoktur. İstemler, okunan dosyalar, komut çıktıları ve EVREN.md içeriği EVREN API'ye gider. Bunun dışında program yalnız şunlara bağlanır: yapılandırılmışsa güncelleme adresi, kullanıcının tanımladığı MCP sunucuları, model web_fetch ile okumak istediğinde izin verilen web adresleri ve [web] search ayarlanmışsa arama sağlayıcısı.

</details>

## Kurulum

Tek ikili; paketle ya da taşınabilir arşivle kurulur. Paketler [GitHub Releases](https://github.com/evrencli/evrencli/releases/latest) sayfasındadır.

**Tek satırla kurulum:**

```sh
# macOS, Linux
curl -fsSL https://evrencli.github.io/install.sh | sh
```

```powershell
# Windows (PowerShell)
irm https://evrencli.github.io/install.ps1 | iex
```

**Ya da dosyayı kendiniz indirin:**

| Sistem | Paket | Taşınabilir arşiv |
|---|---|---|
| macOS, Apple Silicon (M1 ve sonrası, macOS 11+) | [`evren-0.2.0-alpha.9.3-aarch64-apple-darwin.pkg`](https://github.com/evrencli/evrencli/releases/latest/download/evren-0.2.0-alpha.9.3-aarch64-apple-darwin.pkg) | [`evren-0.2.0-alpha.9.3-aarch64-apple-darwin.tar.gz`](https://github.com/evrencli/evrencli/releases/latest/download/evren-0.2.0-alpha.9.3-aarch64-apple-darwin.tar.gz) |
| macOS, Intel (macOS 11+) | [`evren-0.2.0-alpha.9.3-x86_64-apple-darwin.pkg`](https://github.com/evrencli/evrencli/releases/latest/download/evren-0.2.0-alpha.9.3-x86_64-apple-darwin.pkg) | [`evren-0.2.0-alpha.9.3-x86_64-apple-darwin.tar.gz`](https://github.com/evrencli/evrencli/releases/latest/download/evren-0.2.0-alpha.9.3-x86_64-apple-darwin.tar.gz) |
| Linux x86_64 (glibc 2.30+: Debian 11+, Ubuntu 20.04+ …) | [`evren-0.2.0-alpha.9.3-x86_64-unknown-linux-gnu.deb`](https://github.com/evrencli/evrencli/releases/latest/download/evren-0.2.0-alpha.9.3-x86_64-unknown-linux-gnu.deb) | [`evren-0.2.0-alpha.9.3-x86_64-unknown-linux-gnu.tar.gz`](https://github.com/evrencli/evrencli/releases/latest/download/evren-0.2.0-alpha.9.3-x86_64-unknown-linux-gnu.tar.gz) |
| Linux arm64 (aynı dağıtımlar) | [`evren-0.2.0-alpha.9.3-aarch64-unknown-linux-gnu.deb`](https://github.com/evrencli/evrencli/releases/latest/download/evren-0.2.0-alpha.9.3-aarch64-unknown-linux-gnu.deb) | [`evren-0.2.0-alpha.9.3-aarch64-unknown-linux-gnu.tar.gz`](https://github.com/evrencli/evrencli/releases/latest/download/evren-0.2.0-alpha.9.3-aarch64-unknown-linux-gnu.tar.gz) |
| Windows x64 (Windows 10/11) | [`evren-0.2.0-alpha.9.3-x86_64-pc-windows-msvc.msi`](https://github.com/evrencli/evrencli/releases/latest/download/evren-0.2.0-alpha.9.3-x86_64-pc-windows-msvc.msi) | [`evren-0.2.0-alpha.9.3-x86_64-pc-windows-msvc.zip`](https://github.com/evrencli/evrencli/releases/latest/download/evren-0.2.0-alpha.9.3-x86_64-pc-windows-msvc.zip) |
| Windows ARM64 (deneysel) | [`evren-0.2.0-alpha.9.3-aarch64-pc-windows-msvc.msi`](https://github.com/evrencli/evrencli/releases/latest/download/evren-0.2.0-alpha.9.3-aarch64-pc-windows-msvc.msi) | [`evren-0.2.0-alpha.9.3-aarch64-pc-windows-msvc.zip`](https://github.com/evrencli/evrencli/releases/latest/download/evren-0.2.0-alpha.9.3-aarch64-pc-windows-msvc.zip) |

### 1. İndirdiğiniz dosyayı doğrulayın

Her sürümde tüm dosyaların SHA256 özetlerini içeren `SHA256SUMS.txt` bulunur. Kurmadan önce indirdiğiniz dosyayı denetleyin:

```sh
# macOS
grep 'aarch64-apple-darwin.pkg$' SHA256SUMS.txt | shasum -a 256 -c

# Linux
grep 'x86_64-unknown-linux-gnu.deb$' SHA256SUMS.txt | sha256sum -c
```

```powershell
# Windows
(Get-FileHash evren-0.2.0-alpha.9.3-x86_64-pc-windows-msvc.msi).Hash -eq (Select-String 'x86_64-pc-windows-msvc.msi$' SHA256SUMS.txt).Line.Split()[0]
```

Çıktıda `OK` (Windows'ta `True`) görmelisiniz. Linux'ta indirdiğiniz tüm dosyaları birden denetlemek için:
`sha256sum -c --ignore-missing SHA256SUMS.txt`.

### 2a. macOS

**Paketle (önerilen):** `.pkg` dosyasını çift tıklayın ya da terminalden kurun:

```sh
sudo installer -pkg evren-0.2.0-alpha.9.3-aarch64-apple-darwin.pkg -target /   # Intel Mac için x86_64 dosyası
```

`evren`, `/usr/local/bin/evren` olarak kurulur.

> [!WARNING]
> Paketler henüz Apple tarafından imzalanmış ve onaylanmış (notarize) değildir. Tarayıcıyla indirdiğiniz `.pkg` dosyasını
> çift tıkladığınızda macOS “doğrulanamadı” uyarısı verirse Finder'da dosyaya **sağ tıklayıp Aç** deyin; macOS 15 ve
> sonrasında **Sistem Ayarları › Gizlilik ve Güvenlik** bölümündeki **Yine de Aç** düğmesini kullanın. Bunu yalnızca SHA256
> doğrulaması başarılıysa yapın. Yukarıdaki `installer` komutu bu uyarıyı göstermez.

**Arşivle (yönetici izni gerekmez):**

```sh
tar xzf evren-0.2.0-alpha.9.3-aarch64-apple-darwin.tar.gz
cd evren-0.2.0-alpha.9.3-aarch64-apple-darwin
sh install.sh            # ~/.local/bin/evren; PATH satırını kabuk dosyanıza bir kez ekler
```

### 2b. Linux

**Debian / Ubuntu paketi:**

```sh
sudo apt install ./evren-0.2.0-alpha.9.3-x86_64-unknown-linux-gnu.deb   # arm64 için aarch64 dosyası
```

`apt`, ses için gereken `libasound2` (Ubuntu 24.04 ve sonrasında `libasound2t64`) bağımlılığını kendisi kurar.

**Arşivle (diğer dağıtımlar, yönetici izni gerekmez):**

```sh
tar xzf evren-0.2.0-alpha.9.3-x86_64-unknown-linux-gnu.tar.gz
cd evren-0.2.0-alpha.9.3-x86_64-unknown-linux-gnu
sh install.sh            # ~/.local/bin/evren
```

Arşivle kurduğunuzda ALSA kitaplığının yüklü olması gerekir (`libasound2`; Fedora'da `alsa-lib`). Komut sandbox'ı için
`bubblewrap` paketini kurmanız önerilir.

### 2c. Windows

**Tek satırla (önerilen, yönetici izni gerekmez):** PowerShell'de çalıştırın. Paketi indirir, SHA256 ile doğrular, PATH'e ekler:

```powershell
irm https://evrencli.github.io/install.ps1 | iex
```

**Paketle:** `.msi` dosyasını çift tıklayın ya da terminalden kurun (yönetici izni ister):

```powershell
msiexec /i evren-0.2.0-alpha.9.3-x86_64-pc-windows-msvc.msi
```

**Arşivle (yönetici izni gerekmez):**

```powershell
Expand-Archive evren-0.2.0-alpha.9.3-x86_64-pc-windows-msvc.zip .
cd evren-0.2.0-alpha.9.3-x86_64-pc-windows-msvc
powershell -ExecutionPolicy Bypass -File .\install.ps1
```

> [!WARNING]
> Windows paketleri henüz imzalı değildir; Windows “bilinmeyen yayıncı” uyarısı gösterebilir. Yalnız SHA256 doğrulaması
> başarılıysa devam edin. ARM64 paketleri gerçek bir ARM cihazda denenmedi.

Tek satırla ya da arşivle kurulan sürümü kaldırmak için:

```powershell
& ([scriptblock]::Create((irm https://evrencli.github.io/install.ps1))) -Uninstall
```

### 3. Kurulumu denetleyin

**Yeni bir terminal açın** (PATH değişikliği yalnız yeni terminalde görünür):

```sh
evren --version          # evren 0.2.0-alpha.9.3
evren doctor             # ortam denetimi; ağa çıkmaz
```

`install.sh` seçenekleri: `--prefix DİZİN`, `--no-modify-path`, `--dry-run`, `--upgrade`, `--uninstall`.
Kaldırma: macOS paketinde `sudo sh /usr/local/share/evren/uninstall.sh`, Linux paketinde `sudo apt remove evren`,
arşivde `sh install.sh --uninstall`; Windows'ta .msi için Ayarlar › Uygulamalar, arşiv için `install.ps1 -Uninstall`. `~/.evren` dizini silinmez;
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

İlk açılışta anahtar yoksa evren bir kurulum sihirbazı açar: anahtar, varsayılan model ve izin modu sorulur. Sonrası tek cümle.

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

## Sık sorulan sorular

#### Kurulum

<details>
<summary><b>Hangi sistemlerde çalışır?</b></summary>

macOS 11+ (Apple Silicon ve Intel), Linux (x86_64 ve arm64; glibc 2.30+) ve Windows 10/11 (x64; ARM64 deneysel). Her platformun kendi paketi ve kurulum adımları [Kurulum](#kurulum) bölümünde.
</details>

<details>
<summary><b>Node, Python ya da başka bir program gerekir mi?</b></summary>

Hayır. evren tek bir ikilidir. Tek satırlık komutla, paketle ya da taşınabilir arşivdeki kurucuyla kurulur.
</details>

<details>
<summary><b>Nereden indiririm?</b></summary>

Bu deponun [Releases](https://github.com/evrencli/evrencli/releases/latest) sayfasından. Kurmadan önce dosyanın SHA256
özetini `SHA256SUMS.txt` ile doğrulayın.
</details>

<details>
<summary><b>Nasıl kaldırırım?</b></summary>

Arşiv kurulumunda `sh install.sh --uninstall`, Linux paketinde `sudo apt remove evren`, macOS paketinde
`sudo sh /usr/local/share/evren/uninstall.sh`. Kaldırıcılar `~/.evren` dizinine ve kasadaki anahtara dokunmaz; isterseniz
önce `evren logout` çalıştırın.
</details>

#### Anahtar ve gizlilik

<details>
<summary><b>API anahtarım nerede saklanır?</b></summary>

İşletim sistemi kasasında: macOS Anahtar Zinciri, Linux Secret Service. Ayar dosyasına ya da diske düz metin olarak
yazılmaz, loglanmaz. Kasa yoksa anahtar yalnız açık oturum boyunca bellekte tutulur. `EVREN_LLM_API_KEY` tanımlıysa her
zaman önceliklidir.
</details>

<details>
<summary><b>Komut çıktılarındaki sırlar modele gider mi?</b></summary>

Araç ve `!komut` çıktılarındaki API anahtarı ve bilinen sır kalıpları (GitHub, AWS, Slack, GitLab belirteçleri, `sk-`
anahtarları, özel anahtar blokları) modele, oturum kaydına ve ekrana gitmeden önce `[GİZLİ]` ile değiştirilir. Bu en iyi
çaba korumasıdır; her sırrı yakalamaz.
</details>

<details>
<summary><b>Telemetri var mı? Hangi veriler nereye gider?</b></summary>

Telemetri yoktur. İstemleriniz, okunan dosyalar, komut çıktıları ve `EVREN.md` içeriği EVREN API'ye gönderilir. Oturum
dosyaları `~/.evren/sessions` altında düz metindir; paylaşamayacağınız kod içeren projelerde kullanmayın.
</details>

<details>
<summary><b>Anahtarım alt süreçlere geçer mi?</b></summary>

Hayır. Anahtar bash, hook ve MCP süreçlerine aktarılmaz. Adında KEY, TOKEN, SECRET, PASSWORD gibi ifadeler geçen ortam
değişkenleri de alt süreçlerden temizlenir.
</details>

#### İzinler

<details>
<summary><b>evren benden habersiz dosya değiştirir mi?</b></summary>

Varsayılan `default` modunda her dosya yazma ve komut, değişikliği diff olarak gösteren bir onay kartıyla sorulur.
`accept-edits` proje içi düzenlemeleri otomatik yapar, komutları sorar. `plan` yalnız okur. `bypass` onaysız çalışır;
tehlikeli komutlar orada da sorulur.
</details>

<details>
<summary><b>Hangi komutlar her zaman sorulur?</b></summary>

Özyinelemeli silme, `sudo`, iç içe kabuk, `eval`/`source`, uzak `curl`/`wget`/`ssh`, `git push` / `reset --hard` / `clean`,
paket yayınlama, disk işlemleri, `crontab` ve benzerleri her modda onay ister. Başsız modda sorulamadıkları için
reddedilir.
</details>

<details>
<summary><b>Bypass modunda bile neden onay soruyor?</b></summary>

`git push`, özyinelemeli silme, `sudo` ya da uzak sunucuya bağlanma gibi geri dönüşü zor komutlar bilerek her modda sorulur.
Bypass yalnız sıradan dosya düzenlemelerini ve güvenli komutları onaysız çalıştırır.
</details>

<details>
<summary><b>Sandbox ne yapar?</b></summary>

bash aracı ve `!komut` macOS'ta seatbelt, Linux'ta bubblewrap sandbox'ında çalışır. Yazma proje kökü ve geçici dizinlerle
sınırlıdır; `~/.ssh`, `~/.aws` gibi dizinler okunamaz; ağ varsayılan kapalıdır.
</details>

<details>
<summary><b>Bir değişikliği nasıl geri alırım?</b></summary>

`/undo` son turun dosya değişikliklerini geri yükler, `/diff` farkı gösterir. Oturumu devam ettirdikten sonra da çalışır.
bash komutlarının etkileri geri alınmaz.
</details>

#### Sesli mod

<details>
<summary><b>Klavye kullanmadan çalışabilir miyim?</b></summary>

`evren --sesli` ya da oturumda `/sesli on` sesli sohbet modunu açar: evren dinler, susunca isteği gönderir ve yanıtı
seslendirir. Onay soruları da sesli sorulur; “evet”, “hayır”, “hep izin ver” gibi yanıtlar anlaşılır. Görme güçlüğü olan
kullanıcılar için tasarlandı.
</details>

<details>
<summary><b>Ekran okuyucuyla kullanabilir miyim?</b></summary>

Evet, sesli mod bunun için tasarlandı: istekler, onaylar ve yanıtlar sesle yürür, arayüz sakin modda animasyonsuz çalışır,
`/ps` görev panosu simge yerine sözcüklerle düz metin yazar. Sorun yaşarsanız lütfen bir Issue açın; erişilebilirlik
geri bildirimleri önceliklidir.
</details>

<details>
<summary><b>Sesli mod ne gerektirir?</b></summary>

Bir mikrofon ve EVREN API anahtarı. Her konuşma ve her sesli yanıt kredi harcar. macOS'ta terminal uygulamasına mikrofon
izni gerekir; Linux'ta sesle yazma için ALSA kullanılır.
</details>

<details>
<summary><b>Ses kendiliğinden çalar mı?</b></summary>

Hayır. Sesli yanıt yalnız `/oku on` ya da sesli sohbet modu açıkken çalar; <kbd>Esc</kbd> çalan sesi keser. Tam arayüzde
<kbd>Ctrl</kbd>+<kbd>R</kbd> ile sesle yazdığınızda metin kendiliğinden gönderilmez, önce düzenleyebilirsiniz.
</details>

#### Alt ajanlar

<details>
<summary><b>Alt ajan nedir?</b></summary>

Ajan bir işi task aracıyla kendi bağlamı olan bir alt ajana devreder. Yerleşik iki tür vardır: `general` (tüm araçlar) ve
`explore` (salt okuma). Aynı yanıttaki görevler paralel çalışır.
</details>

<details>
<summary><b>Alt ajanlar izinleri aşabilir mi?</b></summary>

Hayır. Alt ajan ana oturumun izin modu ve kurallarıyla çalışır; onay gereken işlemler ana ekrana `[ajan#N]` önekiyle gelir
ve sırayla sorulur. Kullanımı ana sayaca eklenir.
</details>

<details>
<summary><b>Kendi alt ajanımı tanımlayabilir miyim?</b></summary>

Evet: `~/.evren/agents/<ad>.md` ya da `.evren/agents/<ad>.md` dosyasında `name` ve `description` zorunlu, `tools` ve
`model` isteğe bağlı. `/agents` tanımlı alt ajanları listeler.
</details>

#### Maliyet ve ağ

<details>
<summary><b>evren'i kullanmak ücretli mi?</b></summary>

evren'in kendisi ücretsiz indirilir. Model çağrıları kendi EVREN API hesabınızdan kredi harcar. Tahmini harcama durum
satırında görünür; `/cost` oturumun, `evren quota` hesabın durumunu gösterir.
</details>

<details>
<summary><b>Ne kadar harcadığımı nasıl görürüm?</b></summary>

Kullanım şeffaftır: durum satırı her yanıttan sonra token, önbellek oranı ve tahmini krediyi gösterir. `/cost` istek
sayısını, girdi/çıktı/düşünme tokenlarını, model kırılımını ve hesap kotasını verir; `evren quota` kotayı JSON olarak yazar.
Kesin tutar sunucunun hesabıdır.
</details>

<details>
<summary><b>Harcamaya sınır koyabilir miyim?</b></summary>

Evet. `config.toml`'daki `[budget]` bölümüyle görev başına token, görev başına ve oturum başına kredi sınırı tanımlanır;
sınır dolunca görev durur. Varsayılan olarak sınır yoktur.
</details>

<details>
<summary><b>İnternetsiz ne çalışır?</b></summary>

Model çağrısı gereken her şey EVREN API'ye bağlanır. `evren doctor`, `evren models`, `evren init` ve `evren sessions` ağa
çıkmaz. Anahtar doğrulama ve canlı model listesi ücretsiz uçları kullanır, kredi harcamaz.
</details>

<details>
<summary><b>evren başka nerelere bağlanır?</b></summary>

EVREN API'ye ve yapılandırılmışsa güncelleme adresine. Komut sandbox'ında ağ varsayılan kapalıdır. Web sayfası okuma
(`web_fetch`) her alan adı için ayrıca izin ister; web araması varsayılan kapalıdır. MCP sunucularını yalnız siz
tanımlarsınız.
</details>

#### Proje

<details>
<summary><b>evren resmî bir EVREN ürünü mü?</b></summary>

Hayır. EVREN CLI bağımsız bir topluluk projesidir; SSYZ veya EVREN tarafından yayımlanmış resmî bir istemci değildir.
</details>

<details>
<summary><b>Hangi modellerle çalışır?</b></summary>

Yerleşik katalogda `deepseek-v4.1-flash` (varsayılan), `qwen3.8-flash-next`, `gemma-4-31b` ve `glm-5.3` bulunur.
`evren models` listeler; `-m` bayrağı ya da `/model` ile seçilir.
</details>

<details>
<summary><b>Bu depoda kaynak kod neden yok?</b></summary>

Bu depo, derlenmiş sürümleri, belgeleri ve tanıtım materyallerini dağıtmak içindir. Hata bildirimi ve öneriler için
Issues bölümünü kullanabilirsiniz.
</details>

## Sürümler

Tüm sürümler, değişiklik notları ve SHA256 özetleri [Releases](https://github.com/evrencli/evrencli/releases) sayfasındadır.
Son sürüm `0.2.0-alpha.9.3`: ilk Windows paketleri (.msi, .zip), Intel Mac paketi ve Windows için tek satırlık kurucu.

## Bilinen sınırlar

- **Alfa sürüm.** Komutlar, ayarlar ve davranışlar sonraki sürümlerde değişebilir.
- **Windows.** Komut sandbox'ı yoktur; komutlar yalnız izin sistemiyle denetlenir. x64 paketi Windows Server 2022'de sınandı;
  gerçek mikrofon ve hoparlörle denenmedi. ARM64 paketi derlendi ama gerçek bir ARM cihazda çalıştırılmadı.
- **Intel Mac.** Paket Apple Silicon üzerinde Rosetta ile sınandı, gerçek Intel Mac'te denenmedi.
- **İmzasız paketler.** macOS paketleri Apple tarafından imzalanmamış ve onaylanmamış; Linux ve Windows paketleri imzasız. SHA256
  doğrulaması yapın.
- **Canlı doğrulama.** Web araçları, uzak MCP ve akıllı yönlendirme yalnız sahte API ile test edildi. Linux'ta
  sandbox ve ekran görüntüsü gerçek makinede denenmedi.
- **Görseller** doğrudan ana modele verilmez ve panodan yapıştırma (Ctrl+V) yoktur; görseller `look` aracıyla metne
  çevrilerek kullanılır.
- **Arayüz dili** bu sürümde yalnız Türkçe.
- **Otomatik güncelleme** henüz yok; yeni sürümü Releases sayfasından indirip kurun (tek satırlık kurucu Windows'ta kurulu sürümü yükseltir; macOS/Linux arşivinde `sh install.sh --upgrade`).
- **Henüz kodda olmayanlar:** görseli doğrudan ana modele verme, güvenilmeyen içerik filtresi (prompt injection taraması),
  git worktree adaptörü.

<div align="center">

### Terminalinizi açın. evren yazın.

İlk açılışta sihirbaz anahtarınızı, modelinizi ve izin modunuzu sorar. Sonrası tek cümle.

[**Kurulum adımları**](#kurulum) · [**Özellikleri incele**](#özellik-kataloğu)

</div>

## Lisans

EVREN CLI'nin derlenmiş sürümleri **ücretsiz kullanım, tüm hakları saklıdır** lisansıyla dağıtılır: kişisel ve ticari amaçla ücretsiz indirip kullanabilirsiniz; değiştirme, tersine mühendislik ve yeniden dağıtım izni yoktur. Ayrıntılar: [LICENSE.txt](LICENSE.txt). Üçüncü taraf bileşenlerin lisansları her sürüm paketindeki
`THIRD_PARTY_LICENSES.md` dosyasındadır.

---

<div align="center">
<sub>EVREN CLI bağımsız bir topluluk projesidir; SSYZ veya EVREN tarafından yayımlanmış resmî bir istemci değildir.<br>
“EVREN” adı ve ilgili markalar sahiplerine aittir.</sub>
</div>
