## GİRİŞ

`ePolis`-də siz birdən çox istifadəçi yarada və onlara müxtəlif rollar təyin edə bilərsiniz.

Rol istifadəçiyə lazım olan sənədlərə daxil ola bilməsi üçün ona təyin edilmiş icazələr toplusudur. Məsələn, satış işçisinin satış əməliyyatlarına girişi lazımdır, lakin məzuniyyətləri təsdiqləmək imkanı olmayacaq.

`ePolis` sistemində istifadəçilər və onlara icazələrin verilməsi modulu əsas olaraq RBAC (Role Based Access Control) səviyyəsində qurulmuşdur. Əlavə olaraq istifadəçilərin və rolların qruplaşdırılması və icazələrin də həm qrupla, həm qrupsuz verilməsi imkanları nəzərdə tutulmuşdur. Sistemdə heç bir istifadəçi tərəfindən silinə və dəyişilə bilməyən və bütün səlahiyyətlərə malik olan `System Manager` adında bir rol və bu rola bağlı olan eyni qaydada toxunulmaz olan `admin` `(username:admin, password:admin)` adlı istifadəçi mövcuddur. İlkin quraşdırılma və nizamlama işləri bu istifadəçi ilə aparıla bilər.



## İstifadəçilərin əlavə olunması

Yeni bir istifadəçi yaratmaq üçün ilk öncə əsas menyudan

> Ana Səhifə > İstifadəçi və İcazələr > İstifadəçilər

menyusuna keçirik. Bu zaman ekranda açılmış pəncərədə ilkin olaraq sistemdə olan bütün istifadəçilərin siyahısını görəcəyik. Siyahının yuxarı hissəsində `Yeni İstifadəçi` düyməsini vurmaqla açılmış boş pəncərədə istifadəçinin bütün məlumatlarını daxil edib daha sonra isə `Yaddaş` düyməsini sıxaraq bu istifadəçini sistemə daxil etmək mümkündür. 

İstifadəçi altında çoxlu məlumatlar daxil edilə bilər. İstifadə rahatlığı üçün əsas minumum daxil olunması vacib olan məlumatlar bunlardır: 
* İstifadəçi adı (_username_)
* E-Poçt (_email_)
* İstifadəçi şifrəsi (_password_)

İstifadəçinin unikallığını qoruyan əsas sahələr isə bunlardır:
* İstifadəçi adı (_username_)
* E-Poçt (_email_)

> **Qeyd**: 
> İstifadəçi sonradan sistemə yalnız istifadəçi adı `username` və ya E-Poçt `email` ilə daxil ola bilər. 

Sistemdə istifadəçilər haqqında daxil edilməsi məcbur olmayan əlavə məlumatlar isə aşağıdakılardan ibarətdir:
* Cins
* Ad
* Soyad
* Ata adı
* Doğum tarixi
* Mobil Nömrə
* Maraqlar
* Bioqrafiya
* Əlavə qeydlər
* Profil şəkli





