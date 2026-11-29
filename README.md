# OpenCV-Goruntu_Isleme
Python and OpenCV ile goruntu isleme, kamera kullanımı ve video isleme uzerine uygulamalar.

Bu repository, Python kullanarak OpenCV ve NumPy kütüphanelerini öğrenirken hazırladığım görüntü işleme uygulamalarını içermektedir.

Çalışmalarda temel görüntü işlemlerinden başlayarak kamera üzerinden görüntü alma, görüntü üzerinde farklı işlemler yapma ve video işleme konularına kadar ilerledim. Her uygulamada farklı bir konuyu deneyerek hem kullanılan fonksiyonları hem de görüntülerin bilgisayar ortamında nasıl işlendiğini anlamaya çalıştım.

## Kullanılan Teknolojiler

- **Python:** Uygulamaların geliştirildiği programlama dili.
- **OpenCV:** Görüntü ve video işleme işlemleri için kullanılan kütüphane.
- **NumPy:** Görüntü verileri üzerinde dizi ve matematiksel işlemler yapmak için kullanılır.
- **OS:** Dosya ve klasör işlemlerinde kullanılır.

---

## 1. Temel Görüntü İşlemleri (Basic Image Operations)

Bu uygulamada OpenCV kullanarak temel görüntü işlemlerini gerçekleştirdim. Bir görüntünün programa nasıl yüklendiğini, ekranda nasıl gösterildiğini ve görüntü üzerinde basit şekillerin nasıl çizildiğini inceledim.

### Yapılan İşlemler

- `cv2.imread()` ile bilgisayardan görüntü okuma.
- `cv2.imshow()` ile görüntüyü ekranda gösterme.
- `numpy.zeros()` kullanarak boş bir görüntü oluşturma.
- `cv2.rectangle()` ile görüntü üzerine dikdörtgen çizme.
- `cv2.circle()` ile görüntü üzerine daire çizme.
- Görüntünün genişlik, yükseklik ve kanal bilgilerini öğrenme.
- Görüntünün yüklenemediği durumları kontrol etme.

### Nasıl Çalışır?

İlk olarak bilgisayardaki bir görüntü OpenCV ile programa aktarılır. Görüntü başarıyla yüklendikten sonra ekranda gösterilir ve üzerine belirlenen koordinatlarda geometrik şekiller çizilir.

Ayrıca görüntünün boyut bilgileri alınarak bir görüntünün yalnızca görselden ibaret olmadığı, aslında piksel değerlerinden oluşan bir veri yapısı olduğu incelenir.

Görüntü yüklenemediğinde ise NumPy kullanılarak boş bir görüntü oluşturulabilir.

---

## 2. Görüntü ve Kamera Üzerinden Veri Alma (Image and Camera Acquisition)

Bu uygulamada hem bilgisayarda bulunan bir görüntüyü hem de kamera üzerinden canlı görüntüyü programa aktarmayı öğrendim.

### Yapılan İşlemler

- `cv2.imread()` ile dosyadan görüntü alma.
- `cv2.VideoCapture()` ile kameraya erişme.
- Kameradan sürekli görüntü (frame) alma.
- `cv2.imshow()` ile alınan görüntüleri ekranda gösterme.
- Kameranın açılıp açılmadığını kontrol etme.
- `kamera.release()` ile kamera bağlantısını serbest bırakma.
- `cv2.destroyAllWindows()` ile açık OpenCV pencerelerini kapatma.

### Nasıl Çalışır?

Uygulamada iki farklı fonksiyon bulunur. İlk fonksiyon bilgisayardaki bir görüntüyü yüklemek için kullanılır. İkinci fonksiyon ise kamerayı açarak canlı görüntü almaya başlar.

Kamera açıldıktan sonra bir döngü içerisinde sürekli yeni kareler okunur ve ekranda gösterilir. Böylece kamera görüntüsünün gerçek zamanlı olarak programa aktarılması sağlanır.

Uygulamadan çıkıldığında kamera bağlantısı kapatılır ve açık pencereler sonlandırılır.

---

## 3. Görüntü İşleme ve Dönüşümler (Image Processing and Transformations)

Bu uygulamada bir görüntünün tamamı veya belirli bir bölümü üzerinde farklı görüntü işleme tekniklerini denedim. Özellikle görüntüden belirli bir alan seçme, bulanıklaştırma, döndürme ve yakınlaştırma işlemleri üzerinde çalıştım.

### Yapılan İşlemler

- **ROI (Region of Interest):** Görüntünün belirli bir bölgesini seçme.
- **Gaussian Blur:** Seçilen bölgeye bulanıklaştırma uygulama.
- `cv2.getRotationMatrix2D()` ile döndürme matrisi oluşturma.
- `cv2.warpAffine()` ile görüntüyü döndürme.
- Görüntüyü kırpıp yeniden boyutlandırarak dijital yakınlaştırma yapma.
- `np.hstack()` ve `np.vstack()` ile farklı görüntüleri birleştirme.

### Nasıl Çalışır?

İlk olarak görüntü programa yüklenir ve üzerinde işlem yapılacak bölge koordinatlar yardımıyla seçilir. Seçilen bölgeye Gaussian Blur uygulanarak yalnızca o kısmın bulanıklaştırılması sağlanır.

Daha sonra görüntü belirlenen açıya göre döndürülür. Bunun için önce bir dönüşüm matrisi oluşturulur, ardından bu matris kullanılarak görüntü yeniden düzenlenir.

Yakınlaştırma işleminde ise görüntünün merkezinden belirli bir alan kırpılır ve daha büyük boyutlara yeniden ölçeklendirilir.

Son olarak farklı işlemler sonucunda elde edilen görüntüler bir araya getirilerek karşılaştırmalı şekilde gösterilir.

---

## 4. NumPy İşlemleri, Watermark ve Parlaklık Ayarı

Bu uygulamada NumPy ve OpenCV'nin görüntü verileri üzerindeki işlemlerini inceledim. Ayrıca görüntülerin birleştirilmesi, parlaklığının değiştirilmesi ve video içerisinden kare kaydedilmesi gibi işlemleri denedim.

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

İlk bölümde NumPy kullanılarak oluşturulan sayısal değerler üzerinde işlemler yapılır. Burada özellikle `uint8` veri tipinin davranışı incelenir. Bu veri tipi 0 ile 255 arasındaki değerleri tutabildiği için görüntü işlemede önemlidir.

Daha sonra bir watermark oluşturulur ve mevcut görüntüyle `cv2.addWeighted()` kullanılarak birleştirilir.

Görüntünün parlaklığını değiştirmek için `cv2.add()` ve `cv2.subtract()` fonksiyonları kullanılır. Böylece piksel değerlerinin artırılması veya azaltılmasıyla görüntünün nasıl değiştiği gözlemlenir.

Son bölümde ise kamera veya video dosyasından görüntü alınır. İstenilen bir anda klavyeden belirli bir tuşa basılarak o anki kare bilgisayara kaydedilir.

---

## 5. Video İşleme ve Kaydetme (Video Processing and Recording)

Bu uygulamada video dosyası veya kamera üzerinden alınan görüntüleri kare kare işleyerek yeni bir video oluşturmayı denedim.

Video, birbirini hızlı şekilde takip eden görüntü karelerinden oluştuğu için her kare üzerinde ayrı ayrı görüntü işleme işlemleri gerçekleştirilebilir.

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

Öncelikle video dosyası açılır ve içerisindeki kareler bir döngü yardımıyla sırayla okunur.

Her kare üzerinde farklı işlemler gerçekleştirilir. Örneğin görüntünün gri tonlamalı hali elde edilir, Gaussian Blur uygulanır ve Canny algoritması ile görüntüdeki kenarlar belirlenir. Ayrıca görüntünün yeşil renk kanalı da ayrı olarak alınır.

İşlenen görüntüler daha sonra `cv2.VideoWriter()` kullanılarak yeni bir video dosyasına yazılır.

Böylece başlangıçtaki videodan farklı görüntü işleme sonuçları içeren yeni bir video elde edilir. İşlem sırasında ilerleme bilgisi gösterilir ve `q` tuşuyla uygulamadan çıkılabilir.

---

## Kurulum ve Çalıştırma

Öncelikle Python'un bilgisayarınızda kurulu olması gerekir.

Gerekli kütüphaneleri aşağıdaki komutla yükleyebilirsiniz:

```bash
pip install opencv-python numpy
```

`os` kütüphanesi Python ile birlikte geldiği için ayrıca yüklenmesine gerek yoktur.

### Uygulamaları Çalıştırma

Repository'yi bilgisayarınıza indirin:

```bash
git clone REPOSITORY_LINKI
```

Proje klasörüne girin:

```bash
cd REPOSITORY_KLASORU
```

Çalıştırmak istediğiniz Python dosyasını seçerek aşağıdaki şekilde başlatabilirsiniz:

```bash
python dosya_adi.py
```

Bazı uygulamalar görüntü veya video dosyasına ihtiyaç duyarken bazıları kamera bağlantısı kullanır. Bu nedenle ilgili dosyaların doğru konumda olduğundan emin olun.

---

## Öğrendiklerim

Bu çalışmalar sayesinde OpenCV ve NumPy kullanarak görüntülerin nasıl okunduğunu, saklandığını ve işlendiğini daha iyi anladım.

Özellikle görüntülerin piksel yapısı, renk kanalları, ROI kullanımı, filtreleme, geometrik dönüşümler, kamera üzerinden görüntü alma ve video karelerini işleme konularında pratik yapma fırsatı buldum.

Bu repository, görüntü işleme alanındaki öğrenme sürecimin bir parçasıdır. İlerleyen süreçte daha farklı ve kapsamlı bilgisayarlı görü uygulamaları eklemeyi hedefliyorum.

---

**Learning by doing.** 🚀
