<p align="center">
  <img src="logo.png" alt="STORM STICKERS" width="128" height="128"/>
</p>

<h1 align="center">STORM STICKERS</h1>

<p align="center">
  <img src="https://img.shields.io/badge/%D0%AF%D0%B7%D1%8B%D0%BA-C%23_%2F_.NET-8b5cf6?style=for-the-badge&logo=dotnet&logoColor=white" alt="Язык C# / .NET"/>
  <img src="https://img.shields.io/badge/%D0%98%D0%BD%D1%82%D0%B5%D1%80%D1%84%D0%B5%D0%B9%D1%81-WinUI_3_%2F_XAML-06b6d4?style=for-the-badge" alt="Интерфейс WinUI 3 / XAML"/>
  <img src="https://img.shields.io/badge/%D0%9F%D0%BB%D0%B0%D1%82%D1%84%D0%BE%D1%80%D0%BC%D0%B0-Windows_10_%2F_11-3b82f6?style=for-the-badge" alt="Платформа Windows 10 / 11"/>
  <img src="https://img.shields.io/badge/%D0%90%D1%80%D1%85%D0%B8%D1%82%D0%B5%D0%BA%D1%82%D1%83%D1%80%D0%B0-x64_%2F_x86_%2F_ARM64-10b981?style=for-the-badge" alt="Архитектура x64 / x86 / ARM64"/>
  <img src="https://img.shields.io/badge/%D0%A5%D0%BE%D0%BB%D1%81%D1%82-512x512_PNG-f59e0b?style=for-the-badge" alt="Холст 512x512 PNG"/>
  <img src="https://img.shields.io/badge/%D0%AD%D0%BA%D0%BE%D1%81%D0%B8%D1%81%D1%82%D0%B5%D0%BC%D0%B0-STORM_SOFT-ec4899?style=for-the-badge" alt="Экосистема STORM SOFT"/>
</p>

## Описание

**STORM STICKERS** - современное настольное приложение на базе WinUI 3 и .NET для быстрой пакетной подготовки изображений и стикеров для Telegram, Discord и WhatsApp. Инструмент сочетает алгоритмы многосвязной заливки от краев (BFS Flood Fill) и глобального цветового кеинга с регулируемым допуском (Tolerance), автоматически определяет цвет фона по угловым пикселям или через ручную пипетку и выполняет билинейное масштабирование с точным центрированием на прозрачном квадратном холсте 512x512 без искажения пропорций. Удобная очередь с поддержкой Drag & Drop файлов и папок, покадровым предпросмотром в реальном времени, индивидуальной настройкой каждого элемента и работой в системном трее ускоряет выпуск целых наборов стикеров.

## Происхождение и форки

Оригинальная разработка в составе экосистемы STORM SOFT.

## Описание технологического стека

- **Язык и платформа**: C# (.NET 10.0) в конфигурации WinExe с поддержкой Self-Contained развертывания.
- **Пользовательский интерфейс**: Windows App SDK, WinUI 3, XAML и встроенный Drag & Drop для файлов и папок.
- **Обработка графики**: Windows.Graphics.Imaging, Windows Imaging Component (WIC) и SoftwareBitmap.
- **Системный трей**: H.NotifyIcon.WinUI для работы из области уведомлений.

## Ключевые возможности

- **Интеллектуальное удаление фона**: Алгоритмы многосвязной заливки от краев (BFS Flood Fill) и глобального цветового кеинга (Keying) с гибким порогом допуска (Tolerance).
- **Автоопределение цвета фона**: Автоматический анализ фона по угловым пикселям изображения с возможностью точного ручного выбора цвета пипеткой.
- **Подгонка под стандартный холст 512x512**: Билинейное масштабирование и точное центрирование на прозрачном квадратном холсте без искажения исходных пропорций.
- **Пакетная очередь и предпросмотр**: Перетаскивание (Drag & Drop) отдельных файлов и целых папок, покадровый предпросмотр в реальном времени и индивидуальные параметры обработки для каждого стикера.
- **Системный трей и автономность**: Интеграция с панелью задач и областью уведомлений через H.NotifyIcon.WinUI для сворачивания в трей, а также самодостаточная сборка Self-Contained без внешней установки среды выполнения.

## Поддерживаемые платформы и форматы

- **Операционные системы**: Windows 10 (сборки от 1809) и Windows 11.
- **Поддерживаемые архитектуры**: x64, x86 и ARM64 (включая режим Self-Contained без отдельной установки .NET).

## Установка и запуск

- **Готовая сборка (Releases)**: Скачайте инсталлятор `Setup.exe` или портативный архив `Portable.zip` со страницы **Releases** на GitHub.
- **Запуск приложения**: Установите программу через `Setup.exe` или распакуйте `Portable.zip` и запустите исполняемый файл `STORM STICKERS.exe`.
- **Сборка из исходного кода**: Клонируйте репозиторий, установите .NET SDK с поддержкой Windows App SDK и выполните `dotnet build -c Release` для архитектуры `x64`, `x86` или `ARM64`.

## Благодарности

- **Технологии и библиотеки**: Команда Microsoft за платформу Windows App SDK, WinUI 3, Windows.Graphics.Imaging (WIC) и SoftwareBitmap; команда H.NotifyIcon за библиотеку интеграции с системным треем для WinUI.
- **Форматы и сервисы**: Команда Telegram за открытые спецификации стикеров, а также стандарты Discord и WhatsApp для пользовательских наборов.
- **Дизайн-система и экосистема**: Оригинальная разработка экосистемы STORM SOFT.

## Локализация и описание на 16 языках

<details>
<summary><strong>Deutsch</strong></summary>

<div>

**Moderne WinUI-3-Desktop-App fuer die Stapelverarbeitung von Stickern mit Hintergrundentfernung und 512x512-Zuschnitt.**

- **Intelligente Hintergrundentfernung**: BFS-Flood-Fill von den Raendern und globales Color-Keying mit fein einstellbarer Toleranz.
- **Automatische Farberkennung**: Automatische Erkennung der Hintergrundfarbe ueber Eckpixel sowie manuelle Pipetten-Auswahl.
- **512x512-Sticker-Anpassung**: Bilineare Skalierung und exakte Zentrierung auf einer transparenten Leinwand ohne Verzerrung der Proportionen.
- **Stapelverarbeitung und Drag & Drop**: Dateien und Ordner per Drag & Drop einreihen, mit Echtzeit-Vorschau und individuellen Einstellungen pro Datei.
- **Taskleisten- und Tray-Integration**: Minimierung in den Infobereich ueber H.NotifyIcon.WinUI sowie eigenstaendiges Self-Contained-Paket.

Laden Sie `Setup.exe` oder `Portable.zip` aus den GitHub Releases herunter oder kompilieren Sie das Projekt mit `dotnet build -c Release`.

</div>

</details>

<details>
<summary><strong>English</strong></summary>

<div>

**WinUI 3 desktop utility for batch sticker preparation with smart background removal and 512x512 canvas fitting.**

- **Smart Background Removal**: Edge-based BFS Flood Fill and global color keying algorithms with adjustable tolerance thresholds.
- **Automatic Color Detection**: Detects background color automatically from corner pixels with manual eyedropper selection.
- **512x512 Sticker Canvas Fitting**: Bilinear scaling and precise centering onto a transparent square canvas without aspect distortion.
- **Batch Queue and Drag & Drop**: Drop files or entire folders, inspect real-time previews, and tune per-file processing settings.
- **System Tray Integration**: Minimizes cleanly to the notification area via H.NotifyIcon.WinUI and ships as a self-contained Windows app.

Download `Setup.exe` or `Portable.zip` from GitHub Releases and launch the app, or build from source using `dotnet build -c Release`.

</div>

</details>

<details>
<summary><strong>Español</strong></summary>

<div>

**Aplicacion de escritorio WinUI 3 para procesar lotes de stickers, eliminar fondos y ajustar al formato 512x512.**

- **Eliminacion inteligente de fondo**: Algoritmos BFS Flood Fill desde los bordes y clave de color global con tolerancia ajustable.
- **Deteccion automatica de color**: Detecta el color de fondo mediante los pixeles de las esquinas e incluye cuentagotas manual.
- **Ajuste a lienzo 512x512**: Escalado bilineal y centrado preciso en un lienzo cuadrado transparente sin distorsionar proporciones.
- **Cola por lotes y Drag & Drop**: Arrastra archivos o carpetas, revisa la vista previa en tiempo real y ajusta cada elemento por separado.
- **Integracion con la bandeja del sistema**: Minimizacion al area de notificaciones con H.NotifyIcon.WinUI y compilacion autonoma.

Descarga `Setup.exe` o `Portable.zip` desde GitHub Releases y ejecuta la aplicacion, o compila desde el codigo fuente con `dotnet build -c Release`.

</div>

</details>

<details>
<summary><strong>Français</strong></summary>

<div>

**Application bureautique WinUI 3 pour le traitement par lots de stickers avec suppression de fond et recadrage 512x512.**

- **Suppression intelligente de l'arriere-plan**: Algorithmes BFS Flood Fill depuis les bords et chromakey global avec tolerance reglable.
- **Detection automatique de couleur**: Analyse automatique des pixels d'angle et pipette manuelle pour un choix precis.
- **Mise au format 512x512**: Mise a l'echelle bilineaire et centrage sur une toile transparente sans deformation des proportions.
- **Traitement par lots et Drag & Drop**: Glissez-deposez fichiers et dossiers avec apercu en temps reel et reglages par fichier.
- **Integration a la barre systeme**: Reduction dans la zone de notification via H.NotifyIcon.WinUI et deploiement autonome.

Telechargez `Setup.exe` ou `Portable.zip` depuis GitHub Releases et lancez l'application, ou compilez depuis les sources avec `dotnet build -c Release`.

</div>

</details>

<details>
<summary><strong>Italiano</strong></summary>

<div>

**App desktop WinUI 3 per l'elaborazione in batch di sticker con rimozione dello sfondo e formato 512x512.**

- **Rimozione intelligente dello sfondo**: Algoritmi BFS Flood Fill dai bordi e color keying globale con tolleranza regolabile.
- **Rilevamento automatico del colore**: Rileva lo sfondo dai pixel d'angolo con contagocce manuale per selezioni precise.
- **Adattamento a tela 512x512**: Ridimensionamento bilineare e centratura su tela trasparente quadrata senza distorsioni.
- **Elaborazione in batch e Drag & Drop**: Trascina file e cartelle con anteprima in tempo reale e impostazioni individuali per file.
- **Integrazione nella barra di sistema**: Riduzione nell'area di notifica tramite H.NotifyIcon.WinUI e pacchetto autonomo.

Scarica `Setup.exe` o `Portable.zip` da GitHub Releases e avvia l'app, oppure compila dai sorgenti con `dotnet build -c Release`.

</div>

</details>

<details>
<summary><strong>Português (Brasil)</strong></summary>

<div>

**Aplicativo desktop WinUI 3 para processamento em lote de stickers com remocao de fundo e ajuste 512x512.**

- **Remocao inteligente de fundo**: Algoritmos BFS Flood Fill a partir das bordas e color keying global com tolerancia ajustavel.
- **Deteccao automatica de cor**: Identifica a cor de fundo pelos pixels dos cantos e oferece conta-gotas manual.
- **Ajuste para tela 512x512**: Redimensionamento bilinear e centralizacao exata em tela quadrada transparente sem distorcao.
- **Fila em lote e Drag & Drop**: Arraste arquivos ou pastas com visualizacao em tempo real e ajustes individuais por arquivo.
- **Bandeja do sistema**: Integracao com a area de notificacao via H.NotifyIcon.WinUI e distribuicao autocontida.

Baixe `Setup.exe` ou `Portable.zip` em GitHub Releases e execute o aplicativo, ou compile pelo codigo-fonte com `dotnet build -c Release`.

</div>

</details>

<details>
<summary><strong>Tiếng Việt</strong></summary>

<div>

**Ung dung desktop WinUI 3 xu ly hang loat sticker voi tinh nang xoa nen thong minh va can khung 512x512.**

- **Xoa nen thong minh**: Thuat toan BFS Flood Fill tu vien va tach mau toan cuc voi nguong dung sai linh hoat.
- **Tu dong nhan dien mau**: Xac dinh mau nen qua cac pixel o goc va ho tro chon mau thu cong bang ong nho giot.
- **Can chinh khung 512x512**: Phong to thu nho song tuyen tinh va can giua tren nen vuong trong suot ma khong meo ti le.
- **Xu ly hang loat va Drag & Drop**: Keo tha tap tin hoac thu muc, xem truoc thoi gian thuc va tuy chinh rieng cho tung sticker.
- **Tich hop khay he thong**: Thu gon vao khay thong bao qua H.NotifyIcon.WinUI va dong goi doc lap Self-Contained.

Tai `Setup.exe` hoac `Portable.zip` tu GitHub Releases de chay ngay, hoac bien dich tu ma nguon bang lenh `dotnet build -c Release`.

</div>

</details>

<details>
<summary><strong>Беларуская</strong></summary>

<div>

**Настольная праграма WinUI 3 для пакетнай апрацоўкі стыкераў з выдаленнем фону і падгонкай пад 512x512.**

- **Разумнае выдаленне фону**: Алгарытмы шматзвязнай заліўкі ад краёў (BFS Flood Fill) і глабальнага каляровага кеінгу з гнуткім парогам допуску.
- **Аўтавызначэнне колеру**: Аўтаматычны пошук колеру фону па вуглавых пікселях і ручны выбар піпеткай.
- **Падгонка пад палатно 512x512**: Білінейнае маштабаванне і цэнтраванне на празрыстым квадратным палатне без скажэння прапорцый.
- **Пакетная чарга і Drag & Drop**: Зручнае перацягванне файлаў і папак, папярэдні прагляд у рэальным часе і індывідуальныя налады для кожнага файла.
- **Сістэмны трэй**: Згортванне ў вобласць апавяшчэнняў (H.NotifyIcon.WinUI) і самадастатковая зборка Self-Contained.

Спампуйце `Setup.exe` або `Portable.zip` са старонкі Releases на GitHub і запусціце праграму, альбо збярыце з зыходнікаў праз `dotnet build -c Release`.

</div>

</details>

<details>
<summary><strong>Русский</strong></summary>

<div>

**Настольное приложение WinUI 3 для пакетной обработки стикеров с удалением фона и подгонкой под формат 512x512.**

- **Интеллектуальное удаление фона**: Многосвязная заливка от краев (BFS Flood Fill) и глобальный цветовой кеинг с настраиваемым допуском.
- **Автоопределение цвета**: Вычисление цвета фона по угловым пикселям и ручной выбор пипеткой.
- **Холст 512x512 без искажений**: Билинейное масштабирование и точное центрирование на прозрачном квадратном холсте.
- **Пакетная очередь и Drag & Drop**: Перетаскивание файлов и папок, предпросмотр в реальном времени и индивидуальные настройки каждого стикера.
- **Системный трей**: Сворачивание в область уведомлений через H.NotifyIcon.WinUI и самодостаточная сборка для Windows.

Скачайте `Setup.exe` или `Portable.zip` из раздела Releases на GitHub и запустите приложение либо соберите его командой `dotnet build -c Release`.

</div>

</details>

<details>
<summary><strong>Українська</strong></summary>

<div>

**Настільний застосунок WinUI 3 для пакетної обробки стікерів із видаленням фону та підгонкою під 512x512.**

- **Інтелектуальне видалення фону**: Алгоритми багатозв'язної заливки від країв (BFS Flood Fill) і глобального колірного кеїнгу з гнучким порогом допуску.
- **Автовизначення кольору**: Автоматичний пошук кольору фону за кутовими пікселями з можливістю ручного вибору піпеткою.
- **Підгонка під полотно 512x512**: Білінійне масштабування та точне центрування на прозорому квадратному полотні без спотворення пропорцій.
- **Пакетна черга і Drag & Drop**: Перетягування файлів і папок, попередній перегляд у реальному часі та індивідуальні параметри для кожного файлу.
- **Системний трей**: Згортання в область сповіщень через H.NotifyIcon.WinUI та самодостатня збірка Self-Contained.

Завантажте `Setup.exe` або `Portable.zip` зі сторінки Releases на GitHub і запустіть застосунок або зберіть із вихідного коду командою `dotnet build -c Release`.

</div>

</details>

<details>
<summary><strong>اردو</strong></summary>

<div dir="rtl">

**ذہین پس منظر ہٹانے اور 512x512 کینوس فٹنگ کے ساتھ بیچ اسٹیکر پروسیسنگ کے لیے WinUI 3 ڈیسک ٹاپ ایپ۔**

- **ذہین پس منظر کا خاتمہ**: کناروں سے BFS Flood Fill اور قابلِ ترتیب رواداری کے ساتھ گلوبل کلر کیئنگ الگورتھم۔
- **خودکار رنگ کی شناخت**: کونے کے پکسلز سے پس منظر کا رنگ خودکار طور پر پہچاننا اور دستی آئی ڈراپر کا انتخاب۔
- **512x512 کینوس فٹنگ**: تناسب بگاڑے بغیر شفاف مربع کینوس پر بائی لینیئر اسکیلنگ اور درست سینٹرنگ۔
- **بیچ پروسیسنگ اور ڈریگ اینڈ ڈراپ**: فائلیں اور فولڈر ڈریگ اینڈ ڈراپ کریں، رئیل ٹائم پیش منظر دیکھیں اور ہر فائل کے لیے الگ ترتیبات کریں۔
- **سسٹم ٹرے انضمام**: پس منظر میں چلانے کے لیے H.NotifyIcon.WinUI کے ذریعے ٹاسک بار اور سسٹم ٹرے کی سہولت۔

GitHub Releases سے `Setup.exe` یا `Portable.zip` ڈاؤن لوڈ کر کے چلائیں یا `dotnet build -c Release` کے ذریعے سورس سے بلڈ کریں۔

</div>

</details>

<details>
<summary><strong>العربية</strong></summary>

<div dir="rtl">

**تطبيق سطح مكتب WinUI 3 لتحضير حزم الملصقات وإزالة الخلفية وضبطها على مقاس 512x512.**

- **إزالة الخلفية الذكية**: خوارزميات التعبئة BFS من الحواف والمفتاح اللوني العام مع عتبة تسامح مرنة.
- **الكشف التلقائي عن اللون**: تحديد لون الخلفية تلقائيا عبر بكسلات الزوايا مع أداة القطارة للاختيار اليدوي.
- **ملاءمة لوحة 512x512**: تحجيم ثنائي الخطية وتوسيط دقيق على لوحة شفافة دون تشويه الأبعاد.
- **معالجة الدفعات والسحب والإفلات**: دعم سحب وإفلات الملفات والمجلدات، ومعاينة فورية لكل إطار، وإعدادات فردية لكل ملف.
- **صينية النظام**: التكامل مع شريط المهام ومنطقة الإشعارات عبر H.NotifyIcon.WinUI للعمل في الخلفية.

قم بتنزيل `Setup.exe` أو `Portable.zip` من قسم Releases على GitHub وشغل التطبيق، أو قم بالبناء من المصدر عبر `dotnet build -c Release`.

</div>

</details>

<details>
<summary><strong>हिन्दी</strong></summary>

<div>

**स्मार्ट बैकग्राउंड रिमूवल और 512x512 कैनवास फिटिंग के साथ बैच स्टिकर प्रोसेसिंग के लिए WinUI 3 डेस्कटॉप ऐप।**

- **स्मार्ट बैकग्राउंड हटाना**: किनारों से BFS Flood Fill और लचीली टॉलरेंस के साथ ग्लोबल कलर कीइंग एल्गोरिदम।
- **स्वचालित रंग पहचान**: कोने के पिक्सेल से बैकग्राउंड रंग की ऑटो पहचान और सटीक चयन के लिए मैनुअल आईड्रॉपर।
- **512x512 कैनवास फिटिंग**: अनुपात बिगाड़े बिना पारदर्शी वर्गाकार कैनवास पर बाइलीनियर स्केलिंग और सटीक सेंटरिंग।
- **बैच कतार और ड्रैग-एंड-ड्रॉप**: फ़ाइलें और फ़ोल्डर ड्रैग-एंड-ड्रॉप करें, रीयल-टाइम प्रीव्यू देखें और हर फ़ाइल की सेटिंग अलग से बदलें।
- **सिस्टम ट्रे एकीकरण**: बैकग्राउंड कार्य के लिए H.NotifyIcon.WinUI के साथ टास्कबार और सिस्टम ट्रे समर्थन।

GitHub Releases से `Setup.exe` या `Portable.zip` डाउनलोड करके ऐप चलाएं, या `dotnet build -c Release` से सोर्स से बिल्ड करें।

</div>

</details>

<details>
<summary><strong>বাংলা</strong></summary>

<div>

**স্মার্ট ব্যাকগ্রাউন্ড রিমুভাল ও 512x512 ক্যানভাস ফিটিংসহ ব্যাচ স্টিকার প্রসেসিংয়ের জন্য WinUI 3 ডেস্কটপ অ্যাপ।**

- **স্মার্ট ব্যাকগ্রাউন্ড অপসারণ**: প্রান্ত থেকে BFS Flood Fill এবং নমনীয় টলারেন্সসহ গ্লোবাল কালার কিয়িং অ্যালগরিদম।
- **স্বয়ংক্রিয় রঙ শনাক্তকরণ**: কোণার পিক্সেল বিশ্লেষণ করে ব্যাকগ্রাউন্ড রঙ নির্ণয় এবং আইড্রপার দিয়ে ম্যানুয়াল নির্বাচনের সুবিধা।
- **512x512 ক্যানভাস ফিটিং**: অনুপাত ঠিক রেখে স্বচ্ছ বর্গাকার ক্যানভাসে বাইলাইনার স্কেলিং ও নিখুঁত সেন্টারিং।
- **ব্যাচ প্রসেসিং ও ড্র্যাগ-অ্যান্ড-ড্রপ**: ফাইল ও ফোল্ডার ড্র্যাগ-অ্যান্ড-ড্রপ, রিয়েল-টাইম প্রিভিউ এবং প্রতিটি ফাইলের জন্য আলাদা সেটিংস।
- **সিস্টেম ট্রে ইন্টিগ্রেশন**: ব্যাকগ্রাউন্ডে চালানোর জন্য H.NotifyIcon.WinUI এর মাধ্যমে টাস্কবার ও সিস্টেম ট্রে সমর্থন।

GitHub Releases থেকে `Setup.exe` বা `Portable.zip` ডাউনলোড করে চালু করুন, অথবা সোর্স থেকে `dotnet build -c Release` দিয়ে বিল্ড করুন।

</div>

</details>

<details>
<summary><strong>日本語</strong></summary>

<div>

**スマート背景透過と512x512キャンバス調整に対応したWinUI 3バッチステッカー処理アプリ。**

- **スマート背景透過**: 輪郭からのBFSフラッドフィルと許容値を調整できるグローバルカラーキーイングを搭載。
- **背景色の自動判定**: 画像の四隅ピクセルから背景色を自動検出し、スポイトでの手動指定にも対応。
- **512x512 キャンバス最適化**: 縦横比を崩さずにバイリニア補間スケーリングと透明キャンバスへの中央配置を実行。
- **バッチ処理とドラッグ＆ドロップ**: ファイルやフォルダの追加、リアルタイムプレビュー、ファイルごとの個別設定が可能。
- **システムトレイ常駐**: H.NotifyIcon.WinUI によるトレイ格納と自己完結型パッケージに対応。

GitHub Releases から `Setup.exe` または `Portable.zip` をダウンロードして起動するか、`dotnet build -c Release` でソースからビルドしてください。

</div>

</details>

<details>
<summary><strong>简体中文</strong></summary>

<div>

**基于 WinUI 3 的批量贴纸处理桌面工具，支持智能去背景与 512x512 画布适配。**

- **智能去背景**: 采用边缘连通域填充 (BFS Flood Fill) 与全局色键抠图算法，支持灵活调节容差阈值。
- **自动背景取色**: 通过四角像素自动识别背景色，并支持吸管工具手动精确取色。
- **512x512 画布适配**: 在保持原始比例的前提下，通过双线性缩放精准居中至透明正方形画布。
- **批量队列与拖放操作**: 支持文件和文件夹拖放、实时逐帧预览以及单个文件的独立参数调节。
- **系统托盘集成**: 通过 H.NotifyIcon.WinUI 支持任务栏与系统托盘最小化，并提供自包含独立部署包。

从 GitHub Releases 下载 `Setup.exe` 或 `Portable.zip` 并运行，或使用 `dotnet build -c Release` 从源码编译。

</div>

</details>
