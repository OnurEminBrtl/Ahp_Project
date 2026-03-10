# Ahp_Project
Bu proje, işletmelerin tedarikçi seçim süreçlerini Analitik Hiyerarşi Süreci (AHP) metodolojisini kullanarak dijitalleştiren ve otomatize eden bir web uygulamasıdır. Proje, verilerin işlenmesi, ağırlıklandırılması ve dinamik olarak görselleştirilmesi süreçlerini kapsar.
Öne Çıkan Özellikler
Veri Otomasyonu: JSON tabanlı veri setleri üzerinden tedarikçi kriterlerinin ve fiyat bilgilerinin otomatik olarak işlenmesi.

AHP Hesaplama Motoru: Python (Flask) kullanılarak geliştirilen, kriter ağırlıklarını ve normalizasyon işlemlerini gerçekleştiren backend yapısı.

Dinamik Görselleştirme: Chart.js entegrasyonu ile analiz sonuçlarının (fiyat dahil/hariç skorlar) gerçek zamanlı grafiklere dönüştürülmesi.

Admin & Firma Panelleri: Farklı kullanıcı yetkilerine göre veri girişi, ayar güncelleme ve sonuç takibi simülasyonu.

🛠 Teknik Stack
Backend: Python, Flask, Flask-CORS

Frontend: HTML5, Bootstrap 5, JavaScript (Fetch API, Chart.js)

Veri Yönetimi: JSON (Veri saklama ve yapılandırma)

📁 Dosya Yapısı ve İşlevleri
app.py: Veri işleme mantığını ve API uç noktalarını (Endpoints) yöneten ana sunucu dosyası.

veri.json & agirliklar.json: Projenin beslendiği dinamik veri kaynakları.

ahp.html: Hesaplanan skorların filtrelendiği ve görselleştirildiği sonuç ekranı.

admin.html & firma_panel.html: Veri yönetim arayüzleri.
⚙️ Kurulum
Python'un yüklü olduğundan emin olun.

Gerekli kütüphaneleri yükleyin:
pip install flask flask-cors
Uygulamayı başlatın:
python app.py
Arayüze erişmek için herhangi bir .html dosyasını tarayıcınızda açın.
