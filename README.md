# fahri-finance.
<!doctype html>
<html lang="id">
<head>
<meta charset="utf-8"><meta name="viewport" content="width=device-width,initial-scale=1">
<title>FAHRI FINANCE</title>
<style>
*{box-sizing:border-box}body{margin:0;background:#0b1020;color:#f4f7ff;font:15px system-ui,Arial}.wrap{max-width:1050px;margin:auto;padding:28px 18px}
header{display:flex;justify-content:space-between;align-items:center;gap:12px;flex-wrap:wrap;margin-bottom:30px}.logo{font-size:22px;font-weight:900;letter-spacing:1px}.logo span{color:#5794ff}
small,.muted{color:#9aa9c2}.cards{display:grid;grid-template-columns:repeat(3,1fr);gap:14px;margin:20px 0}.card,.panel{background:#141e33;border:1px solid #293650;border-radius:16px;padding:20px}.card small{font-size:13px}.value{font-size:26px;font-weight:800;margin-top:10px}.green{color:#39d6a0}.red{color:#ff7184}
main{display:grid;grid-template-columns:1fr 1fr;gap:14px}.panel h2{font-size:17px;margin:0 0 16px}label{display:block;color:#9aa9c2;font-size:12px;margin:12px 0 6px}input,select{width:100%;padding:12px;border-radius:10px;border:1px solid #34425e;background:#0c1528;color:white;font:inherit}button{border:0;border-radius:10px;padding:12px 15px;background:#5794ff;color:white;font-weight:800;cursor:pointer;margin-top:14px;width:100%}
table{width:100%;border-collapse:collapse;font-size:13px}td,th{text-align:left;padding:11px 6px;border-bottom:1px solid #293650}th{color:#9aa9c2;font-weight:600}.empty{text-align:center;color:#9aa9c2;padding:25px}
@media(max-width:700px){.cards{grid-template-columns:1fr}.value{font-size:23px}main{grid-template-columns:1fr}.wrap{padding:20px 14px}}
</style></head>
<body><div class="wrap">
<header><div><div class="logo">FAHRI <span>FINANCE</span></div><div class="muted">Dashboard keuangan pribadi</div></div><div class="muted" id="today"></div></header>
<h1>Ringkasan Keuangan</h1><div class="muted">Catat pemasukan dan pengeluaranmu dengan mudah.</div>
<section class="cards">
<div class="card"><small>Total Saldo</small><div class="value" id="balance">Rp0</div></div>
<div class="card"><small>Total Pemasukan</small><div class="value green" id="income">Rp0</div></div>
<div class="card"><small>Total Pengeluaran</small><div class="value red" id="expense">Rp0</div></div>
</section>
<main><section class="panel"><h2>Tambah Transaksi</h2>
<form id="form"><label>Jenis transaksi</label><select id="type"><option value="income">Pemasukan</option><option value="expense">Pengeluaran</option></select>
<label>Keterangan</label><input id="desc" placeholder="Contoh: Uang saku" required>
<label>Jumlah (Rupiah)</label><input id="amount" type="number" min="1" step="1" placeholder="Contoh: 50000" required>
<button type="submit">Simpan Transaksi</button></form></section>
<section class="panel"><h2>Riwayat Transaksi</h2><div style="overflow:auto"><table><thead><tr><th>Keterangan</th><th>Jenis</th><th>Jumlah</th></tr></thead><tbody id="rows"><tr><td colspan="3" class="empty">Belum ada transaksi</td></tr></tbody></table></div><button id="clear" style="background:#34425e">Hapus Semua Data</button></section></main>
<p class="muted" style="font-size:12px;margin-top:20px">Data tersimpan di browser/perangkat ini. Pengunjung lain tidak otomatis melihat data transaksi kamu.</p>
</div>
<script>
const key='fahri-finance-transactions';let data=JSON.parse(localStorage.getItem(key)||'[]');
const rupiah=n=>new Intl.NumberFormat('id-ID',{style:'currency',currency:'IDR',maximumFractionDigits:0}).format(n);
function render(){let inc=data.filter(x=>x.type==='income').reduce((a,x)=>a+x.amount,0),out=data.filter(x=>x.type==='expense').reduce((a,x)=>a+x.amount,0);
document.getElementById('balance').textContent=rupiah(inc-out);document.getElementById('income').textContent=rupiah(inc);document.getElementById('expense').textContent=rupiah(out);
let rows=document.getElementById('rows');rows.innerHTML='';if(!data.length){rows.innerHTML='<tr><td colspan="3" class="empty">Belum ada transaksi</td></tr>';return}
[...data].reverse().forEach(x=>{let tr=document.createElement('tr');let a=document.createElement('td'),b=document.createElement('td'),c=document.createElement('td');a.textContent=x.desc;b.textContent=x.type==='income'?'Masuk':'Keluar';b.className=x.type==='income'?'green':'red';c.textContent=(x.type==='income'?'+':'−')+rupiah(x.amount);c.className=b.className;tr.append(a,b,c);rows.append(tr)})}
document.getElementById('form').addEventListener('submit',e=>{e.preventDefault();let desc=document.getElementById('desc').value.trim(),amount=Number(document.getElementById('amount').value);if(!desc||amount<=0)return;data.push({desc,amount,type:document.getElementById('type').value});localStorage.setItem(key,JSON.stringify(data));e.target.reset();render()});
document.getElementById('clear').addEventListener('click',()=>{if(confirm('Hapus semua transaksi di perangkat ini?')){data=[];localStorage.removeItem(key);render()}});
document.getElementById('today').textContent=new Date().toLocaleDateString('id-ID',{weekday:'long',day:'numeric',month:'long',year:'numeric'});render();
</script></body></html>