# UzVPN — Shaxsiy Android VLESS VPN Ilovasi

Xray-core (VLESS Reality / TLS / WS / gRPC) asosida qurilgan, 1-tugmali qorong'i dizaynli shaxsiy VPN ilovasi.

## Imkoniyatlar
- Tayyor `vless://` kalitni buferdan 1 bosishda joylash yoki qo'lda kiritish
- TCP, Reality, TLS, WebSocket, gRPC, XHTTP/HTTPUpgrade qo'llab-quvvatlash
- Real vaqtda Yuklash (↓), Yuborish (↑) tezligi va Ping (ms) o'lchagich
- O'zbekcha zamonaviy qorong'i interfeys va ulanish taymeri

## GitHub Actions orqali APK olish
1. GitHub da yangi repozitoriy yarating (masalan: `uzvpn-apk`).
2. Ushbu arxiv ichidagi barcha fayllarni (shu jumladan `.github/workflows/build.yml` faylini) repozitoriyga yuklang.
3. GitHub sahifasida **Actions** bo'limiga o'ting → **Build UzVPN APK** workflow ishga tushadi (yoki **Run workflow** tugmasini bosing).
4. 2–4 daqiqada **Artifacts** bo'limidan `UzVPN-APK` ni yuklab olib telefonga o'rnating.
