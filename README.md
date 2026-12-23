# OpenCV-Goruntu_Isleme

Python ve OpenCV kullanarak görüntü işleme, kamera kullanımı ve video işleme üzerine hazırladığım uygulamalar.

Bu repository, Python öğrenirken OpenCV ve NumPy kütüphaneleriyle yaptığım görüntü işleme çalışmalarını içeriyor. İlk uygulamalarda temel görüntü işlemleriyle başladım. Daha sonra kamera üzerinden görüntü alma, filtreleme, nesne tespiti ve video işleme gibi konulara geçtim.

Her uygulamada farklı bir konuyu ele aldım. Bazı çalışmalarda hazır görüntüler kullandım, bazılarında ise test görüntülerini kendim oluşturdum. Böylece kullanılan fonksiyonların sonuçlarını farklı durumlarda karşılaştırma fırsatım oldu.

## Kullanılan Teknolojiler

- **Python:** Uygulamaların geliştirildiği programlama dili.
- **OpenCV:** Görüntü ve video işleme işlemlerinde kullandığım kütüphane.
- **NumPy:** Görüntü verileri üzerinde dizi ve matematiksel işlemler yapmak için kullandım.
- **OS:** Dosya ve klasör işlemlerinde kullandığım standart Python modülü.

---

## 1. Temel Görüntü İşlemleri (Basic Image Operations)

İlk uygulamada OpenCV ile bir görüntünün programa nasıl aktarıldığını ve üzerinde nasıl işlem yapılabildiğini denedim. Görüntü açma, ekranda gösterme ve basit geometrik şekiller çizme gibi temel işlemler üzerinde çalıştım.

### Yapılan İşlemler

- `cv2.imread()` ile bilgisayardan görüntü okuma.
- `cv2.imshow()` ile görüntüyü ekranda gösterme.
- `numpy.zeros()` kullanarak boş bir görüntü oluşturma.
- `cv2.rectangle()` ile görüntü üzerine dikdörtgen çizme.
- `cv2.circle()` ile görüntü üzerine daire çizme.
- Görüntünün genişlik, yükseklik ve kanal bilgilerini öğrenme.
- Görüntünün yüklenemediği durumları kontrol etme.

### Nasıl Çalışır?

Öncelikle bilgisayarda bulunan bir görüntü `cv2.imread()` ile programa aktarılıyor. Görüntü başarıyla yüklendikten sonra `cv2.imshow()` kullanılarak ekranda gösteriliyor. Daha sonra belirlenen koordinatlara göre görüntünün üzerine dikdörtgen ve daire çiziliyor.

Görüntünün boyut bilgilerini de kontrol ettim. Böylece bir görüntünün aslında piksel değerlerinden oluşan bir veri yapısı olduğunu daha iyi anladım.

Görüntü dosyası bulunamadığında ise `numpy.zeros()` kullanılarak boş bir görüntü oluşturulabiliyor.

---

## 2. Görüntü ve Kamera Üzerinden Veri Alma (Image and Camera Acquisition)

İkinci uygulamada bilgisayardaki görüntülerle kamera üzerinden alınan canlı görüntüleri aynı çalışma içerisinde ele aldım. Özellikle kameradan sürekli görüntü almanın nasıl gerçekleştiğini ve işlem sonunda bağlantının nasıl kapatıldığını inceledim.

### Yapılan İşlemler

- `cv2.imread()` ile dosyadan görüntü alma.
- `cv2.VideoCapture()` ile kameraya erişme.
- Kameradan sürekli görüntü (frame) alma.
- `cv2.imshow()` ile alınan görüntüleri ekranda gösterme.
- Kameranın açılıp açılmadığını kontrol etme.
- `kamera.release()` ile kamera bağlantısını serbest bırakma.
- `cv2.destroyAllWindows()` ile açık OpenCV pencerelerini kapatma.

### Nasıl Çalışır?

Uygulamada iki farklı fonksiyon bulunuyor. İlk fonksiyon bilgisayardaki bir görüntüyü yüklemek için kullanılıyor. Diğer fonksiyon ise kamerayı açarak canlı görüntü almaya başlıyor.

Kamera açıldıktan sonra bir döngü içerisinde sürekli yeni kareler okunuyor ve ekranda gösteriliyor. Böylece kameradan alınan görüntünün programa nasıl aktarıldığını görebiliyorum.

Programdan çıkıldığında kamera bağlantısı kapatılıyor ve açık OpenCV pencereleri sonlandırılıyor. Bu kısımda özellikle kamera kaynağını serbest bırakmanın önemli olduğunu gördüm.

---

## 3. Görüntü İşleme ve Dönüşümler (Image Processing and Transformations)

Bu uygulamada görüntünün tamamı veya belirli bir bölgesi üzerinde farklı işlemler yaptım. Bölge seçme, bulanıklaştırma, döndürme ve yakınlaştırma işlemlerini aynı çalışmada bir araya getirdim.

### Yapılan İşlemler

- **ROI (Region of Interest):** Görüntünün belirli bir bölgesini seçme.
- **Gaussian Blur:** Seçilen bölgeye bulanıklaştırma uygulama.
- `cv2.getRotationMatrix2D()` ile döndürme matrisi oluşturma.
- `cv2.warpAffine()` ile görüntüyü döndürme.
- Görüntüyü kırpıp yeniden boyutlandırarak dijital yakınlaştırma yapma.
- `np.hstack()` ve `np.vstack()` ile farklı görüntüleri birleştirme.

### Nasıl Çalışır?

İlk olarak görüntü programa yükleniyor ve üzerinde işlem yapılacak bölge koordinatlarla seçiliyor. ROI olarak belirlenen bu alana Gaussian Blur uygulanıyor. Böylece görüntünün tamamı yerine yalnızca seçilen kısmın bulanıklaştırılması sağlanıyor.

Döndürme işleminde önce `cv2.getRotationMatrix2D()` ile bir dönüşüm matrisi hazırlanıyor. Daha sonra bu matris `cv2.warpAffine()` fonksiyonuna verilerek görüntü belirlenen açıya göre döndürülüyor.

Yakınlaştırma için görüntünün merkezinden belirli bir alan kırpılıyor ve daha büyük boyutlara yeniden ölçeklendiriliyor.

Son olarak farklı işlemlerden elde edilen görüntüler bir araya getirilerek karşılaştırmalı şekilde gösteriliyor.

---

## 4. NumPy İşlemleri, Watermark ve Parlaklık Ayarı

Bu bölümde görüntülerin NumPy dizileri olarak nasıl tutulduğuna ve bu diziler üzerinde yapılan işlemlerin görüntüyü nasıl değiştirdiğine odaklandım. Bunun yanında watermark ekleme, parlaklık ayarlama ve videodan kare kaydetme işlemlerini de denedim.

### Yapılan İşlemler

- `uint8` veri tipi ile görüntü piksellerinin nasıl saklandığını inceleme.
- NumPy kullanarak temel matematiksel işlemler yapma.
- Görüntü üzerine watermark (filigran) ekleme.
- `cv2.addWeighted()` ile iki görüntüyü belirli oranlarda birleştirme.
- `cv2.add()` ile görüntünün parlaklığını artırma.
- `cv2.subtract()` ile görüntünün parlaklığını azaltma.
- Kamera veya video dosyasından görüntü alma.
- İstenilen video karesini kaydetme.

### Nasıl Çalışır?

İlk olarak NumPy ile oluşturulan sayısal değerler üzerinde işlemler yapılıyor. Burada özellikle `uint8` veri tipini inceledim. Bu veri tipi 0 ile 255 arasındaki değerleri tutuyor ve görüntü piksellerinin saklanmasında kullanılıyor.

Daha sonra bir watermark oluşturulup mevcut görüntüyle `cv2.addWeighted()` kullanılarak birleştiriliyor. Bu fonksiyon sayesinde iki görüntünün hangi oranda bir araya getirileceği ayarlanabiliyor.

Parlaklığı değiştirmek için `cv2.add()` ve `cv2.subtract()` kullanılıyor. Böylece piksel değerleri artırıldığında veya azaltıldığında görüntünün nasıl değiştiğini görebiliyorum.

Son bölümde ise kamera veya video dosyasından görüntü alınıyor. Klavyeden belirlenen tuşa basıldığında o anki kare bilgisayara kaydediliyor.

---

## 5. Video İşleme ve Kaydetme (Video Processing and Recording)

Önceki uygulamalarda tek bir görüntü üzerinde çalışmıştım. Bu bölümde ise video dosyasını karelerine ayırarak her kare üzerinde farklı işlemler uyguladım. Ayrıca elde edilen sonuçları yeni bir video dosyasına kaydetmeyi denedim.

### Yapılan İşlemler

- `cv2.VideoCapture()` ile video dosyasını açma.
- Video içerisindeki kareleri sırayla okuma.
- BGR görüntüyü gri tonlamaya dönüştürme.
- `cv2.cvtColor()` ile renk uzayı dönüşümü yapma.
- `cv2.GaussianBlur()` ile bulanıklaştırma.
- `cv2.Canny()` ile kenar tespiti yapma.
- Görüntünün yeşil renk kanalını ayırma.
- `cv2.VideoWriter()` ile işlenmiş kareleri yeni bir video dosyasına kaydetme.
- Video FPS bilgisini kullanma.
- İşlem ilerlemesini ekranda gösterme.
- Klavyeden `q` tuşuna basarak işlemi durdurma.

### Nasıl Çalışır?

Önce video dosyası açılıyor ve içerisindeki kareler bir döngü yardımıyla sırayla okunuyor.

Her kare üzerinde farklı işlemler gerçekleştiriliyor. Örneğin görüntünün gri tonlamalı hali elde ediliyor, Gaussian Blur uygulanıyor ve Canny algoritması ile görüntüdeki kenarlar belirleniyor. Ayrıca görüntünün yeşil renk kanalı da ayrı olarak alınıyor.

İşlenen kareler `cv2.VideoWriter()` kullanılarak yeni bir video dosyasına yazılıyor. Burada video FPS bilgisi de kullanılıyor. Böylece başlangıçtaki videodan farklı görüntü işleme sonuçları içeren yeni bir video elde ediliyor.

İşlem sırasında ilerleme bilgisi ekranda gösteriliyor ve `q` tuşuyla uygulamadan çıkılabiliyor.

---

## 6. Histogram Analizi ve Pozlama Teşhisi

Bu bölümde gri tonlamalı görüntülerin histogramını inceleyerek görüntünün ışık durumunu anlamaya çalıştım. Histogramın yanında ortalama ve standart sapma değerlerini de kullandım. Böylece bir görüntünün karanlık, parlak veya düşük kontrastlı olup olmadığını sayısal olarak değerlendirebildim.

### Yapılan İşlemler

- `cv2.calcHist()` ile 256 seviyeli gri ton histogramı hesaplama.
- `cv2.normalize()` ile histogram sütunlarını panel yüksekliğine göre ölçekleme.
- `cv2.convertScaleAbs()` ile karanlık, parlak ve düşük kontrastlı test görüntüleri oluşturma.
- Ortalama ve standart sapma değerlerine göre pozlama ve kontrast değerlendirmesi yapma.
- `np.vstack()` ve `np.hstack()` ile görüntüleri histogramlarıyla birlikte tek ekranda gösterme.

### Nasıl Çalışır?

Bu örnekte dışarıdan bir resim okumak yerine `320x240` boyutlarında dört farklı test görüntüsü oluşturuluyor. Bunlar karanlık, düşük kontrastlı, normal ve parlak görüntülerden oluşuyor.

Her görüntünün histogramı ayrı ayrı hesaplanarak koyu renkli, ızgaralı bir alan üzerinde çizdiriliyor. Ortalama değer `70`'in altındaysa görüntü karanlık, `185`'in üzerindeyse parlak olarak işaretleniyor. Standart sapma `40`'ın altına düştüğünde ise düşük kontrast etiketi gösteriliyor. Bu koşullara girmeyen görüntüler iyi pozlanmış kabul ediliyor.

Son aşamada dört görüntü ve bunlara ait histogramlar aynı pencerede gösteriliyor. Hesaplanan ortalama ve standart sapma değerleri de terminale yazdırılıyor.

---

## 7. Kontrast İyileştirme: Germe, Eşitleme ve CLAHE

Kontrastı düşük görüntülerde farklı yöntemlerin nasıl sonuç verdiğini görmek için histogram germe, klasik histogram eşitleme ve CLAHE yöntemlerini karşılaştırdım. Özellikle ışığın görüntüye eşit dağılmadığı durumlarda hangi yöntemin daha kullanışlı olduğunu incelemek istedim. Renkli görüntülerde yapılan işlemlerin renkleri nasıl etkilediğine de baktım.

### Yapılan İşlemler

- `cv2.normalize(..., cv2.NORM_MINMAX)` ile histogram germe uygulama.
- `cv2.equalizeHist()` ile klasik histogram eşitleme.
- `cv2.createCLAHE()` ile yerel kontrast iyileştirme (`clipLimit=2.5`, `tileGridSize=(8, 8)`).
- BGR kanallarını ayrı ayrı eşitleme ile LAB uzayında yalnızca L kanalına CLAHE uygulama sonuçlarını karşılaştırma.
- `cv2.blur()` kullanarak `15x15` pencerede yerel standart sapma üzerinden kontrastı inceleme.

### Nasıl Çalışır?

Program üç ayrı pencere üzerinden ilerliyor. İlk örnekte ışığı düzgün dağılan ancak kontrastı düşük bir görüntü kullanılıyor. Burada histogram germe de görüntüyü yeterince iyileştirebildiği için daha karmaşık yöntemlere ihtiyaç duyulmuyor.

İkinci örnekte görüntünün sol tarafı karanlık, sağ tarafı ise oldukça parlak ve güneş yansımalı olacak şekilde hazırlanıyor. Parlak bölgede zaten `255` değerinde pikseller bulunduğundan histogram germe beklenen sonucu vermiyor. Klasik eşitleme de sağ tarafın daha fazla parlamasına neden oluyor. Bu görüntüde CLAHE daha dengeli bir sonuç ortaya çıkarıyor.

Son pencerede `veri/resim/ornek.jpg` dosyası kullanılıyor. Dosya bulunamazsa renk haritalı bir test görüntüsü oluşturuluyor. BGR kanallarının ayrı ayrı eşitlenmesiyle oluşan renk değişimi ve LAB uzayında yalnızca L kanalına CLAHE uygulanmasıyla elde edilen sonuç yan yana gösteriliyor.

---

## 8. Canlı Histogram ve Kontrast Modları

Histogram ve kontrast yöntemlerini hazır görüntüler üzerinde denedikten sonra aynı işlemleri kamera veya video akışına taşıdım. Böylece görüntü değiştikçe histogramın nasıl hareket ettiğini ve seçilen kontrast yönteminin görüntüyü nasıl etkilediğini görebiliyorum.

### Yapılan İşlemler

- `cv2.VideoCapture()` ile kameradan görüntü alma; kamera açılamazsa `veri/video/ornek.mp4` dosyasını kullanma.
- Görüntüyü `480x360` boyutuna getirip gri tonlamaya çevirme.
- Klavye üzerinden orijinal, germe, eşitleme ve CLAHE modları arasında geçiş yapma.
- Her kare için ortalama, kontrast ve pozlama bilgilerini görüntü üzerine yazma.
- Görüntünün sağ tarafında `360x360` boyutunda canlı histogram gösterme.

### Nasıl Çalışır?

Program açıldığında ekranın sol tarafında gri tonlamalı görüntü, sağ tarafında ise o anki görüntünün histogramı bulunuyor. Kamera kullanıldığında görüntü ayna görünümü vermesi için yatay olarak çevriliyor.

Klavye tuşlarıyla farklı modlara geçilebiliyor. `o` orijinal görüntüyü, `g` histogram germeyi, `e` klasik eşitlemeyi, `c` ise CLAHE yöntemini seçiyor. Tuşa basıldığında görüntü ve histogram birlikte güncelleniyor. Programdan `q` tuşuyla veya pencereyi kapatarak çıkılabiliyor.

---

## 9. Gürültü Türleri ve Filtre Karşılaştırması (PSNR)

Filtrelerin her gürültü türünde aynı sonucu vermediğini görmek için iki ayrı deney hazırladım. İlkinde Gaussian, ikincisinde ise tuz-biber gürültüsü kullandım. Daha sonra ortalama, Gauss ve medyan filtrelerini uygulayarak sonuçları PSNR değerleri üzerinden karşılaştırdım.

### Yapılan İşlemler

- `np.random.normal()` ile Gaussian gürültüsü ekleme (`siddet=28`).
- Rastgele pikselleri `0` ve `255` yaparak tuz-biber gürültüsü oluşturma (`oran=0.05`).
- `cv2.blur()`, `cv2.GaussianBlur()` ve `cv2.medianBlur()` filtrelerini `5` boyutunda uygulama.
- MSE üzerinden PSNR (dB) hesaplama ve filtre sonuçlarını karşılaştırma.
- Sonuçları yan yana paneller halinde gösterme.

### Nasıl Çalışır?

Her çalıştırmada farklı rastgele gürültüler oluşmaması için `np.random.seed(42)` kullanılıyor. `veri/resim/ornek.jpg` dosyası bulunamazsa kod kendi gri test görüntüsünü oluşturup `340x260` boyutuna getiriyor.

İlk deneyde Gaussian gürültüsü ekleniyor. Bu örnekte Gauss ve medyan filtreleri birbirine yakın PSNR değerleri verebiliyor. Ancak görüntü dokusuna bakıldığında medyan filtresinin bazı ayrıntıları daha fazla düzleştirdiği görülüyor.

İkinci deneyde tuz-biber gürültüsü kullanılıyor. Ortalama ve Gauss filtreleri siyah ve beyaz noktaları çevredeki piksellere yayarken medyan filtresi bu noktaları daha başarılı şekilde temizliyor. Bu nedenle bu deneyde medyan filtresi daha iyi sonuç veriyor.

---

## 10. Canlı Gürültü Temizleme ve Keskinlik Ölçümü

Dokuzuncu bölümde filtreleri hazır görüntüler üzerinde karşılaştırmıştım. Burada aynı işlemleri canlı görüntüye uyguladım. Filtre kullanıldığında görüntüde hangi ayrıntıların kaybolduğunu daha kolay fark edebilmek için orijinal görüntü ile filtrelenmiş görüntü arasındaki farkı da ekranda gösterdim.

### Yapılan İşlemler

- Canlı görüntüyü `420x320` boyutuna getirerek orijinal, filtrelenmiş ve fark görüntüsü şeklinde üç panelde gösterme.
- `1`–`5` tuşlarıyla filtresiz, ortalama, Gauss, medyan ve `cv2.bilateralFilter()` modları arasında geçiş yapma.
- `+` ve `-` tuşlarıyla çekirdek boyutunu tek sayı kalacak şekilde `3`–`31` aralığında değiştirme.
- `cv2.absdiff()` ve `cv2.convertScaleAbs(alpha=6.0)` ile görüntüdeki farkları belirginleştirme.
- `cv2.Laplacian(...).var()` ile keskinlik ölçümü ve `time.perf_counter()` ile yumuşatılmış FPS hesabı yapma.

### Nasıl Çalışır?

Kamera açılamazsa program `veri/video/ornek.mp4` dosyasını kullanıyor. Ekranın sol tarafında orijinal görüntü, ortasında seçilen filtrenin uygulanmış hali ve sağında iki görüntü arasındaki fark bulunuyor. Fark görüntüsü `6` kat belirginleştirildiği için küçük değişiklikleri de görmek mümkün oluyor.

Filtre seçimine ve çekirdek boyutuna göre sağ taraftaki görüntü değişiyor. Özellikle ortalama ve Gauss filtrelerinde çekirdek boyutu büyüdükçe görüntüdeki kenarların ve küçük ayrıntıların kaybolduğu daha belirgin hale geliyor. Laplacian üzerinden hesaplanan keskinlik değeri de bu değişimi sayısal olarak takip etmeyi sağlıyor.

---

## 11. Kenar Tespiti: Bulanıklaştırma, Sobel ve Canny Eşikleri

Kenar tespitinde yalnızca algoritmayı çalıştırmak yerine, görüntüye önceden bulanıklaştırma uygulandığında sonucun nasıl değiştiğini de incelemek istedim. Bu nedenle Canny, Sobel ve farklı eşik değerlerini ayrı deneylerle karşılaştırdım.

### Yapılan İşlemler

- `cv2.Canny()` algoritmasını bulanıklaştırma öncesinde ve `cv2.GaussianBlur((5, 5), 0)` sonrasında karşılaştırma.
- `np.count_nonzero()` ile bulunan kenar piksel sayılarını terminale yazdırma.
- `cv2.Sobel()` (`cv2.CV_64F`, `ksize=3`) ile X ve Y yönündeki türevleri ve kenar büyüklüğünü hesaplama.
- Canny eşik çiftlerini `(20, 60)`, `(50, 150)`, `(100, 200)` ve `(180, 300)` değerleriyle deneme.

### Nasıl Çalışır?

`veri/resim/ornek.jpg` dosyası bulunamazsa kod gürültülü (`std=12`) geometrik şekillerden oluşan `400x300` boyutunda bir test görüntüsü hazırlıyor.

İlk pencerede bulanıklaştırma yapılmadan ve yapıldıktan sonra elde edilen Canny sonuçları karşılaştırılıyor. Bulanıklaştırma uygulanmadığında görüntüdeki küçük gürültülerin de kenar olarak algılanabildiği görülüyor.

İkinci pencerede Sobel sonuçları gösteriliyor. Sobel X dikey kenarları, Sobel Y ise yatay kenarları belirginleştiriyor. İki yöndeki sonuçlar kullanılarak genel kenar büyüklüğü hesaplanıyor.

Son pencerede farklı Canny eşikleri deneniyor. Eşik değerleri yükseltildiğinde zayıf kenarların giderek kaybolduğu ve daha belirgin kenarların kaldığı görülebiliyor.

---

## 12. Sabit, Otsu ve Adaptif Eşikleme

Eşikleme yöntemlerinin özellikle ışığın her noktada aynı olmadığı görüntülerde nasıl davrandığını görmek için sabit eşikleme, Otsu ve adaptif eşikleme yöntemlerini aynı uygulamada topladım.

### Yapılan İşlemler

- `cv2.threshold()` ile ayarlanabilir sabit eşikleme (`THRESH_BINARY`, başlangıç `127`).
- `cv2.THRESH_OTSU` ile otomatik eşik değeri belirleme.
- `cv2.adaptiveThreshold()` ile yerel eşikleme (`blok=21`, `C=8`).
- `GAUSSIAN` ve `MEAN` adaptif yöntemleri arasında geçiş yapma.
- Dört sonucu `2x2` panelde canlı olarak gösterme.

### Nasıl Çalışır?

Bu uygulamayı denerken özellikle kameraya yazılı bir kağıt tutup ışığı yandan vermek, yöntemler arasındaki farkı görmeyi kolaylaştırıyor.

Ekranın sol üstünde orijinal `400x300` görüntü bulunuyor. Sağ üstte sabit eşikleme, sol altta Otsu ve sağ altta adaptif eşikleme sonuçları gösteriliyor.

Sabit eşik değeri `w` ve `s` tuşlarıyla `5` birim artırılıp azaltılabiliyor. `e` ve `d` tuşları adaptif blok boyutunu `2` birim değiştiriyor (`3`–`101` aralığında). `r` ve `f` tuşları ise `C` değerini değiştiriyor (`-20`–`50` aralığında). `m` tuşuyla Gaussian ve Mean yöntemleri arasında geçiş yapılabiliyor. Çıkış için `q` kullanılıyor.

---

## 13. Morfolojik İşlemlerle Maske Temizleme

İkili maskelerde küçük lekeler, nesnelerin içindeki delikler ve ince çatlaklar oluşabiliyor. Bunları temizlemek için aşınma, genişleme, açma ve kapama işlemlerini aynı test görüntüsü üzerinde denedim.

### Yapılan İşlemler

- Delikler, dış lekeler ve ortasında dikey çatlak bulunan `380x300` boyutunda sentetik maske oluşturma.
- `cv2.getStructuringElement(cv2.MORPH_ELLIPSE, ...)` ile `5x5` ve `13x13` elips çekirdekleri hazırlama.
- `cv2.erode()` ile aşınma ve `cv2.dilate()` ile genişleme uygulama.
- `cv2.morphologyEx()` ile açma (`MORPH_OPEN`), kapama (`MORPH_CLOSE`) ve iki işlemin birlikte kullanıldığı bir uygulama hazırlama.
- `cv2.findContours(..., cv2.RETR_CCOMP)` ile kalan parça ve delik sayılarını hesaplama.

### Nasıl Çalışır?

Test görüntüsünde hedef, tek bir bütün parça elde etmek ve içindeki delikleri ortadan kaldırmak. Aşınma işlemi dışarıdaki küçük lekeleri temizlerken nesnenin içindeki delikleri büyütebiliyor. Genişleme ise delikleri küçültüyor ancak bu kez dışarıdaki lekelerin de büyümesine neden olabiliyor.

Açma işlemini tek başına kullandığımda dışarıdaki küçük lekeler temizleniyor fakat ortadaki çatlak kalıyor. Kapama işlemi çatlağı ve iç delikleri kapatırken dış lekeleri temizleyemiyor.

Son olarak önce `5x5` açma, ardından `13x13` kapama uygulandığında hedeflenen maske elde ediliyor. Sonuçlar altı ayrı panelde gösteriliyor ve her panelin altında parça/delik sayıları yer alıyor.

---

## 14. Kaydırıcılı HSV Renk Maskesi ve Renk Öğrenme

HSV renk uzayında belirli bir rengi ayırmak için ayarlanabilir bir maske hazırladım. İlk başta renk aralığını elle belirlemek mümkün olsa da her görüntüde aynı değerleri kullanmak kolay olmuyor. Bu yüzden kameranın ortasındaki nesnenin rengini tek tuşla öğrenebilen bir özellik de ekledim.

### Yapılan İşlemler

- `cv2.cvtColor(..., cv2.COLOR_BGR2HSV)` ile HSV dönüşümü ve `cv2.createTrackbar()` ile canlı H/S/V ve çekirdek ayarları.
- Kırmızı gibi Hue ekseninin iki ucuna taşan renklerde (`H alt > H üst`) iki aralığı `cv2.bitwise_or()` ile birleştirme.
- `sin`, `cos` ve `arctan2` kullanarak ortadaki `60x60` bölgeden dairesel renk ortalaması hesaplama.
- İsteğe bağlı morfolojik açma ve kapama işlemleriyle maskeyi temizleme.
- `cv2.bitwise_and()` ile maskelenmiş görüntü oluşturma.
- `RETR_CCOMP` kullanarak ham ve temizlenmiş maskelerdeki parça/delik sayılarını karşılaştırma.

### Nasıl Çalışır?

Program açıldığında `420x320` boyutundaki panellerden oluşan `2x2` ana ekran ve kaydırıcıların bulunduğu `Ayarlar` penceresi açılıyor.

Kamerada ayırmak istediğim nesneyi ortadaki beyaz karenin içine getirip `p` tuşuna bastığımda program bu bölgenin HSV değerlerini hesaplıyor ve ilgili kaydırıcılara aktarıyor. Nesnenin rengi çok soluk veya karanlıksa terminale uyarı yazdırılıyor.

`m` tuşuyla morfoloji filtresi açılıp kapatılabiliyor. Böylece ham maske ile temizlenmiş maske arasındaki farkı aynı anda görmek mümkün oluyor.

---

## 15. Kontur Bulma, Alan Filtresi ve Nesne Merkezi

Bu uygulamada eşikleme ve morfolojik işlemlerden sonra elde edilen maskeden nesnelerin sınırlarını çıkardım. Ayrıca küçük gürültü parçalarının gerçek nesne olarak algılanmasını önlemek için alan filtresi kullandım. Son aşamada her nesnenin merkez noktasını hesaplayıp görüntü üzerinde işaretledim.

### Yapılan İşlemler

- `cv2.threshold(60)` ve `5x5` elips açma/kapama işlemleriyle nesne maskesi oluşturma.
- `cv2.findContours(..., cv2.RETR_EXTERNAL, cv2.CHAIN_APPROX_SIMPLE)` ile dış konturları bulma.
- `cv2.contourArea()` ile alan filtresi uygulama (`ASGARI_ALAN = 800`).
- `cv2.boundingRect()` ile sınırlayıcı kutu ve en/boy oranı (`w / h`) hesaplama.
- `cv2.moments()` (`m10 / m00`, `m01 / m00`) ile ağırlık merkezini (centroid) bulma.

### Nasıl Çalışır?

`veri/resim/ornek.jpg` bulunamadığında program `520x360` boyutunda, dört geometrik şekil ve 120 küçük gürültü noktasından oluşan bir test görüntüsü hazırlıyor.

Uygulama başlamadan önce terminalde `[0, 20, 50, 800, 5000]` alan eşikleri deneniyor. Böylece alan filtresi kullanılmadığında küçük gürültülerin de nesne olarak algılandığı, eşik çok yükseltildiğinde ise gerçek şekillerin de elenebildiği görülebiliyor.

Daha sonra `ASGARI_ALAN = 800` değeri kullanılarak bulunan nesneler büyükten küçüğe sıralanıyor. Ekranın sol tarafında maske, sağ tarafında ise nesnelerin etrafına çizilen kutular ve kırmızı artı işaretiyle gösterilen merkez noktaları bulunuyor.

---

## 16. Merkez Tabanlı Nesne Takibi ve Çizgi Sayımı (Object Tracking)

Nesne tespitinden sonra aynı nesnenin sonraki karelerde de tanınabilmesi için basit bir takip sistemi hazırladım. Burada hazır bir takip kütüphanesi kullanmak yerine merkez noktaları arasındaki mesafeyi hesaplayarak kendi `MerkezIzleyici` sınıfımı oluşturdum. Ayrıca nesnelerin belirli bir çizgiden geçişini sayan ayrı bir sınıf ekledim.

### Yapılan İşlemler

- Öklid mesafesine göre kareler arasında kimlik eşleştirmesi yapan `MerkezIzleyici` sınıfı (`sabir=15`, `azami_mesafe=90`).
- `np.linalg.norm()` ve `np.argsort()` ile en yakın merkezleri eşleştirme.
- Sarı çizgiden geçiş yönünü tek seferde sayan `CizgiSayaci` sınıfı (`cizgi_y=260`).
- Her kimliğe sabit renk atama ve son 28 konumdan oluşan hareket izini çizme.
- Sağ alt köşeye `320x200` boyutunda küçültülmüş tespit maskesi yerleştirme.

### Nasıl Çalışır?

Program varsayılan olarak `calistir(None)` komutuyla kendi oluşturduğu `640x400` boyutundaki test sahnesini çalıştırıyor. Bu sahnede aşağı ve yukarı yönde hareket eden dört araç bulunuyor.

Takip sisteminin kimlik hafızasını da kontrol edebilmek için en sağdaki araç `y=90..104` aralığında kısa süreliğine kaybolup tekrar ortaya çıkıyor. Böylece nesne birkaç kare boyunca algılanmadığında eski kimliğinin korunup korunmadığı test ediliyor.

Her karede önce eşikleme, morfoloji ve `900` piksel alan filtresi uygulanarak nesneler bulunuyor. Daha sonra bulunan merkezler önceki karedeki merkezlerle karşılaştırılıyor ve uygun kimlikler eşleştiriliyor.

Programın sonunda toplam kimlik sayısı ve çizgiyi aşağı/yukarı yönde geçen nesnelerin sayısı terminale yazdırılıyor. Gerçek kamera veya video kullanmak için son satırdaki `None` yerine video dosyasının yolu ya da kamera için `0` verilebiliyor.

---

## 17. CustomTkinter ile Masaüstü Arayüz İskeleti

Önceki uygulamalarda işlemleri klavye üzerinden ve OpenCV pencerelerinde yapıyordum. Bu bölümde ise video açma, ayar değiştirme ve görüntü üzerinde bölge çizme işlemlerini tek bir masaüstü arayüzünden yönetebilmek için CustomTkinter kullandım.

### Yapılan İşlemler

- `customtkinter` ve `PIL.ImageTk` ile `1320x720` boyutunda canlı görüntü ve yan kontrol paneli oluşturma.
- Video dosyası yükleme, canlı kamera başlatma ve oynat/duraklat kontrolleri ekleme.
- Güven eşiği (`0–100%`), parlaklık (`-100`–`+100`), kontrast (`0.50`–`2.50`) ve kare gecikmesi (`1`–`120 ms`) için kaydırıcılar hazırlama.
- `tkinter.Canvas` üzerinde sol tıklamayla köşe ekleme ve sağ tıklamayla poligonu kapatma.
- Yeşil/kırmızı ROI bölgeleri oluşturma.
- Canlı rapor kutusu, ilerleme çubuğu, ekran görüntüsü (`ciktilar/ekran_*.png`) ve 20 FPS MP4 kayıt (`ciktilar/kayit_*.mp4`) özellikleri ekleme.

### Nasıl Çalışır?

Bu uygulamada `kare_isle()` fonksiyonu henüz örnek bir işlem olarak duruyor. Gelen görüntü gri tonlamaya çevriliyor, eşikleme ve morfoloji işlemlerinden geçiriliyor. Daha sonra `900` piksel üzerindeki konturların merkezleri bulunuyor ve `cv2.pointPolygonTest()` kullanılarak çizilen bölgelerin içinde olup olmadıkları kontrol ediliyor.

Sonuçlar her 20 karede bir rapor alanına yazdırılıyor. İleride bu bölüme gerçek bir yapay zeka modeli bağlanabilecek şekilde arayüzü hazırladım.

Fareyle çizilen bölgelerin koordinatları da pencerenin boyutuna göre hesaplanıyor. Böylece pencere büyütülüp küçültüldüğünde fareyle seçilen noktaların görüntü üzerindeki karşılıkları doğru şekilde bulunabiliyor.

---

## 18. Yüz ve Plaka Adayı Maskeleme (KVKK)

Görüntülerde kişisel bilgilerin görünmesini önlemek için yüz ve olası araç plakalarını bulan, ardından bunları farklı yöntemlerle gizleyen bir uygulama hazırladım. Maskeleme işleminin nasıl göründüğünü karşılaştırabilmek için üç farklı yöntem ekledim.

### Yapılan İşlemler

- Haar cascade (`haarcascade_frontalface_default.xml`) ile `cv2.CascadeClassifier()` üzerinden yüz tespiti.
- `bilateralFilter()`, `Canny(40, 200)`, `(19, 5)` dikdörtgen kapama ve alan/en-boy/doluluk filtreleriyle plaka adayı bulma.
- Çakışan kutuları eleme ve tespit kutularını `%10` genişletme.
- Üç farklı maskeleme yöntemi uygulama: uyarlamalı bulanıklaştırma (`blur`), pikselleştirme (`mozaik`, `blok=8`) ve düz kapatma (`kapat` / `"KVKK"`).
- Türkçe veya özel karakter içeren dosya yollarında sorun yaşamamak için `np.fromfile()` ve `cv2.imdecode()` ile görüntü okuma.

### Nasıl Çalışır?

Program başladığında üç seçenekli bir menü gösteriliyor:

1. Canlı kamera üzerinden işlem yapma.
2. Bilgisayardan bir görüntü seçme.
3. Üzerinde üç adet `"34 ABC 12"` plakası bulunan test görüntüsünde yöntemleri karşılaştırma.

Canlı kamera ve resim modlarında `y` tuşuyla maskeleme yöntemi değiştirilebiliyor. `i` tuşu tespit kutularını gösterip gizliyor. `s` tuşuyla maskelenmiş görüntü `ciktilar/` klasörüne kaydediliyor. Resim modunda çıktı tam boyutta kaydediliyor. Programdan `q` tuşuyla çıkılıyor.

---

## 19. Su Üstü Hedef Tespiti (Maritime Target Detection)

Deniz görüntülerinde hareketli hedefleri sudan ayırmak her zaman kolay olmuyor. Özellikle dalgalar ve güneş yansımaları tespiti zorlaştırabiliyor. Bu nedenle hedefleri yalnızca renk bilgisine göre değil, hareket bilgisine göre de inceleyen üç farklı mod hazırladım.

### Yapılan İşlemler

- LAB renk uzayında `CLAHE(clipLimit=2.0)` ile ışık dengeleme.
- Görüntünün alt `%38`'lik bölümünden ortalama ve `2.2 * std` değerleriyle su rengini otomatik öğrenme.
- `V >= 238` olan parlama noktalarını ve ufuk çizgisinin üstünü (`0.40`) maskeleme.
- `cv2.createBackgroundSubtractorMOG2()` (`history=320`, `varThreshold=42`) ile hareket maskesi oluşturma.
- `cv2.connectedComponents()` ve `np.bincount()` ile renk ve hareket maskelerinin kesişimini hesaplama (`asgari_hareket=30`).

### Nasıl Çalışır?

Program varsayılan olarak `calistir(None)` komutuyla `640x400` boyutunda yapay bir deniz sahnesi oluşturuyor. Bu sahnede dalga çizgileri, hareketli güneş parlamaları ve bir tekne bulunuyor. Sağ tarafta renk maskesi ve hareket maskesi birlikte gösteriliyor.

Üç farklı çalışma modu bulunuyor. `1` tuşu yalnızca renk bilgisine, `2` tuşu yalnızca hareket bilgisine, `3` tuşu ise iki maskenin kesişimine göre tespit yapıyor.

`o` tuşuna basıldığında su rengi o anki görüntüye göre yeniden öğreniliyor. `u` ve `j` tuşlarıyla ufuk çizgisi yukarı veya aşağı taşınabiliyor (`±0.02`). Programdan `q` tuşuyla çıkılıyor.

---

## 20. Otonom Karar Destek Sistemi ve Telemetri

Önceki bölümlerde hazırladığım nesne takip ve su üstü hedef tespit sistemlerini bu uygulamada bir araya getirdim. Bunlara ek olarak takip edilen hedefin konumuna göre yön komutu üretme, yaklaşık mesafe ve hız hesaplama, ayrıca belirlenen bölgelerde ihlal kontrolü yapma özellikleri ekledim.

### Yapılan İşlemler

- `KomutUretici` sınıfıyla birincil hedefin konumuna göre `"SOLA DON"`, `"SAGA DON"`, `"ILERI GIT"` veya `"HEDEF YOK - TARAMA"` komutu üretme.
- `Kalibrasyon` sınıfıyla (`hedef_boyu_m=12.0`, `gorus_acisi=60.0`, `fps=25.0`) piksel genişliğinden yaklaşık mesafe (m) ve hız (km/h) tahmini.
- `HizTakipcisi` sınıfında `collections.deque(maxlen=8)` ile her kimliğin son 8 merkez konumunu tutma.
- `YasakBolge` poligonu ve `cv2.pointPolygonTest()` ile bölge ihlalini kontrol etme.
- İhlal durumunda kırmızı çerçeveli alarm ekranı gösterme.
- Telemetri kayıtlarını her 10 karede bir `ciktilar/telemetri.json` dosyasına yazma.

### Nasıl Çalışır?

Program açıldığında önceki bölümdeki gibi yapay deniz sahnesi çalışıyor. Takip edilen en fazla 6 hedefin üzerinde kimlik ve tahmini hız bilgileri gösteriliyor. Ekranın üst kısmındaki HUD panelinde ise aktif yön komutu, görüntü merkezinden sapma (px), hız ve mesafe değerleri yer alıyor.

Birincil hedef turuncu poligonla belirlenen yasak bölgeye girdiğinde bölgenin rengi kırmızıya dönüyor ve ekran kenarında uyarı gösteriliyor.

Pencere kapatıldığında o ana kadar tutulan kayıtların sayısı, ihlal anları ve komut değişim sayısı terminale yazdırılıyor. Ayrıca telemetri bilgileri JSON dosyasında saklanıyor.

---

## 21. YOLOv8 ile Nesne Tespiti ve Model Karşılaştırması

Bu bölümde klasik görüntü işleme yöntemlerinden derin öğrenme tabanlı nesne tespitine geçtim. Hazır YOLOv8 modellerini kullanarak hem görüntü üzerinde nesne tespiti yaptım hem de farklı güven eşiklerinin ve model boyutlarının sonuçlarını karşılaştırdım.

### Yapılan İşlemler

- `ultralytics.YOLO` ile `yolov8s.pt` modelini yükleme ve 8 trafik sınıfını (yaya, bisiklet, otomobil, motosiklet, otobüs, kamyon, trafik lambası, dur tabelası) Türkçe etiketleme.
- Bir görüntü üzerinde `conf` değerlerini `0.15`, `0.35`, `0.55`, `0.75` olarak değiştirip `2x2` panelde karşılaştırma.
- `yolov8n.pt` ve `yolov8s.pt` modellerini 1 ısınma ve 8 ölçüm çalıştırmasıyla ms/kare ve FPS üzerinden karşılaştırma.
- Canlı görüntüde güven eşiği ayarı, sınıf filtresi ve son 30 karenin ortalamasına göre FPS gösterimi.
- Dosya yollarında sorun yaşamamak için `np.fromfile()` ve `cv2.imdecode()` kullanımı.

### Nasıl Çalışır?

Program başladığında model yükleniyor ve ardından bir menü açılıyor. Buradan canlı kamera, bilgisayardaki bir görüntü veya video dosyası seçilebiliyor.

Resim modunda önce güven eşiğinin tespit sayısını nasıl etkilediği dört farklı değerle gösteriliyor. Daha sonra terminalde `yolov8n.pt` ve `yolov8s.pt` modellerinin hız karşılaştırması yapılıyor.

Kamera ve video modlarında `+` ve `-` tuşlarıyla güven eşiği `0.05`–`0.95` aralığında değiştirilebiliyor. `t` tuşuyla yalnızca trafik sınıfları veya tüm COCO sınıfları arasında geçiş yapılabiliyor.

---

## 22. YOLOv8 ve ByteTrack ile Gerçek Zamanlı Trafik Analizi

Son uygulamada YOLOv8 ile nesne tespitini ByteTrack ile nesne takibiyle birleştirdim. Buradaki amacım yalnızca araçları tespit etmek değil, aynı aracı farklı karelerde tekrar saymadan şeritlere göre araç sayılarını takip etmekti.

### Yapılan İşlemler

- `model.track(..., persist=True, tracker="bytetrack.yaml")` ile otomobil, motosiklet, otobüs ve kamyon sınıflarını (`[2, 3, 5, 7]`) takip etme.
- `Serit` sınıfıyla `SOL SERIT` ve `SAG SERIT` poligonları tanımlama ve araç merkezlerine göre anlık/biricik araç sayılarını hesaplama.
- Trafik yoğunluğunu `AKICI`, `ORTA` (`>= 4`) ve `YOGUN` (`>= 8`) olarak sınıflandırma.
- Her aracın son 22 konumundan oluşan hareket izini çizme.
- Çıkarım süresini (ms) ve FPS değerini üst panelde gösterme.
- Kare atlama (`kare_atlama`) ayarıyla hız ve akıcılık arasındaki farkı gözlemleme.
- Analiz kayıtlarını `ciktilar/trafik_analizi.json` dosyasına yazma.

### Nasıl Çalışır?

Program ilk olarak `veri/video/trafik.mp4` dosyasını arıyor. Bu dosya bulunamazsa `0` numaralı kamerayı kullanıyor. İşlenen görüntünün genişliği en fazla `960` piksel olacak şekilde küçültülüyor.

Araçlar YOLOv8 ile tespit edildikten sonra ByteTrack kullanılarak takip ediliyor. Araçların merkez noktaları belirlenen şerit poligonlarına göre kontrol ediliyor. Böylece her şeritteki anlık araç sayısı ve daha önce sayılmış araçların kimlikleri takip edilebiliyor.

Her 30 karede bir FPS ve şerit bilgileri belleğe alınıyor. `a` ve `z` tuşlarıyla kare atlama sayısı `1`–`10` arasında değiştirilebiliyor. `+` ve `-` tuşlarıyla güven eşiği `0.05`–`0.95` aralığında ayarlanabiliyor. Programdan `q` tuşuyla çıkıldığında terminalde özet analiz raporu gösteriliyor ve kayıtlar JSON dosyasına yazılıyor.

---

## Kullanılan Ek Kütüphaneler ve Kurulum Notları

İlk beş uygulamada kullanılan `opencv-python`, `numpy` ve `os` dışında ilerleyen bölümlerde bazı ek kütüphanelere ihtiyaç duyuluyor.

- **Standart Python modülleri (ayrıca kurulmaları gerekmez):** `time`, `json`, `math`, `sys`, `traceback`, `collections`, `tkinter`

- **Arayüz (`_17_Ders.py`):**

```bash
pip install customtkinter pillow
```

- **YOLOv8 ve ByteTrack (`_21_ders.py`, `_22_ders.py`):**

```bash
pip install ultralytics lap
```

`ultralytics` kurulumu sırasında PyTorch da yaklaşık 2 GB boyutunda indiriliyor. `lap` paketi ise `_22_ders.py` içerisinde kullanılan takip algoritması için gerekli.

## Kurulum ve Çalıştırma

Öncelikle Python'un bilgisayarınızda kurulu olması gerekiyor.

İlk beş uygulama için gerekli temel kütüphaneleri aşağıdaki komutla yükleyebilirsiniz:

```bash
pip install opencv-python numpy
```

`os` ve diğer standart Python modüllerini ayrıca yüklemenize gerek yoktur.

Repository'yi bilgisayarınıza indirmek için:

```bash
git clone REPOSITORY_LINKI
```

Proje klasörüne geçmek için:

```bash
cd REPOSITORY_KLASORU
```

Çalıştırmak istediğiniz Python dosyasını aşağıdaki şekilde başlatabilirsiniz:

```bash
python dosya_adi.py
```

### Çalıştırırken Dikkat Edilmesi Gerekenler

- **`_7_Ders.py` ve `_8_Ders.py` import satırı:** Bu iki dosya `from d03_01_histogram_analizi import ...` şeklinde eski modül adını arıyor. İlgili fonksiyonlar bu repoda `_6_Ders.py` içerisinde bulunduğundan doğrudan çalıştırırken modül adının `_6_Ders` olarak değiştirilmesi gerekiyor.
- **Yüz modeli (`_18_Ders.py`):** `haarcascade_frontalface_default.xml` dosyası OpenCV'nin `cv2.data.haarcascades` dizininde bulunamazsa `veri/modeller/` klasörüne yerleştirilmeli.
- **Varsayılan test sahneleri:** `_16_Ders.py`, `_19_Ders.py` ve `_20_ders.py` doğrudan çalıştırıldığında kamera yerine kendi oluşturdukları test sahnelerini açıyor.
- **Örnek medya dosyaları:** Görseller için `veri/resim/ornek.jpg` (ve `_21_ders.py` için `veri/resim/trafik.jpg`), videolar için `veri/video/ornek.mp4` ve `veri/video/trafik.mp4` yolları kullanılıyor. Programların oluşturduğu çıktılar ise `ciktilar/` klasörüne kaydediliyor.

---

## Öğrendiklerim

Bu repository üzerinde çalışırken görüntü işlemenin yalnızca bir resmi ekranda göstermekten ibaret olmadığını daha iyi anladım. Görüntülerin piksel yapısı, renk kanalları, filtreleme yöntemleri ve farklı dönüşümler üzerinde çalışmak, OpenCV'nin nasıl kullanılabileceğini öğrenmemi sağladı.

İlerleyen uygulamalarda kamera ve video üzerinden gerçek zamanlı işlem yapmaya başladım. Özellikle eşikleme, morfolojik işlemler, kontur bulma ve nesne takibi gibi konular önceki uygulamalarda öğrendiğim işlemleri bir arada kullanmamı gerektirdi.

YOLOv8 ve ByteTrack bölümlerinde ise klasik görüntü işleme yöntemlerinden farklı olarak hazır derin öğrenme modelleriyle çalıştım. Nesne tespiti ile nesne takibinin birbirinden farklı işlemler olduğunu ve birlikte kullanıldıklarında ne gibi sonuçlar elde edilebildiğini gördüm.

Bu repository, görüntü işleme ve bilgisayarlı görü konularındaki öğrenme sürecim boyunca yaptığım çalışmaları bir araya getiriyor. İlerleyen zamanda yeni uygulamalar ve farklı denemeler eklemeyi planlıyorum.

---

**Learning by doing.** 🚀
