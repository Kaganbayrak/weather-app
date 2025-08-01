# 🌤️ Weather App

Modern ve kullanıcı dostu bir hava durumu uygulaması. Dünyanın herhangi bir şehrinin güncel hava durumu bilgilerini görüntüleyebilirsiniz.

## ✨ Özellikler

- **Gerçek Zamanlı Hava Durumu**: OpenWeatherMap API kullanarak güncel hava durumu verileri
- **Şehir Arama**: Dünyanın herhangi bir şehrini arayabilme
- **Detaylı Bilgiler**: Sıcaklık, nem oranı ve rüzgar hızı
- **Dinamik İkonlar**: Hava durumuna göre değişen görsel ikonlar
- **Responsive Tasarım**: Tüm cihazlarda mükemmel görünüm
- **Modern UI**: Gradient arka plan ve temiz tasarım

## 🛠️ Teknolojiler

- **HTML5**: Yapısal markup
- **CSS3**: Modern styling ve responsive tasarım
- **JavaScript (ES6+)**: Dinamik içerik ve API entegrasyonu
- **OpenWeatherMap API**: Hava durumu verileri

## 🚀 Kurulum

1. Projeyi klonlayın:
```bash
git clone https://github.com/kullaniciadi/weather-app.git
cd weather-app
```

2. `script.js` dosyasında API anahtarınızı güncelleyin:
```javascript
const apiKey = "YOUR_API_KEY_HERE";
```

3. `index.html` dosyasını tarayıcınızda açın.

## 🔑 API Kurulumu

Bu uygulama OpenWeatherMap API kullanmaktadır. Kendi API anahtarınızı almak için:

1. [OpenWeatherMap](https://openweathermap.org/) sitesine gidin
2. Ücretsiz hesap oluşturun
3. API anahtarınızı alın
4. `script.js` dosyasındaki `apiKey` değişkenini güncelleyin

## 📁 Proje Yapısı

```
WeatherApp/
├── index.html          # Ana HTML dosyası
├── style.css           # CSS stilleri
├── script.js           # JavaScript fonksiyonları
└── images/             # Hava durumu ikonları
    ├── clear.png
    ├── clouds.png
    ├── drizzle.png
    ├── humidity.png
    ├── mist.png
    ├── rain.png
    ├── search.png
    ├── snow.png
    └── wind.png
```

## 🎨 Özellikler Detayı

### Hava Durumu Bilgileri
- **Sıcaklık**: Celsius cinsinden
- **Nem Oranı**: Yüzde olarak
- **Rüzgar Hızı**: km/h cinsinden
- **Şehir Adı**: Arama yapılan şehir

### Desteklenen Hava Durumları
- ☀️ Açık (Clear)
- ☁️ Bulutlu (Clouds)
- 🌧️ Yağmurlu (Rain)
- 🌦️ Çisenti (Drizzle)
- 🌫️ Sisli (Mist)
- ❄️ Karlı (Snow)

## 🎯 Kullanım

1. Arama kutusuna şehir adını yazın
2. Arama butonuna tıklayın veya Enter tuşuna basın
3. Hava durumu bilgileri otomatik olarak güncellenecektir
4. Geçersiz şehir adı girilirse hata mesajı görüntülenir

## 🎨 Tasarım Özellikleri

- **Gradient Arka Plan**: Mavi-yeşil gradient
- **Modern Kart Tasarımı**: Yuvarlatılmış köşeler
- **Responsive Layout**: Mobil uyumlu
- **Temiz Tipografi**: Segoe UI font ailesi
- **İkon Entegrasyonu**: Hava durumuna özel ikonlar

## 🔧 Özelleştirme

### Renk Teması Değiştirme
`style.css` dosyasındaki gradient değerlerini değiştirerek farklı renk temaları oluşturabilirsiniz:

```css
background: linear-gradient(135deg, #YOUR_COLOR1, #YOUR_COLOR2);
```

### Yeni Hava Durumu İkonları Ekleme
`images/` klasörüne yeni ikonlar ekleyip `script.js` dosyasında koşulları güncelleyebilirsiniz.

## 📱 Responsive Tasarım

Uygulama aşağıdaki cihazlarda mükemmel çalışır:
- 📱 Mobil telefonlar
- 📱 Tabletler
- 💻 Masaüstü bilgisayarlar
- 🖥️ Büyük ekranlar

## 🐛 Bilinen Sorunlar

- API anahtarı olmadan uygulama çalışmaz
- İnternet bağlantısı gereklidir
- Bazı şehir isimleri API'de bulunmayabilir

## 🤝 Katkıda Bulunma

1. Bu repository'yi fork edin
2. Yeni bir branch oluşturun (`git checkout -b feature/yeni-ozellik`)
3. Değişikliklerinizi commit edin (`git commit -am 'Yeni özellik eklendi'`)
4. Branch'inizi push edin (`git push origin feature/yeni-ozellik`)
5. Pull Request oluşturun

## 📄 Lisans

Bu proje MIT lisansı altında lisanslanmıştır.

## 👨‍💻 Geliştirici

**Kagan Bayrak**
- GitHub: [@kaganbayrak](https://github.com/kaganbayrak)

## 🙏 Teşekkürler

- [OpenWeatherMap](https://openweathermap.org/) - Hava durumu API'si için
- [Font Awesome](https://fontawesome.com/) - İkonlar için (varsa)

---

⭐ Bu projeyi beğendiyseniz yıldız vermeyi unutmayın! 