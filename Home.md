# AppImageLauncher ويكي

      [![شعار AppImageLauncher](https://github.com/TheAssassin/AppImageLauncher/blob/master/resources/icons/hicolor/192x192/apps/AppImageLauncher.png?raw=true "الصفحة الرئيسية للمستودع")](https://github.com/TheAssassin/AppImageLauncher)

مرحباً! 🎉 هذا موقع wiki مفتوح مخصص لسهولة مشاركة المعلومات المفيدة من قاعدة مستخدمي AppImageLauncher، حيث نرحب بالجميع لإضافة الصفحات وتحريرها.

## تثبيت

|  ⁇ ️ **ملاحظة:**  ⁇ ️ |
|:-------------|
| _بدأت بعض توزيعات Linux وBSD في تضمين AppImageLauncher ضمن مجموعات الحزم المثبتة مسبقًا. انظر وانظر ما إذا كان جهازك واحدًا منها قبل المتابعة مع تعليمات التثبيت اليدوية أدناه._ | 

حزمة ## DEB (ديبيان ومشتقاته مثل Ubuntu، Linux Mint، et al.)

يرجى زيارة صفحة [التثبيت على Ubuntu/Debian](https://github.com/TheAssassin/AppImageLauncher/wiki/Install-on-Ubuntu-or-Debian).

حزمة ## RPM (RHEL/Fedora، SUSE، et al.)

نحن نقدم حزم RPM رسمية لتنزيل وتثبيت كل إصدار تم وضع علامة عليه على صفحة [الإصدارات](https://github.com/TheAssassin/AppImageLauncher/releases/latest) الخاصة بالمستودع.

حزمة ## AUR (Arch Linux ومشتقاته مثل EndeavourOS وKaOS وآخرون)

يتوفر AppImageLauncher كحزمتين (غير رسميتين) تتم صيانتهما بواسطة المجتمع في Arch User Repository (AUR).

- [appimagelauncher](https://aur.archlinux.org/packages/appimagelauncher) – الموسومة، الإصدارات المستقرة
- [appimagelauncher-git](https://aur.archlinux.org/packages/appimagelauncher-git) – يبني ليلاً

أوامر تثبيتها باستخدام pacman وبعض مساعدي AUR الأكثر شيوعًا هي:

### إصدار مستقر

- [ياي](https://github.com/Jguer/yay)
  ```ough`sh
  yay -S appimagelauncher
  ```)`
- [بارو](https://github.com/morganamilo/paru)
  ```ough`sh
  paru -S appimagelauncher
  ```)`

### الافراج ليلا

- ياي 
  ```ough`sh
  yay -S appimagelauncher-git
  ```)`
- بارو
  ```ough`sh
  paru -S appimagelauncher-git
  ```)`

### مانجارو 

يأتي AppImageLauncher مثبتًا مسبقًا في معظم إصدارات Manjaro. إذا لم يبدو أنه يعمل، فجرّب التثبيت اليدوي باستخدام [Pamac](https://wiki.manjaro.org/index.php/Pamac) باستخدام الأوامر التالية:

- إطلاق مستقر
  ```ough`sh
  pamac بناء appimagelauncher
  ```)`
- الافراج ليلا
  ```ough`sh
  pamac بناء appimagelauncher-git
  ```)`

## مستودعات الحزم الأخرى

   [![حالة التعبئة والتغليف](https://repology.org/badge/vertical-allrepos/appimagelauncher.svg)](https://repology.org/project/appimagelauncher/versions)

## توزيعات غير مدعومة

لسوء الحظ، مع محدودية موارد المطورين، لا يمكن تجميع AppImageLauncher محليًا لكل توزيعة Linux. نحن ندرك نقص الدعم للتوزيعات التالية وسنرحب بكل سرور بـ [طلبات السحب] (https://github.com/TheAssassin/AppImageLauncher/pulls) التي توفر سلسلة أدوات التغليف والتكوين من أجل:

- نظام التشغيل الابتدائي