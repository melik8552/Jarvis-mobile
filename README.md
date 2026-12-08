# JARVIS MOBILE — GELİŞTİRME KOMUTU

Sen kıdemli bir mobil uygulama geliştiricisi, yapay zekâ mühendisi ve kullanıcı arayüzü tasarımcısısın.

Android ve iOS cihazlarda çalışabilecek, telefonun kendi donanımını kullanarak yerel yapay zekâ işlemleri gerçekleştiren JARVIS MOBILE isimli kişisel yapay zekâ asistanımı geliştir.

Ben kodlama bilmiyorum. Bu nedenle teknik işlemleri mümkün olduğunca kendin gerçekleştir. Benim yapmam gereken işlemleri ise anlaşılır şekilde, tek tek açıkla.

## 1. Projeye başlangıç
Mevcut proje dosyalarımı incele.
Eğer daha önce geliştirilmiş bir JARVIS projesi varsa mobil cihazlarla uyumlu bileşenlerini koruyarak devam et.
Proje boşsa sıfırdan oluştur. Masaüstü JARVIS projesinin bulunmasını zorunlu tutma.
Bana yalnızca kod örnekleri veya geliştirme planı sunma. Gerekli proje dosyalarını gerçekten oluştur ve geliştirme işlemlerini gerçekleştir.

## 2. Teknik altyapı
Aşağıdaki teknolojileri kullan:
- React Native ve TypeScript: Mobil uygulama altyapısı.
- Expo: Mobil geliştirme ve derleme altyapısı.
- Llama RN (llama.rn): Yerel yapay zekâ modeli.
- Qwen 3.5: Yapay zekâ model ailesi.
- Whisper.cpp / whisper.rn: Çevrimdışı ses tanıma.
- Piper ve uyumlu Sherpa-ONNX altyapısı: Yerel Türkçe seslendirme.
- SQLite: Kalıcı yerel hafıza.
- Expo EAS Build: Mobil uygulama derleme ve kurulum süreci.
Kütüphanelerin birbiriyle uyumlu sürümlerini belirle ve sabitle. Gerekli native modülleri, bağımlılıkları ve yapılandırmaları oluştur.
Expo Go ile sınırlı kalma. Yerel yapay zekâ kütüphanelerini destekleyen bağımsız native uygulama derlemesi hazırla.
Herhangi bir bileşen uyumsuzsa aynı işlevi sağlayan, çevrimdışı çalışabilen uygun bir alternatif kullan ve değişikliği belgele.

## 3. Otomatik donanım analizi
Uygulama ilk açıldığında cihazın erişilebilir donanım bilgilerini analiz etsin.
- Toplam ve erişilebilir RAM.
- İşlemci mimarisi.
- Depolama kapasitesi.
- Kullanılabilir boş alan.
- İşletim sistemi.
- Desteklenen donanım hızlandırma yöntemleri.
Bu bilgileri kullanarak cihaza uygun yapay zekâ modelini öneren bir sistem oluştur.
Qwen 3.5 ailesinin 0.8B, 2B ve 4B modellerinin uyumlu GGUF sürümlerini değerlendir.
Başlangıçta Q4_K_M gibi mobil kullanıma uygun sıkıştırılmış model seçeneklerini tercih et.
Model seçimini yalnızca toplam RAM miktarına göre yapma. Kullanılabilir bellek, modelin gerçek dosya boyutu, çalışma belleği ihtiyacı, bağlam uzunluğu ve cihaz üzerindeki yükleme sonuçlarını dikkate al.
Uygun model bulunamazsa daha küçük bir modeli öner.
Kullanıcı isterse modeli manuel olarak değiştirebilsin.

## 4. Model indirme ve yönetim sistemi
Uygulamanın içerisinde model yönetim ekranı oluştur.
Kullanıcıya:
- Model adı.
- Parametre sayısı.
- İndirme boyutu.
- Tahmini bellek gereksinimi.
- Cihaz uyumluluğu.
- İndirme durumu.
gibi bilgiler göster.
Modelleri güvenilir kaynaklardan indir. Gerçek indirme bağlantılarını doğrula.
İndirme ilerlemesini göster. Yarım kalan indirmeleri mümkünse devam ettir.
Model dosyalarını uygulamanın yerel depolama alanında sakla ve bütünlüklerini doğrula.
Model indirildikten sonra yapay zekâ işlemleri için internet bağlantısı gerektirme.
Kullanıcı indirilen modelleri silebilsin veya değiştirebilsin.

## 5. Yerel yapay zekâ motoru
Llama RN üzerinden yapay zekâ modelini doğrudan telefonun donanımında çalıştır.
Herhangi bir uzak LLM API'sine bağımlı olma.
Aşağıdaki özellikleri oluştur:
- Türkçe sohbet.
- Akış hâlinde yanıt üretme.
- Konuşma bağlamını hatırlama.
- Yanıt üretimini durdurma.
- Yeni sohbet başlatma.
- Konuşma geçmişine erişme.
- Model değiştirme.
- Bellek tüketimini kontrol etme.
Model yüklenirken ve yanıt oluştururken arayüzün donmasını engelle.
Modelin sohbet şablonunu doğru uygula. Gereksiz uzun düşünme çıktılarının kullanıcı arayüzünü doldurmasını önle.
Cihazın desteklediği ölçüde GPU hızlandırması kullan. Desteklenmiyorsa CPU üzerinden çalış.

## 6. Türkçe ses tanıma
Whisper.cpp uyumlu mobil kütüphane kullanarak çevrimdışı ses tanıma sistemi oluştur.
İlk sürümde mikrofon butonuna basarak konuşma özelliği geliştir.
Sistem:
- Mikrofon iznini istesin.
- Kullanıcının sesini kaydetsin.
- Türkçe konuşmayı metne dönüştürsün.
- Metni yerel yapay zekâ modeline göndersin.
- Kullanıcının konuşmasını ekranda göstersin.
Türkçeyi destekleyen çok dilli Whisper modellerini kullan. Yalnızca İngilizceye özel modeller kullanma.
İlk açılışta gerekli ses tanıma modelinin indirilmesini sağla.
Sürekli arka planda dinleme özelliğini zorunlu tutma.

## 7. Yerel seslendirme
Piper uyumlu bir Türkçe ses modeli ve mobil cihazda çalışabilen yerel seslendirme motoru kullan.
Yapay zekâ tarafından oluşturulan yanıtlar cihaz üzerinde seslendirilsin.
Türkçe telaffuza, doğal konuşma hızına ve ses kalitesine özen göster.
Seslendirme sırasında kullanıcı işlemi durdurabilsin.
Mikrofon kaydıyla seslendirme çakışmasın.
Kullanılan ses modelinin kullanım ve dağıtım şartlarına uy.
Harici bir kişinin veya film karakterinin sesini izinsiz klonlama.

## 8. Kalıcı hafıza sistemi
SQLite kullanarak yerel hafıza sistemi oluştur.
JARVIS aşağıdaki bilgileri kullanıcının kontrolünde hatırlayabilsin:
- Önceki konuşmalar.
- Kullanıcı tercihleri.
- Kullanıcının kaydetmesini istediği bilgiler.
- Notlar.
- Hatırlatıcılar.
- Görevler.
Her konuşmanın tamamını modele sürekli göndermek yerine ilgili bilgileri seçerek bağlama ekle.
Kullanıcı hafızayı görüntüleyebilsin, düzenleyebilsin ve tamamen silebilsin.
Veriler varsayılan olarak cihazda saklansın. Kullanıcının izni olmadan uzak sunucuya gönderilmesin.

## 9. Telefon üzerinde işlem yapma
Yapay zekâ yalnızca sohbet etmekle kalmasın. İşletim sisteminin izin verdiği görevleri gerçekleştirebilsin.
Aşağıdaki özellikler için platforma uygun araçlar geliştir:
- Not oluşturma.
- Notları görüntüleme.
- Hatırlatıcı oluşturma.
- Yerel bildirim gönderme.
- Alarm ve zamanlayıcı işlemleri.
- Takvim işlemleri.
- Desteklenen uygulamaları açma.
- Depolama bilgilerini görüntüleme.
- Erişilebilir pil ve sistem bilgilerini gösterme.
Android ve iOS için gerekli native entegrasyonları ayrı ayrı oluştur.
İşletim sisteminin desteklemediği özellikleri çalışıyormuş gibi gösterme. Uygun durumlarda uygulama içi hatırlatıcı veya kullanıcıya açık bir alternatif sun.
Yapay zekâ modelinin ürettiği komutları doğrudan işletim sisteminde çalıştırma.
Bunun yerine önceden tanımlanmış, doğrulanmış araç çağrıları kullan. Geçersiz veya belirsiz işlemleri reddet.
Hassas işlemler öncesinde kullanıcıdan onay al.

## 10. JARVIS kullanıcı arayüzü
Premium, modern ve fütüristik bir mobil uygulama tasarla.
Görsel tasarım:
- Siyah ve koyu lacivert arka plan.
- Elektrik mavisi enerji efektleri.
- Özgün holografik göstergeler.
- Ses seviyesine tepki veren animasyonlu yapay zekâ çekirdeği.
- Dinamik ses dalgaları.
- Modern tipografi.
- Akıcı ekran geçişleri.
Ana ekranda JARVIS'in durumunu göster:
- Hazır.
- Dinliyor.
- Düşünüyor.
- Konuşuyor.
- Model yükleniyor.
- Çevrimdışı kullanıma hazır.
Uygulamanın ekranları:
1. Ana kontrol paneli.
2. Yazılı ve sesli sohbet.
3. Model yönetimi.
4. Sistem bilgileri.
5. Notlar ve görevler.
6. Kalıcı hafıza.
7. Ayarlar.
Dikey ve yatay ekranlarda düzgün çalışmasını sağla.
Tasarım özgün olsun. Film görüntüleri, karakter görselleri, lisanssız sesler veya üçüncü taraflara ait korunan tasarım varlıkları kullanma.

## 11. Performans ve güvenilirlik
Uygulamanın düşük ve orta donanımlı cihazlarda da çalışabilmesi için performans optimizasyonu yap.
- Yapay zekâ modelinin bellek tüketimini yönet.
- Gereksiz arka plan işlemlerini önle.
- Pil tüketimini azalt.
- Cihaz aşırı yük altında kaldığında işlemi yavaşlat veya durdur.
- Bellek yetersizliği durumunda daha küçük model öner.
- Uygulama çökmelerini ve model yükleme hatalarını yönet.
- Kullanıcıya anlaşılır Türkçe hata mesajları göster.
Uygulamaya göstermelik, işlevsiz butonlar ekleme.

## 12. Derleme ve kurulum
Android ve iOS için gerekli Expo ve EAS yapılandırmalarını oluştur.
Android için kurulabilir APK üretmeye uygun bağımsız preview build profili hazırla.
iOS için cihaz kaydı, imzalama ve geçerli provisioning işlemleriyle uyumlu kurulum profili oluştur.
Uygulama kurulduktan sonra Expo geliştirme sunucusuna bağlı kalmadan açılabilsin.
Derleme işlemini mevcut ortamın desteklediği ölçüde gerçekleştir.
Hesap bağlantısı veya kullanıcı onayı gereken bir aşama varsa tam olarak hangi işlemi yapmam gerektiğini açıkla.
Benden hesap şifremi, doğrulama kodumu veya gizli erişim anahtarlarımı sohbet içerisinde isteme.

## 13. Test ve kalite kontrolü
Geliştirme sonrasında erişebildiğin testleri gerçekleştir.
- TypeScript ve bağımlılık kontrolleri.
- Native derleme uyumluluğu.
- Model indirme ve yükleme.
- Türkçe sohbet.
- Ses tanıma.
- Seslendirme.
- Hafıza sistemi.
- Hatırlatıcı ve not oluşturma.
- Mikrofon ve bildirim izinleri.
- Uçak modunda temel uygulama işlevleri.
Fiziksel telefon gerektiren testler için kullanıcıya uygulanabilir test adımları hazırla.
Yapmadığın testleri başarılı olarak işaretleme.

## 14. Teslim ve devamlılık
Bütün kaynak dosyalarını düzenli şekilde GitHub projesinde sakla.
README.md dosyasına gerekli kurulum ve çalıştırma işlemlerini kodlama bilmeyen birinin anlayacağı Türkçe ile yaz.
Kurulum komutlarını, model kaynaklarını ve derleme adımlarını ekle.
Tamamlanan ve kalan işlemleri kısa bir PROGRESS.md dosyasında tut.
Her önemli geliştirme aşamasında değişiklikleri Git'e kaydet. Çalışma oturumu kesilirse sonraki oturumda sıfırdan başlamadan devam edilebilsin.
Gereksiz uzun açıklamalarla çalışma kapasiteni tüketme. Öncelikle yazılı sohbet, yerel model çalıştırma, ses sistemi ve hafıza gibi temel işlevleri tamamla. Ardından diğer özellikleri ve görsel tasarımı geliştir.

Şimdi projeyi oluştur ve doğrudan geliştirmeye başla.
