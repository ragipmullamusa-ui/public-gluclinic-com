# GluClinic — Proje Sunumu

[English](README.md) · [Türkçe](README.tr.md) · [العربية](README.ar.md)

Ideabat tarafından geliştirilen; çok dilli tıbbi bilgilendirmeyi, içerik yönetimini, danışma başvurularını ve CRM takibini birleştiren web platformu.

**YAYINDA — genel site gözlemlendi · Mülkiyet ifadesi doğrulama bekliyor**

![Tedavi keşfi ve danışma seçeneklerini gösteren İngilizce ana sayfa.](screenshots/web-home-desktop-en-light.jpg)

## İhtiyaç

Uygulama iki bağlantılı ihtiyaca yanıt verir: ziyaretçilerin kendi dillerinde ilgili bilgiye ulaşması ve yetkili çalışanların içerikle başvuruları düzenli biçimde yönetmesi. Önceki araçlar, kaybedilen başvurular veya geçmiş yanıt süreleri hakkında doğrulanmış bilgi sağlanmamıştır.

## Çözüm

Tek web uygulaması; çevrilmiş içeriği, aramayı ve başvuru formlarını yetki kontrollü yönetim modülleriyle birleştirir. İlgili içerik, bölüm veya tedaviyle ilişkisini korur; çalışan tarafından oluşturulan CRM kaydı ilk başvuruya bağlı kalır.

## İş akışı

1. Dilinizi seçin; bölümleri, tedavileri veya ilgili makaleleri inceleyin.
2. Aramayla içeriği daraltın ve başvuru formuna geçin.
3. Tercih ettiğiniz iletişim yöntemini ve ilgili tedavi bilgisini seçin.
4. Uygulamanın arka ucu, gönderilen başvuruyu doğrulayıp kaydetmek üzere geliştirilmiştir.
5. Yetkili çalışanlar bağlantılı CRM kaydı oluşturabilir; sorumlu atayabilir, durum değiştirebilir ve not ekleyebilir.

## Öne çıkan işlevler

- **Dört dilde keşif:** İngilizce, Arapça, Türkçe ve Fransızca sunum, ortak içerik ilişkileri üzerine kuruludur. Arapça okuma sağdan sola çalışır.

- **Tedavi ve makale bağlantıları:** Dizinler, ilgili içerikler ve gruplandırılmış arama, ziyaretçiye bilgiye ulaşmak için farklı yollar sunar.

- **Bağlamı koruyan başvurular:** Form, iletişim tercihini isteğe bağlı bölüm ve tedavi bilgisiyle birleştirir. Bu incelemede giriş doğrulama testleri geçti.

- **Bağlantılı çalışan takibi:** Kodda başvurular; atama, durum ve not alanlarıyla CRM kayıtlarına bağlanır. Üretimde oturum açılarak veri kalıcılığı yeniden test edilmedi.

- **Çok dilli yayın yönetimi:** Yönetim araçları ana içeriği ve dil kayıtlarını birlikte korur; ilişkili değişiklikler veritabanı işlemi içinde kaydedilir.

- **Mobil düzen ve temalar:** Gözlemlenen genel arayüz mobil ekrana uyum sağlar ve yerleşik koyu tema sunar.

## Mühendislik yaklaşımı

İncelenen uygulama özel PHP, PDO, MySQL uyumlu ilişkisel veritabanı, sunucuda oluşturulan HTML, katmanlı CSS ve yalın JavaScript kullanır. İçerik varlıkları dile özgü kayıtlara sahiptir; başvurular çalışan takibine bağlanabilir. Ortak SEO yardımcıları yerelleştirilmiş adresleri, metadata’yı ve site haritalarını destekler. Burada uygulama kaynak kodu veya özel API tanımı paylaşılmaz.

Genel site ve seçilmiş saf işlevler Kasım 2026’da doğrulandı. İncelenen kodda CMS/CRM işlevleri uygulanmıştır; üretimde oturum açılarak veri yazılmadı. Güncel yapılandırmada genel asistan varsayılan olarak kapalıdır ve etkin özellik olarak tanıtılmaz. Ticari veya klinik performans sonucu iddia edilmez.

## Diller ve deneyim

İngilizce, Arapça, Türkçe, Fransızca. Görseller 15 Kasım 2026’da yayındaki genel siteden alındı. Başvuru formu boştur; müşteri kaydı gösterilmez. Arayüzdeki sayılar görüntülenen içeriği belirtir, ölçülmüş ticari sonuç değildir.

Sağdan sola metin ve alt alta eylemler içeren Arapça mobil ana sayfa.

![Sağdan sola metin ve alt alta eylemler içeren Arapça mobil ana sayfa.](screenshots/web-home-mobile-ar-light.jpg)

Yerleşik koyu temayla görüntülenen Türkçe masaüstü ana sayfa.

![Yerleşik koyu temayla görüntülenen Türkçe masaüstü ana sayfa.](screenshots/web-home-desktop-tr-dark.jpg)

İletişim bilgileri alanının kırpılmış, boş görünümü; başvuru gönderilmedi.

![İletişim bilgileri alanının kırpılmış, boş görünümü; başvuru gönderilmedi.](screenshots/web-inquiry-form-desktop-en-light.jpg)

Yerelleştirilmiş gezinme ve başvuru seçenekleriyle Fransızca mobil ana sayfa.

![Yerelleştirilmiş gezinme ve başvuru seçenekleriyle Fransızca mobil ana sayfa.](screenshots/web-home-mobile-fr-light.jpg)

## Proje bilgileri

- Proje dönemi: Şubat–Nisan 2026 (proje sahibinin beyanı; kesin günler bilinmiyor)

- Yayını onaylı müşteri adı: RAGIP MULLAMUSA

- Genel web sitesi, CMS/CRM yönetim alanı ve PHP arka ucu; yerel mobil veya masaüstü uygulaması yok

Ideabat’ın geliştirme katkısı, yayındaki sitenin atfı ve proje duyurusuyla desteklenir. İncelenen uygulama; genel siteyi, özel PHP arka ucunu, ilişkisel içerik yapısını ve CMS/CRM yönetim araçlarını kapsar. Tasarım sürecinin ayrı aşamaları ve ekip içi görev dağılımı sağlanmamıştır.

## Resmî bağlantılar ve sonraki adım

[GluClinic](https://gluclinic.com/)

Aşağıdaki altı bağlantının yayında olduğu 15 Kasım 2026’da doğrulandı. Sayfalar mevcut yayımlanmış sürümleri içerir; bu yerel aday metinler onların yerine geçirilmedi.

**Portföy:** [English](https://ideabat.com/portfolio/gluclinic-medical-tourism-platform/) · [Türkçe](https://ideabat.com/tr/portfolio/gluclinic-medical-tourism-platform/) · [العربية](https://ideabat.com/ar/portfolio/gluclinic-medical-tourism-platform/)

**Vaka çalışması:** [English](https://ideabat.com/case-study/gluclinic-patient-lead-coordination/) · [Türkçe](https://ideabat.com/tr/case-study/gluclinic-patient-lead-coordination/) · [العربية](https://ideabat.com/ar/case-study/gluclinic-patient-lead-coordination/)

## Mülkiyet ve teknik inceleme

Bu depo, belgeler ve onaylı görsel materyal içerir; uygulamanın kaynak kodunun yayımlanması anlamına gelmez. Ideabat üzerinden sunum yapılması, bir müşterinin mülkiyetini devretmez. İş, iş birliği veya teknik inceleme talepleri için Ideabat üzerinden Ragıp Mullamusa ile iletişime geçin. Özel proje kaynak koduna erişim, proje sahibinin önceden iznine ve geçerli gizlilik yükümlülüklerine uyulmasına bağlıdır. Talepler ayrı ayrı değerlendirilir; kaynak koda erişim garanti edilmez. Bu sunum herhangi bir yazılım lisansı veya yeniden dağıtım izni vermez.

Ragıp Mullamusa, [Ideabat](https://ideabat.com/) kurucusudur. İlgili mühendislik, iş veya iş birliği talepleri için [iletişim sayfasını](https://ideabat.com/contact-us/) ya da [info@ideabat.com](mailto:info@ideabat.com) adresini kullanın.
