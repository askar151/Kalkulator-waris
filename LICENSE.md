<!DOCTYPE html>
<html lang="id">
<head>
  <meta charset="UTF-8" />
  <title>Kalkulator Faraidh - Abdullah Umar Alatas</title>
  <style>
    body {
      font-family: 'Segoe UI', Arial, sans-serif;
      margin: 0; padding: 0;
      background: linear-gradient(135deg, #1d4ed8, #9333ea);
      color: #f9fafb;
      transition: background 0.3s, color 0.3s;
    }
    body.dark { background:#111; color:#eee; }
    h1 { text-align:left; padding:20px; margin:0; }
    .subtitle {
      text-align:left; font-size:20px; font-weight:bold;
      margin:0 20px 8px;
    }
    .container { display:flex; flex-direction:column; gap:20px; margin:20px; }
    .card {
      background: rgba(255,255,255,0.95);
      color:#111; padding:20px;
      border-radius:12px; box-shadow:0 4px 12px rgba(0,0,0,0.2);
      transition: background 0.3s, color 0.3s;
    }
    body.dark .card { background:#222; color:#eee; }
    label { display:block; text-align:left; margin:8px 0; }
    input[type="number"], input[type="checkbox"] {
      margin-left:10px; padding:6px; border:1px solid #ccc; border-radius:6px;
    }
    .btns {
      display:flex; justify-content:center; gap:12px;
      margin:20px 0;
    }
    button {
      padding:10px 16px; border:none; border-radius:8px;
      background:#2563eb; color:#fff; font-weight:600; cursor:pointer;
      transition: background 0.3s;
    }
    button:hover { background:#1e40af; }
    .result {
      margin:20px; background:#fff; color:#111; padding:20px;
      border-radius:12px; box-shadow:0 4px 12px rgba(0,0,0,0.2);
      transition: background 0.3s, color 0.3s;
      text-align:left;
    }
    body.dark .result { background:#222; color:#eee; }
    table { width:100%; border-collapse:collapse; margin-top:10px; }
    th, td { border:1px solid #ccc; padding:6px; text-align:left; }
    th { background:#f3f4f6; }
    body.dark th { background:#333; color:#eee; }
    footer { text-align:left; padding:15px; font-size:14px; }
    .watermark {
      position:fixed; bottom:10px; right:10px; opacity:0.2;
      font-size:18px; color:#000; pointer-events:none;
    }
  </style>
  <script src="https://cdnjs.cloudflare.com/ajax/libs/jspdf/2.5.1/jspdf.umd.min.js"></script>
</head>
<body>
  <h1>Kalkulator Faraidh (Hukum Waris Islam)</h1>
  <p class="subtitle">Dibuat oleh <strong>Abdullah Umar Alatas</strong></p>
  <hr style="margin:8px 0 16px; border:1px solid rgba(255,255,255,0.35);">

  <div class="container">
    <div class="card">
      <h3>Data Harta & Potongan</h3>
      <label>Total Harta (Rp): <input id="estate" type="number" value="100000000"></label>
      <label>Biaya Pemakaman (Rp): <input id="funeral" type="number" value="0"></label>
      <label>Utang (Rp): <input id="debts" type="number" value="0"></label>
      <label>Wasiat (Rp): <input id="bequests" type="number" value="0"></label>
    </div>
    <div class="card">
      <h3>Data Ahli Waris (contoh inti)</h3>
      <label><input id="husband" type="checkbox"> Suami</label>
      <label>Istri (jumlah): <input id="wifeCount" type="number" value="0"></label>
      <label><input id="father" type="checkbox"> Ayah</label>
      <label><input id="mother" type="checkbox"> Ibu</label>
      <label>Anak Laki-laki: <input id="sons" type="number" value="0"></label>
      <label>Anak Perempuan: <input id="daughters" type="number" value="0"></label>
    </div>
  </div>

  <div class="btns">
    <button onclick="calculate()">Hitung Warisan</button>
    <button onclick="exportPDF()">Export PDF</button>
    <button onclick="toggleDark()">Toggle Dark Mode</button>
  </div>

  <div class="result" id="result"></div>

  <footer>© 2025 | Aplikasi ini dibuat oleh <strong>Abdullah Umar Alatas</strong></footer>
  <div class="watermark">© Abdullah Umar Alatas</div>

<script>
function formatRp(n){return n.toLocaleString('id-ID');}
function sumFractions(shares){return shares.reduce((a,s)=>a+s.fraction,0);}
function calculate(){
  const estate=+document.getElementById('estate').value;
  const funeral=+document.getElementById('funeral').value;
  const debts=+document.getElementById('debts').value;
  const bequests=+document.getElementById('bequests').value;
  const netEstate=Math.max(estate-funeral-debts-bequests,0);

  const shares=[];
  if(document.getElementById('husband').checked){
    shares.push({role:'Suami',fraction:0.25,note:'Ada anak'});
  }
  const wifeCount=+document.getElementById('wifeCount').value;
  if(wifeCount>0){
    shares.push({role:'Istri',fraction:0.125,count:wifeCount,note:'Ada anak'});
  }
  if(document.getElementById('mother').checked){
    shares.push({role:'Ibu',fraction:1/6,note:'Ada anak'});
  }
  if(document.getElementById('father').checked){
    shares.push({role:'Ayah',fraction:1/6,note:'Ada anak'});
  }
  const sons=+document.getElementById('sons').value;
  const daughters=+document.getElementById('daughters').value;
  if(sons>0||daughters>0){
    const totalUnits=sons*2+daughters;
    const unitShare=(1-sumFractions(shares))/totalUnits;
    if(sons>0)shares.push({role:'Anak laki-laki',fraction:unitShare*2,count:sons,note:'Ashabah'});
    if(daughters>0)shares.push({role:'Anak perempuan',fraction:unitShare,count:daughters,note:'Ashabah'});
  }

  const results=shares.map(s=>({
    role:s.role,
    fraction:s.fraction,
    count:s.count||1,
    amount:Math.round(s.fraction*netEstate),
    note:s.note
  }));

  const html=`
    <h3>Hasil Pembagian Warisan</h3>
    <p><strong>Harta Bersih:</strong> Rp ${formatRp(netEstate)}</p>
    <table>
      <thead>
        <tr><th>Ahli Waris</th><th>Pecahan</th><th>Nominal (Rp)</th><th>Catatan</th></tr>
      </thead>
      <tbody>
        ${results.map(r=>`
          <tr>
            <td>${r.role}${r.count>1?' x'+r.count:''}</td>
            <td>${r.fraction.toFixed(4)}</td>
            <td>${formatRp(r.amount)}</td>
            <td>${r.note}</td>
          </tr>`).join('')}
      </tbody>
    </table>
  `;
  document.getElementById('result').innerHTML=html;
}
function exportPDF(){
  const {jsPDF}=window.jspdf;
  const doc=new jsPDF();
  doc.setFontSize(16);
  doc.text("Hasil Pembagian Warisan (Faraidh)",20,20);
  const text=document.getElementBy
