<!DOCTYPE html>
<html>
<head>
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Barcode Scanner</title>
  <script src="https://unpkg.com/html5-qrcode/minified/html5-qrcode.min.js"></script>
  <style>
    #reader {
      width: 100%;
      max-width: 400px;
      margin: auto;
      border: 2px solid #333;
      border-radius: 10px;
    }
    #result {
      margin-top: 15px;
      font-size: 18px;
      font-weight: bold;
      text-align: center;
    }
  </style>
</head>
<body>
  <h2 style="text-align:center;">📷 Scan Barcode</h2>
  <div id="reader"></div>
  <p id="result">Arahkan kamera ke barcode...</p>

  <script>
    function onScanSuccess(decodedText) {
      document.getElementById("result").innerText = "✅ Barcode: " + decodedText;

      // Kirim ke Google Apps Script Web App (ganti dengan URL kamu)
      fetch("PASTE_YOUR_APPS_SCRIPT_URL_HERE", {
        method: "POST",
        body: JSON.stringify({ qr: decodedText }),
        headers: { "Content-Type": "application/json" }
      })
      .then(res => res.text())
      .then(txt => {
        document.getElementById("result").innerText = txt;
      })
      .catch(err => {
        document.getElementById("result").innerText = "❌ Error: " + err;
      });

      html5QrcodeScanner.clear(); // stop setelah 1 kali scan
    }

    var html5QrcodeScanner = new Html5QrcodeScanner(
      "reader", 
      { fps: 10, qrbox: { width: 250, height: 100 } } // qrbox bisa diatur untuk barcode panjang
    );
    html5QrcodeScanner.render(onScanSuccess);
  </script>
</body>
</html>
