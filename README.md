# femme-boutique
<!DOCTYPE html>
<html lang="fr">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>Boutique Femme — Complet</title>
  <style>
    :root{--pink:#e91e63;--bg:#fbfbfb;--card:#fff;--muted:#666}
    *{box-sizing:border-box}
    body{margin:0;font-family:Inter, system-ui, -apple-system, "Segoe UI", Roboto, "Helvetica Neue", Arial;background:var(--bg);color:#222}
    header{background:linear-gradient(90deg,var(--pink),#ff6fa3);color:#fff;padding:14px 20px;display:flex;align-items:center;gap:16px}
    .logo{display:flex;align-items:center;gap:12px}
    .logo svg{width:48px;height:48px}
    nav{margin-left:auto;display:flex;gap:12px}
    nav a{color:#fff;text-decoration:none;font-weight:600}
    .container{max-width:1100px;margin:28px auto;padding:0 16px}

    /* Hero */
    .hero{background:#fff;border-radius:14px;padding:28px;display:flex;gap:20px;align-items:center;box-shadow:0 6px 20px rgba(0,0,0,0.06)}
    .hero .text h1{margin:0;font-size:28px}
    .hero .text p{margin:6px 0;color:var(--muted)}
    .hero img{width:220px;border-radius:12px;object-fit:cover}

    /* Grid products */
    .products{display:grid;grid-template-columns:repeat(auto-fill,minmax(220px,1fr));gap:18px;margin-top:20px}
    .card{background:var(--card);border-radius:12px;padding:12px;box-shadow:0 6px 18px rgba(0,0,0,0.05);display:flex;flex-direction:column}
    .card img{width:100%;height:160px;object-fit:cover;border-radius:8px}
    .card h3{margin:10px 0 6px;color:var(--pink)}
    .card p{margin:0;color:var(--muted)}
    .card .price{font-weight:700;margin-top:8px}
    .card .controls{display:flex;gap:8px;margin-top:auto;align-items:center}

    /* Cart */
    #cart-panel{position:fixed;right:18px;bottom:18px;width:320px;background:#fff;padding:12px;border-radius:12px;box-shadow:0 10px 30px rgba(0,0,0,0.12);z-index:60}
    #cart-panel h4{margin:0 0 10px}
    #cart-list{max-height:220px;overflow:auto;margin:0;padding:0;list-style:none}
    #cart-list li{display:flex;justify-content:space-between;padding:8px 0;border-bottom:1px solid #f0f0f0}
    .small{font-size:13px;color:var(--muted)}
    .qty-btn{border:1px solid #eee;padding:4px 8px;border-radius:6px;cursor:pointer;background:#fafafa}

    /* Admin */
    .admin-panel{background:#fff;padding:16px;border-radius:10px;box-shadow:0 8px 20px rgba(0,0,0,0.06)}
    .field{display:flex;gap:8px;margin-bottom:8px}
    .field input,.field select{flex:1;padding:8px;border:1px solid #e8e8e8;border-radius:6px}

    /* Footer / responsive */
    footer{margin-top:40px;padding:20px;text-align:center;color:var(--muted)}
    @media(max-width:800px){
      .hero{flex-direction:column;text-align:center}
      header{padding:12px}
      nav{display:none}
      #cart-panel{right:8px;width:92%}
    }

    /* badge */
    .badge{background:rgba(233,30,99,0.1);color:var(--pink);padding:6px 10px;border-radius:999px;font-weight:700}
  </style>
</head>
<body>
  <header>
    <div class="logo">
      <!-- Simple SVG logo -->
      <svg viewBox="0 0 64 64" fill="none" xmlns="http://www.w3.org/2000/svg">
        <rect width="64" height="64" rx="12" fill="white"/>
        <path d="M32 15c4 0 8 3 8 8s-4 8-8 8-8-3-8-8 4-8 8-8z" fill="#e91e63"/>
        <path d="M20 44c2-6 10-8 12-8s10 2 12 8" stroke="#ff6fa3" stroke-width="3" stroke-linecap="round" stroke-linejoin="round"/>
      </svg>
      <div style="line-height:1">
        <div style="font-weight:800">Boutique Femme</div>
        <div style="font-size:12px;opacity:0.9">Chic & Authentique</div>
      </div>
    </div>

    <nav>
      <a href="#home" onclick="navigate('#home')">Accueil</a>
      <a href="#boutique" onclick="navigate('#boutique')">Boutique</a>
      <a href="#about" onclick="navigate('#about')">À propos</a>
      <a href="#faq" onclick="navigate('#faq')">FAQ</a>
      <a href="#contact" onclick="navigate('#contact')">Contact</a>
      <a href="#admin" onclick="navigate('#admin')" style="background:rgba(255,255,255,0.12);padding:6px 10px;border-radius:8px">Admin</a>
    </nav>
  </header>

  <main class="container" id="app">
    <!-- Home -->
    <section id="home-section">
      <div class="hero">
        <div class="text">
          <h1>Produits soigneusement sélectionnés pour elle</h1>
          <p>Vêtements, accessoires, articles de cuisine et beauté — livraison rapide au Maroc.</p>
          <div style="margin-top:10px"><span class="badge">Livraison: Casablanca, Rabat, Marrakech</span></div>
        </div>
        <img src="https://source.unsplash.com/800x500/?women-fashion,market" alt="hero" />
      </div>

      <h2 style="margin-top:28px">Nos produits populaires</h2>
      <div id="products" class="products"></div>
    </section>

    <!-- About -->
    <section id="about-section" style="display:none">
      <div class="admin-panel">
        <h2>À propos de Boutique Femme</h2>
        <p class="small">Boutique Femme est une boutique en ligne créée pour offrir des produits de qualité pensée pour les femmes : mode, accessoires, cuisine et beauté — au meilleur prix.</p>
        <h3 style="margin-top:14px">Services</h3>
        <ul>
          <li>Livraison nationale</li>
          <li>Retours sous 7 jours</li>
          <li>Service client disponible 7/7</li>
        </ul>
      </div>
    </section>

    <!-- FAQ -->
    <section id="faq-section" style="display:none">
      <div class="admin-panel">
        <h2>Foire aux questions</h2>
        <h4>Quels moyens de paiement ?</h4>
        <p class="small">Carte bancaire (Stripe demo), PayPal (sandbox) — à intégrer côté serveur pour production.</p>
        <h4>Délais de livraison</h4>
        <p class="small">2–5 jours ouvrés selon la zone.</p>
        <h4>Politique de retour</h4>
        <p class="small">30 jours pour retourner un produit non utilisé.</p>
      </div>
    </section>

    <!-- Contact -->
    <section id="contact-section" style="display:none">
      <div class="admin-panel">
        <h2>Contact</h2>
        <p>Email: contact@boutiquefemme.ma</p>
        <p>Téléphone: +212 6 00 00 00 00</p>
        <h3>Formulaire</h3>
        <div style="max-width:500px">
          <div class="field"><input id="contact-name" placeholder="Nom"/></div>
          <div class="field"><input id="contact-email" placeholder="Email"/></div>
          <div class="field"><textarea id="contact-msg" placeholder="Message" style="width:100%;padding:8px;border-radius:6px;border:1px solid #eee"></textarea></div>
          <div class="field"><button onclick="sendContact()">Envoyer</button></div>
        </div>
      </div>
    </section>

    <!-- Admin -->
    <section id="admin-section" style="display:none">
      <div class="admin-panel">
        <h2>Administration</h2>
        <div id="admin-login">
          <div class="field"><input id="admin-user" placeholder="Utilisateur" value="admin"/></div>
          <div class="field"><input id="admin-pass" placeholder="Mot de passe" type="password"/></div>
          <div class="field"><button onclick="adminLogin()">Se connecter</button></div>
          <p class="small">(Mot de passe demo: <strong>admin123</strong>)</p>
        </div>

        <div id="admin-panel-ui" style="display:none">
          <h3>Gérer les produits</h3>
          <div class="field"><input id="p-title" placeholder="Titre"/></div>
          <div class="field"><input id="p-price" placeholder="Prix" type="number"/></div>
          <div class="field"><input id="p-img" placeholder="URL image"/></div>
          <div class="field"><select id="p-cat"><option value="vetements">Vêtements</option><option value="accessoires">Accessoires</option><option value="cuisine">Cuisine</option><option value="beaute">Beauté</option></select></div>
          <div class="field"><button onclick="addProductFromAdmin()">Ajouter / Mettre à jour</button></div>
          <h4>Produits existants</h4>
          <div id="admin-products-list"></div>
        </div>
      </div>
    </section>

  </main>

  <!-- Cart panel -->
  <div id="cart-panel">
    <h4>🛒 Panier</h4>
    <ul id="cart-list"></ul>
    <p class="small">Total: <strong><span id="cart-total">0</span> DH</strong></p>
    <div style="display:flex;gap:8px;margin-top:8px">
      <button onclick="checkout()">Payer (demo)</button>
      <button onclick="downloadInvoice()">Télécharger facture</button>
    </div>
  </div>

  <footer>
    © 2025 Boutique Femme — Design par ChatGPT. Livraison & retours disponibles.
  </footer>

  <script>
    /* ------- data layer (localStorage) ------- */
    const STORAGE_KEY = 'boutique_femme_products_v1';
    const CART_KEY = 'boutique_femme_cart_v1';

    // initial products if none
    const defaultProducts = [
      {id:1,title:'Robe Élégante',price:250,cat:'vetements',img:'https://source.unsplash.com/400x400/?dress'},
      {id:2,title:'Sac à main',price:180,cat:'accessoires',img:'https://source.unsplash.com/400x400/?handbag'},
      {id:3,title:'Set de casseroles',price:400,cat:'cuisine',img:'https://source.unsplash.com/400x400/?kitchen'},
      {id:4,title:'Kit maquillage',price:150,cat:'beaute',img:'https://source.unsplash.com/400x400/?cosmetics'}
    ];

    function loadProducts(){
      const raw = localStorage.getItem(STORAGE_KEY);
      if(!raw){localStorage.setItem(STORAGE_KEY,JSON.stringify(defaultProducts));return defaultProducts}
      try{return JSON.parse(raw)}catch(e){localStorage.setItem(STORAGE_KEY,JSON.stringify(defaultProducts));return defaultProducts}
    }

    function saveProducts(list){localStorage.setItem(STORAGE_KEY,JSON.stringify(list))}

    function loadCart(){
      const raw = localStorage.getItem(CART_KEY);
      if(!raw){localStorage.setItem(CART_KEY,JSON.stringify([]));return []}
      try{return JSON.parse(raw)}catch(e){localStorage.setItem(CART_KEY,JSON.stringify([]));return []}
    }

    function saveCart(cart){localStorage.setItem(CART_KEY,JSON.stringify(cart))}

    /* ------- render products ------- */
    function renderProducts(){
      const products = loadProducts();
      const wrap = document.getElementById('products');
      wrap.innerHTML = '';
      products.forEach(p=>{
        const el = document.createElement('div');el.className='card';
        el.innerHTML = `<img src="${p.img}" alt="${p.title}"/><h3>${p.title}</h3><p class="small">Cat: ${p.cat}</p><div class="price">${p.price} DH</div><div class="controls"><button onclick="addToCart(${p.id})">Ajouter</button></div>`;
        wrap.appendChild(el);
      });
      renderAdminList();
    }

    /* ------- cart logic ------- */
    function addToCart(id){
      const products = loadProducts();
      const p = products.find(x=>x.id===id); if(!p) return;
      const cart = loadCart();
      const existing = cart.find(i=>i.id===id);
      if(existing){existing.qty += 1}else{cart.push({id:p.id,title:p.title,price:p.price,qty:1})}
      saveCart(cart);updateCartUI();
    }

    function removeFromCart(id){
      let cart = loadCart(); cart = cart.filter(i=>i.id!==id); saveCart(cart); updateCartUI();
    }

    function changeQty(id, delta){
      const cart = loadCart(); const it = cart.find(i=>i.id===id); if(!it) return; it.qty += delta; if(it.qty<1) it.qty=1; saveCart(cart); updateCartUI();
    }

    function updateCartUI(){
      const cart = loadCart(); const list = document.getElementById('cart-list'); const mini = document.getElementById('cart-items');
      list.innerHTML=''; mini && (mini.innerHTML='');
      let total = 0;
      cart.forEach(i=>{
        total += i.price * i.qty;
        const li = document.createElement('li');
        li.innerHTML = `<span>${i.title} <small class="small">(${i.qty}×${i.price})</small></span><span><button class="qty-btn" onclick="changeQty(${i.id},-1)">-</button> <button class="qty-btn" onclick="changeQty(${i.id},1)">+</button> <button class="qty-btn" onclick="removeFromCart(${i.id})">suppr</button></span>`;
        list.appendChild(li);
        if(mini){const li2 = document.createElement('li');li2.textContent = `${i.title} - ${i.qty}×${i.price} DH`; mini.appendChild(li2)}
      });
      document.getElementById('cart-total').textContent = total; const totalMini = document.getElementById('cart-total');
      const totalSpan = document.getElementById('cart-total'); totalSpan && (totalSpan.textContent = total);
      saveCart(cart);
    }

    /* ------- checkout & invoice (demo) ------- */
    function checkout(){
      // Demo: In production, redirect to Stripe/PayPal backend
      alert('Redirection vers le paiement (demo). Pour un paiement réel, intégrez Stripe/PayPal côté serveur.');
    }

    function downloadInvoice(){
      const cart = loadCart(); if(cart.length===0){alert('Panier vide');return}
      let total=0; let txt = 'FACTURE - Boutique Femme

';
      cart.forEach(i=>{txt += `${i.title} - ${i.qty} × ${i.price} DH
`; total += i.qty*i.price});
      txt += `
TOTAL: ${total} DH

Merci pour votre achat!`;
      const blob = new Blob([txt],{type:'text/plain'}); const url = URL.createObjectURL(blob);
      const a = document.createElement('a'); a.href = url; a.download = 'facture.txt'; document.body.appendChild(a); a.click(); a.remove(); URL.revokeObjectURL(url);
    }

    /* ------- admin actions ------- */
    function adminLogin(){
      const user = document.getElementById('admin-user').value; const pass = document.getElementById('admin-pass').value;
      if(user==='admin' && pass==='admin123'){document.getElementById('admin-panel-ui').style.display='block';document.getElementById('admin-login').style.display='none';renderAdminList()}else{alert('Identifiants incorrects (demo)')}
    }

    function addProductFromAdmin(){
      const title = document.getElementById('p-title').value; const price = Number(document.getElementById('p-price').value); const img = document.getElementById('p-img').value; const cat = document.getElementById('p-cat').value;
      if(!title||!price){alert('Titre et prix requis');return}
      const list = loadProducts(); const id = Date.now(); list.unshift({id,title,price,cat,img: img||'https://source.unsplash.com/400x400/?product'}); saveProducts(list); renderProducts(); alert('Produit ajouté')
    }

    function renderAdminList(){
      const list = loadProducts(); const wrap = document.getElementById('admin-products-list'); if(!wrap) return; wrap.innerHTML='';
      list.forEach(p=>{
        const d = document.createElement('div'); d.style.display='flex'; d.style.justifyContent='space-between'; d.style.alignItems='center'; d.style.padding='8px 0'; d.innerHTML = `<div><strong>${p.title}</strong> <div class="small">${p.price} DH • ${p.cat}</div></div><div><button onclick='editProduct(${p.id})' class="qty-btn">éditer</button> <button onclick='deleteProduct(${p.id})' class="qty-btn">suppr</button></div>`;
        wrap.appendChild(d);
      });
    }

    function editProduct(id){
      const list = loadProducts(); const p = list.find(x=>x.id===id); if(!p) return; document.getElementById('p-title').value = p.title; document.getElementById('p-price').value = p.price; document.getElementById('p-img').value = p.img; document.getElementById('p-cat').value = p.cat; // delete old then add on save
      deleteProduct(id);
    }

    function deleteProduct(id){
      let list = loadProducts(); list = list.filter(x=>x.id!==id); saveProducts(list); renderProducts();
    }

    /* ------- routing simple ------- */
    function navigate(hash){
      document.querySelectorAll('main > section').forEach(s=>s.style.display='none');
      if(hash==='#home' || !hash) document.getElementById('home-section').style.display='block';
      if(hash==='#boutique') document.getElementById('home-section').style.display='block';
      if(hash==='#about') document.getElementById('about-section').style.display='block';
      if(hash==='#faq') document.getElementById('faq-section').style.display='block';
      if(hash==='#contact') document.getElementById('contact-section').style.display='block';
      if(hash==='#admin') document.getElementById('admin-section').style.display='block';
      window.scrollTo(0,0);
    }

    /* contact */
    function sendContact(){const n=document.getElementById('contact-name').value;const e=document.getElementById('contact-email').value;const m=document.getElementById('contact-msg').value; if(!n||!e||!m){alert('Remplir tous les champs');return} alert('Message envoyé (demo). Nous vous contacterons bientôt.'); document.getElementById('contact-name').value='';document.getElementById('contact-email').value='';document.getElementById('contact-msg').value='';}

    /* init */
    window.addEventListener('load',()=>{renderProducts();updateCartUI(); navigate(location.hash||'#home')});
    window.addEventListener('hashchange',()=>navigate(location.hash));
  </script>
</body>
</html>
