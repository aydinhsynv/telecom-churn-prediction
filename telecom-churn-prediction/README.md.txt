# 📞 Telekom Sektöründe Müşteri Kaybı (Churn) Tahmini ve Performans Analizi

Bu proje, İstanbul Gedik Üniversitesi Mühendislik Fakültesi Bilgisayar Mühendisliği Bölümü **BLM308 Veri Madenciliği** dersi final projesi kapsamında yürütülmüştür. 

Çalışmada, telekomünikasyon müşteri veri seti üzerinde proaktif müşteri kaybı yönetimi sağlamak amacıyla **CRISP-DM** metodolojisi izlenmiş ve **Weka** (Waikato Environment for Knowledge Analysis) platformu üzerinde deneysel simülasyonlar gerçekleştirilmiştir.

---

## 📂 Proje Yapısı ve Klasör Şeması

Proje reponuz aşağıdaki klasör ve dosya düzenine sahip olacak şekilde yapılandırılmıştır:

```text
telecom-churn-prediction/
│
├── veri/
│   └── churn_data.arff          # Weka formatındaki 18 öznitelikli, 25 örnekli nihai veri seti
│
├── gorseller/
│   ├── preprocess.png           # Weka ön işleme (Şekil 1) ekran görüntüsü
│   ├── naive_bayes_output.png   # Naive Bayes sınıflandırma çıktısı (Şekil 2)
│   ├── j48_output.png           # J48 Karar Ağacı sınıflandırma çıktısı (Şekil 3)
│   └── random_forest_output.png # Random Forest sınıflandırma çıktısı (Şekil 4)
│
├── rapor.pdf                    # Tam akademik standartlarda hazırlanmış final proje raporu
├── rapor_sablonu.html           # Raporun A4 standartlarında derlenmesini sağlayan HTML/CSS şablonu
└── README.md                    # Şu an okuduğunuz proje vitrin dökümanı