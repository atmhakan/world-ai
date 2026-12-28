# TV World AI — Fedora 45 prototipi

## Çalıştırma
```bash
mkdir -p ~/TVWorldAI
unzip ~/İndirilenler/tv-world-ai-fedora.zip -d ~/TVWorldAI
cd ~/TVWorldAI/tv-world-ai
python3 -m http.server 8001
```
Tarayıcıda http://localhost:8001 adresini açın.

## Özellikler
- Sabit, sürüklenebilir ve yakınlaştırılabilir dünya haritası
- Kanal konumu bulunan ülkeler için harita işaretleri
- Ülkeye göre TV kanalı listesi, arama ve dil filtresi
- HLS ve tarayıcının desteklediği doğrudan yayınları oynatma
- Fare, dokunmatik ekran ve mobil uyumlu arayüz

## Veri ve sınırlamalar
Kanal ve yayın listeleri IPTV-org açık API'sinden alınır. Harita OpenStreetMap döşemelerini kullanır. Uygulama internet bağlantısı gerektirir. Her kanalın yayını çalışmayabilir; coğrafi kısıt, yayıncı politikası, CORS, codec veya tarayıcı desteği etkili olabilir. Bu proje yayın barındırmaz; yalnızca listelenen kaynaklara erişim sağlar.
