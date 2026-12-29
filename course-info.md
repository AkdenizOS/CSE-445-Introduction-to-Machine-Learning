# CSE 445 · Introduction to Machine Learning

Akdeniz Üniversitesi Mühendislik Fakültesi, Bilgisayar Mühendisliği Bölümü (İngilizce) — 4. sınıf seçmeli dersi.

> **Müfredat değişikliği notu:** `CSE 445` kodu sonraki dönemlerde *Deep Learning* ([AkdenizOS/CSE-445-Deep-Learning](https://github.com/AkdenizOS/CSE-445-Deep-Learning)) olarak güncellenmiştir. Bu arşivde dersin **2023 Güz (Fall 2023)** döneminde *Introduction to Machine Learning* olarak işlendiği materyaller (HW0 Python kodu ve 15 Ocak 2024 final sınavı) eksiksiz biçimde korunmaktadır.

## Kapsam ve konu haritası

Dersin mevcut arşiv materyallerinden (HW0, HW2 MNIST referansları ve 2023 Güz Finali) çıkarılan ana konu akışı aşağıdadır:

| Bölüm | Konu | Etkileşimli ders | Dayanak materyal |
| --- | --- | --- | --- |
| 1 | Matris cebiri, ampirik CDF ve Merkezî Limit Teoremi | [Matris ve olasılık](https://akdenizos.org/lec/cse-445/?konu=matris-ve-olasilik) | [HW0 Python çözümleri](assignments/hw0/) (`q9.py`, `q10a.py`, `q10b.py`, `othere/`) |
| 2 | Lineer regresyon, Ridge ($L_2$) ve Lasso ($L_1$) düzenlileştirmesi | [Lineer regresyon ve düzenlileştirme](https://akdenizos.org/lec/cse-445/?konu=lineer-regresyon-ve-duzenlilestirme) | [2023 Finali](exams/archive/2023-fall-final.pdf) Q1, Q8, Q10 |
| 3 | Genelleme, bias–variance dengesi ve k-fold çapraz doğrulama | [Bias–variance ve çapraz doğrulama](https://akdenizos.org/lec/cse-445/?konu=bias-variance-ve-capraz-dogrulama) | [2023 Finali](exams/archive/2023-fall-final.pdf) Q4, Q10, Q11 |
| 4 | Lojistik regresyon, sigmoid ve karar sınırları | [Lojistik regresyon](https://akdenizos.org/lec/cse-445/?konu=lojistik-regresyon) | [2023 Finali](exams/archive/2023-fall-final.pdf) Q2, Q3, Q9 (HW2 MNIST 2 vs 7) |
| 5 | Gradyan inişi, adım büyüklüğü ve yakınsama | [Gradyan inişi ve optimizasyon](https://akdenizos.org/lec/cse-445/?konu=gradyan-inisi-ve-optimizasyon) | [2023 Finali](exams/archive/2023-fall-final.pdf) Q2(b), Q5, Q9(b) |
| 6 | Yapay sinir ağları, aktivasyon ve backpropagation | [Sinir ağları ve backpropagation](https://akdenizos.org/lec/cse-445/?konu=sinir-aglari-ve-backpropagation) | [2023 Finali](exams/archive/2023-fall-final.pdf) Q6, Q7 |

## Ödevler (arşiv)

- **HW0** ([assignments/hw0/](assignments/hw0/)):
  - [`q9.py`](assignments/hw0/q9.py): $3 \times 3$ matrisin tersi ($A^{-1}$), $A^{-1}b$ lineer sistem çözümü ve $Ac$ çarpımı (`numpy.linalg.inv`, `numpy.matmul`).
  - [`q10a.py`](assignments/hw0/q10a.py) ve [`q10b.py`](assignments/hw0/q10b.py): Standart normal dağılımdan ($n = 10^4, 10^5$) ampirik CDF $F_n(x)$ çizimi ve gerçek $\Phi(x)$ ile karşılaştırma.
  - [`othere/q10a.py`](assignments/hw0/othere/q10a.py) ve [`othere/q10b.py`](assignments/hw0/othere/q10b.py): Rademacher değişkenleri $B_{ij} \in \{-1, +1\}$ için $Y^{(k)} = \frac{1}{\sqrt{k}}\sum_{j=1}^k B_{ij}$ toplamlarının $k \in \{1, 8, 64, 512\}$ ile standart normale yakınsamasının (Merkezî Limit Teoremi) simülasyonu.
- **HW2** (2023 Finali Q2 ve Q9'da referans verilen ödev): MNIST veri setinde `2` ve `7` rakamlarını $L_2$-düzenlileştirmeli lojistik regresyon ve gradyan inişi ile ikili sınıflandırma.

## Sınav arşivi

- **2023 Güz Final Sınavı** ([`exams/archive/2023-fall-final.pdf`](exams/archive/2023-fall-final.pdf)): 15 Ocak 2024, 100 dakika, 11 soru (100 puan). Tüm sorular çözümleri ve kırpılmış görselleriyle [`exams/questions.json`](exams/questions.json) içinde yer alır.

## Önemli terimler

| İngilizce terim | Türkçe karşılık |
| --- | --- |
| Empirical CDF ($F_n(x)$) | Ampirik kümülatif dağılım fonksiyonu |
| Central Limit Theorem (CLT) | Merkezî Limit Teoremi |
| Regularization (Ridge / Lasso) | Düzenlileştirme ($L_2$ / $L_1$ cezası) |
| Sparsity | Seyreklik (bazı ağırlıkların tam sıfırlanması) |
| Bias–Variance Tradeoff | Yanlılık–varyans dengesi |
| $k$-Fold Cross-Validation | $k$-katlı çapraz doğrulama |
| Negative Log-Likelihood (NLL) | Negatif log-olabilirlik kaybı |
| Decision Boundary | Karar sınırı |
| Gradient Descent / Step-size ($\eta$) | Gradyan inişi / öğrenme oranı (adım büyüklüğü) |
| Backpropagation | Geri yayılım |
