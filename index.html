<!DOCTYPE html>
<html>
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Adify - Watch Ads, Earn</title>
<style>
*{box-sizing:border-box;font-family:Arial} body{margin:0;background:#0f172a;color:#fff;padding:16px}
.card{background:#1e293b;padding:20px;border-radius:16px;max-width:420px;margin:20px auto}
h1{text-align:center;color:#22c55e} h2{margin-top:0} input{width:100%;padding:13px;margin:8px 0;border-radius:10px;border:none;background:#334155;color:#fff}
button{width:100%;padding:14px;border:none;border-radius:10px;background:#22c55e;color:#000;font-weight:700;font-size:16px;margin-top:8px;cursor:pointer}
button.gray{background:#475569;color:#fff} button.gold{background:#facc15}
.link{text-align:center;color:#38bdf8;margin-top:12px;cursor:pointer}
.small{font-size:13px;color:#cbd5e1;text-align:center}
.hidden{display:none} .bal{font-size:36px;text-align:center;color:#facc15;margin:10px 0}
.adbox{background:#000;border-radius:12px;padding:20px;text-align:center;margin:12px 0;min-height:180px}
#timer{font-size:22px;color:#22c55e}
</style>
</head>
<body>
<h1>💰 ADIFY</h1>

<!-- AUTH -->
<div id="authCard" class="card">
  <h2 id="authTitle">Create Account</h2>
  <div id="regFields">
    <input id="regName" placeholder="Full Name">
    <input id="regWhatsapp" placeholder="WhatsApp Number e.g 0771234567">
  </div>
  <input id="email" type="email" placeholder="Email Address">
  <input id="password" type="password" placeholder="Password (6+ chars)">
  <button id="mainBtn" onclick="handleAuth()">Create Account & Send Verification Email</button>
  <div class="link" onclick="toggleAuth()" id="toggleText">Already have account? Login</div>
  <div class="link" onclick="forgot()">Forgot Password?</div>
  <p id="authMsg" class="small"></p>
</div>

<!-- VERIFY -->
<div id="verifyCard" class="card hidden">
  <h2>Verify Your Email 📧</h2>
  <p class="small">We sent a verification link to <b id="verifyEmail"></b>. Open your email and tap the link, then come back and tap below.</p>
  <button onclick="checkVerified()">I Have Verified - Check Now</button>
  <button class="gray" onclick="resendVerification()">Resend Verification Email</button>
  <button class="gray" onclick="logout()">Use Different Email</button>
  <p id="verifyMsg" class="small"></p>
</div>

<!-- DASHBOARD -->
<div id="dashCard" class="card hidden">
  <h2>Welcome, <span id="userName"></span> 👋</h2>
  <p class="small" id="userEmail"></p>
  <div class="bal"><span id="points">0</span> pts</div>
  <p class="small">100 pts = $1.00 | 10 pts per ad</p>
  <div class="adbox">
    <p>📺 ADVERTISEMENT</p>
    <p id="adText">Tap Watch Ad to start</p>
    <p id="timer"></p>
    <button id="watchBtn" class="gold" onclick="watchAd()">▶ Watch Ad (30s)</button>
  </div>
  <p class="small">Ads watched today: <span id="adsToday">0</span> / 50</p>
  <hr>
  <h3>Cash Out via EcoCash</h3>
  <input id="ecocashNum" placeholder="EcoCash Number e.g 0771234567">
  <input id="withdrawPts" type="number" placeholder="Points to withdraw (min 100)">
  <button onclick="requestWithdraw()">Request Withdrawal</button>
  <p id="dashMsg" class="small"></p>
  <button class="gray" onclick="logout()">Logout</button>
</div>

<script type="module">
import { initializeApp } from "https://www.gstatic.com/firebasejs/10.12.2/firebase-app.js";
import { getAuth, createUserWithEmailAndPassword, signInWithEmailAndPassword, sendEmailVerification, sendPasswordResetEmail, onAuthStateChanged, signOut } from "https://www.gstatic.com/firebasejs/10.12.2/firebase-auth.js";
import { getFirestore, doc, setDoc, getDoc, updateDoc, addDoc, collection } from "https://www.gstatic.com/firebasejs/10.12.2/firebase-firestore.js";

const firebaseConfig = {
  apiKey: "AIzaSyB4tAe8HO8gj_I2OBW98BtjsR2QSanlaLE",
  authDomain: "adify-8f904.firebaseapp.com",
  projectId: "adify-8f904",
  storageBucket: "adify-8f904.firebasestorage.app",
  messagingSenderId: "60855136140",
  appId: "1:60855136140:web:aedf4f2e3f8075be2f30a9",
  measurementId: "G-31C1PHS3SW"
};
const app = initializeApp(firebaseConfig);
const auth = getAuth(app);
const db = getFirestore(app);

let isLogin = false, currentUserData=null;
window.toggleAuth = () => {
  isLogin = !isLogin;
  document.getElementById('authTitle').innerText = isLogin ? "Login" : "Create Account";
  document.getElementById('regFields').style.display = isLogin ? "none" : "block";
  document.getElementById('mainBtn').innerText = isLogin ? "Login" : "Create Account & Send Verification Email";
  document.getElementById('toggleText').innerText = isLogin ? "New here? Create Account" : "Already have account? Login";
};
window.forgot = async () => {
  const em = document.getElementById('email').value;
  if(!em) return alert("Type your email first");
  await sendPasswordResetEmail(auth, em);
  alert("Reset link sent to " + em);
};
window.handleAuth = async () => {
  const email = document.getElementById('email').value.trim();
  const pass = document.getElementById('password').value;
  const msg = document.getElementById('authMsg');
  try{
    if(isLogin){
      const cred = await signInWithEmailAndPassword(auth, email, pass);
      if(!cred.user.emailVerified){ showVerify(); return; }
      msg.innerText="Login success!";
    } else {
      const name = document.getElementById('regName').value.trim();
      const wa = document.getElementById('regWhatsapp').value.trim();
      if(!name || !wa) return alert("Fill Name and WhatsApp");
      const cred = await createUserWithEmailAndPassword(auth, email, pass);
      await setDoc(doc(db,"users",cred.user.uid),{name, whatsapp:wa, email, points:0, adsToday:0, createdAt:new Date().toISOString()});
      await sendEmailVerification(cred.user);
      showVerify();
    }
  }catch(e){ msg.innerText = e.message; }
};
function showVerify(){
  document.getElementById('authCard').classList.add('hidden');
  document.getElementById('dashCard').classList.add('hidden');
  document.getElementById('verifyCard').classList.remove('hidden');
  document.getElementById('verifyEmail').innerText = auth.currentUser?.email || "";
}
window.checkVerified = async () => {
  await auth.currentUser.reload();
  if(auth.currentUser.emailVerified){ loadDashboard(); }
  else document.getElementById('verifyMsg').innerText="Not verified yet. Check your email (also Spam folder) and tap the link.";
};
window.resendVerification = async () => {
  await sendEmailVerification(auth.currentUser);
  alert("Verification email resent!");
};
window.logout = async () => { await signOut(auth); location.reload(); };

async function loadDashboard(){
  document.getElementById('authCard').classList.add('hidden');
  document.getElementById('verifyCard').classList.add('hidden');
  document.getElementById('dashCard').classList.remove('hidden');
  const snap = await getDoc(doc(db,"users",auth.currentUser.uid));
  currentUserData = snap.data();
  document.getElementById('userName').innerText = currentUserData.name;
  document.getElementById('userEmail').innerText = auth.currentUser.email + " • Verified ✓";
  document.getElementById('points').innerText = currentUserData.points;
  document.getElementById('adsToday').innerText = currentUserData.adsToday || 0;
  document.getElementById('ecocashNum').value = currentUserData.whatsapp || "";
}
onAuthStateChanged(auth, async (user)=>{
  if(user){
    if(!user.emailVerified){ showVerify(); }
    else { loadDashboard(); }
  }
});
const ads = ["🔥 Econet: New Data Bundles!", "🥤 Coca-Cola: Taste the Feeling", "🏦 Steward Bank: Open Account Today", "📱 TelOne: Fibre WiFi Deals"];
window.watchAd = () => {
  if((currentUserData?.adsToday||0) >= 50) return alert("Daily limit reached");
  const btn = document.getElementById('watchBtn'); btn.disabled=true;
  document.getElementById('adText').innerText = ads[Math.floor(Math.random()*ads.length)];
  let s=30; document.getElementById('timer').innerText = s+"s remaining...";
  const iv = setInterval(async ()=>{
    s--; document.getElementById('timer').innerText = s+"s remaining...";
    if(s<=0){
      clearInterval(iv);
      const newPts = (currentUserData.points||0)+10;
      const newAds = (currentUserData.adsToday||0)+1;
      await updateDoc(doc(db,"users",auth.currentUser.uid),{points:newPts, adsToday:newAds});
      currentUserData.points=newPts; currentUserData.adsToday=newAds;
      document.getElementById('points').innerText=newPts;
      document.getElementById('adsToday').innerText=newAds;
      document.getElementById('timer').innerText="✅ +10 pts added!";
      document.getElementById('adText').innerText="Ad finished!";
      btn.disabled=false;
    }
  },1000);
};
window.requestWithdraw = async () => {
  const pts = parseInt(document.getElementById('withdrawPts').value);
  const num = document.getElementById('ecocashNum').value;
  if(!pts || pts<100) return alert("Minimum 100 pts");
  if(pts > currentUserData.points) return alert("Not enough points");
  await addDoc(collection(db,"withdrawals"),{userId:auth.currentUser.uid, name:currentUserData.name, email:auth.currentUser.email, ecocash:num, points:pts, amount:pts/100, status:"pending", createdAt:new Date().toISOString()});
  await updateDoc(doc(db,"users",auth.currentUser.uid),{points: currentUserData.points - pts});
  currentUserData.points -= pts;
  document.getElementById('points').innerText = currentUserData.points;
  document.getElementById('dashMsg').innerText="✅ Withdrawal requested! You will get EcoCash soon.";
};
</script>
</body>
</html>
