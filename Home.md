<!DOCTYPE html>
<html lang="ar">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>صفحة تحت الإنشاء - نيون</title>
    <style>
        @font-face {
            font-family: '29LT Bukra Regular';
            src: url('29LTBukraRegular.woff') format('woff'),
                 url('29LTBukraRegular.ttf') format('truetype'); /* تأكد من وضع الملف الصحيح هنا */
            font-weight: normal;
            font-style: normal;
        }
        
        @font-face {
            font-family: '29LT Bukra Bold';
            src: url('29LTBukraBold.woff') format('woff'),
                 url('29LTBukraBold.ttf') format('truetype');
            font-weight: bold;
            font-style: normal;
        }

        body {
            font-family: '29LT Bukra Regular', sans-serif;
            background-color: #FFFFFF; /* الخلفية البيضاء */
            color: #333;
            text-align: center;
            padding: 20px; /* تقليل padding ليتناسب مع الشاشات الصغيرة */
        }
        .content {
            max-width: 800px; /* تحديد عرض المحتوى كحد أقصى */
            width: 90%; /* جعل العرض 90% ليتناسب مع الشاشات الصغيرة */
            margin: 0 auto; /* توسيط المحتوى */
        }
        h1, h2 {
            font-family: '29LT Bukra Bold', sans-serif;
            color: #FF4500; /* اللون الأحمر */
        }
        p {
            font-family: '29LT Bukra Regular', sans-serif; /* استخدام خط 29LT Bukra Regular */
            line-height: 1.6;
        }
        a {
            color: #007BFF;
            text-decoration: none;
        }

        /* تحسين التصميم على الشاشات الصغيرة */
        @media (max-width: 600px) {
            h1 {
                font-size: 24px; /* حجم خط أقل للعناوين */
            }
            h2 {
                font-size: 20px; /* حجم خط أقل للعناوين الفرعية */
            }
            p {
                font-size: 16px; /* حجم خط أقل للنصوص */
            }
        }

        /* تحسين التصميم على الشاشات الأكبر */
        @media (min-width: 601px) {
            h1 {
                font-size: 32px; /* حجم خط أكبر للعناوين */
            }
            h2 {
                font-size: 26px; /* حجم خط أكبر للعناوين الفرعية */
            }
            p {
                font-size: 18px; /* حجم خط أكبر للنصوص */
            }
        }
    </style>
</head>
<body>

    <div class="content">
        <h1>مرحبًا بكم في نيون!</h1>

        <p>نحن شركة متخصصة في التسويق الإلكتروني، نؤمن بأهمية تقديم استراتيجيات مبتكرة لمساعدتك في تحقيق أهدافك التجارية. يتمتع فريقنا بخبرات واسعة في إدارة الحملات الإعلانية، تحسين محركات البحث (SEO)، التسويق عبر وسائل التواصل الاجتماعي، وتصميم وتطوير المواقع.</p>

        <h2>ما الذي نقدمه؟</h2>
        <p>نحن ملتزمون بتقديم خدمات عالية الجودة تساعد عملائنا على التميز في السوق الرقمي. سواء كنت شركة ناشئة أو مؤسسة كبيرة، لدينا الحلول المناسبة لك.</p>

        <h2>تابعونا</h2>
        <p>ترقبوا إطلاق موقعنا الجديد قريبًا، حيث سنقدم لك محتوى وموارد قيمة لتعزيز وجودك الرقمي. يمكنك أيضًا متابعتنا على وسائل التواصل الاجتماعي للحصول على تحديثات حصرية.</p>

        <h2>اتصل بنا</h2>
        <p>لأي استفسارات، لا تتردد في التواصل معنا عبر:</p>
        <p>
            البريد الإلكتروني: <a href="mailto:info@ne10.ly">info@ne10.ly</a><br>
            الهاتف: <a href="tel:0913917029">0913917029</a>
        </p>

        <p>نشكركم على اهتمامكم ونتطلع إلى خدمتك قريبًا!</p>
    </div>

</body>
</html>
