[index_2.html](https://github.com/user-attachments/files/36251669/index_2.html)
<!DOCTYPE html>
<html lang="vi">
<head>
<meta charset="utf-8">
<title>Xé Bảng Tên – Bài Kiểm Tra Cuối Cùng</title>
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<script src="https://www.gstatic.com/firebasejs/10.12.2/firebase-app-compat.js"></script>
<script src="https://www.gstatic.com/firebasejs/10.12.2/firebase-database-compat.js"></script>
<style>
:root{--bg:#f6f3ee;--card:#fff;--tx:#1d1b18;--mu:#6d675e;--bd:#ddd6ca;--red:#d62b2b;--yl:#e8a800;--gr:#1f9d55;box-sizing:border-box;padding-top:env(safe-area-inset-top,0px);padding-bottom:env(safe-area-inset-bottom,0px)}
@media (prefers-color-scheme:dark){:root:not([data-theme="light"]){--bg:#141211;--card:#1f1c1a;--tx:#f3eee6;--mu:#a39b8f;--bd:#363029;--red:#ff4d4d;--yl:#ffc83d;--gr:#3fcf80}}
:root[data-theme="dark"]{--bg:#141211;--card:#1f1c1a;--tx:#f3eee6;--mu:#a39b8f;--bd:#363029;--red:#ff4d4d;--yl:#ffc83d;--gr:#3fcf80}
html{scroll-padding-top:env(safe-area-inset-top,0px)}
*{box-sizing:border-box}
body{margin:0;background:var(--bg);color:var(--tx);font-family:system-ui,-apple-system,"Segoe UI",Roboto,sans-serif;max-width:1240px;margin:auto;padding:14px}
h1{font-size:20px;margin:4px 0 2px}h2{font-size:15px;margin:0 0 8px}
.mu{color:var(--mu);font-size:13px}
.card{background:var(--card);border:1px solid var(--bd);border-radius:14px;padding:14px;margin:10px 0}
.banner{border-radius:14px;padding:14px;margin:10px 0;font-weight:700;text-align:center;font-size:17px}
.b-win{background:var(--yl);color:#1d1b18}.b-duel{background:var(--red);color:#fff}
button,select,input{font:inherit;color:var(--tx)}
button{background:var(--card);border:1px solid var(--bd);border-radius:10px;padding:7px 11px;cursor:pointer}
button:active{transform:scale(.96)}
.pri{background:var(--red);color:#fff;border-color:var(--red);font-weight:700}
.gr{background:var(--gr);color:#fff;border-color:var(--gr)}
input,select{background:var(--bg);border:1px solid var(--bd);border-radius:10px;padding:8px 10px}
.row{display:flex;gap:8px;flex-wrap:wrap;align-items:center}
.big{font-variant-numeric:tabular-nums;font-weight:800;font-size:64px;text-align:center;line-height:1.1;margin:6px 0}
.grid{display:grid;grid-template-columns:repeat(auto-fill,minmax(190px,1fr));gap:8px}
.p{display:flex;flex-direction:column;align-items:center;gap:4px;padding:10px 8px;border:1px solid var(--bd);border-radius:12px;background:var(--bg);text-align:center}
.t{font-variant-numeric:tabular-nums;font-weight:800;font-size:30px}
.low{color:var(--red)}.out{opacity:.45;text-decoration:line-through}
.acts{display:flex;gap:4px;flex-wrap:wrap;justify-content:center}.acts button{padding:4px 7px;font-size:12px}
.wheelbox{position:relative;width:220px;height:220px;margin:12px auto}
.wheel{width:100%;height:100%;border-radius:50%;border:4px solid var(--tx);background:conic-gradient(#e8a800 0 90deg,#d62b2b 90deg 180deg,#1f9d55 180deg 270deg,#3b6fd6 270deg 360deg);transition:transform 4s cubic-bezier(.1,.7,.1,1);position:relative}
.wheel span{position:absolute;left:50%;top:50%;font-weight:800;color:#fff;font-size:20px;transform-origin:0 0}
.pin{position:absolute;top:-12px;left:50%;transform:translateX(-50%);font-size:26px}
.tag{font-size:12px;padding:2px 8px;border-radius:99px;background:var(--bd)}
.item{background:var(--yl);color:#1d1b18;display:inline-block;margin:4px 4px 0 0}
</style>
</head>
<body>
<h1>💣 XÉ BẢNG TÊN 1: BÀI KIỂM TRA CUỐI CÙNG</h1>
<div class="mu" id="role">Đang kết nối…</div>
<div id="app"></div>
<script>
// ====== CẤU HÌNH (xem hướng dẫn trong README) ======
const FIREBASE_CONFIG={
  apiKey:"AIzaSyAInpVmtWLd88gBdZWiZg2cdAn06OPAxtM",
  authDomain:"running-soi-ss3.firebaseapp.com",
  databaseURL:"https://running-soi-ss3-default-rtdb.firebaseio.com",
  projectId:"running-soi-ss3",
  appId:"1:1072870628839:web:c8768e41bdf2b5049fb142"
};
const HOST_PIN="1234"; // mã PIN của BTC, hãy đổi
// ====================================================
const MIN=60000, TOTAL=90*MIN, START=30*MIN, ITEM_MS=15*MIN;
const ITEMS={cloak:{n:'🫥 Áo khoác tàng hình'},giant:{n:'🔲 Bảng tên khổng lồ'},gloves:{n:'🧤 Găng tay mèo'}};
const itemRem=()=>Math.max(0,ITEM_MS-gel());
const WHEEL=[0,5,10,-10]; // đổi tại đây nếu muốn (vd -5)
let db=null,user=null,isHost=false,players=[],game=null,me=null,spinning=false,confirmReset=false;
try{me=localStorage.getItem('me')}catch(e){}
const $=s=>document.querySelector(s);
const esc=s=>String(s).replace(/[&<>"']/g,c=>({'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;',"'":'&#39;'}[c]));
let offset=0;
const now=()=>Date.now()+offset;
const rem=p=>Math.max(0,p.ref?p.base-(now()-p.ref):p.base);
const gel=()=>!game?0:(game.ref?game.base+now()-game.ref:game.base||0);
const fmt=ms=>{const s=Math.ceil(ms/1000),m=Math.floor(s/60);return String(m).padStart(2,'0')+':'+String(s%60).padStart(2,'0')};
const alive=()=>players.filter(p=>!p.out);
const running=()=>!!(game&&game.ref);
const pdoc=id=>({update:p=>db.ref('players/'+id).update(p),set:p=>db.ref('players/'+id).set(p),delete:()=>db.ref('players/'+id).remove()});
const gdoc=()=>({set:o=>db.ref('game').set(o)});

function save(id,patch){return pdoc(id).update(patch).catch(e=>console.error(e))}
function adjust(p,delta,note){
  const cur=rem(p);let nb=Math.max(0,cur+delta*MIN);
  const patch={base:nb,ref:running()?now():null,last:note+' ('+(delta>0?'+':'')+delta+')'};
  if(nb<=0){patch.out=true}
  return save(p.id,patch);
}
function setGame(patch){return gdoc().set({...(game||{}),...patch}).catch(e=>console.error(e))}

function roleText(){
  $('#role').innerHTML=isHost?'Chế độ BTC (quản trò) · <button data-a="hostlogout">Thoát BTC</button>':'Chế độ người chơi · <button data-a="hostlogin">🔐 Đăng nhập BTC</button>';
}
async function init(){
  try{isHost=localStorage.getItem('host')==='1'}catch(e){}
  roleText();
  if(FIREBASE_CONFIG.apiKey.startsWith('DÁN')){$('#app').innerHTML='<div class="card">Chưa cấu hình Firebase. Hãy làm theo README rồi dán cấu hình vào đầu file này.</div>';return}
  try{firebase.initializeApp(FIREBASE_CONFIG);db=firebase.database()}catch(e){$('#app').innerHTML='<div class="card">Không kết nối được dữ liệu.</div>';return}
  db.ref('.info/serverTimeOffset').on('value',s=>{offset=s.val()||0});
  db.ref('players').on('value',s=>{const v=s.val()||{};players=Object.entries(v).map(([id,d])=>({id,...d}));render()},e=>console.error(e));
  db.ref('game').on('value',s=>{game=s.val();render()},e=>console.error(e));
  setInterval(tick,500);
}

function tick(){
  document.querySelectorAll('[data-t]').forEach(el=>{
    const p=players.find(x=>x.id===el.dataset.t);if(!p)return;
    const r=rem(p);el.textContent=hideTimes()?'⚔️':fmt(r);el.classList.toggle('low',r<5*MIN&&!p.out);
  });
  document.querySelectorAll('[data-it]').forEach(el=>{const r=itemRem();el.textContent=r>0?fmt(r):'hết hạn'});
  const g=$('#gt');if(g)g.textContent=fmt(Math.max(0,TOTAL-gel()));
  if(!isHost||!running())return;
  for(const p of alive()){if(rem(p)<=0&&!p.busy){p.busy=1;save(p.id,{out:true,base:0,ref:null,last:'Bom nổ 💥'})}}
  if(gel()>=TOTAL){endGame('time')}
  else if(players.length>1&&alive().length<=1){endGame('last')}
}
function endGame(why,winner){
  if(game&&game.over)return;
  const t=now();
  players.forEach(p=>{if(p.ref)save(p.id,{base:rem(p),ref:null})});
  let w=winner;
  if(why==='time'){w=[...alive()].sort((a,b)=>rem(b)-rem(a))[0]?.id}
  if(why==='last'){w=alive()[0]?.id}
  setGame({base:Math.min(TOTAL,gel()),ref:null,over:why,winner:w||null});
}
const hideTimes=()=>game&&!game.over&&running()&&alive().length===2;

function banner(){
  let h='';
  if(game&&game.over){
    const w=players.find(p=>p.id===game.winner);
    const why={keys:'tìm đủ 3 mảnh chìa khoá 🔑',last:'là người trụ lại cuối cùng',time:'có nhiều thời gian nhất sau 90 phút'}[game.over];
    h+=`<div class="banner b-win">🏆 ${w?esc(w.name):'—'} chiến thắng! (${why})</div>`;
  }else if(game&&running()&&alive().length===2){
    h+=`<div class="banner b-duel">⚔️ CHỈ CÒN 2 NGƯỜI: ĐỐI KHÁNG 1:1 – thời gian không còn quan trọng!</div>`;
  }
  return h;
}

function render(){
  if(!db)return;
  const st=!game?'Chưa bắt đầu':game.over?'Đã kết thúc':running()?'ĐANG CHẠY':'Tạm dừng';
  let h=banner();
  h+=`<div class="card"><div class="row" style="justify-content:space-between"><div><b>Trạng thái:</b> ${st}</div><div class="mu">Đồng hồ game còn lại: <b id="gt">${fmt(Math.max(0,TOTAL-gel()))}</b> / 90:00</div></div>`;
  if(isHost){
    h+=`<div class="row" style="margin-top:10px">
    ${running()?'<button data-a="pause">⏸ Tạm dừng</button>':'<button class="pri" data-a="start">▶ '+(game&&!game.over&&game.base?'Tiếp tục':'Bắt đầu game')+'</button>'}
    <button data-a="reset">${confirmReset?'Bấm lại để xoá tất cả':'↺ Reset game'}</button></div>`;
  }
  h+='</div>';
  h+= isHost?hostView():playerView();
  $('#app').innerHTML=h;tick();
}

function itemChips(p){
  return (p.items||[]).map(k=>ITEMS[k]?`<span class="tag item">${ITEMS[k].n} · <b data-it="1">${fmt(itemRem())}</b></span>`:'').join('');
}
function playerRows(host){
  const seeAll=host||!!(players.find(x=>x.id===me)||{}).intel;
  const list=[...players].sort((a,b)=>(a.out-b.out)||(seeAll?rem(b)-rem(a):a.name.localeCompare(b.name)));
  if(!list.length)return '<div class="mu">Chưa có người chơi nào.</div>';
  return '<div class="grid">'+list.map(p=>{const see=seeAll||p.id===me;return `<div class="p"><div><b class="${p.out?'out':''}">${esc(p.name)}</b> ${p.out?'<span class="tag">bị loại</span>':''}${p.intel&&see?' <span class="tag">🕵️ tình báo</span>':''}
   ${see?`<div class="mu">${[p.spins>0?'🎡 '+p.spins+' lượt quay':'',p.last?esc(p.last):''].filter(Boolean).join(' · ')}</div>${itemChips(p)}`:''}</div>
   ${see?`<div class="t ${p.out?'out':''}" data-t="${p.id}">${fmt(rem(p))}</div>`:'<div class="t mu">🔒</div>'}
   ${host?`<div class="acts" style="width:100%">
    <button data-a="adj" data-id="${p.id}" data-d="10">+10 xé</button>
    <button data-a="adj" data-id="${p.id}" data-d="5">+5</button>
    
    <button data-a="adj" data-id="${p.id}" data-d="-5">−5</button>
    <button data-a="adj" data-id="${p.id}" data-d="-10">−10</button>
    <button data-a="spin" data-id="${p.id}">🎡 Cấp lượt quay</button>
    
    
    <button data-a="out" data-id="${p.id}">${p.out?'Hồi sinh':'Loại'}</button>
    <button data-a="del" data-id="${p.id}">🗑</button></div>
    <div class="acts" style="width:100%">${Object.keys(ITEMS).map(k=>`<button data-a="item" data-k="${k}" data-id="${p.id}">${(p.items||[]).includes(k)?'✔ ':''}${ITEMS[k].n}</button>`).join('')}<button data-a="intel" data-id="${p.id}">${p.intel?'✔ ':''}🕵️ Tình báo nội bộ</button></div>`:''}</div>`}).join('')+'</div>';
}

function hostView(){
  return `<div class="card"><h2>Người chơi (${players.length})</h2>
   <div class="row" style="margin-bottom:8px"><input id="nn" placeholder="Tên người chơi" maxlength="30"><button class="gr" data-a="add">+ Thêm</button></div>
   ${playerRows(true)}</div>
   <div class="mu">Bấm "+10 xé" khi có ảnh xé bảng tên. Khi xác nhận mật thư đúng, bấm "Cấp lượt quay" để người chơi tự quay vòng quay. Bom nổ sẽ tự loại; game tự kết thúc khi còn 1 người hoặc hết 90 phút. Gửi link trang này cho người chơi.</div>`;
}

function playerView(){
  const mine=players.find(p=>p.id===me);
  let h='';
  if(!mine){
    h+=`<div class="card"><h2>Bạn là ai?</h2>`+(players.length?`<div class="row"><select id="who">${players.map(p=>`<option value="${p.id}">${esc(p.name)}</option>`).join('')}</select><button class="pri" data-a="iam">Vào game</button></div>`:'<div class="mu">BTC chưa thêm người chơi nào.</div>')+'</div>';
  }else{
    h+=`<div class="card"><div class="mu" style="text-align:center">${esc(mine.name)} ${mine.out?'· đã bị loại 💥':''}</div>
     <div class="big ${mine.out?'out':''}" data-t="${mine.id}">${fmt(rem(mine))}</div>
     <div class="mu" style="text-align:center">${mine.last?esc(mine.last):''}</div>
     <div style="text-align:center;margin-top:6px">${itemChips(mine)}</div>
     ${mine.intel?'<div class="mu" style="text-align:center;margin-top:6px">🕵️ Bạn có Tình báo nội bộ: xem được thời gian của mọi người ở bảng bên dưới</div>':''}
     <div class="row" style="justify-content:center;margin-top:10px">
     ${mine.spins>0&&!mine.out?`<button class="pri" data-a="dospin">🎡 Quay vòng quay (${mine.spins})</button>`:''}
     <button data-a="notme">Không phải tôi</button></div>
     <div class="wheelbox" ${mine.spins>0||spinning?'':'style="display:none"'} id="wb"><div class="pin">🔻</div>
     <div class="wheel" id="wh">${WHEEL.map((v,i)=>`<span style="transform:rotate(${i*90+45-90}deg) translate(40px,-10px)">${v>0?'+':''}${v}</span>`).join('')}</div></div></div>`;
  }
  h+=`<div class="card"><h2>Bảng xếp hạng</h2>${playerRows(false)}</div>`;
  return h;
}

async function doSpin(){
  const p=players.find(x=>x.id===me);if(!p||spinning||!(p.spins>0))return;
  spinning=true;
  const i=Math.floor(Math.random()*WHEEL.length),v=WHEEL[i];
  const wh=$('#wh');if(wh){wh.style.transform=`rotate(${360*5+(360-(i*90+45))}deg)`}
  await new Promise(r=>setTimeout(r,4200));
  const cur=rem(p);
  const nb=Math.max(0,cur+v*MIN);
  const patch={spins:(p.spins||1)-1,base:nb,ref:running()?now():null,last:'Vòng quay '+(v>0?'+':'')+v+' phút'};
  if(nb<=0)patch.out=true;
  await save(p.id,patch);
  spinning=false;
  alert_(`Kết quả: ${v>0?'+':''}${v} phút`);
}
function alert_(t){const d=document.createElement('div');d.className='banner b-win';d.textContent=t;$('#app').prepend(d);setTimeout(()=>d.remove(),4000)}

document.addEventListener('click',async e=>{
  const b=e.target.closest('[data-a]');if(!b||!db)return;
  const a=b.dataset.a,id=b.dataset.id,p=players.find(x=>x.id===id);
  if(a!=='reset')confirmReset=false;
  if(a==='hostlogin'){const pin=window.prompt('Nhập mã PIN của BTC');if(pin===HOST_PIN){isHost=true;try{localStorage.setItem('host','1')}catch(e){}roleText();render()}else if(pin!==null)window.alert('Sai mã PIN')}
  else if(a==='hostlogout'){isHost=false;try{localStorage.removeItem('host')}catch(e){}roleText();render()}
  else if(a==='iam'){me=$('#who').value;try{localStorage.setItem('me',me)}catch(e){}render()}
  else if(a==='notme'){me=null;try{localStorage.removeItem('me')}catch(e){}render()}
  else if(a==='dospin')doSpin();
  else if(!isHost)return;
  else if(a==='add'){const n=$('#nn').value.trim();if(n){const nid='p'+Math.random().toString(36).slice(2,9);await pdoc(nid).set({name:n,base:START,ref:running()?now():null,out:false,keys:0,spins:0,last:''})}}
  else if(a==='start'){
    if(!game||!game.base&&!game.over){players.forEach(q=>save(q.id,{base:START,ref:now(),out:false,keys:0,spins:0,last:''}));setGame({base:0,ref:now(),over:null,winner:null})}
    else{players.forEach(q=>{if(!q.out)save(q.id,{base:rem(q),ref:now()})});setGame({ref:now()})}
  }
  else if(a==='pause'){players.forEach(q=>{if(q.ref)save(q.id,{base:rem(q),ref:null})});setGame({base:gel(),ref:null})}
  else if(a==='reset'){
    if(!confirmReset){confirmReset=true;render();return}
    confirmReset=false;
    for(const q of players)await pdoc(q.id).set({name:q.name,base:START,ref:null,out:false,keys:0,spins:0,last:'',items:q.items||[],intel:!!q.intel});
    await gdoc().set({base:0,ref:null,over:null,winner:null});
  }
  else if(a==='adj'&&p){adjust(p,+b.dataset.d,b.dataset.d>0?'BTC cộng':'BTC trừ')}
  else if(a==='spin'&&p){save(id,{spins:(p.spins||0)+1,last:'Được cấp lượt quay 🎡'})}
  else if(a==='item'&&p){const k=b.dataset.k,it=p.items||[];save(id,{items:it.includes(k)?it.filter(x=>x!==k):[...it,k]})}
  else if(a==='intel'&&p){save(id,{intel:!p.intel,last:p.intel?'Hết Tình báo nội bộ':'Nhận Tình báo nội bộ 🕵️'})}
  else if(a==='out'&&p){save(id,p.out?{out:false,base:START/3,ref:running()?now():null,last:'Hồi sinh'}:{out:true,base:0,ref:null,last:'Bị loại'})}
  else if(a==='del'&&p){pdoc(id).delete()}
});
init();
</script>
</body>
</html>
