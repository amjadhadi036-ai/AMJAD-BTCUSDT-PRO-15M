<!doctype html>
<html lang="ur" dir="rtl">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1,maximum-scale=1">
<meta name="theme-color" content="#08111f">
<title>AMJAD BTCUSDT PRO 15M</title>
<style>
:root{--bg:#08111f;--panel:#101d30;--line:#233650;--txt:#eaf2ff;--muted:#9db0c9;--green:#19c784;--red:#ff5d6c;--gold:#f6c453;--blue:#56a7ff}
*{box-sizing:border-box}body{margin:0;background:linear-gradient(160deg,#08111f,#0b1728);color:var(--txt);font-family:system-ui,-apple-system,Segoe UI,sans-serif;padding:14px;max-width:900px;margin:auto}
header{text-align:center;padding:12px 4px 18px}h1{font-size:23px;margin:4px 0;color:#fff}header p{color:var(--muted);margin:5px 0;font-size:13px}
.pill{display:inline-block;border:1px solid #315071;border-radius:20px;padding:5px 12px;color:#9dccff;font-size:12px}
.grid{display:grid;grid-template-columns:repeat(2,minmax(0,1fr));gap:10px}.card{background:linear-gradient(145deg,#13233a,#0e1a2c);border:1px solid var(--line);border-radius:14px;padding:13px;margin-bottom:10px;min-width:0}
.wide{grid-column:1/-1}.label{font-size:12px;color:var(--muted);margin-bottom:7px}.value{font-size:19px;font-weight:750;overflow-wrap:anywhere}.small{font-size:12px;color:var(--muted);line-height:1.7}.signal{text-align:center;padding:20px 10px}.signal .value{font-size:30px}.green{color:var(--green)}.red{color:var(--red)}.gold{color:var(--gold)}.blue{color:var(--blue)}
h2{font-size:15px;margin:0 0 12px;color:#dceaff}.row{display:flex;justify-content:space-between;gap:10px;padding:7px 0;border-bottom:1px solid #203149;font-size:13px}.row:last-child{border:0}.row span:last-child{text-align:left;font-weight:650}
button{background:#1768bd;color:white;border:0;border-radius:10px;padding:11px 15px;font-weight:700;font-size:14px}button:active{opacity:.8}.actions{display:flex;gap:8px;flex-wrap:wrap;margin:12px 0}.status{font-size:12px;color:var(--muted);margin-top:8px}.bar{height:8px;background:#24364e;border-radius:10px;overflow:hidden;margin:8px 0}.bar i{display:block;height:100%;background:var(--green);width:50%}
.note{border-right:3px solid var(--gold);padding:8px 10px;background:#17243a;border-radius:7px;font-size:12px;line-height:1.8;color:#d4e1f3}
a{color:#80bdff}footer{text-align:center;color:var(--muted);font-size:11px;padding:16px}
@media(max-width:430px){body{padding:10px}.value{font-size:17px}.signal .value{font-size:27px}}
</style>
</head>
<body>
<header>
 <div class="pill">BINANCE USDT-M PERPETUAL · LIVE</div>
 <h1>AMJAD BTCUSDT PRO</h1>
 <p>15 منٹ سگنل سسٹم · اردو ورژن</p>
</header>
<div class="grid">
 <section class="card signal wide">
  <div class="label">حتمی ٹریڈ سگنل — صرف مکمل 15M کینڈل پر</div>
  <div id="signal" class="value gold">ڈیٹا لوڈ ہو رہا ہے…</div>
  <div id="signalReason" class="small">Binance Futures سے ڈیٹا حاصل کیا جا رہا ہے</div>
  <div class="status" id="candleStatus">اگلی اپ ڈیٹ کا انتظار…</div>
 </section>
 <section class="card"><div class="label">BTCUSDT قیمت</div><div id="price" class="value">—</div><div id="change" class="small">24 گھنٹے تبدیلی: —</div></section>
 <section class="card"><div class="label">15M رجحان</div><div id="trend" class="value">—</div><div id="momentum" class="small">مومینٹم: —</div></section>
 <section class="card"><div class="label">RSI (14)</div><div id="rsi" class="value">—</div><div class="small">70 سے اوپر مضبوط خرید / 30 سے نیچے مضبوط فروخت زون</div></section>
 <section class="card"><div class="label">EMA 9 / EMA 21</div><div id="ema" class="value">—</div><div id="emaState" class="small">—</div></section>
 <section class="card"><div class="label">MACD</div><div id="macd" class="value">—</div><div id="macdState" class="small">—</div></section>
 <section class="card"><div class="label">Bollinger Bands</div><div id="bb" class="value">—</div><div id="bbState" class="small">—</div></section>
 <section class="card"><div class="label">ATR (14)</div><div id="atr" class="value">—</div><div class="small">اسٹاپ لاس کی اتار چڑھاؤ بنیاد</div></section>
 <section class="card"><div class="label">آرڈر بک دباؤ</div><div id="book" class="value">—</div><div id="bookState" class="small">—</div></section>
 <section class="card"><div class="label">خرید / فروخت والیوم</div><div id="volume" class="value">—</div><div id="volumeState" class="small">—</div></section>
 <section class="card wide">
  <h2>ٹریڈ پلان</h2>
  <div class="row"><span>Entry</span><span id="entry">—</span></div>
  <div class="row"><span>Stop Loss</span><span id="sl">—</span></div>
  <div class="row"><span>Take Profit 1 (1R)</span><span id="tp1">—</span></div>
  <div class="row"><span>Take Profit 2 (2R)</span><span id="tp2">—</span></div>
  <div class="row"><span>Take Profit 3 (3R)</span><span id="tp3">—</span></div>
  <div class="row"><span>تخمینی پوزیشن سائز (BTC)</span><span id="qty">—</span></div>
  <div class="row"><span>رسک بجٹ</span><span>0.51 USDT (102 کا 0.5%)</span></div>
  <div class="row"><span>لیوریج / مارجن حد</span><span>5x / 85 USDT</span></div>
  <p class="small">یہ صرف حسابی تخمینہ ہے؛ فیس، فنڈنگ، سلپیج اور ایکسچینج کی کم از کم مقدار الگ اثر ڈال سکتی ہے۔</p>
 </section>
 <section class="card">
  <h2>گزشتہ دن کی سطحیں</h2>
  <div class="row"><span>Previous Day High</span><span id="pdHigh">—</span></div>
  <div class="row"><span>Previous Day Low</span><span id="pdLow">—</span></div>
  <div class="row"><span>Midpoint</span><span id="pdMid">—</span></div>
  <div class="small" id="pdPosition">قیمت کی پوزیشن: —</div>
 </section>
 <section class="card">
  <h2>مارکیٹ کنفرمیشن</h2>
  <div class="row"><span>لانگ کنفرمیشن</span><span id="longVotes">—</span></div>
  <div class="row"><span>شارٹ کنفرمیشن</span><span id="shortVotes">—</span></div>
  <div class="row"><span>ڈیٹا کی حالت</span><span id="dataState">—</span></div>
 </section>
 <section class="card wide">
  <h2>ادارہ جاتی ڈیٹا — ETF / BlackRock / Bloomberg</h2>
  <div class="note">اس ورژن میں جعلی ETF inflow/outflow یا Bloomberg Terminal ڈیٹا نہیں دکھایا جائے گا۔ BlackRock IBIT اور مجموعی Spot Bitcoin ETF flows کی تصدیق شدہ روزانہ معلومات کے لیے اصل عوامی ماخذ درکار ہے۔ Bloomberg Terminal ڈیٹا عموماً لائسنس کے تحت ہوتا ہے، اس لیے اسے مفت لائیو فیڈ ظاہر نہیں کیا جا سکتا۔</div>
  <div class="row"><span>BlackRock IBIT / ETF Flow</span><span class="gold">تصدیق شدہ فیڈ منسلک نہیں</span></div>
  <div class="row"><span>Institutional / Bloomberg-style</span><span class="gold">مکمل ڈیٹا دستیاب نہیں</span></div>
  <div class="small">مفید ماخذ: <a href="https://www.blackrock.com/us/individual/products/333011/ishares-bitcoin-trust-etf" target="_blank" rel="noopener">BlackRock IBIT</a> · <a href="https://farside.co.uk/btc/" target="_blank" rel="noopener">Farside ETF Flow Data</a></div>
 </section>
 <section class="card wide">
  <h2>سگنل کی منطق</h2>
  <p class="small">EMA 9/21، RSI، MACD، Bollinger Bands، والیوم اور Order Book کو ملا کر کنفرمیشن بنتی ہے۔ LONG/SHORT کے لیے کم از کم 5 میں سے 7 مضبوط پوائنٹس اور رجحان کی تائید ضروری ہے۔ متضاد یا کمزور ڈیٹا پر NO TRADE۔ سگنل مکمل 15 منٹ کینڈل بند ہونے پر ہی تبدیل ہوتا ہے۔</p>
  <div class="actions"><button id="refreshBtn">ابھی ڈیٹا ریفریش کریں</button><button id="soundBtn">آواز: بند</button></div>
  <div class="status" id="lastUpdate">آخری اپ ڈیٹ: —</div>
 </section>
</div>
<footer>AMJAD BTCUSDT PRO 15M · Signals only — خودکار آرڈر نہیں لگاتا۔</footer>
<script>
const API='https://fapi.binance.com';
let sound=false,lastClosed=0,lastSignal='NO TRADE',busy=false;
const $=id=>document.getElementById(id), fmt=n=>Number.isFinite(n)?n.toLocaleString('en-US',{maximumFractionDigits:2}):'—';
async function get(path){const r=await fetch(API+path,{cache:'no-store'});if(!r.ok)throw Error('Binance API '+r.status);return r.json()}
function ema(a,p){let k=2/(p+1),v=a[0];for(let i=1;i<a.length;i++)v=a[i]*k+v*(1-k);return v}
function rsi(a,p=14){let g=0,l=0;for(let i=a.length-p;i<a.length;i++){let d=a[i]-a[i-1];if(d>0)g+=d;else l-=d}if(l===0)return 100;return 100-100/(1+g/l)}
function atr(k,p=14){let s=0;for(let i=k.length-p;i<k.length;i++){let x=k[i],prev=k[i-1];s+=Math.max(x[2]-x[3],Math.abs(x[2]-prev[4]),Math.abs(x[3]-prev[4]))}return s/p}
function macd(a){let m=ema(a,12)-ema(a,26);let hist=m-(ema(a.slice(-35),9));return {m,hist}}
function boll(a){let x=a.slice(-20),mid=x.reduce((s,v)=>s+v,0)/20,sd=Math.sqrt(x.reduce((s,v)=>s+(v-mid)**2,0)/20);return {up:mid+2*sd,mid,low:mid-2*sd}}
function set(id,v){$(id).textContent=v}
function signalTone(s){$('signal').className='value '+(s==='LONG'?'green':s==='SHORT'?'red':'gold')}
async function update(){
 if(busy)return;busy=true;
 try{
  const [raw,ticker,depth]=await Promise.all([
   get('/fapi/v1/klines?symbol=BTCUSDT&interval=15m&limit=150'),
   get('/fapi/v1/ticker/24hr?symbol=BTCUSDT'),
   get('/fapi/v1/depth?symbol=BTCUSDT&limit=100')
  ]);
  const now=Date.now(),k=raw.map(x=>({t:x[0],o:+x[1],h:+x[2],l:+x[3],c:+x[4],v:+x[5],q:+x[7],tb:+x[9]}));
  const closed=k.filter(x=>x.t+900000<=now),cur=closed[closed.length-1],prev=closed[closed.length-2];
  if(closed.length<40)throw Error('کافی کینڈلز موصول نہیں ہوئیں');
  const c=closed.map(x=>x.c),e9=ema(c.slice(-80),9),e21=ema(c.slice(-100),21),rv=rsi(c),av=atr(closed),mc=macd(c),bb=boll(c);
  const price=+ticker.lastPrice,change=+ticker.priceChangePercent;
  const bids=depth.bids.reduce((s,x)=>s+(+x[0])*(+x[1]),0),asks=depth.asks.reduce((s,x)=>s+(+x[0])*(+x[1]),0),imb=(bids-asks)/(bids+asks||1);
  const buy=cur.tb, sell=Math.max(0,cur.v-buy),volRatio=cur.v/(closed.slice(-21,-1).reduce((s,x)=>s+x.v,0)/20||1);
  const up=e9>e21, down=e9<e21;
  let L=0,S=0,reasons=[];
  if(up)L++;if(down)S++;
  if(rv>52&&rv<72)L++;if(rv<48&&rv>28)S++;
  if(mc.hist>0)L++;if(mc.hist<0)S++;
  if(price>bb.mid)L++;if(price<bb.mid)S++;
  if(imb>0.08)L++;if(imb<-.08)S++;
  if(cur.c>cur.o&&volRatio>0.9)L++;if(cur.c<cur.o&&volRatio>0.9)S++;
  if(change>0.3)L++;if(change<-.3)S++;
  let sig='NO TRADE';
  if(L>=5&&up&&rv>50&&imb>-.02)sig='LONG';
  if(S>=5&&down&&rv<50&&imb<.02)sig='SHORT';
  const entry=cur.c,dist=Math.max(av*1.5,entry*.0008),risk=.51,qty=risk/dist,margin=qty*entry/5,allowed=margin<=85;
  if(!allowed)sig='NO TRADE';
  const sl=sig==='LONG'?entry-dist:sig==='SHORT'?entry+dist:null;
  const tp=(r)=>sig==='LONG'?entry+dist*r:sig==='SHORT'?entry-dist*r:null;
  set('price',fmt(price)+' USDT');set('change','24 گھنٹے تبدیلی: '+(change>=0?'+':'')+fmt(change)+'%');
  set('trend',up?'UPTREND':down?'DOWNTREND':'SIDEWAYS');$('trend').className='value '+(up?'green':down?'red':'gold');
  set('momentum',`RSI ${fmt(rv)} · MACD ${mc.hist>=0?'مثبت':'منفی'}`);
  set('rsi',fmt(rv));set('ema',fmt(e9)+' / '+fmt(e21));set('emaState',up?'EMA 9 اوپر — تیزی':'EMA 9 نیچے — مندی');
  set('macd',fmt(mc.hist));set('macdState',mc.hist>0?'مثبت مومینٹم':'منفی مومینٹم');
  set('bb',fmt(bb.low)+' — '+fmt(bb.up));set('bbState','درمیانی سطح: '+fmt(bb.mid));
  set('atr',fmt(av)+' USDT');set('book',(imb*100).toFixed(1)+'%');
  set('bookState',imb>.08?'خریدار غالب':imb<-.08?'فروخت کنندہ غالب':'آرڈر بک متوازن');
  set('volume',fmt(cur.v)+' BTC');set('volumeState',`خرید ${fmt(buy)} · فروخت ${fmt(sell)} · اوسط سے ${fmt(volRatio)}x`);
  const daily=await get('/fapi/v1/klines?symbol=BTCUSDT&interval=1d&limit=3');
  const pd=daily[daily.length-2],ph=+pd[2],pl=+pd[3],pm=(ph+pl)/2;
  set('pdHigh',fmt(ph));set('pdLow',fmt(pl));set('pdMid',fmt(pm));set('pdPosition',price>ph?'قیمت گزشتہ دن کی بلند سطح سے اوپر':price<pl?'قیمت گزشتہ دن کی کم سطح سے نیچے':price>pm?'Midpoint سے اوپر':'Midpoint سے نیچے');
  set('longVotes',L+'/7');set('shortVotes',S+'/7');set('dataState','Live · Binance');
  if(cur.t!==lastClosed){lastClosed=cur.t;lastSignal=sig;if(sound&&sig!=='NO TRADE'){try{let a=new AudioContext(),o=a.createOscillator(),g=a.createGain();o.connect(g);g.connect(a.destination);o.frequency.value=sig==='LONG'?880:440;g.gain.value=.07;o.start();o.stop(a.currentTime+.25)}catch(e){}}}
  signalTone(lastSignal);set('signal',lastSignal);
  set('signalReason',lastSignal==='LONG'?`لانگ: ${L}/7 کنفرمیشن، EMA رجحان اور RSI موافق`:lastSignal==='SHORT'?`شارٹ: ${S}/7 کنفرمیشن، EMA رجحان اور RSI موافق`:`NO TRADE — لانگ ${L}/7، شارٹ ${S}/7؛ مضبوط اتفاق موجود نہیں`);
  const activeDist=Math.max(av*1.5,entry*.0008), activeSL=lastSignal==='LONG'?entry-activeDist:lastSignal==='SHORT'?entry+activeDist:null;
  const activeTP=r=>lastSignal==='LONG'?entry+activeDist*r:lastSignal==='SHORT'?entry-activeDist*r:null;
  const activeQty=risk/activeDist;
  set('entry',lastSignal==='NO TRADE'?'—':fmt(entry));set('sl',activeSL?fmt(activeSL):'—');set('tp1',activeTP(1)?fmt(activeTP(1)):'—');set('tp2',activeTP(2)?fmt(activeTP(2)):'—');set('tp3',activeTP(3)?fmt(activeTP(3)):'—');set('qty',lastSignal==='NO TRADE'?'—':fmt(activeQty));
  set('candleStatus','آخری مکمل 15M کینڈل: '+new Date(cur.t+900000).toLocaleTimeString('ur-PK'));
  set('lastUpdate','آخری اپ ڈیٹ: '+new Date().toLocaleString('ur-PK'));
 }catch(e){set('signal','ڈیٹا دستیاب نہیں');$('signal').className='value gold';set('signalReason',e.message+' — انٹرنیٹ یا Binance API چیک کریں');set('dataState','API Error')}
 finally{busy=false}
}
$('refreshBtn').onclick=update;$('soundBtn').onclick=()=>{sound=!sound;set('soundBtn','آواز: '+(sound?'چالو':'بند'))};
update();setInterval(update,60000);
</script>
</body></html> AMJAD-BTCUSDT-PRO-15M
