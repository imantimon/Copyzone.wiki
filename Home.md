Welcome to the Copyzone wiki!<!doctype html>

<html lang="fa" dir="rtl">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>CopyZone — تعمیر و فروش پرینتر</title>
  <meta name="description" content="CopyZone — تعمیر، فروش و سرویس پرینتر و کپی لیزری" />
  <style>
    :root{
      --bg:#ffffff;
      --surface:#f7fbff;
      --text:#0b2340;
      --primary:#2a6f9e; /* نیلی */
      --accent:#e9f5ff;
      --muted:#6b7680;
    }
    [data-theme='dark']{
      --bg:#0b0f12;
      --surface:#07111a;
      --text:#e6eef6;
      --primary:#0f3550; /* مشکی-نیلی */
      --accent:#061821;
      --muted:#9fb0c3;
    }*{box-sizing:border-box}
body{font-family: 'Segoe UI', Tahoma, Arial, sans-serif;background:var(--bg);color:var(--text);margin:0;line-height:1.45}
.container{max-width:1100px;margin:28px auto;padding:20px}
header{display:flex;align-items:center;justify-content:space-between;gap:12px}
.brand{display:flex;align-items:center;gap:12px}
.logo{width:56px;height:56px;border-radius:10px;background:linear-gradient(135deg,var(--primary),#66a3d6);display:flex;align-items:center;justify-content:center;color:white;font-weight:700;font-size:18px}
h1{margin:0;font-size:20px}
p.lead{margin:6px 0 0;color:var(--muted)}

nav{display:flex;gap:8px}
.btn{background:var(--primary);color:#fff;padding:8px 12px;border-radius:10px;border:0;cursor:pointer}
.ghost{background:transparent;border:1px solid rgba(0,0,0,0.06);padding:8px 12px;border-radius:10px}

main{display:grid;grid-template-columns:1fr 340px;gap:20px;margin-top:20px}
.card{background:var(--surface);padding:18px;border-radius:14px;box-shadow:0 6px 20px rgba(10,20,30,0.03)}

.services{display:grid;grid-template-columns:repeat(2,1fr);gap:12px}
.service{padding:12px;border-radius:10px;background:linear-gradient(180deg,rgba(255,255,255,0.02),transparent);border:1px solid rgba(0,0,0,0.03)}
label.small{display:block;font-size:13px;color:var(--muted);margin-bottom:6px}

form.order{display:flex;flex-direction:column;gap:10px}
input,select,textarea{padding:10px;border-radius:10px;border:1px solid rgba(0,0,0,0.08);background:transparent;color:var(--text)}
textarea{min-height:80px}
footer{margin-top:26px;text-align:center;color:var(--muted);font-size:13px}

.contacts{display:flex;flex-direction:column;gap:8px}
.contact-row{display:flex;align-items:center;gap:8px}
.social{display:flex;gap:8px}

/* edit mode badge */
.editbar{position:fixed;left:18px;bottom:18px;display:flex;gap:8px;z-index:120}
.small-btn{padding:8px 10px;border-radius:10px;border:0;cursor:pointer}

/* responsive */
@media (max-width:900px){main{grid-template-columns:1fr} .logo{width:48px;height:48px}}

/* helper classes for editable outlines */
.editing [contenteditable='true']{outline:2px dashed rgba(100,160,220,0.4);padding:4px;border-radius:6px}

  </style>
</head>
<body>
  <!--
    فایل سایت CopyZone — تک فایل HTML
    امکانات:
     - تم اصلی نیلی/سفید و نایت مود مشکی-نیلی
     - دکمه 'ویرایش' (Edit) برای تغییر متن‌ها در مرورگر (contenteditable)
     - ذخیره تغییرات در مرورگر (localStorage) و امکان خروجی گرفتن HTML یا سفارش‌ها
     - فرم سفارش آنلاین با گزینه‌ها: نوع سرویس، مدل پرینتر، تحویل (مغازه/درگاه)
     - لینک اینستا، واتساپ، آدرس و تلفن در هدر/فوتر (قابل ویرایش)
    برای نصب: فایل را دانلود و داخل هاست یا فایل‌ سیستمت قرار بده و آدرسش رو باز کن.
  -->
  <div class="container" id="page">
    <header>
      <div class="brand">
        <div class="logo">CZ</div>
        <div>
          <h1 contenteditable="true" id="site-title">CopyZone — تعمیر و فروش پرینتر</h1>
          <p class="lead" contenteditable="true" id="site-tag">تعمیر، فروش و سرویس کارتریج و دستگاه کپی لیزری</p>
        </div>
      </div>
      <nav>
        <button class="btn" id="toggle-theme">نایت مود</button>
        <button class="btn" id="toggle-edit">ویرایش</button>
        <button class="ghost" id="export-html">خروجی HTML</button>
      </nav>
    </header><main>
  <section>
    <div class="card">
      <h2 contenteditable="true">خدمات ما</h2>
      <div class="services">
        <div class="service" contenteditable="true">تعمیر دستگاه پرینتر و کپی لیزری</div>
        <div class="service" contenteditable="true">فروش پرینتر و دستگاه کپی لیزری</div>
        <div class="service" contenteditable="true">سرویس و شارژ کارتریج</div>
        <div class="service" contenteditable="true">فروش کارتریج و لوازم جانبی</div>
      </div>

      <h3 style="margin-top:16px;">درباره ما</h3>
      <p contenteditable="true">CopyZone با بیش از ۱۰ سال تجربه در تعمیر و سرویس پرینترهای لیزری و شارژ کارتریج — آماده خدمت‌رسانی به شما مشتریان عزیز است.</p>

      <h3 style="margin-top:16px;">نمونه کار و عکس‌ها</h3>
      <p contenteditable="true">(اینجا می‌تونی عکس‌های تعمیرات و فروش رو بذاری — بعدا می‌تونم راهنمایی کنم که چطور گالری قابل آپدیت بذاری)</p>
    </div>

    <div class="card" style="margin-top:12px">
      <h3>نحوه سفارش آنلاین</h3>
      <ol>
        <li>فرم سفارش را پر کن.</li>
        <li>نوع تحویل را انتخاب کن — تحویل در مغازه یا درب منزل.</li>
        <li>ما تماس می‌گیریم و زمان و هزینه را هماهنگ می‌کنیم.</li>
      </ol>

      <h3 style="margin-top:8px">فرم سفارش</h3>
      <form class="order" id="order-form">
        <label class="small">نام و نام خانوادگی</label>
        <input type="text" id="o_name" placeholder="مثلا: ایمان" required />

        <label class="small">تلفن</label>
        <input type="text" id="o_phone" placeholder="09xx..." required />

        <label class="small">نوع سرویس</label>
        <select id="o_service">
          <option>تعمیر</option>
          <option>فروش</option>
          <option>شارژ کارتریج</option>
          <option>سرویس دوره‌ای</option>
        </select>

        <label class="small">نوع دستگاه / مدل</label>
        <input type="text" id="o_model" placeholder="مثلا: HP LaserJet Pro M404dn" />

        <label class="small">تحویل</label>
        <select id="o_delivery">
          <option>تحویل در مغازه</option>
          <option>در محل مشتری</option>
        </select>

        <label class="small">توضیحات</label>
        <textarea id="o_note" placeholder="اطلاعات اضافی"></textarea>

        <div style="display:flex;gap:8px;align-items:center">
          <button type="submit" class="btn">ارسال سفارش</button>
          <button type="button" class="ghost" id="download-orders">خروجی سفارش‌ها</button>
        </div>
        <div id="order-msg" style="color:var(--primary);font-weight:600;margin-top:8px"></div>
      </form>
    </div>

  </section>

  <aside>
    <div class="card">
      <h3 contenteditable="true">تماس با ما</h3>
      <div class="contacts">
        <div class="contact-row"><strong>تلفن:</strong> <span contenteditable="true" id="phone">+98 912 000 0000</span></div>
        <div class="contact-row"><strong>واتساپ:</strong> <a href="https://wa.me/989120000000" id="whatsapp" target="_blank">ارسال پیام</a></div>
        <div class="contact-row"><strong>اینستاگرام:</strong> <a href="https://instagram.com/yourshop" id="insta" target="_blank">@yourshop</a></div>
        <div class="contact-row"><strong>آدرس:</strong> <span contenteditable="true" id="addr">خیابان اصلی، پلاک ۱۲</span></div>
      </div>

      <div style="margin-top:12px">
        <h4 contenteditable="true">ساعات کاری</h4>
        <p contenteditable="true">شنبه تا پنج‌شنبه: ۹ صبح تا ۷ عصر — جمعه‌ها تعطیل</p>
      </div>
    </div>

    <div class="card" style="margin-top:12px">
      <h4>نقشه (آدرس)</h4>
      <p>در نسخه نهایی می‌توانم نقشه گوگل امبد کنم. الان فقط آدرس را ویرایش کن.</p>
    </div>

  </aside>
</main>

<footer class="container" style="max-width:1100px">
  <div class="card" style="text-align:center">
    <p contenteditable="true">© 2025 CopyZone — همه حقوق محفوظ است. طراحی شده برای نمایش سریع و ویرایش محلی.</p>
  </div>
</footer>

<div class="editbar">
  <button class="small-btn ghost" id="toggle-edit-bottom">فعال کردن ویرایش</button>
  <button class="small-btn ghost" id="save-local">ذخیره محلی</button>
  <button class="small-btn ghost" id="reset-local">بازنشانی</button>
</div>

  </div>  <script>
    // حالات اولیه
    const themeBtn = document.getElementById('toggle-theme');
    const editBtn = document.getElementById('toggle-edit');
    const editBtn2 = document.getElementById('toggle-edit-bottom');
    const exportBtn = document.getElementById('export-html');
    const saveLocalBtn = document.getElementById('save-local');
    const resetLocalBtn = document.getElementById('reset-local');

    // load theme from localStorage
    function applyTheme(t){
      if(t==='dark') document.documentElement.setAttribute('data-theme','dark');
      else document.documentElement.removeAttribute('data-theme');
      localStorage.setItem('cz_theme',t);
      themeBtn.textContent = t==='dark' ? 'نور (Light)' : 'نایت مود';
    }
    applyTheme(localStorage.getItem('cz_theme') || 'light');
    themeBtn.addEventListener('click',()=>{
      const cur = document.documentElement.getAttribute('data-theme')==='dark' ? 'light':'dark';
      applyTheme(cur);
    });

    // edit mode
    function setEdit(on){
      const page = document.getElementById('page');
      if(on){
        page.classList.add('editing');
        document.querySelectorAll('[contenteditable]').forEach(el=>el.setAttribute('contenteditable','true'));
        editBtn.textContent='خروج از ویرایش';
        editBtn2.textContent='خروج از ویرایش';
      }else{
        page.classList.remove('editing');
        document.querySelectorAll('[contenteditable]').forEach(el=>el.setAttribute('contenteditable','false'));
        editBtn.textContent='ویرایش';
        editBtn2.textContent='فعال کردن ویرایش';
      }
      localStorage.setItem('cz_edit_mode', on ? '1':'0');
    }
    // set default off
    setEdit(false);
    editBtn.addEventListener('click',()=> setEdit(!(document.getElementById('page').classList.contains('editing'))));
    editBtn2.addEventListener('click',()=> setEdit(!(document.getElementById('page').classList.contains('editing'))));

    // save and load content
    function saveContent(){
      const keys=['site-title','site-tag','phone','addr'];
      const data={};
      keys.forEach(k=>{
        const el=document.getElementById(k);
        if(el) data[k]=el.innerHTML;
      });
      // also save body HTML for full page restore
      data['full']=document.documentElement.outerHTML;
      localStorage.setItem('cz_saved', JSON.stringify(data));
      alert('تغییرات محلی ذخیره شد.');
    }
    saveLocalBtn.addEventListener('click',saveContent);

    resetLocalBtn.addEventListener('click',()=>{
      if(confirm('آیا مطمئنی می‌خوای تغییرات محلی پاک شه؟')){
        localStorage.removeItem('cz_saved');
        location.reload();
      }
    });

    // load saved content if exists (only basic fields to keep structure)
    (function loadSaved(){
      const s = localStorage.getItem('cz_saved');
      if(!s) return;
      try{
        const data=JSON.parse(s);
        ['site-title','site-tag','phone','addr'].forEach(k=>{if(data[k]) document.getElementById(k).innerHTML=data[k]});
      }catch(e){console.warn(e)}
    })();

    // export HTML
    exportBtn.addEventListener('click',()=>{
      const html = '<!doctype html>\n' + document.documentElement.outerHTML;
      const blob = new Blob([html],{type:'text/html;charset=utf-8'});
      const url = URL.createObjectURL(blob);
      const a = document.createElement('a');
      a.href = url; a.download = 'copyzone.html';
      document.body.appendChild(a); a.click(); a.remove();
      URL.revokeObjectURL(url);
    });

    // ORDER form handling: store orders in localStorage and show message
    const form = document.getElementById('order-form');
    const ordersKey = 'cz_orders';
    form.addEventListener('submit',e=>{
      e.preventDefault();
      const order = {
        time: new Date().toISOString(),
        name: document.getElementById('o_name').value,
        phone: document.getElementById('o_phone').value,
        service: document.getElementById('o_service').value,
        model: document.getElementById('o_model').value,
        delivery: document.getElementById('o_delivery').value,
        note: document.getElementById('o_note').value
      };
      const arr = JSON.parse(localStorage.getItem(ordersKey) || '[]');
      arr.push(order);
      localStorage.setItem(ordersKey, JSON.stringify(arr));
      document.getElementById('order-msg').textContent = 'سفارش شما ثبت شد؛ ما باهات تماس می‌گیریم.';
      form.reset();
    });

    // download orders as CSV
    document.getElementById('download-orders').addEventListener('click',()=>{
      const arr = JSON.parse(localStorage.getItem(ordersKey) || '[]');
      if(!arr.length){ alert('سفاری وجود نداره'); return }
      const header = ['time','name','phone','service','model','delivery','note'];
      const csv = [header.join(',')].concat(arr.map(o=>header.map(k=> '"'+(o[k]||'')+'"').join(','))).join('\n');
      const blob = new Blob([csv],{type:'text/csv;charset=utf-8'});
      const url = URL.createObjectURL(blob);
      const a = document.createElement('a'); a.href=url; a.download='copyzone_orders.csv'; document.body.appendChild(a); a.click(); a.remove(); URL.revokeObjectURL(url);
    });

    // make initial contenteditable=false so user doesn't accidentally edit
    document.querySelectorAll('[contenteditable]').forEach(el=>el.setAttribute('contenteditable','false'));

    // small UX: when user edits phone or insta links, update href
    const insta = document.getElementById('insta');
    const whatsapp = document.getElementById('whatsapp');
    function updateLinks(){
      const phoneText = document.getElementById('phone').innerText.trim().replace(/\s+/g,'');
      if(phoneText) whatsapp.href = 'https://wa.me/' + phoneText.replace(/^\+?/,'');
      // insta text -> href
      const atext = insta.innerText || insta.getAttribute('href');
      if(atext && atext.indexOf('http')===-1) insta.href = 'https://instagram.com/' + atext.replace('@','');
    }
    // observe changes to phone and insta
    const obs = new MutationObserver(updateLinks);
    obs.observe(document.getElementById('phone'),{childList:true,characterData:true,subtree:true});
    obs.observe(insta,{childList:true,characterData:true,subtree:true});

  </script></body>
</html>