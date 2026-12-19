# İSG DENETİM MERKEZİ — Yapay Zeka Destekli Tesis ve Güvenlik Platformu

Bu proje, bir ekip tarafından **Yapay Zeka dersi** kapsamında geliştirilmiştir.

Endüstriyel tesislerde iş sağlığı ve güvenliği standartlarını (KKD uyumu, risk analitiği, mevzuat danışmanlığı ve yönetici raporlaması) gerçek zamanlı yapay zeka ile denetleyen yeni nesil operasyon ve izleme merkezi.

---

## Ekran Görüntüleri

### 1. Canlı Denetim ve Operasyon Merkezi
YOLO modeli ile canlı KKD (baret/yelek) tespiti, telemetri göstergeleri ve anlık risk kadranı.
![Canlı Denetim Arayüzü](screenshots/arayuz.png)

### 2. İSG Mevzuat Asistanı (RAG & Qwen 2.5)
6331 sayılı İSG Kanunu ve Yapı İşleri Yönetmeliği ile doğrulanmış yerel yapay zeka asistanı.
![İSG Mevzuat Asistanı](screenshots/asistan.png)

### 3. Otomatik Yönetici Denetim Raporu
SQLite veritabanı kayıtlarını analiz ederek tek tıkla üretilen resmi yönetici özeti ve DÖF aksiyon planı.
![Yönetici Denetim Raporu](screenshots/rapor.png)

---

## Özellikler

- **Gerçek Zamanlı KKD Tespiti:** Fine-tune edilmiş YOLO modeli ile baret ve yelek uyumunu fotoğraf veya kamera üzerinden saniyeler içinde tespit eder.
- **Makine Öğrenmesi Risk Skoru:** Random Forest modeli ile 0–10 arası tehlike skoru ve Düşük / Orta / Yüksek risk sınıflandırması üretir.
- **RAG Tabanlı Mevzuat Asistanı:** 6331 Sayılı İSG Kanunu ve Yapı İşleri Yönetmeliği PDF'lerinden oluşturulan FAISS vektör indeksi üzerinde Qwen 2.5 (3B) ile Türkçe soru-cevap yapar.
- **Otomatik Rapor Üretici:** Veritabanındaki denetim kayıtlarından yönetici özeti ve DÖF aksiyon planı içeren Markdown raporu oluşturur.
- **Denetim Veritabanı:** Tüm ihlaller ve risk skorları SQLite'a otomatik kaydedilir, geçmiş ve istatistikler anlık görüntülenebilir.

---

## Teknoloji Stack'i

| Katman | Teknoloji |
|---|---|
| Web Arayüzü | Streamlit 1.62 |
| Bilgisayarlı Görü | Ultralytics YOLO + OpenCV |
| Makine Öğrenmesi | scikit-learn (Random Forest) |
| Vektör Arama | FAISS + sentence-transformers |
| Büyük Dil Modeli | Ollama — Qwen 2.5 (3B, yerel) |
| Veritabanı | SQLite |
| Veri İşleme | pandas, numpy |

---

## Temel Modüller

```
├── app.py                  # Streamlit dashboard (ana arayüz, 7 sekme)
├── main.py                 # Programatik denetim entegrasyonu
├── core/
│   ├── risk_engine.py      # ML risk tahmini (Random Forest)
│   ├── train_model.py      # Model eğitim scripti
│   └── data_preprocessor.py
├── vision/
│   ├── detector_pipeline.py  # YOLO tespit pipeline'ı
│   └── live_monitor.py       # Canlı kamera izleme
├── genai/
│   ├── rag_chain.py          # RAG pipeline (FAISS + LLM)
│   ├── llm_client.py         # Ollama istemcisi
│   ├── vector_search.py      # FAISS vektör arama
│   └── report_generator.py   # Otomatik rapor üretici
├── database/
│   └── db_manager.py         # SQLite yöneticisi
├── models/                   # YOLO ve Random Forest ağırlıkları
├── vectorstore/              # FAISS indeks dosyaları
└── reports/                  # Üretilen yönetici raporları
```

---

## Kurulum ve Çalıştırma

### Gereksinimler
- Python 3.12+
- [Ollama](https://ollama.com/download/windows)

```bash
# 1. Bağımlılıkları yükle
pip install -r requirements.txt

# 2. LLM modelini indir (bir kez)
ollama pull qwen2.5:3b

# 3. Uygulamayı başlat
streamlit run app.py
```

Tarayıcıda **http://localhost:8501** adresini aç.

---

## Uygulama Sekmeleri

| Sekme | Açıklama |
|---|---|
| Canlı Denetim | Fotoğraf/kamera ile YOLO KKD tespiti ve anlık risk skoru |
| Risk Analitiği | Geçmiş denetimlerin ihlal ve risk grafikleri |
| Olay Geçmişi | Tüm denetim kayıtlarının tablosu |
| Denetim Raporları | Yapay zeka ile Türkçe yönetici raporu üretimi |
| Kamera İstasyonları | Kamera konfigürasyon gösterimi |
| Yapay Zeka Modelleri | Yüklü modellerin teknik katalog bilgileri |
| Ayarlar | YOLO eşik değerleri ve bildirim politikaları |

Sağ alt köşedeki **"Mevzuat Asistanı"** butonundan her sayfada İSG mevzuatı hakkında soru sorulabilir.

---

## Testler

```bash
python -m unittest discover tests
```
