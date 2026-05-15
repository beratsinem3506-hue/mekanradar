# 📡 Mekan Radar — MVP Kurulum Kılavuzu

Sosyal mekan keşif uygulaması. Mekanları keşfet, puanla, yorum yap, yeni mekanlar ekle.

---

## 🗂 Proje Yapısı

```
MekanRadar/
├── App.js                         # Giriş noktası
├── app.json                       # Expo konfigürasyonu
├── package.json
├── babel.config.js
├── firestore.rules                # Firebase güvenlik kuralları
└── src/
    ├── screens/
    │   ├── SplashScreen.js        # Açılış ekranı (animasyonlu)
    │   ├── LoginScreen.js         # Giriş / Kayıt
    │   ├── HomeScreen.js          # Ana Sayfa — Keşfet Feed
    │   ├── PlaceDetailScreen.js   # Mekan Detay + Yorumlar
    │   ├── AddPlaceScreen.js      # Yeni Mekan Ekle
    │   └── ProfileScreen.js       # Kullanıcı Profili
    ├── components/
    │   └── PlaceCard.js           # Mekan kartı bileşeni
    ├── context/
    │   └── AuthContext.js         # Auth state yönetimi
    ├── navigation/
    │   └── AppNavigator.js        # Stack + Tab navigasyon
    ├── services/
    │   ├── firebase.js            # Firebase init (⚠️ config buraya)
    │   └── firestore.js           # Tüm Firestore & Storage işlemleri
    └── utils/
        └── theme.js               # Renkler, spacing, kategori listesi
```

---

## 🚀 Kurulum Adımları

### 1. Node.js & Expo CLI

```bash
# Node.js 18+ gerekli
node --version

# Expo CLI
npm install -g @expo/cli
```

### 2. Projeyi Kur

```bash
# Proje klasörüne gir
cd MekanRadar

# Bağımlılıkları yükle
npm install
```

### 3. Firebase Projesi Oluştur

1. **https://console.firebase.google.com** → "Yeni Proje" oluştur
2. **Authentication** → "Sign-in method" → **Email/Password** aktif et
3. **Firestore Database** → "Create database" → Test mode seç
4. **Storage** → "Get started" → Test mode seç

### 4. Firebase Config

```
Firebase Console → Project Settings (⚙️) → Your Apps → </> Web App
```

`src/services/firebase.js` dosyasını aç ve kendi bilgilerini gir:

```js
const firebaseConfig = {
  apiKey: "AIzaSy...",
  authDomain: "YOUR_PROJECT.firebaseapp.com",
  projectId: "YOUR_PROJECT",
  storageBucket: "YOUR_PROJECT.appspot.com",
  messagingSenderId: "123456789",
  appId: "1:123456789:web:abc123",
};
```

### 5. Firestore Security Rules

Firebase Console → Firestore → **Rules** sekmesi → `firestore.rules` içeriğini yapıştır → **Publish**

### 6. Uygulamayı Başlat

```bash
# Expo Dev Server
npx expo start

# iOS Simulator
npx expo start --ios

# Android Emulator
npx expo start --android

# Fiziksel cihaz (Expo Go uygulamasıyla QR okut)
npx expo start
```

---

## 📱 Ekranlar & Özellikler

| Ekran | Özellikler |
|-------|-----------|
| **Splash** | Radar animasyonu, fade geçiş |
| **Login/Register** | Email/şifre, form validasyon, shake animasyonu |
| **Keşfet (Ana)** | Mekan kartları, arama, kategori filtre, pull-to-refresh |
| **Mekan Detay** | Fotoğraf galerisi (slider), ortalama puan, yorumlar, beğeni |
| **Mekan Ekle** | Çoklu fotoğraf, kategori seç, Firestore'a kaydet |
| **Profil** | Avatar, istatistikler, eklediği mekanlar, yorum geçmişi |

---

## 🗄 Firebase Veri Yapısı

```
Firestore:
├── users/{userId}
│   ├── id: string
│   ├── email: string
│   └── createdAt: timestamp
│
├── places/{placeId}
│   ├── name: string
│   ├── location: string
│   ├── category: string
│   ├── images: string[]        // Storage URL'leri
│   ├── ratingAverage: number
│   ├── ratingCount: number
│   ├── likeCount: number
│   ├── likedBy: string[]       // userId listesi
│   ├── createdBy: string       // userId
│   └── createdAt: timestamp
│
└── reviews/{reviewId}
    ├── placeId: string
    ├── userId: string
    ├── userEmail: string
    ├── rating: number          // 1-5
    ├── comment: string
    └── createdAt: timestamp
```

---

## 🎨 Tasarım Sistemi

- **Tema:** Dark mode (koyu arka plan `#0A0A0F`)
- **Ana renk:** Pembe-kırmızı `#FF4D6D`
- **Vurgu:** Mor `#C77DFF` · Teal `#4CC9F0`
- **Kart tabanlı UI** + yuvarlatılmış köşeler
- **Animasyonlar:** Splash radar, shake form, gradient butonlar

---

## ⚠️ Sık Karşılaşılan Sorunlar

**`AsyncStorage` uyarısı:**
```bash
npx expo install @react-native-async-storage/async-storage
```

**`getReactNativeConfig` hatası:**
```bash
npx expo install react-native-reanimated
```
`babel.config.js`'de `react-native-reanimated/plugin` olduğundan emin ol.

**Fotoğraf yüklenmiyor:**
Firebase Storage kurallarının `allow read, write` olduğunu kontrol et (Test mode).

**iOS'ta Expo Go çalışmıyor:**
```bash
npx expo start --tunnel
```

---

## 📦 Bağımlılıklar

| Paket | Kullanım |
|-------|---------|
| `firebase` | Auth, Firestore, Storage |
| `@react-navigation/*` | Stack + Tab navigasyon |
| `expo-image-picker` | Galeri/Kamera erişimi |
| `expo-linear-gradient` | Gradient arka planlar |
| `expo-blur` | Blur efektleri |
| `react-native-reanimated` | Animasyonlar |
| `@expo/vector-icons` | Ionicons ikonları |

---

## 🔮 Geliştirme Fikirleri

- [ ] Google Haritalar entegrasyonu (mekan konumu)
- [ ] Push bildirimler (Expo Notifications)
- [ ] Sosyal paylaşım (Share API)
- [ ] Mekan sahipliği talebi sistemi
- [ ] Çevrimdışı destek (Firestore offline persistence)
- [ ] Kullanıcı takip sistemi

---

**Mekan Radar** — Şehrini Keşfet 📡
