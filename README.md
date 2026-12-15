# NIDON IPTV

Android TV için kişisel IPTV oynatıcısı. Bu depo uygulamanın **güncelleme sunucusu** olarak kullanılır.

| Dosya | Açıklama |
|---|---|
| `NIDON-IPTV.apk` | En son sürüm (kalıcı anahtarla imzalı) |
| `update.json` | Sürüm bilgisi; uygulama açılışta buna bakar |

Uygulama şu adresi denetler:
`https://raw.githubusercontent.com/onurerdem34/nidon-iptv/main/update.json`

Yeni sürüm yayınlamak = `NIDON-IPTV.apk` ve `update.json` dosyalarını güncelleyip `main` dalına göndermek
(`versionCode` her seferinde artmalı, `sha256` APK'nın özetiyle eşleşmeli).

> Uygulama içerik sağlamaz; kullanıcı kendi listesini ekler.
