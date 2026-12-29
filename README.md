# Twitter Clone

Firebase ile Twitter (X) benzeri sosyal medya uygulaması.

![Uygulama ekrani](docs/ekran.png)

## Özellikler

- E-posta ve Google ile kayıt / giriş
- Tweet atma, medya ekleme
- Firestore'dan canlı akış
- Beğenme, düzenleme ve silme

## Kullanılan teknolojiler

- React (Vite)
- Firebase Auth
- Cloud Firestore
- Firebase Storage
- Tailwind CSS

## Çalıştırma

1. Bağımlılıkları kurun: `npm install`
2. Uygulamayı başlatın: `npm run dev`

## API anahtarı

Uygulama Firebase kullanır. Ayarlar GitHub'a yüklenmez:

1. Firebase konsolunda bir proje açın, bir **web uygulaması** ekleyin; Authentication (Google / e-posta) ve Firestore'u etkinleştirin.
2. `.env.example` dosyasını kopyalayıp adını `.env` yapın ve web uygulamasının ayarlarını yazın.

> Not: Firebase Storage yeni projelerde ücretli (Blaze) plan gerektirir; ücretsiz planda medya yükleme çalışmaz, metin tweetleri çalışır.

---

Udemig Full Stack & Mobil Uygulama Geliştirme programı kapsamında geliştirilmiştir.
