Olist Brazilian E-Commerce
--------------------------------

Olist Brazilian E-Commerce dataseti 2016-2018-ci illər arasında Braziliya marketplace-lərindəki real satış məlumatlarını əhatə edir.
9 fayldan, 52 sütundan və təxminən 100K sifarişdən ibarətdir — müştəri məlumatları, sifariş tarixləri, ödəniş metodları, çatdırılma müddətləri, məhsul xüsusiyyətləri və müştəri rəyləri əsas komponentlər idi.

-----------------------------------------

Data Cleaning
--------------------
1) Orders cədvəlinin tarix sütunlarında 160-dan 2965-ə qədər null dəyər var idi. Bu nulllar median gecikmə hesablanaraq dolduruldu.
2) Reviews cədvəlində minlərlə boş şərh sahəsi mövcud idi. Bunlar "No Comment" ilə əvəz edildi.
3) Products cədvəlində həm kateqoriya sütununda həm də ölçü sütunlarında nulllar var idi. Kateqoriya nullları "Unknown", rəqəm sütunları isə müvafiq sütun medianı ilə dolduruldu.
4) Nəticədə bütün 9 dataset sıfır null dəyərlə təmizləndi.

--------------------------------------------------------------
Feature Engineering
-------------------------
1) Çatdırılma müddəti, gecikmə günü sayı və is_late binary flag-ı yaradıldı.
2) Günün hissəsi (Morning / Afternoon / Evening / Night) və mövsüm sütunları əlavə edildi.
3) Yük nisbəti, məhsul həcmi və çəki-həcm nisbəti hesablandı.
4) Ümumilikdə 15-dən çox yeni sütun yaradıldı və bunlar sonrakı bütün analizlərin əsasını təşkil etdi.

------------------------------------------------------------------------------------------------

Visualizations
------------------------
1) Sifariş statuslarının log-scale paylanması qrafiki quruldu — sifarişlərin 96%-dən çoxunun uğurla çatdırıldığı görüldü.
2) Aylıq sifariş trendi xətti çəkildi — 2017 Noyabrda Black Friday effektindən qaynaqlanан aydın bir pik müşahidə edildi.
3) Çatdırılma müddəti histoqramı hazırlandı — paylanmanın sağa çarpaz olduğu, ortalama 12, median 10 gün olduğu müəyyən edildi.
4) Həftə günü × saat istilik xəritəsi quruldu — ən yüksək aktivliyin iş günlərinin saat 10-16 aralığında olduğu aşkar edildi.
5) Bunlarla yanaşı review skor paylanması, top 10 kateqoriya satışı, ödəniş növü müqayisəsi və gecikmiş vs vaxtında çatdırılma qrafiki də hazırlandı.

------------------------------

Statistik Analiz
--------------------------
1) Çatdırılma müddətinin deskriptiv statistikası hesablandı — ortalama 12 gün, maksimum isə 209 gün idi.
2) Gecikmiş sifarişlərdə ortalama review skoru 2.26, vaxtında çatanlarda isə 4.21 idi. Fərq 1.95 xal idi.
3) Ödəniş növləri üzrə ortalama sifariş dəyəri müqayisə edildi — kredit kartı istifadəçilərinin ortalama xərci 163 BRL, boleto istifadəçilərininki isə 145 BRL idi.

-------------------------------------------------

Hypothesis Testing
---------------------------------------
1) São Paulo ilə Rio de Janeiro arasındakı çatdırılma müddəti Welch t-testi ilə müqayisə edildi.
2) São Paulo-da ortalama çatdırılma 7.65 gün, Rio de Janeiro-da isə 14.12 gün idi.
3) P-value sıfıra yaxın çıxdı və H0 rədd edildi — iki şəhər arasında statistik cəhətdən mənalı fərqin olduğu təsdiqləndi.

------------------------------------
Advanced Analiz
----------------------------
1) RFM analizi ilə 96K müştəri Champions, Loyal Customers, Potential Loyalists, At Risk və Lost seqmentlərinə ayrıldı. At Risk və Lost birlikdə 16K müştəri təşkil edirdi.
2) ABC analizində cəmi 12 kateqoriyanın ümumi gəlirin 69%-ini yaratdığı müəyyən edildi. Bed bath table, health beauty və computers accessories A sinfinə daxil olan əsas kateqoriyalar idi.
3) Churn analizində 180 günlük kəsim nöqtəsi tətbiq edildi — müştərilərin 71%-nin platformaya geri dönmədiyi ortaya çıxdı.
4) Cohort analizində aylıq retention heatmap quruldu — ilk aydan sonra saxlama nisbətinin 3-5%-ə düşdüyü, sonrakı aylarda isə daha da azaldığı görüldü.

---------------------------------

Power BI Dashboard
----------------------------------
1) Təmizlənmiş data Power BI-a idxal edildi və Calendar table yaradıldı.
2) Time Intelligence əsaslı DAX measures yazıldı — YTD gəlir, aylıq artım faizi, rolling ortalama hesablandı.
3) Overview səhifəsində ümumi KPI-lar və satış trendi, Detail Analysis səhifəsində çatdırılma performansı və kateqoriya müqayisəsi, Advanced Insights səhifəsində isə RFM, ABC və Churn nəticələri vizuallaşdırıldı.
4) Hər səhifəyə biznes şərhi əlavə edildi.

---------------------------------------

Nəticə
--------------------------
1) Gecikmiş çatdırılma müştəri məmnuniyyətini 2 xal aşağı salır — lojistika optimallaşdırması birinci prioritetdir.
2) Rio müştəriləri São Paulo müştərilərindən 2 dəfə uzun gözləyir — şəhər bazlı strategiya tələb olunur.
3) Gəlirin 70%-i cəmi 12 kateqoriyadan gəlir — bu kateqoriyalara fokuslanmaq kifayətdir.
4) Müştərilərin 71%-i bir daha alış etmir — müştəri saxlama proqramı olmadan böyümə yalnız yeni müştəri cəlbinə bağlıdır.
