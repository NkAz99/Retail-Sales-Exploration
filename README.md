# Data Loading, Cleaning and First Exploration - Report

Bu hesabat pərakəndə satış məlumat dəstinin (retail sales dataset) yüklənməsi, ilkin təhlili, təmizlənməsi və əldə edilən ilkin biznes analizi nəticələrini təqdim edir.

## 1. Data Cleaning Steps (Məlumatın Təmizlənməsi Addımları)

*   **Datanın Yüklənməsi:** `sales_data_sample.csv` faylı `ISO-8859-1` (`latin1`) kodlaşdırması ilə `pandas` kitabxanasına uğurla yüklənmişdir [2]. İlkin olaraq datada **2823 sətir və 25 sütun** mövcuddur.
*   **Təkrarlanan Sətirlər (Duplicates):** `df.duplicated().sum()` funksiyası ilə yoxlama aparılmış və datada hər hansı təkrarlanan dublikat sətir **tapılmamışdır** (0 təkrarlanan sətir) [2].
*   **Tarix Formatının Düzəldilməsi:** İlkin olaraq `object` (mətn) formatında olan `ORDERDATE` sütunu `pd.to_datetime()` funksiyası vasitəsilə `datetime64[ns]` formatına çevrilmişdir [2]. Bu addım gələcəkdə zaman seriyası analizlərini aparmağa imkan yaradır.
*   **Boş Dəyərlərin İdarə Edilməsi (Missing Values):**
    *   `ADDRESSLINE2` sütununda **%71** (2521 sətir) boşluq müəyyən edilmiş və "Unknown" ilə əvəzlənmişdir [2].
    *   `STATE` sütununda **%29** (1486 sətir) boşluq müəyyən edilmiş və "Unknown" ilə əvəzlənmişdir [2].
    *   `POSTALCODE` sütununda **%15** (76 sətir) boşluq müəyyən edilmiş və "Unknown" ilə əvəzlənmişdir [2].
    *   `TERRITORY` sütununda olan boşluqlar da regional analizlərdə xəta yaratmaması üçün "Unknown" olaraq qeyd edilmişdir.

## 2. Summary Statistics (Xülasə Statistika)

*   **SALES (Satış məbləği):**
    *   Minimum satış: **$482**
    *   Maksimum satış: **$14,082**
    *   Ortalama (Mean) satış məbləği: **$3,553**
    *   Median satış məbləği: **$3,184** (Medianın ortalamadan az olması sağa doğru asimmetrik/müsbət meylli bir paylanmanın (right-skewed distribution) olduğunu göstərir).
*   **Sifariş Statusları (STATUS):** Sifarişlərin böyük əksəriyyəti, yəni **%92.6-sı** (2617 sifariş) "Shipped" (Göndərildi) statusundadır. Digər statuslar arasında "Cancelled" (Ləğv edildi), "Resolved" (Həll olundu) və "On Hold" (Gözləmədə) kimi kateqoriyalar yer alır.
*   **Məhsul Qrupları (PRODUCTLINE):** Ən çox sifariş edilən məhsul kateqoriyası **Classic Cars** (Klassik Maşınlar), ikinci yerdə isə **Vintage Cars** kateqoriyası gəlir.

## 3. Business Insights (Biznes Nəticələri)

1.  **Satış Paylanmasının Strukturu:** 
    Sifarişlərin böyük hissəsi $1,000 ilə $5,000 aralığında cəmləşmişdir. Çox yüksək məbləğli sifarişlər (məsələn, $10,000+) olduqca nadirdir. Biznes bu məlumat əsasında orta qiymət seqmentində olan məhsullara olan marketinq fəaliyyətlərini daha da gücləndirə bilər.
2.  **Sifarişlərin İllər üzrə Dinamikası:** 
    Ən çox sifariş **2004-cü ildə** (1351 sifariş) qeydə alınmışdır. 2003-cü ildə bu göstərici 1000 sifariş ətrafında olmuşdur. 2005-ci ildə isə sifariş sayında kəskin azalma müşahidə olunur ki, bu da datanın həmin il üçün tam yox, yalnız ilin müəyyən bir dövrünə (məsələn, ilk rübünə) aid olmasından qaynaqlana bilər.
3.  **Yüksək Əməliyyat Effektivliyi:** 
    Sifarişlərin təxminən **%92.6-nın** uğurla göndərilməsi ("Shipped") şirkətin logistika və tədarük zənciri proseslərinin stabil və yüksək effektivliklə işlədiyinin göstəricisidir. Ləğv olunma və ya gözləmədə qalan sifariş faizləri minimaldır.
4.  **Əsas Coğrafi Bazar (Bonus Insight):** 
    Sifarişlərin böyük payı Amerika Birləşmiş Ştatları (USA) bazarına məxsusdur. Satışların diversifikasiyası (şaxələndirilməsi) üçün digər Avropa və Asiya bazarlarına yönəlik lokal kampaniyaların təşkil edilməsi məqsədəuyğun ola bilər.

## 4. Visualizations (Vizuallaşdırmalar)
Aparılan analizlər əsasında yaradılan qrafiklər aşağıdakılardır [2]:
*   `sales_histogram.png` - Satış məbləğlərinin paylanmasını göstərən histoqram (ortalama və median xətləri ilə).
*   `orders_by_year.png` - İllər üzrə sifarişlərin ümumi sayını əks etdirən bar qrafik.
*   `top_countries.png` - Ən çox sifariş verən top 5 ölkənin müqayisəli qrafiki.