Sipariş Verisi Analizi – Bitirme Projesi

UNDP Türkiye & Karabük DİGEM Uygulamalı Veri Analizi Eğitimi kapsamında hazırlanmış bireysel bitirme projesidir.

Bir e-ticaret sitesine ait 1545 sipariş kaydı Python ile okunmuş, temizlenmiş, görselleştirilmiş ve yorumlanmıştır.

Dosyalar
Dosya	Açıklama
EfeHamzaBayav_BitirmeProjesi.ipynb	Projenin tamamını içeren Jupyter Notebook
siparis_verisi_kirli.csv	Ham (temizlenmemiş) sipariş veri seti
Veri Seti

Sütunlar: sipariş tarihi, müşteri yaşı, cinsiyet, şehir, kategori, birim fiyat, adet, indirim, ödeme yöntemi, teslimat süresi, puan, sipariş durumu ve toplam tutar.

Veri bilerek "kirli" bırakılmıştır: eksik değerler, tekrar eden siparişler, mantıksız değerler (yaş 999, adet 99 vb.) ve aynı değerin farklı yazımları içerir.

Proje Aşamaları
Veriyi okuma ve tanıma: head(), shape, info(), NumPy ve Pandas ile inceleme
İlk özetler: value_counts(), sort_values(), groupby()
Veri ön işleme: eksik değer doldurma, tekrar silme, aykırı değer filtreleme, yazım düzeltme (1545 satır → 1420 satır)
Görselleştirme: Matplotlib ve Seaborn ile 5 grafik (barplot, sütun grafiği, histogram, boxplot, heatmap) ve her grafiğin altında yorum
İstatistiksel analiz: describe() ve corr() ile bulgular ve öneriler
Öne Çıkan Bulgular
Elektronik kategorisi siparişlerin yaklaşık %19'unu oluşturuyor ama toplam cironun yaklaşık %64,6'sını getiriyor.
Siparişlerin %13,3'ü (189 sipariş) iptal veya iade edilmiş.
Ortalama teslimat süresi 3,59 gün; siparişlerin yaklaşık %83,7'si 5 gün veya daha kısa sürede teslim edilmiş.
En güçlü korelasyon adet ile toplam tutar arasında (0,34).

Nasıl Çalıştırılır?
bash
  pip install pandas numpy matplotlib seaborn notebook
  jupyter notebook

EfeHamzaBayav_BitirmeProjesi.ipynb dosyasını açıp Kernel → Restart & Run All ile çalıştırın. CSV dosyası notebook ile aynı klasörde olmalıdır.

Kullanılan Araçlar

Python · Pandas · NumPy · Matplotlib · Seaborn · Jupyter Notebook

Hazırlayan
Efe Hamza Bayav
