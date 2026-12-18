<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>OWINO SMART MTWAPA | Admin</title>
<style>
:root{--green:#173b2a;--dark:#10271b;--gold:#e8b84b;--cream:#f7f5ed;--ink:#1e2922;--muted:#68756d;--line:#e4e8e2;--white:#fff}
*{box-sizing:border-box}body{margin:0;background:var(--cream);color:var(--ink);font-family:Arial,sans-serif}
header{background:var(--dark);color:white;padding:20px 16px;border-bottom:4px solid var(--gold)}
.wrap{max-width:1050px;margin:auto}header h1{font-size:21px;margin:0 0 5px}header p{margin:0;color:#d8e2da;font-size:13px}
main{max-width:1050px;margin:22px auto;padding:0 14px}
.panel{background:white;border:1px solid var(--line);border-radius:15px;padding:18px;margin-bottom:16px;box-shadow:0 5px 20px #10271b0b}
h2{font-size:18px;margin:0 0 14px;color:var(--green)}
input,button,select{font:inherit;border-radius:9px;padding:12px;border:1px solid #ccd5ce;width:100%}
input{margin:6px 0 12px}button{background:var(--green);color:white;border:0;font-weight:700;cursor:pointer}
button.secondary{background:#edf2ee;color:var(--green);border:1px solid #d7e0d9}
button.gold{background:var(--gold);color:var(--dark)}
.actions{display:flex;gap:9px;flex-wrap:wrap}.actions button{width:auto}
#loginPanel{max-width:440px;margin:35px auto}
#message{font-size:13px;margin-top:10px;color:#a13c2e;white-space:pre-wrap}
#dashboard{display:none}
.stats{display:grid;grid-template-columns:repeat(3,1fr);gap:10px;margin-bottom:16px}
.stat{background:white;border:1px solid var(--line);border-radius:13px;padding:14px}
.stat small{color:var(--muted)}.stat strong{display:block;font-size:24px;margin-top:6px;color:var(--green)}
.order{border:1px solid var(--line);border-radius:13px;padding:15px;margin:12px 0;background:#fff}
.orderTop{display:flex;justify-content:space-between;gap:10px;flex-wrap:wrap}
.order h3{margin:0 0 6px;font-size:16px}
.meta{font-size:13px;color:var(--muted);line-height:1.6}
.items{background:#f7f9f6;border-radius:9px;padding:10px;margin:12px 0;font-size:14px;line-height:1.6}
.controls{display:grid;grid-template-columns:1fr 1fr;gap:10px}
.controls label{font-size:12px;color:var(--muted)}
.controls select{margin-top:5px;background:white}
.total{font-weight:700;color:var(--green);margin:8px 0}
.pill{display:inline-block;background:#f3e8c5;color:#634a0d;padding:5px 9px;border-radius:30px;font-size:11px;font-weight:bold}
.empty{text-align:center;color:var(--muted);padding:30px 10px}
.tabs{display:flex;gap:8px;flex-wrap:wrap;margin:14px 0}.tabs button{width:auto;flex:1;min-width:130px}.tabs button.active{background:var(--gold);color:var(--dark)}
.menuCard{border:1px solid var(--line);border-radius:12px;padding:13px;margin:10px 0;background:#fff}.menuGrid{display:grid;grid-template-columns:1fr 1fr;gap:9px}.menuGrid label{font-size:12px;color:var(--muted)}.menuGrid input,.menuGrid select{margin:4px 0 8px}.menuCard .actions{margin-top:8px}.available{display:flex;align-items:center;gap:8px;font-size:13px;margin:7px 0}.available input{width:auto;margin:0}@media(max-width:560px){.menuGrid{grid-template-columns:1fr}}
footer{text-align:center;color:var(--muted);font-size:12px;padding:20px}
@media(max-width:560px){.stats{grid-template-columns:1fr 1fr}.controls{grid-template-columns:1fr}.stat:last-child{grid-column:span 2}}
</style>
</head>
<body>
<header><div class="wrap"><h1>OWINO SMART MTWAPA</h1><p>Private order management dashboard</p></div></header>
<main>
<section class="panel" id="loginPanel">
<h2>Admin sign in</h2>
<p class="meta">Sign in using the email and password of the administrator account registered in Supabase.</p>
<form id="loginForm">
<label>Email address</label><input id="email" type="email" autocomplete="username" required placeholder="Admin email">
<label>Password</label><input id="password" type="password" autocomplete="current-password" required placeholder="Your password">
<button type="submit" id="loginBtn">Sign in securely</button>
</form>
<div id="message"></div>
</section>

<section id="dashboard">
<div class="panel">
<div class="actions" style="justify-content:space-between;align-items:center">
<div><h2 style="margin-bottom:4px">Admin dashboard</h2><div class="meta" id="signedInAs"></div></div>
<div class="actions"><button class="secondary" id="refreshBtn" type="button">Refresh</button><button class="gold" id="logoutBtn" type="button">Sign out</button></div>
</div>
</div>
<div class="tabs"><button type="button" class="active" id="ordersTab">Manage Orders</button><button type="button" class="secondary" id="menuTab">Manage Food Menu</button></div>
<div id="ordersSection">
<div class="stats">
<div class="stat"><small>Total orders loaded</small><strong id="totalCount">0</strong></div>
<div class="stat"><small>New orders</small><strong id="newCount">0</strong></div>
<div class="stat"><small>Preparing</small><strong id="prepCount">0</strong></div>
</div>
<div id="ordersList"><div class="empty">Loading orders…</div></div>
<div id="dashMessage" class="meta"></div>
</div>
<div id="menuSection" style="display:none">
  <div class="panel">
    <h2>Add a new food item</h2>
    <form id="addMenuForm">
      <div class="menuGrid">
        <label>Food name<input id="newName" required placeholder="e.g. Beef burger"></label>
        <label>Price (KSh)<input id="newPrice" type="number" min="0" step="1" required placeholder="e.g. 350"></label>
        <label>Category<input id="newCategory" required list="menuCategories" placeholder="e.g. Snacks"></label>
        <label>Food icon / emoji<input id="newIcon" value="🍽️" maxlength="8"></label>
      </div>
      <label class="meta">Description<input id="newDescription" placeholder="Short description (optional)"></label>
      <button type="submit" id="addMenuBtn">Add food to menu</button>
    </form>
    <div id="menuMessage" class="meta" style="margin-top:10px"></div>
    <datalist id="menuCategories"><option>Breakfast</option><option>Snacks</option><option>Rice & Pilau</option><option>Ugali & Traditional</option><option>Chicken</option><option>Beef & Fish</option><option>Vegetarian</option><option>Coastal & Specials</option></datalist>
  </div>
  <div class="panel"><div class="actions" style="justify-content:space-between;align-items:center"><h2 style="margin:0">Existing food items</h2><button type="button" class="secondary" id="refreshMenuBtn">Refresh menu</button></div><p class="meta">Edit the details, change the price, or switch availability off when a dish is sold out.</p><div id="menuList"><div class="empty">Loading menu…</div></div></div>
</div>
</section>
</main>
<footer>OWINO SMART MTWAPA • Admin access is protected by Supabase authentication and database policies.</footer>

<script src="https://cdn.jsdelivr.net/npm/@supabase/supabase-js@2"></script>
<script>
const SUPABASE_URL = "https://guufuyzcjaroxetixwzh.supabase.co";
const SUPABASE_PUBLISHABLE_KEY = "sb_publishable_8Qt8YtS4cWP1MovsD13z-g_V8odKbCZ";
const db = window.supabase.createClient(SUPABASE_URL, SUPABASE_PUBLISHABLE_KEY);

const loginPanel = document.getElementById("loginPanel");
const dashboard = document.getElementById("dashboard");
const message = document.getElementById("message");
const dashMessage = document.getElementById("dashMessage");
const list = document.getElementById("ordersList");
const menuList = document.getElementById("menuList");
const menuFormMessage = document.getElementById("menuFormMessage");

function safe(value){
  return String(value ?? "").replace(/[&<>"']/g, c => ({"&":"&amp;","<":"&lt;",">":"&gt;",'"':"&quot;","'":"&#39;"}[c]));
}
function kes(value){return "KSh " + Number(value || 0).toLocaleString("en-KE");}
function itemLines(items){
  if(!Array.isArray(items)) return safe(JSON.stringify(items || []));
  return items.map(item=>{
    const name = item.name || item.title || item.item || "Menu item";
    const qty = item.quantity ?? item.qty ?? 1;
    const price = item.price ?? item.unit_price;
    const line = item.line_total ?? item.total ?? (Number(price || 0) * Number(qty || 1));
    return `<div>${safe(name)} × ${safe(qty)}${price != null ? ` — ${kes(line)}` : ""}</div>`;
  }).join("");
}
function dateText(value){
  if(!value) return "Date not available";
  return new Date(value).toLocaleString("en-KE",{dateStyle:"medium",timeStyle:"short"});
}
function showLogin(text=""){
  loginPanel.style.display="block"; dashboard.style.display="none"; message.textContent=text;
}
function showDashboard(user){
  loginPanel.style.display="none"; dashboard.style.display="block";
  document.getElementById("signedInAs").textContent = "Signed in: " + (user.email || "administrator");
}
function showSection(which){
  const orders=which==="orders";
  document.getElementById("ordersSection").style.display=orders?"block":"none";
  document.getElementById("menuSection").style.display=orders?"none":"block";
  document.getElementById("ordersTab").classList.toggle("active",orders);
  document.getElementById("menuTab").classList.toggle("active",!orders);
  if(!orders) loadMenu();
}
async function loadMenu(){
  const menuList=document.getElementById("menuList");
  const menuMessage=document.getElementById("menuMessage");
  menuList.innerHTML='<div class="empty">Loading menu…</div>';
  const {data,error}=await db.from("owino_menu_items").select("*").order("sort_order",{ascending:true}).order("name",{ascending:true});
  if(error){menuList.innerHTML='<div class="empty">Could not load menu items.</div>';menuMessage.textContent=error.message;return;}
  menuMessage.textContent=`${(data||[]).length} food items loaded.`;
  if(!data || !data.length){menuList.innerHTML='<div class="empty">No menu items found. Add your first dish above.</div>';return;}
  menuList.innerHTML=data.map(item=>`<article class="menuCard" data-id="${safe(item.id)}">
    <div class="orderTop"><strong>${safe(item.icon||"🍽️")} ${safe(item.name)}</strong><span class="pill">${item.is_available?"AVAILABLE":"UNAVAILABLE"}</span></div>
    <div class="menuGrid">
      <label>Food name<input class="editName" value="${safe(item.name)}" required></label>
      <label>Price (KSh)<input class="editPrice" type="number" min="0" step="1" value="${safe(item.price_kes)}" required></label>
      <label>Category<input class="editCategory" list="menuCategories" value="${safe(item.category)}" required></label>
      <label>Icon / emoji<input class="editIcon" maxlength="8" value="${safe(item.icon||"🍽️")}"></label>
    </div>
    <label class="meta">Description<input class="editDescription" value="${safe(item.description||"")}"></label>
    <label class="available"><input class="editAvailable" type="checkbox" ${item.is_available?"checked":""}> Available for customers to order</label>
    <div class="actions"><button type="button" class="saveMenuBtn">Save changes</button><button type="button" class="secondary deleteMenuBtn">Delete item</button></div>
    <div class="meta menuSaveMessage" style="margin-top:7px"></div>
  </article>`).join("");
  menuList.querySelectorAll(".menuCard").forEach(card=>{
    card.querySelector(".saveMenuBtn").addEventListener("click",async()=>{
      const btn=card.querySelector(".saveMenuBtn"), note=card.querySelector(".menuSaveMessage");
      const name=card.querySelector(".editName").value.trim();
      const category=card.querySelector(".editCategory").value.trim();
      const price_kes=Number(card.querySelector(".editPrice").value);
      if(!name||!category||!Number.isFinite(price_kes)||price_kes<0){note.textContent="Enter a food name, category and valid price.";return;}
      btn.disabled=true;btn.textContent="Saving…";
      const changes={name,category,price_kes,icon:card.querySelector(".editIcon").value.trim()||"🍽️",description:card.querySelector(".editDescription").value.trim(),is_available:card.querySelector(".editAvailable").checked,updated_at:new Date().toISOString()};
      const {error}=await db.from("owino_menu_items").update(changes).eq("id",card.dataset.id);
      note.textContent=error?"Save failed: "+error.message:"Changes saved successfully.";
      btn.disabled=false;btn.textContent="Save changes";
      if(!error) await loadMenu();
    });
    card.querySelector(".deleteMenuBtn").addEventListener("click",async()=>{
      if(!confirm("Delete this food item permanently?"))return;
      const btn=card.querySelector(".deleteMenuBtn"),note=card.querySelector(".menuSaveMessage");btn.disabled=true;btn.textContent="Deleting…";
      const {error}=await db.from("owino_menu_items").delete().eq("id",card.dataset.id);
      if(error){note.textContent="Delete failed: "+error.message;btn.disabled=false;btn.textContent="Delete item";}else{await loadMenu();}
    });
  });
}
async function loadOrders(){
  list.innerHTML='<div class="empty">Loading orders…</div>';
  dashMessage.textContent="";
  const {data,error}=await db.from("owino_orders").select("*").order("created_at",{ascending:false});
  if(error){
    list.innerHTML='<div class="empty">Could not load orders.</div>';
    dashMessage.textContent=error.message;
    return;
  }
  const orders=data || [];
  document.getElementById("totalCount").textContent=orders.length;
  document.getElementById("newCount").textContent=orders.filter(o=>o.status==="new").length;
  document.getElementById("prepCount").textContent=orders.filter(o=>o.status==="preparing").length;
  if(!orders.length){list.innerHTML='<div class="panel empty">No orders have been saved yet.</div>';return;}
  list.innerHTML=orders.map(o=>`
    <article class="order" data-id="${safe(o.id)}">
      <div class="orderTop">
        <div><h3>${safe(o.customer_name || "Customer")}</h3><div class="meta">${safe(o.customer_phone || "No phone")} • ${safe(o.order_type || "Order")}</div></div>
        <span class="pill">${safe((o.status || "new").toUpperCase())}</span>
      </div>
      <div class="meta">Received: ${safe(dateText(o.created_at))}</div>
      ${o.delivery_address ? `<div class="meta">Address: ${safe(o.delivery_address)}</div>` : ""}
      <div class="items">${itemLines(o.items)}</div>
      <div class="total">Food subtotal: ${kes(o.subtotal_kes)}<br>Delivery fee: ${kes(o.delivery_fee_kes)}<br>Order total: ${kes(Number(o.subtotal_kes||0)+Number(o.delivery_fee_kes||0))}</div>
      <div class="meta">Payment method: ${safe(o.payment_method || "Not specified")} • Payment: ${safe(o.payment_status || "unconfirmed")}</div>
      ${o.notes ? `<div class="meta">Customer notes: ${safe(o.notes)}</div>` : ""}
      <div class="controls">
        <label>Order status
          <select class="statusSelect">
            ${["new","preparing","ready","delivered","cancelled"].map(s=>`<option value="${s}" ${o.status===s?"selected":""}>${s.charAt(0).toUpperCase()+s.slice(1)}</option>`).join("")}
          </select>
        </label>
        <label>Payment status
          <select class="paymentSelect">
            ${["unconfirmed","pending","paid","failed","refunded"].map(s=>`<option value="${s}" ${o.payment_status===s?"selected":""}>${s.charAt(0).toUpperCase()+s.slice(1)}</option>`).join("")}
          </select>
        </label>
      </div>
      <button type="button" class="saveBtn" style="margin-top:10px">Save order update</button>
      <div class="meta saveMessage" style="margin-top:7px"></div>
    </article>`).join("");

  list.querySelectorAll(".order").forEach(card=>{
    card.querySelector(".saveBtn").addEventListener("click",async()=>{
      const btn=card.querySelector(".saveBtn");
      const note=card.querySelector(".saveMessage");
      btn.disabled=true;btn.textContent="Saving…";note.textContent="";
      const id=card.dataset.id;
      const status=card.querySelector(".statusSelect").value;
      const payment_status=card.querySelector(".paymentSelect").value;
      const {error}=await db.from("owino_orders").update({status,payment_status}).eq("id",id);
      if(error){note.textContent="Update failed: "+error.message;}
      else{note.textContent="Order updated successfully.";card.querySelector(".pill").textContent=status.toUpperCase();}
      btn.disabled=false;btn.textContent="Save order update";
      if(!error) await loadStatsOnly();
    });
  });
}

async function loadMenu(){
  menuList.innerHTML='<div class="empty">Loading menu…</div>';
  const {data,error}=await db.from("owino_menu_items").select("*").order("sort_order",{ascending:true}).order("name",{ascending:true});
  if(error){menuList.textContent="Could not load menu: "+error.message;return;}
  if(!data || !data.length){menuList.innerHTML='<div class="empty">No food items yet. Add one above.</div>';return;}
  menuList.innerHTML=data.map(x=>`
    <article class="order menuItem" data-id="${safe(x.id)}">
      <h3>${safe(x.icon||"🍽️")} ${safe(x.name)} — ${kes(x.price_kes)}</h3>
      <div class="meta">${safe(x.category)} • ${x.is_available?"Available":"Hidden"}</div>
      <label>Food name<input class="mName" value="${safe(x.name)}"></label>
      <label>Category<select class="mCategory">${["Breakfast","Snacks","Rice & Pilau","Ugali & Traditional","Chicken","Beef & Fish","Vegetarian","Coastal & Specials","Drinks"].map(c=>`<option ${x.category===c?"selected":""}>${safe(c)}</option>`).join("")}</select></label>
      <label>Price (KSh)<input class="mPrice" type="number" min="0" step="1" value="${Number(x.price_kes||0)}"></label>
      <label>Emoji<input class="mIcon" value="${safe(x.icon||"🍽️")}"></label>
      <label>Description<input class="mDesc" value="${safe(x.description||"")}"></label>
      <div class="actions">
        <button type="button" class="mSave">Save edits</button>
        <button type="button" class="secondary mToggle">${x.is_available?"Hide item":"Show item"}</button>
        <button type="button" class="secondary mDelete">Delete</button>
      </div><div class="meta mNote"></div>
    </article>`).join("");
  menuList.querySelectorAll(".menuItem").forEach(card=>{
    const id=card.dataset.id, note=card.querySelector(".mNote");
    card.querySelector(".mSave").onclick=async()=>{
      const b=card.querySelector(".mSave");b.disabled=true;note.textContent="Saving…";
      const price_kes=Number(card.querySelector(".mPrice").value);
      const name=card.querySelector(".mName").value.trim();
      if(!name||!Number.isFinite(price_kes)||price_kes<0){note.textContent="Enter a valid name and price.";b.disabled=false;return;}
      const {error}=await db.from("owino_menu_items").update({
        name,category:card.querySelector(".mCategory").value,price_kes,
        icon:card.querySelector(".mIcon").value.trim()||"🍽️",
        description:card.querySelector(".mDesc").value.trim(),updated_at:new Date().toISOString()
      }).eq("id",id);
      if(error){note.textContent="Save failed: "+error.message;b.disabled=false;}else await loadMenu();
    };
    card.querySelector(".mToggle").onclick=async()=>{
      const b=card.querySelector(".mToggle");b.disabled=true;
      const {error}=await db.from("owino_menu_items").update({is_available:b.textContent==="Show item",updated_at:new Date().toISOString()}).eq("id",id);
      if(error){note.textContent=error.message;b.disabled=false;}else await loadMenu();
    };
    card.querySelector(".mDelete").onclick=async()=>{
      if(!confirm("Permanently delete this food item?"))return;
      const b=card.querySelector(".mDelete");b.disabled=true;
      const {error}=await db.from("owino_menu_items").delete().eq("id",id);
      if(error){note.textContent="Delete failed: "+error.message;b.disabled=false;}else await loadMenu();
    };
  });
}
document.getElementById("menuForm").addEventListener("submit",async e=>{
  e.preventDefault();const b=document.getElementById("addFoodBtn");b.disabled=true;
  menuFormMessage.textContent="Adding food…";
  const row={name:foodName.value.trim(),category:foodCategory.value,price_kes:Number(foodPrice.value),icon:foodIcon.value.trim()||"🍽️",description:foodDescription.value.trim(),is_available:true};
  const {error}=await db.from("owino_menu_items").insert(row);
  if(error)menuFormMessage.textContent="Could not add: "+error.message;
  else{menuFormMessage.textContent="Food item added.";e.target.reset();foodIcon.value="🍽️";await loadMenu();}
  b.disabled=false;
});
document.getElementById("refreshMenuBtn").addEventListener("click",loadMenu);
document.querySelectorAll(".tabBtn").forEach(b=>b.addEventListener("click",()=>{
  const menu=b.dataset.tab==="menuTab";
  ordersTab.style.display=menu?"none":"block";menuTab.style.display=menu?"block":"none";
  document.querySelectorAll(".tabBtn").forEach(x=>x.classList.toggle("secondary",x!==b));
  if(menu)loadMenu();
}));

async function loadStatsOnly(){
  const {data,error}=await db.from("owino_orders").select("status");
  if(!error && data){
    document.getElementById("totalCount").textContent=data.length;
    document.getElementById("newCount").textContent=data.filter(o=>o.status==="new").length;
    document.getElementById("prepCount").textContent=data.filter(o=>o.status==="preparing").length;
  }
}
document.getElementById("loginForm").addEventListener("submit",async e=>{
  e.preventDefault();message.textContent="Signing in…";
  const email=document.getElementById("email").value.trim();
  const password=document.getElementById("password").value;
  const {data,error}=await db.auth.signInWithPassword({email,password});
  if(error){message.textContent=error.message;return;}
  showDashboard(data.user);await loadOrders();
});
document.getElementById("refreshBtn").addEventListener("click",loadOrders);
document.getElementById("ordersTab").addEventListener("click",()=>showSection("orders"));
document.getElementById("menuTab").addEventListener("click",()=>showSection("menu"));
document.getElementById("refreshMenuBtn").addEventListener("click",loadMenu);
document.getElementById("addMenuForm").addEventListener("submit",async e=>{
  e.preventDefault();const btn=document.getElementById("addMenuBtn"),note=document.getElementById("menuMessage");
  const name=document.getElementById("newName").value.trim(),category=document.getElementById("newCategory").value.trim(),price_kes=Number(document.getElementById("newPrice").value);
  if(!name||!category||!Number.isFinite(price_kes)||price_kes<0){note.textContent="Enter a food name, category and valid price.";return;}
  btn.disabled=true;btn.textContent="Adding…";
  const {error}=await db.from("owino_menu_items").insert([{name,category,price_kes,icon:document.getElementById("newIcon").value.trim()||"🍽️",description:document.getElementById("newDescription").value.trim(),is_available:true}]);
  if(error){note.textContent="Could not add item: "+error.message;}else{note.textContent="Food item added successfully.";e.target.reset();document.getElementById("newIcon").value="🍽️";await loadMenu();}
  btn.disabled=false;btn.textContent="Add food to menu";
});
document.getElementById("logoutBtn").addEventListener("click",async()=>{
  await db.auth.signOut();showLogin("You have signed out.");
});
(async()=>{
  const {data}=await db.auth.getSession();
  if(data.session){showDashboard(data.session.user);await loadOrders();}
})();
</script>
</body>
  </html>
