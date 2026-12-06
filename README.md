# 🎬 Filmania

## 📌 Proje Hakkında

**Filmania**, kullanıcıların milyonlarca film, dizi ve aktörü keşfedebileceği modern bir web uygulamasıdır.

React ve Node.js teknolojileri kullanılarak geliştirilen proje, film ve dizi içeriklerini arama, aktörlerin filmografilerini inceleme ve yeni içerikler oluşturma imkânı sunar. Modern arayüzü, responsive tasarımı ve dinamik veri yönetimiyle kullanıcı dostu bir keşif deneyimi hedefler.

---

## 📸 Ekran Görüntüsü

![Filmania Demo](./filmmania.gif)

## ✨ Öne Çıkan Özellikler

- **Film ve Dizi Arama:** İsim üzerinden film, dizi ve aktör arama.
- **Aktör Keşfi:** Oyuncuların filmografilerini inceleme.
- **Film Oluşturma:** "+ Film Oluştur" özelliğiyle yeni içerikler ekleme.
- **Popüler İçerikler:** Ana sayfada öne çıkan film ve dizi posterlerini görüntüleme.
- **Modern Arayüz:** Gradient tasarım anlayışı ve modern içerik kartları.
- **Responsive Tasarım:** Farklı ekran boyutlarına uyum sağlayan kullanıcı arayüzü.
- **Sayfa Yönlendirme:** React Router DOM ile uygulama içi navigasyon.
- **Bildirim Sistemi:** React Toastify ile kullanıcıya işlem bildirimleri sunma.
- **Veri Yönetimi:** TanStack Query ile sunucu verilerini yönetme ve önbellekleme.

## 🛠️ Kullanılan Teknolojiler

| Teknoloji | Kullanım Amacı |
|---|---|
| React 19 | Kullanıcı arayüzü geliştirme |
| Vite | Geliştirme sunucusu ve build aracı |
| React Router DOM 7 | Sayfa yönlendirme ve navigasyon |
| TanStack Query | Sunucu verilerinin yönetimi ve önbellekleme |
| Tailwind CSS 4 | Stil yönetimi ve responsive tasarım |
| Axios | HTTP istekleri ve API iletişimi |
| Lucide React | İkon bileşenleri |
| React Toastify | Bildirim ve kullanıcı geri bildirimleri |
| Node.js | Backend çalışma ortamı |
| Express.js (varsa) | REST API geliştirme |
| CORS | Farklı kaynaklar arasında API erişimi |
| Nodemon | Geliştirme sırasında sunucuyu otomatik yeniden başlatma |

## 🧱 Teknoloji Mimarisi

Proje, frontend ve backend katmanlarının birbirinden ayrıldığı full-stack mimari yaklaşımıyla geliştirilmiştir.

- **Frontend:** React 19, Vite
- **Styling:** Tailwind CSS 4
- **Routing:** React Router DOM 7
- **Data Management:** TanStack Query
- **HTTP Client:** Axios
- **Backend:** Node.js
- **API Framework:** Express.js (kullanılmışsa)
- **Middleware:** CORS
- **Development Tool:** Nodemon

Frontend, Axios aracılığıyla backend API ile iletişim kurarak film, dizi ve aktör verilerini işler ve kullanıcıya sunar.

## 📂 Proje Yapısı

Proje, istemci ve sunucu tarafındaki kodların ayrı klasörlerde tutulduğu modüler bir yapıya sahiptir.

```text
filmania/
├── frontend/             # React + Vite frontend
│   ├── src/
│   ├── package.json
│   └── ...
│
├── backend/              # Node.js tabanlı backend
│   ├── server.js
│   ├── package.json
│   └── ...
│
└── README.md
```

## 🎨 Tasarım Yaklaşımı

Filmania, film ve dizi keşif deneyimini ön plana çıkaran modern bir dijital içerik platformu anlayışıyla geliştirilmiştir.

Tasarım sürecinde aşağıdaki unsurlara önem verilmiştir:

- Film ve dizi posterlerinin görsel odaklı sunulması.
- Gradient renk geçişleriyle modern tasarım anlayışı.
- İçerik kartlarında düzenli ve anlaşılır yerleşim.
- Kullanıcı dostu navigasyon yapısı.
- Responsive tasarımla farklı cihazlara uyumluluk.
- Lucide React ikonlarıyla sade arayüz bileşenleri.

## 🚀 Kurulum ve Çalıştırma

Projeyi yerel ortamında çalıştırmak için aşağıdaki adımları takip edebilirsin.

### Gereksinimler

- [Node.js](https://nodejs.org/) (v18 veya üzeri önerilir).
- npm veya yarn.
- [Git](https://git-scm.com/).

### 1. Projeyi klonla

```bash
git clone https://github.com/furkan-culha/filmania.git
```

### 2. Proje klasörüne gir

```bash
cd filmania
```

### 3. Frontend kurulumu

```bash
cd frontend
npm install
npm run dev
```

Frontend uygulaması varsayılan olarak aşağıdaki adreste çalışır:

```text
http://localhost:5173
```

### 4. Backend kurulumu

Yeni bir terminal açarak proje ana dizinine dön ve backend klasörüne gir:

```bash
cd backend
npm install
npm run dev
```

Backend sunucusu yapılandırılan port üzerinden çalışacaktır. Varsayılan portun `5000` olması durumunda adres:

```text
http://localhost:5000
```

<text color="secondary" size="sm">Not: Backend için gerekli ortam değişkenleri veya API anahtarları bulunuyorsa proje ana dizinindeki ya da ilgili klasördeki `.env` dosyasında yapılandırılmalıdır. Gerçek port ve ortam değişkenleri proje yapılandırmasına göre değişebilir.</text>

## 📝 Geliştirme Notları

Filmania, film ve dizi keşif deneyimini geliştirmeye yönelik full-stack bir uygulama altyapısına sahiptir.

Gelecekte değerlendirilebilecek geliştirmeler:

- Kullanıcı kayıt ve giriş sistemi.
- Favori film ve dizileri kaydetme.
- Film ve dizilere puan verme ve yorum yapma.
- İzleme listesi oluşturma.
- Gelişmiş kategori ve tür filtreleme.
- Film ve dizi detay sayfalarının geliştirilmesi.
- İçerik yönetimi için yönetici paneli.
- Gelişmiş aktör ve filmografi arama seçenekleri.

## 🤝 Katkıda Bulunma

Projeye katkıda bulunmak isteyen geliştiriciler aşağıdaki adımları takip edebilir:

1. Depoyu fork'la.
2. Yeni bir branch oluştur:

   ```bash
   git checkout -b ozellik/yeni-ozellik
   ```

3. Değişikliklerini commit et:

   ```bash
   git commit -m "Yeni özellik eklendi"
   ```

4. Branch'ini GitHub'a gönder:

   ```bash
   git push origin ozellik/yeni-ozellik
   ```

5. Pull Request oluştur.

## ⚖️ Lisans

Bu proje [ISC Lisansı](LICENSE) altında lisanslanmıştır.
