# Muhasebe ve belge okuma kaynakları

Bu bölüm, ekran görüntülerinden belirlenen iki üçüncü taraf projeyi **kaynak bağlantısı** olarak kaydeder. Yazılımlar veya lisanslı içerikler bu depoya kopyalanmamış, kurulmamış ve mevcut uygulamalara entegre edilmemiştir.

## 1. PaddleOCR — belge okuma ve yapılandırılmış veri

- Kaynak: https://github.com/PaddlePaddle/PaddleOCR
- Resmî dokümantasyon: https://www.paddleocr.com/
- Tür: OCR / PDF ve görüntülerden metin, tablo ve yapılandırılmış JSON/Markdown elde etme
- Kullanım örnekleri: taranmış fatura, fiş, dekont ve muhasebe belgesinin okunması; ardından insan kontrollü veri çıkarımı
- Lisans: Apache-2.0 (kütüphanenin deposunda belirtilen lisans; modellerin ve bağımlılıkların şartları ayrıca kontrol edilmelidir)

**Not:** OCR çıktıları hatalı olabilir; tutar, vergi, kimlik ve tarih alanları orijinal belgeye karşı doğrulanmalıdır. Hassas finansal belgeler için veri koruma ve erişim izinleri gözden geçirilmelidir.

## 2. OpenAccountants — Türkiye muhasebe/vergi bilgi paketi

- Kaynak depo: https://github.com/openaccountants/openaccountants
- Türkiye paketi: https://github.com/openaccountants/openaccountants/tree/main/packages/turkey
- Paket açıklaması: https://github.com/openaccountants/openaccountants/blob/main/packages/turkey/README.md
- Lisans ve kullanım koşulları: https://github.com/openaccountants/openaccountants/blob/main/LICENSING.md
- Tür: AI muhasebe asistanları için Türkiye odaklı beceri ve iş akışı dosyaları
- Kapsam: şirket kuruluşu, kurumlar vergisi, gelir vergisi, KDV, bordro/sosyal güvenlik, uluslararası vergi ve transfer fiyatlandırması

### Türkiye paketindeki doğrulanmış dosyalar

`foundation.md`, `intake.md`, `references.md`, `tr-company-formation.md`, `tr-corporate-income-tax.md`, `tr-cross-border.md`, `tr-payroll-social.md`, `tr-tax-overview.md`, `tr-transfer-pricing.md`, `turkey-company-formation-entity-choice-2.md`, `turkey-pit.md`, `turkey-vat.md`, `company-formation-workflow-base.md`, `payroll-workflow-base.md`, `transfer-pricing-workflow-base.md`, `vat-workflow-base.md`, `workflow-base.md`, `README.md`.

**Önemli:** OpenAccountants deposu karma lisanslıdır; Türkiye paketindeki beceri içerikleri için özel koşullar ve bazı üçüncü taraf içeriklerinde ayrı copyleft hükümleri bulunabilir. Kaynak dosyaları lisans doğrulaması olmadan yeniden dağıtmayın veya ticari ürüne gömmeyin. Vergi oranları, eşikler ve uygulamalar yürürlükteki GİB ve ilgili mevzuattan; bütün sonuçlar yetkili meslek mensubunca doğrulanmalıdır.

## Birlikte kullanım fikri (henüz kurulmadı)

1. PaddleOCR ile belgeyi dijital metne veya yapılandırılmış veriye dönüştürün.
2. Belgeleri dikkatle doğrulayıp ilgili Türkiye muhasebe iş akışına yönlendirin.
3. Mevzuat, hesaplama ve kayıtları meslek mensubu incelemesinden geçirin.

Bu bağlantılar üçüncü taraf projelere yönlendirir; onay, entegrasyon, güvenlik garantisi veya ticari kullanım izni anlamına gelmez.
