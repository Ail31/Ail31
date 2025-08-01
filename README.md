<!DOCTYPE html><html lang="ar" dir="rtl">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>مجموعة الكعبي للتداول والاستثمار</title>
  <style>
    body {
      font-family: 'Arial', sans-serif;
      background-color: #f5f5f5;
      margin: 0;
      padding: 0;
      text-align: center;
      direction: rtl;
    }
    header {
      background-color: #1a237e;
      color: white;
      padding: 20px;
    }
    .container {
      margin: 30px auto;
      padding: 20px;
      background: white;
      border-radius: 10px;
      max-width: 600px;
      box-shadow: 0 2px 10px rgba(0,0,0,0.1);
    }
    input[type="file"] {
      margin-top: 20px;
    }
    button {
      background-color: #1a237e;
      color: white;
      padding: 10px 20px;
      border: none;
      margin-top: 20px;
      border-radius: 5px;
      cursor: pointer;
    }
    .result {
      margin-top: 20px;
      font-size: 20px;
      color: #2e7d32;
    }
    footer {
      margin-top: 40px;
      padding: 10px;
      background: #eee;
    }
  </style>
</head>
<body>
  <header>
    <h1>مجموعة الكعبي للتداول والاستثمار</h1>
  </header>  <div class="container">
    <h2>ارفع صورة من منصة MT5</h2>
    <input type="file" accept="image/*" id="imageInput">
    <br>
    <button onclick="analyzeImage()">تحليل الصورة</button><div class="result" id="resultBox"></div>

  </div>  <footer>
    &copy; 2025 مجموعة الكعبي - جميع الحقوق محفوظة
  </footer>  <script>
    function analyzeImage() {
      const resultBox = document.getElementById('resultBox');
      resultBox.innerText = "جاري تحليل الصورة...";

      // محاكاة التحليل
      setTimeout(() => {
        const signals = ["فرصة صعود قوية", "فرصة هبوط محتملة", "تحذير: لا توجد إشارة واضحة"];
        const randomSignal = signals[Math.floor(Math.random() * signals.length)];
        resultBox.innerText = randomSignal;
      }, 2000);
    }
  </script></body>
</html>
