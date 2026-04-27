# LoveSpace - Romantik Platform

Bu proje tek HTML değildir. Hesap, chat ve daha düzenli geliştirme için klasör yapısı kullanır.

## Dosyalar
- index.html: ana sayfa
- style.css: tasarım
- app.js: uygulama mantığı
- firebase-config.js: Firebase bağlantısı

## Kullanım
1. Zipi çıkar.
2. index.html dosyasını aç.
3. Firebase kurmazsan demo mod çalışır.
4. Gerçek hesap/chat için Firebase config doldur.

## Firebase Kurulumu
1. Firebase Console'da proje oluştur.
2. Web app ekle.
3. Authentication > Email/Password aç.
4. Firestore Database oluştur.
5. Project settings içindeki config'i firebase-config.js içine yapıştır.

Firebase Authentication e-posta/şifre ile hesap açmayı destekler. Firestore web SDK ile koleksiyonlara mesaj kaydedilebilir.
