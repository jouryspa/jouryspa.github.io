<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Joury Spa & More | جوري سبا للمساج والعناية المتكاملة - شرم الشيخ</title>
    <style>
        * {
            box-sizing: border-box;
        }
        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            margin: 0;
            padding: 0;
            background-color: #f8f6f2;
            color: #2d3436;
            line-height: 1.7;
        }
        /* الشريط العلوي */
        nav {
            background-color: #1b362d;
            color: #fff;
            padding: 15px 30px;
            display: flex;
            justify-content: space-between;
            align-items: center;
            position: sticky;
            top: 0;
            z-index: 1000;
            box-shadow: 0 2px 10px rgba(0,0,0,0.1);
        }
        .logo {
            font-size: 1.5em;
            font-weight: bold;
            color: #d4af37;
            letter-spacing: 1px;
        }
        .nav-btn {
            background-color: #25D366;
            color: #fff;
            padding: 8px 20px;
            border-radius: 20px;
            text-decoration: none;
            font-weight: bold;
            font-size: 0.95em;
            transition: 0.3s;
        }
        .nav-btn:hover {
            background-color: #1ebe57;
        }
        /* الواجهة الرئيسية */
        header {
            background: linear-gradient(135deg, #1b362d 0%, #2c5346 100%);
            color: #fff;
            padding: 80px 20px;
            text-align: center;
        }
        header h1 {
            margin: 0 0 10px;
            font-size: 2.8em;
            color: #d4af37;
            letter-spacing: 1px;
        }
        header h2 {
            margin: 0 0 20px;
            font-size: 1.5em;
            font-weight: normal;
            color: #e8ecea;
        }
        header p {
            max-width: 650px;
            margin: 0 auto 30px;
            font-size: 1.15em;
            color: #cbd5d1;
        }
        .hero-btns {
            display: flex;
            justify-content: center;
            gap: 15px;
            flex-wrap: wrap;
        }
        .btn-primary {
            background-color: #d4af37;
            color: #1b362d;
            padding: 14px 32px;
            text-decoration: none;
            border-radius: 30px;
            font-weight: bold;
            font-size: 1.1em;
            transition: 0.3s;
        }
        .btn-primary:hover {
            background-color: #e5c352;
        }
        .btn-secondary {
            background-color: transparent;
            color: #fff;
            border: 2px solid #d4af37;
            padding: 12px 28px;
            text-decoration: none;
            border-radius: 30px;
            font-weight: bold;
            font-size: 1.05em;
            transition: 0.3s;
        }
        .btn-secondary:hover {
            background-color: #d4af37;
            color: #1b362d;
        }
        /* الحاوية العامة */
        .container {
            max-width: 1150px;
            margin: 50px auto;
            padding: 0 20px;
        }
        .section-header {
            text-align: center;
            margin-bottom: 40px;
        }
        .section-header h2 {
            color: #1b362d;
            font-size: 2.1em;
            margin-bottom: 10px;
        }
        .section-header p {
            color: #636e72;
            font-size: 1.1em;
        }
        /* بطاقات الخدمات */
        .services-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
            gap: 25px;
        }
        .card {
            background: #fff;
            padding: 30px 25px;
            border-radius: 15px;
            box-shadow: 0 5px 15px rgba(0,0,0,0.05);
            border-top: 4px solid #d4af37;
            display: flex;
            flex-direction: column;
            justify-content: space-between;
            transition: transform 0.3s;
        }
        .card:hover {
            transform: translateY(-5px);
        }
        .card h3 {
            color: #1b362d;
            margin-top: 0;
            font-size: 1.4em;
        }
        .card p {
            color: #555;
            margin-bottom: 20px;
        }
        .card-btn {
            display: inline-block;
            text-align: center;
            background-color: #f1f5f3;
            color: #1b362d;
            padding: 10px 20px;
            border-radius: 8px;
            text-decoration: none;
            font-weight: bold;
            border: 1px solid #1b362d;
            transition: 0.3s;
        }
        .card-btn:hover {
            background-color: #1b362d;
            color: #fff;
        }
        /* قسم المعلومات والموقع */
        .info-section {
            background-color: #fff;
            border-radius: 15px;
            padding: 40px 30px;
            margin-top: 60px;
            box-shadow: 0 5px 15px rgba(0,0,0,0.05);
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
            gap: 30px;
            text-align: center;
        }
        .info-box h3 {
            color: #1b362d;
            margin-bottom: 10px;
            font-size: 1.3em;
        }
        .info-box p, .info-box a {
            color: #555;
            text-decoration: none;
            font-size: 1.05em;
            display: block;
            margin: 5px 0;
        }
        .info-box a:hover {
            color: #d4af37;
            font-weight: bold;
        }
        /* الفوتر */
        footer {
            background-color: #132620;
            color: #b2bec3;
            text-align: center;
            padding: 25px 20px;
            margin-top: 60px;
        }
        footer span {
            color: #d4af37;
            font-weight: bold;
        }
    </style>
</head>
<body>

    <nav>
        <div class="logo">Joury Spa & More</div>
        <a href="https://wa.me" target="_blank" class="nav-btn">احجز عبر واتساب</a>
    </nav>

    <header>
        <h1>Joury Spa & More</h1>
        <h2>وجهتك المتكاملة للاسترخاء والعناية بالجسم والجمال في شرم الشيخ</h2>
        <p>نقدم لك تجربة سبا استثنائية تجمع بين الهدوء، الخبرة، وأفضل تقنيات التدليك والعناية بالبشرة والشعر لتجديد طاقتك بالكامل.</p>
        <div class="hero-btns">
            <a href="https://wa.meً%20Joury%20Spa،%20أرغب%20في%20حجز%20جلسة" target="_blank" class="btn-primary">احجز جلستك الآن (واتساب 1)</a>
            <a href="https://wa.meً%20Joury%20Spa،%20أرغب%20في%20حجز%20جلسة" target="_blank" class="btn-secondary">تواصل معنا (واتساب 2)</a>
        </div>
    </header>

    <div class="container">
        <div class="section-header">
            <h2>قائمة خدماتنا المميزة</h2>
            <p>اختر الجلسة المناسبة لك واحجز موعدك بضغطة زر</p>
        </div>

        <div class="services-grid">
            <div class="card">
                <div>
                    <h3>المساج الاسترخائي</h3>
                    <p>جلسات تدليك هادئة بالزيوت العطرية الطبيعية لتصفية الذهن، التخلص من التوتر، وإراحة عضلات الجسم بالكامل.</p>
                </div>
                <a href="https://wa.me" target="_blank" class="card-btn">احجز هذه الجلسة</a>
            </div>

            <div class="card">
                <div>
                    <h3>المساج العلاجي</h3>
                    <p>تدليك عميق يستهدف مناطق الألم والشد العضلي في الرقبة والكتفين والظهر لاستعادة مرونة الجسم ونشاطه.</p>
                </div>
                <a href="https://wa.me" target="_blank" class="card-btn">احجز هذه الجلسة</a>
            </div>

            <div class="card">
                <div>
                    <h3>مساج الأحجار الساخنة</h3>
                    <p>تقنية فاخرة تستخدم أحجار البازلت الدافئة لتنشيط الدورة الدموية وتفكيك التشنجات العضلية العميقة.</p>
                </div>
                <a href="https://wa.me" target="_blank" class="card-btn">احجز هذه الجلسة</a>
            </div>

            <div class="card">
                <div>
                    <h3>الحمام المغربي الملكي</h3>
                    <p>تنظيف عميق وتقشير للبشرة باستخدام الصابون المغربي الأصيل والليفة المغربية لنعومة فائقة وإشراقة صحية.</p>
                </div>
                <a href="https://wa.me" target="_blank" class="card-btn">احجز هذه الجلسة</a>
            </div>

            <div class="card">
                <div>
                    <h3>الحجامة العلاجية والوقائية</h3>
                    <p>جلسات حجامة احترافية بأدوات معقمة بالكامل لتنشيط الدورة الدموية، تجديد النشاط، وتخفيف الآلام المزمنة.</p>
                </div>
                <a href="https://wa.me" target="_blank" class="card-btn">احجز هذه الجلسة</a>
            </div>

            <div class="card">
                <div>
                    <h3>تنظيف البشرة العميق</h3>
                    <p>جلسات عناية متكاملة لتنقية المسام، إزالة الرؤوس السوداء، وترطيب البشرة لاستعادة نضارتها وحيويتها.</p>
                </div>
                <a href="https://wa.me" target="_blank" class="card-btn">احجز هذه الجلسة</a>
            </div>

            <div class="card">
                <div>
                    <h3>العناية بالشعر الكيرلي</h3>
                    <p>جلسات ترطيب وتغذية عميقة وتصفيف احترافي مخصص للشعر الكيرلي للحفاظ على حيويته ولمعانه الطبيعي.</p>
                </div>
                <a href="https://wa.me" target="_blank" class="card-btn">احجز هذه الجلسة</a>
