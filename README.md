# Makine Nasıl Öğrenir?

Öğretmenler ve öğrenciler için hazırlanmış, kurulum gerektirmeyen etkileşimli **Makine Öğrenmesi** ders sayfası.  
Kavramsal anlatımı, kısa değerlendirme testini ve **Google Teachable Machine** ile eğitilmiş canlı web kamerası modelini tek bir statik web sayfasında birleştirir.

> **Canlı Yayın (GitHub Pages):** Depoyu GitHub'a yükleyip GitHub Pages'i etkinleştirdiğinizde sayfa doğrudan `https://<kullanici-adi>.github.io/<repo-adi>/` adresinden HTTPS üzerinden çalışır (kamera erişimi için HTTPS gereklidir).

---

## İçerik ve Özellikler

1. **Kural mı, örnek mi?**  
   Geleneksel kural temelli programlama ile örnek temelli makine öğrenmesi arasındaki farkı atık ayrıştırma senaryosu üzerinden karşılaştırır.
2. **Dört soru, dört problem türü**  
   *Sınıflandırma (Hangisi?)*, *Regresyon (Kaç?)*, *Kümeleme (Kimler benzer?)* ve *Boyut azaltma (Nasıl sadeleşir?)* kavramlarını günlük hayat örnekleriyle özetler.
3. **Mini Test (3 Soru)**  
   Anında geri bildirim veren, doğru sayısını takip eden ve sıfırlanabilen etkileşimli değerlendirme alanı.
4. **Modelim (Canlı Kamera Tahmini)**  
   `model/` klasöründeki Teachable Machine görüntü modelini (`0`–`5` açık parmak sayısı) tarayıcıda **TensorFlow.js** üzerinde yerel olarak çalıştırır; kamera görüntüsü hiçbir sunucuya gönderilmez.

---

## Proje Yapısı

```text
ml-sayfam/
├── index.html          # Ders içeriği, stiller, mini test ve Teachable Machine arayüzü
├── favicon.svg         # Sayfa simgesi
├── model/
│   ├── metadata.json   # Teachable Machine model üstverisi (sınıf etiketleri: 0–5)
│   ├── model.json      # TensorFlow.js model mimarisi
│   └── weights.bin     # Eğitilmiş model ağırlıkları (~2.15 MB)
├── .nojekyll           # GitHub Pages üzerinde Jekyll işlemesini devre dışı bırakır
├── .gitignore
├── LICENSE             # MIT Lisansı
└── README.md
```

---

## Yerel Bilgisayarda Çalıştırma

Tarayıcı güvenlik kuralları (`fetch()` ve kamera izinleri) nedeniyle `index.html` dosyası doğrudan `file://` yoluyla açıldığında model yüklenemez. Klasörü yerel bir HTTP sunucusu üzerinden açmanız gerekir:

### Seçenek 1: Python ile
```bash
python -m http.server 8000
```
Ardından tarayıcıda `http://localhost:8000` adresini açın.

### Seçenek 2: Node.js ile
```bash
npx serve .
```

### Seçenek 3: VS Code Live Server
VS Code içinde projeyi açıp **Live Server** eklentisiyle `index.html` üzerinde **Go Live** seçeneğini kullanın.

---

## GitHub Pages ile Yayınlama

1. Bu klasörü yeni bir GitHub deposuna (`git push`) gönderin.
2. GitHub'da deponuzun **Settings → Pages** bölümüne girin.
3. **Build and deployment → Source** kısmında **Deploy from a branch** seçin.
4. Branch olarak `main` (veya varsayılan dalınızı), klasör olarak `/ (root)` seçip **Save** butonuna tıklayın.
5. Birkaç dakika içinde sayfanız HTTPS üzerinden yayına alınacaktır.

---

## Kendi Teachable Machine Modelinizle Değiştirme

Sayfadaki **Modelim** bölümü, hem **Görüntü (Image)** hem de **Poz (Pose)** türündeki Teachable Machine modellerini otomatik olarak algılar:

1. [Teachable Machine](https://teachablemachine.withgoogle.com/) üzerinde modelinizi eğitin.
2. **Export Model → TensorFlow.js → Download my model** adımlarıyla dışa aktarın.
3. İndirilen zip içindeki `model.json`, `metadata.json` ve `weights.bin` dosyalarını bu projedeki `model/` klasörünün içine kopyalayıp mevcutların üzerine yazın.
4. *(İsteğe bağlı)* Modelinizde eli göstermediğiniz durumu temsil eden `"Boş"` adında bir sınıf varsa, arayüz bu sınıf baskın olduğunda otomatik olarak *"Kameraya elinizi gösterin"* durumuna geçer.

---

## Kullanılan Teknolojiler

- **HTML5 / CSS3 / Vanilla JavaScript** (derleme veya paket yöneticisi gerektirmez)
- **TensorFlow.js** (`@tensorflow/tfjs@1.7.4`)
- **Teachable Machine Image** (`@teachablemachine/image@0.8.5`)
- **Teachable Machine Pose** (`@teachablemachine/pose@0.8.6` — yalnızca Poz modeli kullanıldığında dinamik olarak yüklenir)

---

## Lisans

Bu proje [MIT Lisansı](./LICENSE) ile lisanslanmıştır. Eğitim amaçlı olarak serbestçe kullanabilir, uyarlayabilir ve paylaşabilirsiniz.
