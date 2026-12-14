# Türkiye EPG

**Türkiye televizyon kanalları için yapılandırılabilir XMLTV birleştirme ve kanal eşleştirme motoru.**

[![EPG Güncelleme](https://github.com/erol-demirer/turkiye-epg/actions/workflows/update.yml/badge.svg)](https://github.com/erol-demirer/turkiye-epg/actions/workflows/update.yml)

[English documentation](README.md) · [Durum raporu](public/status.json) · [Eşleştirme raporu](public/matches.csv) · [Sorun bildir](https://github.com/erol-demirer/turkiye-epg/issues)

## Proje hakkında

Farklı elektronik program rehberi (EPG) kaynakları aynı televizyon kanalını farklı isim veya kimliklerle tanımlayabilir. Tek bir kaynak, yayın akışının tamamını da sağlamayabilir. Türkiye EPG, farklı XMLTV kaynaklarını birleştirerek mevcut IPTV oynatma listesindeki `tvg-id` değerleriyle uyumlu bir rehber üretir.

Python standart kütüphanesiyle çalışan çekirdek motorun yanı sıra yerel M3U kanal bilgisi çıkarma aracı, tanılama raporları, isteğe bağlı IPTV-ORG veri toplama entegrasyonu, testler ve otomatik dağıtım iş akışları içerir. Proje canlı yayın barındırmaz, yeniden yayınlamaz, abonelik sağlamaz ve ücretli kanallara erişim sunmaz.

## Rehber kapsamı

13 Aralık 2026, 21:32 UTC tarihli üretim raporu:

| Ölçüt | Değer |
| --- | ---: |
| Yapılandırılmış hedef kanal ID | 125 |
| Program verisi bulunan hedef ID | 107 |
| Hedef ID kapsamı | %85,6 |
| Program kaydı | 16.474 |

Bir televizyon kanalı birden fazla hedef ID ile temsil edilebilir. Bu değerler kullanıcı veya indirme sayısı değildir. Güncel depo raporu için [status.json](public/status.json) dosyasına bakın.

## Özellikler

- HTTPS üzerinden veya yerel dosyadan XMLTV okuma; XML ve gzip desteği.
- Hedef kanal ID'lerini koruma ve kaynak ID'lerini bu değerlere eşleştirme.
- Manuel eşleştirme kuralları, tam ID, normalize isim ve belirsiz olmayan kalite varyantları üzerinden eşleştirme.
- Türkçe karakterleri, ülke ön eklerini, HD/FHD/4K gibi kalite ifadelerini normalize etme.
- Belirsiz eşleşmelerde tahmin yürütmeme; veri içeren alternatifleri değerlendirme.
- Geçersiz program saatlerini, boş başlıkları ve bilinen yer tutucu başlıkları filtreleme.
- Kaynak önceliğine göre çakışmaları çözme ve boşlukları diğer kaynaklarla doldurma.
- Kaynak hataları, kanal kapsamı ve önümüzdeki 24/48 saat için program verisi raporlama.
- Minimum program sayısı sağlanmadığında önceki geçerli rehberi koruma.
- XMLTV, gzip, JSON ve CSV çıktıları.
- M3U dosyasından yayın URL'si ve hesap bilgilerini dışa aktarmadan kanal bilgisi çıkarma.

## Mimari

```mermaid
flowchart TD
    A[Uzak XMLTV kaynakları] --> C[EPG motoru]
    B[Yerel XMLTV kaynakları] --> C
    U[İsteğe bağlı IPTV-ORG toplayıcı] --> B
    M[Yerel M3U listesi] --> X[Kanal bilgisi çıkarıcı]
    X --> T[Hedef kanal ID bilgileri]
    T --> C
    O[Kaynak sırası ve eşleştirme kuralları] --> C
    C --> V[Doğrulama ve eşleştirme]
    V --> P[Önceliğe göre birleştirme]
    P --> E[XMLTV ve gzip]
    P --> R[Kapsam ve eşleştirme raporları]
    E --> G[GitHub Pages dağıtımı]
    R --> G
```

Motor saatleri UTC üzerinden karşılaştırır; üretim anından 5 saat öncesi ile 8 gün sonrası arasındaki pencereyle kesişen programları değerlendirir. Gerçek kapsam kaynaklara bağlıdır. Programların kanal referansları hedef ID değerlerine dönüştürülür.

## Hızlı başlangıç

Git ve Python 3.10 veya üzeri gereklidir. CI ortamında Python 3.12 kullanılır. Çekirdek motor için pip paketi gerekmez.

```bash
git clone https://github.com/erol-demirer/turkiye-epg.git
cd turkiye-epg
python scripts/engine.py
```

Başarılı üretimde dosyalar `public/` dizinine yazılır. Bazı kaynaklar bağımsız olarak başarısız olabilir; sonuçları kullanmadan önce durum raporunu inceleyin.

Yerel XMLTV ile test:

```bash
python scripts/engine.py --offline-xml sample.xml --out local/output
```

Örnek dosya depo içinde veya mutlak bir dosya yolunda bulunmalıdır. Güncel tarihler ve eşleşen kanal ID'leri içeren test verisi kullanın.

### Kendi oynatma listenizi kullanma

```bash
python scripts/extract_targets.py /path/to/playlist.m3u --out config/targets.json --missing-out local/unnamed.json
python scripts/engine.py
```

Dosya yolunu kendi sisteminize göre değiştirin. Mevcut araç, adı büyük/küçük harf fark etmeksizin `TR:` ile başlayan kayıtları işler. Boş ID'ler ayrı raporlanır; aynı ID'ye ait isimler gruplanır. Orijinal M3U dosyasını Git'e eklemeyin; yayın URL'leri hesap bilgileri içerebilir. Dışa aktarılan kanal isimlerini ve ID'leri de gizlilik açısından kontrol edin.

### Otomatik barındırma

Verilerin yayınlanmasına izin varsa depoyu fork edin, varsayılan dalı `main` olarak tutun ve **Settings → Pages → Build and deployment → GitHub Actions** ayarını yapın. Gerekirse Actions'ı etkinleştirin. **Update Turkish EPG** iş akışını elle çalıştırın. Başarılı güncellemeden sonra Pages dağıtımı tetiklenir; dağıtım ayrıca elle başlatılabilir.

Beklenen URL şablonları:

```text
https://USERNAME.github.io/REPOSITORY/epg.xml.gz
https://USERNAME.github.io/REPOSITORY/epg.xml
```

Kendi kullanıcı ve depo adınızı yazın. Bu adresler dağıtım şablonudur; aktif yayın garantisi değildir. Yeniden dağıtım izni yoksa rehberi yerel veya özel ortamda kullanın.

## İstemci entegrasyonu

**TiviMate:** Settings → EPG → EPG sources → Add source bölümünden XMLTV veya gzip adresini ekleyin ve ilgili oynatma listesiyle ilişkilendirin. ID eşleşmiyorsa Assign EPG ile elle eşleştirin.

**Xtream Codes tabanlı listeler:** `config/targets.json` içindeki ID değerleri korunur. Harici XMLTV desteği bulunan oynatıcıya rehber adresini tanımlayın. Proje bir Xtream Codes API sunucusu değildir.

**Diğer istemciler:** Harici XMLTV destekleyen uygulamalar da uyumlu olabilir. Gzip desteklenmiyorsa düz XML kullanın. Tüm istemcilerde uyumluluk bağımsız olarak test edilmemiştir.

## Yapılandırma

| Dosya | Görevi |
| --- | --- |
| `config/targets.json` | Hedef ID ve kanal isimleri |
| `config/sources.json` | Öncelik sırasına göre yerel veya uzak kaynaklar; ilk kaynak en yüksek önceliklidir |
| `config/overrides.json` | Kaynağa özel manuel ID eşleştirmeleri |

Örnek hedef:

```json
{"channels": [{"id": "TRT1.tr", "names": ["TR: TRT 1 HD"]}]}
```

Örnek yerel kaynak:

```json
{"sources": [{"name": "local-guide", "path": "local/guide.xml"}]}
```

Örnek manuel eşleştirme:

```json
{"local-guide": {"TRT1.tr": ["example.source.id"]}}
```

Örnek kaynak ID yerine gerçek XMLTV ID değerini yazın. Yerel yollar mutlak veya depo köküne göre göreli olabilir. Uzak kaynaklar `path` yerine HTTPS ile başlayan `url` kullanır.

| Komut seçeneği | Varsayılan / işlev |
| --- | --- |
| `--targets` | `config/targets.json` |
| `--sources` | `config/sources.json` |
| `--overrides` | `config/overrides.json` |
| `--out` | `public/` |
| `--offline-xml` | Tek yerel XMLTV kaynağı kullanır |
| `--min-programmes` | `1`; eşik altında önceki rehberi değiştirmez |

```bash
python scripts/engine.py --targets config/targets.json --sources config/sources.json --overrides config/overrides.json --out local/output --min-programmes 100
```

## Çıktılar

| Dosya | İçerik |
| --- | --- |
| `epg.xml` | Birleştirilmiş XMLTV rehberi |
| `epg.xml.gz` | Sıkıştırılmış rehber |
| `status.json` | Kaynak durumları, sayımlar ve kanal kapsamı |
| `matches.csv` | Kanal eşleştirme tanılama raporu |
| `last_attempt.json` | Minimum program eşiği sağlanmadığında hata raporu |

## Otomatik güncellemeler

GitHub Actions iş akışı UTC 00:17, 06:17, 12:17 ve 18:17 saatlerinde planlanır; GitHub zamanlamayı geciktirebilir. Elle çalıştırma da desteklenir. Python ve Node.js ortamı hazırlanır, isteğe bağlı IPTV-ORG veri toplama denenir, rehber üretilir, testler çalıştırılır ve değişen çıktı depoya kaydedilir. Başarılı güncellemeden sonra Pages iş akışı `public/` dizinini dağıtır.

Toplayıcı [iptv-org/epg](https://github.com/iptv-org/epg) projesini kullanır. İsteğe bağlı `TR_EPG_PROXY` ayarı ortam değişkeni veya GitHub Actions Secret olarak okunur; kimlik bilgilerini depoya eklemeyin. Bu entegrasyon deneysel durumdadır ve çalışan uzak kaynaklardan EPG üretmek için zorunlu değildir.

## Veri kaynakları ve atıflar

Yapılandırmada IPTV-ORG ile yerel olarak üretilen rehberler, IPTV-EPG, Open EPG ve EPGShare kaynakları yer alır. [sources.json](config/sources.json) yapılandırmayı, [status.json](public/status.json) ise gözlenen erişilebilirliği gösterir. Yapılandırılmış bir kaynak her zaman çalışıyor veya yeniden dağıtıma izin veriyor olmayabilir.

Üçüncü taraf araç ve veriler kendi lisanslarına, kullanım koşullarına ve hak sahiplerine tabidir. Kamuya açık dağıtımdan önce gerekli izinleri kontrol edin. Adı geçen yayıncı, hizmet ve istemcilerle resmî bağlantı iddiası yoktur.

## Testler

```bash
python -m unittest discover -s tests -v
```

İncelenen motor testlerinde isim normalizasyonu, tarih ayrıştırma, tam ID eşleştirme, belirsiz eşleşme ve XML ayrıştırma kapsanır. Yeni testlerde gerçek hesap bilgileri yerine sentetik veri kullanın.

## Bilinen sınırlamalar ve önerilen geliştirmeler

- Kaynakların erişilebilirliği ve doğruluğu değişebilir; tam kanal kapsamı garanti edilmez.
- Boş ID veya belirsiz eşleşmelerde manuel müdahale gerekebilir.
- İsteğe bağlı toplayıcıda tek site tanımının karakter karakter işlenmesine yol açan bilinen hata bulunuyor. Uzak kaynaklardan üretim bağımsız olarak devam edebilir.
- Toplayıcı güvenilirliğini artırma ve kaynak hataları, yer tutucu başlıklar, çakışmalar için regresyon testleri ekleme.
- Kanal eşleştirmelerini, kapsam raporlarını ve yayın öncesi güncel veri kontrolünü iyileştirme.
- Dağıtım dokümantasyonu ve tekrarlanabilir derleme sürecini iyileştirme.

Geliştirme önerileri tamamlanmış özellik veya teslim taahhüdü değildir.

## Katkıda bulunma

Hatalı eşleştirmeleri, eksik kapsama ve tekrarlanabilir hataları [GitHub Issues](https://github.com/erol-demirer/turkiye-epg/issues) üzerinden bildirebilirsiniz. Hedef ID, kaynak, ilgili zaman ve anonimleştirilmiş örnek ekleyin. Özel M3U URL'lerini, token ve parolaları paylaşmayın.

Kod önerilerinde ayrı dal kullanın, ilgili testleri ekleyin ve pull request göndermeden önce testleri çalıştırın. Yeni kaynakların kullanım izinlerini entegrasyon öncesinde değerlendirin.

## Lisans

Dokümantasyon incelemesinde depo genelinde açık bir kaynak kodu lisansı bulunamadı. Deponun herkese açık olması tek başına kodu yeniden kullanma, değiştirme veya dağıtma izni vermez. Lisans koşulları için proje sahibiyle iletişime geçin. Üçüncü taraf kod ve rehber verileri ayrı hak ve koşullara tabidir.

## Proje sahibi

[Erol Demirer](https://github.com/erol-demirer) — proje geliştirme ve bakım.
