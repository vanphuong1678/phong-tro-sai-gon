<!doctype html>
<html lang="vi">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<title>Phòng Trọ Sài Gòn</title>
<style>
:root{--green:#123d35;--gold:#e8bf76;--ink:#17231f;--muted:#66736d;--bg:#f4f7f5;--line:#e2e9e5}
*{box-sizing:border-box}body{margin:0;font-family:Arial,sans-serif;background:var(--bg);color:var(--ink)}
header{background:var(--green);color:white;padding:22px max(20px,calc((100% - 1100px)/2))}.brand{font-weight:800;letter-spacing:.7px;font-size:20px}.brand span{color:var(--gold)}
.hero{max-width:1100px;margin:0 auto;padding:28px 20px 24px}h1{font-size:clamp(27px,5vw,42px);margin:8px 0}.hero p{color:#d6e4dc;margin:0 0 22px}
.search{background:white;border-radius:16px;padding:16px;display:grid;grid-template-columns:2fr 1fr 1fr auto;gap:10px;box-shadow:0 8px 30px #0001}
input,select,button{font:inherit;border-radius:9px;padding:12px;border:1px solid var(--line);min-width:0}button{cursor:pointer;background:var(--green);color:white;border:0;font-weight:700}button.secondary{background:#edf3ef;color:var(--green)}button.danger{background:#a73535}
main{max-width:1100px;margin:26px auto;padding:0 20px}.topline{display:flex;justify-content:space-between;align-items:center;gap:12px;margin-bottom:15px}.topline h2{margin:0;font-size:22px}.count{color:var(--muted);font-size:14px}
.grid{display:grid;grid-template-columns:repeat(3,1fr);gap:16px}.room{background:white;border:1px solid var(--line);border-radius:15px;overflow:hidden}.photos{height:175px;background:linear-gradient(135deg,#d8e6df,#a8c5b5);display:flex;overflow-x:auto}.photos img{width:100%;height:100%;object-fit:cover;flex:0 0 100%}.photo-empty{width:100%;display:grid;place-items:center;color:#426454;font-size:42px}
.info{padding:15px}.tag{font-size:11px;font-weight:700;color:#176343;background:#e8f5ed;padding:6px 9px;border-radius:20px}.room h3{margin:12px 0 8px;font-size:17px}.meta{font-size:13px;color:var(--muted);line-height:1.7}.price{font-weight:800;color:#13804d;font-size:22px;margin:12px 0}.actions{display:flex;gap:8px}.actions a{flex:1;text-align:center;text-decoration:none;padding:11px 8px;border-radius:9px;background:var(--green);color:white;font-size:13px;font-weight:700}.actions a.zalo{background:#eaf2ff;color:#1764c0}
.empty{background:white;padding:30px;text-align:center;border-radius:14px;color:var(--muted);grid-column:1/-1}
footer{margin-top:45px;background:var(--green);color:white;padding:25px 20px;text-align:center}footer p{color:#d6e4dc;font-size:13px}
.admin{background:white;border:1px solid var(--line);padding:18px;border-radius:15px;margin:25px 0}.admin h2{margin-top:0}.admin-grid{display:grid;grid-template-columns:1fr 1fr;gap:10px}.admin small{color:var(--muted);display:block;margin-top:10px;line-height:1.5}.hidden{display:none!important}.admin-list{margin-top:12px}.admin-row{display:flex;justify-content:space-between;gap:10px;padding:10px 0;border-top:1px solid var(--line);align-items:center;font-size:14px}.admin-buttons{display:flex;gap:7px}.status{font-size:13px;color:var(--muted);margin:10px 0}.form-actions{display:flex;gap:8px;flex-wrap:wrap;margin-top:10px}
@media(max-width:760px){.search{grid-template-columns:1fr 1fr}.search input{grid-column:1/-1}.grid{grid-template-columns:1fr 1fr}}
@media(max-width:500px){.search{grid-template-columns:1fr}.search input{grid-column:auto}.grid{grid-template-columns:1fr}.photos{height:190px}.admin-grid{grid-template-columns:1fr}.topline{align-items:flex-start;flex-direction:column}}
</style>
</head>
<body>
<header><div class="brand">PHÒNG TRỌ <span>SÀI GÒN</span></div></header>
<section style="background:var(--green);color:white"><div class="hero">
<div style="color:var(--gold);font-weight:700;font-size:12px;letter-spacing:1.5px">KẾT NỐI PHÒNG TRỌ TP.HCM</div>
<h1>Tìm phòng trọ phù hợp<br>nhanh chóng, dễ dàng</h1>
<p>Xem thông tin phòng và liên hệ trực tiếp qua điện thoại hoặc Zalo.</p>
<div class="search">
<input id="keyword" placeholder="Tìm theo tên phòng hoặc khu vực..." oninput="render()">
<select id="district" onchange="render()"><option value="">Tất cả khu vực</option><option>Bình Thạnh</option><option>Gò Vấp</option><option>Thủ Đức</option><option>Tân Bình</option><option>Tân Phú</option><option>Quận 7</option><option>Quận 12</option><option>Bình Tân</option><option>Phú Nhuận</option><option>Quận 10</option><option>Quận 1</option></select>
<select id="budget" onchange="render()"><option value="">Tất cả mức giá</option><option value="under3">Dưới 3 triệu</option><option value="3to5">3–5 triệu</option><option value="over5">Trên 5 triệu</option></select>
<button onclick="clearFilters()">Xóa lọc</button>
</div></div></section>
<main>
<div class="topline"><h2>Phòng trọ đang tìm khách</h2><span class="count" id="count">Đang tải...</span></div>
<div class="grid" id="rooms"><div class="empty">Đang tải phòng trọ...</div></div>
<section class="admin">
<h2>Quản lý tin đăng</h2>
<p style="color:var(--muted);font-size:14px">Chỉ tài khoản quản trị Firebase mới được đăng, sửa và xóa tin.</p>
<div id="loginBox"><div class="admin-grid"><input id="adminEmail" type="email" autocomplete="username" placeholder="Email quản trị"><input id="adminPassword" type="password" autocomplete="current-password" placeholder="Mật khẩu"></div><div class="form-actions"><button id="loginBtn" onclick="login()">Đăng nhập</button></div></div>
<div id="adminPanel" class="hidden">
<div class="status" id="adminStatus"></div>
<div class="admin-grid" style="margin-top:14px">
<input id="roomName" placeholder="Tên phòng trọ">
<input id="roomPrice" type="text" inputmode="decimal" placeholder="Giá thuê (VD: 3500000 hoặc 3,5 triệu)" onblur="formatPriceInput()">
<select id="roomArea"><option>Gò Vấp</option><option>Bình Thạnh</option><option>Thủ Đức</option><option>Tân Bình</option><option>Tân Phú</option><option>Quận 7</option><option>Quận 12</option><option>Bình Tân</option><option>Phú Nhuận</option><option>Quận 10</option><option>Quận 1</option></select>
<input id="roomSize" placeholder="Diện tích (ví dụ 20 m²)">
<input id="roomFeatures" placeholder="Tiện nghi">
<label style="display:block;font-size:14px;color:#66736d;grid-column:1/-1">Chọn tối đa 5 ảnh<input id="roomImages" type="file" accept="image/*" multiple style="display:block;width:100%;margin-top:7px"></label>
</div>
<small>Ảnh được tự giảm dung lượng và lưu cùng tin trong Firestore. Để tránh vượt giới hạn, tổng ảnh mỗi tin được giới hạn khoảng 650 KB.</small>
<div class="form-actions"><button id="saveRoomBtn" onclick="saveRoom()">Thêm phòng</button><button class="secondary hidden" id="cancelEditBtn" onclick="cancelEdit()">Hủy sửa</button><button class="secondary" onclick="logout()">Đăng xuất</button></div>
<div class="admin-list" id="adminList"></div>
</div><div class="status" id="status"></div>
</section>
</main>
<footer><b>PHÒNG TRỌ SÀI GÒN</b><p>Liên hệ tư vấn và xem phòng</p><p>Hotline: 0907840367 · Zalo: 0907840367</p>© 2026 Phòng Trọ Sài Gòn</footer>
<script type="module">
import {initializeApp} from "https://www.gstatic.com/firebasejs/10.12.2/firebase-app.js";
import {getAuth,signInWithEmailAndPassword,onAuthStateChanged,signOut} from "https://www.gstatic.com/firebasejs/10.12.2/firebase-auth.js";
import {getFirestore,collection,addDoc,deleteDoc,doc,updateDoc,onSnapshot,query,orderBy} from "https://www.gstatic.com/firebasejs/10.12.2/firebase-firestore.js";
const firebaseConfig={apiKey:"AIzaSyAusRsxMSylK768e2JYOJJ6y7HMx0jrAxY",authDomain:"phong-tro-sai-gon.firebaseapp.com",projectId:"phong-tro-sai-gon",storageBucket:"phong-tro-sai-gon.firebasestorage.app",messagingSenderId:"953500475504",appId:"1:953500475504:web:6b30b7b9b6e649271754b5",measurementId:"G-HQ8RX64N8R"};
const app=initializeApp(firebaseConfig),auth=getAuth(app),db=getFirestore(app),roomsRef=collection(db,"rooms"),phone="0907840367";
const $=id=>document.getElementById(id);let rooms=[],user=null,editingId=null,unsubscribe=null;
const status=m=>$("status").textContent=m;
function esc(s){return String(s??"").replace(/[&<>"']/g,c=>({"&":"&amp;","<":"&lt;",">":"&gt;",'"':"&quot;","'":"&#39;"}[c]))}
function money(n){return (Number(n)/1e6).toLocaleString("vi-VN",{maximumFractionDigits:2})+" triệu/tháng"}
function parsePrice(v){let s=String(v??"").trim().toLowerCase().replace(/\s+/g,"").replace(/₫|đ|vnd|vnđ/g,"");if(!s)return NaN;let m=/(triệu|tr)$/.test(s),k=/(nghìn|ngàn|k)$/.test(s);s=s.replace(/triệu|tr|nghìn|ngàn|k/g,"");if(m||k){let n=Number(s.replace(",","."));return Number.isFinite(n)?n*(m?1e6:1e3):NaN}if(/^\d+[.,]\d{1,2}$/.test(s))return Number(s.replace(",","."))*1e6;let d=s.replace(/[.,]/g,"");return /^\d+$/.test(d)?Number(d):NaN}
window.formatPriceInput=()=>{let p=parsePrice($("roomPrice").value);if(Number.isFinite(p)&&p>0)$("roomPrice").value=Math.round(p).toLocaleString("vi-VN")};
window.clearFilters=()=>{["keyword","district","budget"].forEach(x=>$(x).value="");render()};
function render(){let kw=$("keyword").value.toLowerCase(),d=$("district").value,b=$("budget").value;let list=rooms.filter(r=>(!d||r.area===d)&&(!kw||(r.name+" "+r.area+" "+(r.features||"")).toLowerCase().includes(kw))&&(!b||(b==="under3"?r.price<3e6:b==="3to5"?r.price>=3e6&&r.price<=5e6:r.price>5e6)));$("count").textContent=list.length+" phòng phù hợp";$("rooms").innerHTML=list.length?list.map(r=>{let imgs=Array.isArray(r.images)?r.images:[];return `<article class="room"><div class="photos">${imgs.length?imgs.map(src=>`<img src="${src}" alt="Ảnh ${esc(r.name)}">`).join(""):'<div class="photo-empty">🏠</div>'}</div><div class="info"><span class="tag">ĐANG NHẬN KHÁCH</span><h3>${esc(r.name)}</h3><div class="meta">📍 ${esc(r.area)}, TP.HCM<br>📐 ${esc(r.size||"Chưa cập nhật")}<br>${esc(r.features||"Liên hệ để biết thêm")}</div><div class="price">${money(r.price)}</div><div class="actions"><a href="tel:${phone}">Gọi điện</a><a class="zalo" href="https://zalo.me/${phone}" target="_blank" rel="noopener">Nhắn Zalo</a></div></div></article>`}).join(""):'<div class="empty">Chưa tìm thấy phòng phù hợp.</div>'}
function adminList(){$("adminList").innerHTML=rooms.map(r=>`<div class="admin-row"><span><b>${esc(r.name)}</b><br>${esc(r.area)} · ${money(r.price)}</span><div class="admin-buttons"><button class="secondary" onclick="editRoom('${r.id}')">Sửa</button><button class="danger" onclick="removeRoom('${r.id}')">Xóa</button></div></div>`).join("")}
function watchRooms(){if(unsubscribe)unsubscribe();unsubscribe=onSnapshot(query(roomsRef,orderBy("createdAt","desc")),s=>{rooms=s.docs.map(d=>({id:d.id,...d.data()}));render();if(user)adminList()},e=>{console.error(e);status("Lỗi tải dữ liệu: "+e.message+" — kiểm tra Firestore Rules và collection rooms.")})}
window.login=async()=>{try{await signInWithEmailAndPassword(auth,$("adminEmail").value.trim(),$("adminPassword").value);$("adminPassword").value=""}catch(e){alert("Đăng nhập lỗi: "+e.message)}};
window.logout=()=>signOut(auth);
onAuthStateChanged(auth,u=>{user=u;if(u){$("loginBox").classList.add("hidden");$("adminPanel").classList.remove("hidden");$("adminStatus").textContent="Đã đăng nhập: "+u.email;adminList()}else{$("loginBox").classList.remove("hidden");$("adminPanel").classList.add("hidden")}});
async function compress(file){if(!file.type.startsWith("image/"))throw Error("Có tệp không phải hình ảnh.");let data=await new Promise((ok,no)=>{let r=new FileReader();r.onload=()=>ok(r.result);r.onerror=no;r.readAsDataURL(file)});let img=await new Promise((ok,no)=>{let i=new Image();i.onload=()=>ok(i);i.onerror=no;i.src=data});let c=document.createElement("canvas"),scale=Math.min(1,850/Math.max(img.width,img.height));c.width=Math.round(img.width*scale);c.height=Math.round(img.height*scale);c.getContext("2d").drawImage(img,0,0,c.width,c.height);let q=.55,out=c.toDataURL("image/jpeg",q);while(out.length>150000&&q>.25){q-=.07;out=c.toDataURL("image/jpeg",q)}return out}
async function selectedImages(){let fs=[...$("roomImages").files];if(fs.length>5)throw Error("Chỉ chọn tối đa 5 ảnh.");let a=[];for(let f of fs)a.push(await compress(f));if(a.reduce((n,x)=>n+x.length,0)>650000)throw Error("Tổng ảnh vẫn quá lớn. Hãy chọn ảnh ít hơn hoặc ảnh nhẹ hơn.");return a}
function resetForm(){["roomName","roomPrice","roomSize","roomFeatures","roomImages"].forEach(x=>$(x).value="");editingId=null;$("saveRoomBtn").textContent="Thêm phòng";$("cancelEditBtn").classList.add("hidden")}
window.cancelEdit=resetForm;
window.saveRoom=async()=>{if(!user){alert("Bạn cần đăng nhập.");return}let name=$("roomName").value.trim(),price=parsePrice($("roomPrice").value),area=$("roomArea").value;if(!name||!Number.isFinite(price)||price<100000){alert("Nhập tên phòng và giá thuê hợp lệ.");return}let btn=$("saveRoomBtn");btn.disabled=true;try{let pics=await selectedImages(),old=editingId?rooms.find(r=>r.id===editingId):null;let data={name,price:Math.round(price),area,size:$("roomSize").value.trim(),features:$("roomFeatures").value.trim(),images:pics.length?pics:(old?.images||[]),updatedAt:Date.now()};if(editingId){await updateDoc(doc(db,"rooms",editingId),data);status("Đã cập nhật tin.")}else{data.createdAt=Date.now();await addDoc(roomsRef,data);status("Đã đăng tin lên website.")}resetForm()}catch(e){console.error(e);alert("Không lưu được: "+e.message)}finally{btn.disabled=false}};
window.editRoom=id=>{let r=rooms.find(x=>x.id===id);if(!r)return;editingId=id;$("roomName").value=r.name||"";$("roomPrice").value=Number(r.price).toLocaleString("vi-VN");$("roomArea").value=r.area||"Gò Vấp";$("roomSize").value=r.size||"";$("roomFeatures").value=r.features||"";$("roomImages").value="";$("saveRoomBtn").textContent="Lưu chỉnh sửa";$("cancelEditBtn").classList.remove("hidden");window.scrollTo({top:$("roomName").getBoundingClientRect().top+window.scrollY-100,behavior:"smooth"})};
window.removeRoom=async id=>{if(user&&confirm("Xóa tin phòng này?"))try{await deleteDoc(doc(db,"rooms",id));status("Đã xóa tin.")}catch(e){alert("Không xóa được: "+e.message)}};
watchRooms();
</script>
</body></html>
