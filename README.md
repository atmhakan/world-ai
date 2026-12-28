# WORLD AI — TV & Radio (v1.1)

Fedora 45 üzerinde çalışan birleşik televizyon ve radyo keşif prototipi.

## Kurulum
```bash
mkdir -p ~/WorldAI
unzip ~/İndirilenler/world-ai-fedora-v1.1.zip -d ~/WorldAI
cd ~/WorldAI/world-ai
python3 -m http.server 8003
```
Tarayıcı: http://localhost:8003

## Yeni düzen
- Sol üstte sabit, yakınlaştırılabilir dünya haritası.
- Sol altta geniş TV görüntüleme veya radyo dinleme alanı.
- Sağ tarafta TV/radyo seçimi, arama ve ülke yayın listesi.
- Yayın bilgileri ve oynatıcı sol taraftaki büyük alanda.

## Kaynaklar
- Ülke sınırları: datasets/geo-countries GeoJSON (GitHub)
- TV: IPTV-org streams M3U listeleri
- Radyo: Radio Browser API
- Harita: D3.js; HLS: hls.js

İnternet bağlantısı gerekir. Yayınlar kaynakların erişilebilirliğine, bölgesel kısıtlamalara ve tarayıcı desteğine bağlıdır.
