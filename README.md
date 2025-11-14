<!doctype html>
<html lang="fr">
<head>
<meta charset="utf-8" />
<meta name="viewport" content="width=device-width,initial-scale=1" />
<title>Prestige Visa — Services Erasmus, Études & Tourisme</title>
<meta name="description" content="Prestige Visa — accompagnement premium pour Erasmus, visas étudiants et touristiques (Schengen, USA, Canada). Multilingue — FR/EN/AR."/>
<link rel="icon" href="data:;base64,iVBORw0KGgo=">
<style>
  /* ====== Reset & base ====== */
  :root{
    --bg:#0b0b0d;
    --card:#0f1113;
    --muted:#9aa1a6;
    --gold:#c9a34a;
    --white:#f7f7f8;
    --accent:rgba(201,163,74,0.12);
    --max-width:1100px;
    --radius:12px;
    font-family: Inter, "Helvetica Neue", Arial, sans-serif;
  }
  *{box-sizing:border-box}
  html,body{height:100%;margin:0;background:linear-gradient(180deg,#070709 0%, #0c0d10 100%);color:var(--white);-webkit-font-smoothing:antialiased}
  a{color:var(--gold);text-decoration:none}
  .container{max-width:var(--max-width);margin:36px auto;padding:24px}
  header{display:flex;align-items:center;justify-content:space-between;gap:16px}
  .brand{display:flex;align-items:center;gap:14px}
  .logo{
    width:56px;height:56px;border-radius:12px;background:linear-gradient(135deg,#151518,#1c1d21);display:flex;align-items:center;justify-content:center;border:1px solid rgba(255,255,255,0.04)
  }
  .logo span{font-weight:700;color:var(--gold);font-size:20px;letter-spacing:0.6px}
  h1{margin:0;font-size:20px}
  nav{display:flex;gap:14px;align-items:center}
  nav a{padding:8px 12px;border-radius:8px;font-weight:600;color:var(--muted);background:transparent}
  .cta{background:linear-gradient(90deg,#c9a34a,#f7e7b0);color:#0b0b0d;padding:10px 14px;border-radius:10px;font-weight:700;box-shadow:0 6px 18px rgba(201,163,74,0.12)}
  /* hero */
  .hero{display:grid;grid-template-columns:1fr 420px;gap:28px;margin-top:30px;align-items:center}
  .hero-card{background:linear-gradient(180deg, rgba(255,255,255,0.02), transparent);padding:26px;border-radius:16px;border:1px solid rgba(255,255,255,0.03)}
  .hero h2{font-size:32px;margin:0 0 12px 0}
  .hero p{color:var(--muted);margin:0 0 18px 0;line-height:1.5}
  .features{display:flex;flex-direction:column;gap:12px}
  .feature{display:flex;gap:10px;align-items:flex-start}
  .badge{width:44px;height:44px;border-radius:10px;background:linear-gradient(180deg, rgba(201,163,74,0.12), transparent);display:grid;place-items:center;font-weight:700;color:var(--gold);border:1px solid rgba(201,163,74,0.08)}
  /* right column card */
  .card-right{background:linear-gradient(180deg,#0e0f11,#131416);padding:20px;border-radius:14px;border:1px solid rgba(255,255,255,0.04)}
  .service-list{display:flex;flex-direction:column;gap:12px}
  .service-item{display:flex;justify-content:space-between;align-items:center;padding:12px;border-radius:10px;background:linear-gradient(180deg, rgba(255,255,255,0.01), transparent);border:1px solid rgba(255,255,255,0.02)}
  .service-item small{color:var(--muted)}
  /* sections */
  section{margin-top:28px}
  .grid-3{display:grid;grid-template-columns:repeat(3,1fr);gap:14px}
  .card{background:linear-gradient(180deg,#0f1113,#121316);padding:18px;border-radius:12px;border:1px solid rgba(255,255,255,0.03)}
  .muted{color:var(--muted)}
  footer{margin-top:36px;padding-top:18px;border-top:1px solid rgba(255,255,255,0.02);text-align:center;color:var(--muted)}
  /* forms */
  input,textarea,select{width:100%;padding:12px;border-radius:8px;background:#0b0b0d;border:1px solid rgba(255,255,255,0.04);color:var(--white);outline:none}
  label{display:block;font-weight:600;margin-bottom:6px}
  .row{display:flex;gap:12px}
  .lang-switch{display:flex;gap:8px;align-items:center}
  .lang-btn{background:transparent;padding:8px;border-radius:8px;color:var(--muted);border:1px solid rgba(255,255,255,0.02);cursor:pointer}
  .lang-btn.active{color:var(--bg);background:var(--gold);font-weight:700}
  /* responsive */
  @media (max-width:980px){.hero{grid-template-columns:1fr;}.grid-3{grid-template-columns:1fr 1fr}.container{padding:18px}}
  @media (max-width:640px){.grid-3{grid-template-columns:1fr}.brand .title{display:none}}
  /* RTL support (applied dynamically when language = ar) */
  [dir="rtl"]{direction:rtl}
</style>
</head>
<body>
  <div class="container" id="site">
    <header>
      <div class="brand">
        <div class="logo"><span>PV</span></div>
        <div>
          <h1 id="brandTitle">Prestige Visa</h1>
          <div class="muted" id="brandTag">Accompagnement premium — Erasmus / Études / Tourisme</div>
        </div>
      </div>

      <nav aria-label="Main navigation">
        <a href="#home" data-i18n="nav.home">Accueil</a>
        <a href="#services" data-i18n="nav.services">Services</a>
        <a href="#process" data-i18n="nav.process">Démarches</a>
        <a href="#contact" data-i18n="nav.contact">Contact</a>
        <button class="cta" id="ctaBtn" data-i18n="nav.cta">Demander un dossier</button>
      </nav>

      <div class="lang-switch" role="navigation" aria-label="Language switcher">
        <button class="lang-btn active" data-lang="fr">FR</button>
        <button class="lang-btn" data-lang="en">EN</button>
        <button class="lang-btn" data-lang="ar">AR</button>
      </div>
    </header>

    <!-- HERO -->
    <main id="home" class="hero" role="main">
      <div class="hero-card">
        <h2 id="heroTitle">Accompagnement premium pour étudiants & voyageurs</h2>
        <p id="heroDesc">Services complets pour Erasmus, visas étudiants et touristiques — dossiers, RDV consulaire, traduction certifiée, assurances et suivi personnalisé.</p>

        <div class="features" aria-hidden="false">
          <div class="feature"><div class="badge">1</div><div><strong data-i18n="feat.fast">Service VIP rapide</strong><div class="muted" data-i18n="feat.fastDesc">Traitement prioritaire et check-list complète.</div></div></div>
          <div class="feature"><div class="badge">2</div><div><strong data-i18n="feat.docs">Dossiers complets</strong><div class="muted" data-i18n="feat.docsDesc">Traduction, légalisation, et prise de RDV.</div></div></div>
          <div class="feature"><div class="badge">3</div><div><strong data-i18n="feat.support">Support dédié</strong><div class="muted" data-i18n="feat.supportDesc">Chargé de dossier personnel disponible 7j/7.</div></div></div>
        </div>
      </div>

      <aside class="card-right" aria-labelledby="servicesTitle">
        <h3 id="servicesTitle" data-i18n="right.title">Nos Packs & Services</h3>
        <div class="service-list">
          <div class="service-item">
            <div>
              <strong data-i18n="packs.erasmus">Pack Erasmus</strong><div class="muted" data-i18n="packs.erasmusDesc">Accompagnement mobilité, lettres, visa & logement.</div>
            </div>
            <small data-i18n="packs.from">À partir de</small>
            <div><strong>€290</strong></div>
          </div>
          <div class="service-item">
            <div>
              <strong data-i18n="packs.studySchengen">Visa Études (Schengen)</strong><div class="muted" data-i18n="packs.studySchengenDesc">Dossier complet + RDV consulaire.</div>
            </div>
            <small data-i18n="packs.from">À partir de</small>
            <div><strong>€360</strong></div>
          </div>
          <div class="service-item">
            <div>
              <strong data-i18n="packs.usa">USA (F-1 / B-2)</strong><div class="muted" data-i18n="packs.usaDesc">Préparation I-20, DS-160, simulation d’entretien.</div>
            </div>
            <small data-i18n="packs.from">À partir de</small>
            <div><strong>€520</strong></div>
          </div>
          <div class="service-item">
            <div>
              <strong data-i18n="packs.canada">Canada (Études / Visiteur)</strong><div class="muted" data-i18n="packs.canadaDesc">Permis d'études, eTA, demandes en ligne.</div>
            </div>
            <small data-i18n="packs.from">À partir de</small>
            <div><strong>€420</strong></div>
          </div>
        </div>

        <div style="margin-top:14px">
          <button class="cta" id="contactTrigger" data-i18n="right.cta">Obtenir mon devis</button>
        </div>
      </aside>
    </main>

    <!-- Services section -->
    <section id="services" aria-labelledby="sHeading">
      <h2 id="sHeading" data-i18n="services.title">Nos services</h2>
      <div class="grid-3" role="list">
        <article class="card" role="listitem">
          <h3 data-i18n="services.erasmus.title">Erasmus & Mobilité</h3>
          <p class="muted" data-i18n="services.erasmus.desc">Aide pour lettre d'acceptation, visa court/long séjour, inscription, assurance & logement.</p>
        </article>
        <article class="card" role="listitem">
          <h3 data-i18n="services.study.title">Visas Études (Schengen / USA / Canada)</h3>
          <p class="muted" data-i18n="services.study.desc">Dossier d'inscription, I-20, permis d'études Canada, preuves financières, préparation entretien consulaire.</p>
        </article>
        <article class="card" role="listitem">
          <h3 data-i18n="services.tourism.title">Visas Touristiques</h3>
          <p class="muted" data-i18n="services.tourism.desc">Visas court séjour Schengen, B-2 USA, eTA/visa Canada : dossier & prise de RDV.</p>
        </article>
      </div>
    </section>

    <!-- Process / Steps -->
    <section id="process" aria-labelledby="processHeading">
      <h2 id="processHeading" data-i18n="process.title">Processus — comment ça marche</h2>
      <div class="grid-3" style="margin-top:12px">
        <div class="card">
          <h4 data-i18n="process.step1.title">1 — Évaluation</h4>
          <p class="muted" data-i18n="process.step1.desc">Analyse de votre situation et checklist personnalisée.</p>
        </div>
        <div class="card">
          <h4 data-i18n="process.step2.title">2 — Montage du dossier</h4>
          <p class="muted" data-i18n="process.step2.desc">Traductions, attestations, réservation assurance, paiement des frais.</p>
        </div>
        <div class="card">
          <h4 data-i18n="process.step3.title">3 — RDV & Suivi</h4>
          <p class="muted" data-i18n="process.step3.desc">Prise de RDV consulaire, simulation d'entretien, monitoring du dossier.</p>
        </div>
      </div>
    </section>

    <!-- Contact / Form -->
    <section id="contact" aria-labelledby="contactHeading">
      <h2 id="contactHeading" data-i18n="contact.title">Contact & Demande de dossier</h2>
      <div class="card" style="margin-top:12px">
        <form id="leadForm" method="post" action="https://example.com/submit-dossier">
          <!-- Change action to your backend endpoint -->
          <div style="display:flex;gap:12px;flex-wrap:wrap">
            <div style="flex:1;min-width:220px">
              <label for="name" data-i18n="form.name">Nom complet</label>
              <input id="name" name="name" required placeholder="Ex: Ahmed Ben Ali" />
            </div>
            <div style="flex:1;min-width:220px">
              <label for="email" data-i18n="form.email">E-mail</label>
              <input id="email" type="email" name="email" required placeholder="nom@exemple.com" />
            </div>
          </div>

          <div style="display:flex;gap:12px;margin-top:10px;flex-wrap:wrap">
            <div style="flex:1;min-width:220px">
              <label for="service" data-i18n="form.service">Service demandé</label>
              <select id="service" name="service">
                <option value="erasmus" data-i18n="opt.erasmus">Erasmus</option>
                <option value="study_schengen" data-i18n="opt.studySchengen">Visa Études — Schengen</option>
                <option value="study_usa" data-i18n="opt.studyUSA">Visa Études — USA (F-1)</option>
                <option value="study_canada" data-i18n="opt.studyCanada">Permis d'études — Canada</option>
                <option value="tourist" data-i18n="opt.tourist">Visa Touristique</option>
              </select>
            </div>
            <div style="flex:1;min-width:220px">
              <label for="country" data-i18n="form.country">Pays de destination</label>
              <input id="country" name="country" placeholder="Ex: France / USA / Canada" />
            </div>
          </div>

          <div style="margin-top:12px">
            <label for="message" data-i18n="form.message">Message</label>
            <textarea id="message" name="message" rows="4" placeholder="Détails, dates, questions..."></textarea>
          </div>

          <div style="display:flex;gap:10px;align-items:center;margin-top:12px">
            <button type="submit" class="cta" id="sendBtn" data-i18n="form.submit">Envoyer la demande</button>
            <small class="muted" data-i18n="form.note">Nous répondons sous 24–48h (jours ouvrés).</small>
          </div>

          <p class="muted" style="margin-top:12px" data-i18n="form.privacy">En envoyant vous acceptez notre politique de confidentialité.</p>
        </form>
      </div>
    </section>

    <!-- Footer -->
    <footer>
      <div class="muted" id="footText">© <span id="year"></span> Prestige Visa — Tous droits réservés</div>
    </footer>
  </div>

<script>
/* ===========================
   Traductions (FR / EN / AR)
   Modifie les textes ici si besoin.
   =========================== */
const translations = {
  fr: {
    "nav.home":"Accueil","nav.services":"Services","nav.process":"Démarches","nav.contact":"Contact","nav.cta":"Demander un dossier",
    "heroTitle":"Accompagnement premium pour étudiants & voyageurs","heroDesc":"Services complets pour Erasmus, visas étudiants et touristiques — dossiers, RDV consulaire, traduction certifiée, assurances et suivi personnalisé.",
    "feat.fast":"Service VIP rapide","feat.fastDesc":"Traitement prioritaire et check-list complète.",
    "feat.docs":"Dossiers complets","feat.docsDesc":"Traduction, légalisation, et prise de RDV.",
    "feat.support":"Support dédié","feat.supportDesc":"Chargé de dossier personnel disponible 7j/7.",
    "right.title":"Nos Packs & Services","packs.erasmus":"Pack Erasmus","packs.erasmusDesc":"Accompagnement mobilité, lettres, visa & logement.","packs.from":"À partir de",
    "packs.studySchengen":"Visa Études (Schengen)","packs.studySchengenDesc":"Dossier complet + RDV consulaire.","packs.usa":"USA (F-1 / B-2)","packs.usaDesc":"Préparation I-20, DS-160, simulation d’entretien.","packs.canada":"Canada (Études / Visiteur)","packs.canadaDesc":"Permis d'études, eTA, demandes en ligne.","right.cta":"Obtenir mon devis",
    "services.title":"Nos services","services.erasmus.title":"Erasmus & Mobilité","services.erasmus.desc":"Aide pour lettre d'acceptation, visa court/long séjour, inscription, assurance & logement.","services.study.title":"Visas Études (Schengen / USA / Canada)","services.study.desc":"Dossier d'inscription, I-20, permis d'études Canada, preuves financières, préparation entretien consulaire.","services.tourism.title":"Visas Touristiques","services.tourism.desc":"Visas court séjour Schengen, B-2 USA, eTA/visa Canada : dossier & prise de RDV.",
    "process.title":"Processus — comment ça marche",
    "process.step1.title":"1 — Évaluation","process.step1.desc":"Analyse de votre situation et checklist personnalisée.","process.step2.title":"2 — Montage du dossier","process.step2.desc":"Traductions, attestations, réservation assurance, paiement des frais.","process.step3.title":"3 — RDV & Suivi","process.step3.desc":"Prise de RDV consulaire, simulation d'entretien, monitoring du dossier.",
    "contact.title":"Contact & Demande de dossier",
    "form.name":"Nom complet","form.email":"E-mail","form.service":"Service demandé","opt.erasmus":"Erasmus","opt.studySchengen":"Visa Études — Schengen","opt.studyUSA":"Visa Études — USA (F-1)","opt.studyCanada":"Permis d'études — Canada","opt.tourist":"Visa Touristique","form.country":"Pays de destination","form.message":"Message","form.submit":"Envoyer la demande","form.note":"Nous répondons sous 24–48h (jours ouvrés).","form.privacy":"En envoyant vous acceptez notre politique de confidentialité.",
    "right.cta":"Obtenir mon devis"
  },
  en: {
    "nav.home":"Home","nav.services":"Services","nav.process":"Process","nav.contact":"Contact","nav.cta":"Request dossier",
    "heroTitle":"Premium support for students & travellers","heroDesc":"Full services for Erasmus, student & tourist visas — dossiers, consular appointments, certified translations, insurance & personal follow-up.",
    "feat.fast":"VIP fast-track","feat.fastDesc":"Priority handling and complete checklist.",
    "feat.docs":"Complete dossiers","feat.docsDesc":"Translation, legalization, and appointment booking.",
    "feat.support":"Dedicated support","feat.supportDesc":"Personal case manager, 7/7 availability.",
    "right.title":"Our Packs & Services","packs.erasmus":"Erasmus Pack","packs.erasmusDesc":"Mobility support, acceptance letters, visa & accommodation.","packs.from":"From",
    "packs.studySchengen":"Study Visa (Schengen)","packs.studySchengenDesc":"Complete file + consulate appointment.","packs.usa":"USA (F-1 / B-2)","packs.usaDesc":"I-20, DS-160 prep, interview coaching.","packs.canada":"Canada (Study / Visitor)","packs.canadaDesc":"Study permits, eTA, online applications.","right.cta":"Get my quote",
    "services.title":"Our services","services.erasmus.title":"Erasmus & Mobility","services.erasmus.desc":"Help with acceptance letter, short/long stay visas, enrollment, insurance & housing.","services.study.title":"Student Visas (Schengen / USA / Canada)","services.study.desc":"Application files, I-20, Canada study permit, financial proofs, consular interview prep.","services.tourism.title":"Tourist Visas","services.tourism.desc":"Schengen short-stay, US B-2, Canada eTA/visa: file prep & appointment booking.",
    "process.title":"Process — how it works",
    "process.step1.title":"1 — Assessment","process.step1.desc":"We analyze your situation and prepare a personalized checklist.","process.step2.title":"2 — File preparation","process.step2.desc":"Translations, certificates, insurance booking, fee payments.","process.step3.title":"3 — Appointments & Follow-up","process.step3.desc":"Consular appointment booking, mock interview, dossier monitoring.",
    "contact.title":"Contact & Dossier request",
    "form.name":"Full name","form.email":"E-mail","form.service":"Requested service","opt.erasmus":"Erasmus","opt.studySchengen":"Study Visa — Schengen","opt.studyUSA":"Study Visa — USA (F-1)","opt.studyCanada":"Study Permit — Canada","opt.tourist":"Tourist Visa","form.country":"Destination country","form.message":"Message","form.submit":"Send request","form.note":"We reply within 24–48h (business days).","form.privacy":"By sending you accept our privacy policy."
  },
  ar: {
    "nav.home":"الصفحة الرئيسية","nav.services":"الخدمات","nav.process":"الإجراءات","nav.contact":"اتصل بنا","nav.cta":"طلب ملف",
    "heroTitle":"خدمة مميزة للطلاب والمسافرين","heroDesc":"خدمات كاملة لإيراسموس، تأشيرات الدراسة والسياحة — ملفات، مواعيد القنصليات، ترجمة معتمدة، تأمين ومتابعة شخصية.",
    "feat.fast":"خدمة سريعة VIP","feat.fastDesc":"معالجة أولية وقائمة تدقيق كاملة.",
    "feat.docs":"ملفات متكاملة","feat.docsDesc":"الترجمة والتصديق وحجز المواعيد.",
    "feat.support":"دعم مخصص","feat.supportDesc":"مشرف ملف شخصي متاح 7 أيام.",
    "right.title":"الباقات والخدمات","packs.erasmus":"باقـة إيراسموس","packs.erasmusDesc":"دعم التنقل، خطابات القبول، التأشيرة والسكن.","packs.from":"من",
    "packs.studySchengen":"تأشيرة دراسة (شينغن)","packs.studySchengenDesc":"ملف كامل + موعد بالقنصلية.","packs.usa":"الولايات المتحدة (F-1 / B-2)","packs.usaDesc":"إعداد I-20 و DS-160 وتدريب المقابلة.","packs.canada":"كندا (دراسة / زائر)","packs.canadaDesc":"تصاريح دراسة، eTA، طلبات عبر الإنترنت.","right.cta":"الحصول على عرض",
    "services.title":"خدماتنا","services.erasmus.title":"إيراسموس والتنقل","services.erasmus.desc":"مساعدة في خطاب القبول، تأشيرات قصيرة/طويلة، التسجيل، التأمين والسكن.","services.study.title":"تأشيرات الدراسة (شينغن / الولايات / كندا)","services.study.desc":"ملفات التسجيل، I-20، تصريح الدراسة في كندا، إثباتات مالية، تحضير مقابلة القنصلية.","services.tourism.title":"تأشيرات سياحية","services.tourism.desc":"تأشيرات شينغن قصيرة، B-2 للولايات، eTA/تأشيرة كندا: إعداد الملف وحجز المواعيد.",
    "process.title":"الخطوات — كيف نعمل",
    "process.step1.title":"1 — التقييم","process.step1.desc":"نحلّل وضعك ونعد قائمة مستندات مخصصة.","process.step2.title":"2 — تجهيز الملف","process.step2.desc":"الترجمات والشهادات وحجز التأمين ودفع الرسوم.","process.step3.title":"3 — المواعيد والمتابعة","process.step3.desc":"حجز الموعد القنصلي، تجربة المقابلة، متابعة الملف.",
    "contact.title":"اتصل واطلب ملف",
    "form.name":"الاسم الكامل","form.email":"البريد الإلكتروني","form.service":"الخدمة المطلوبة","opt.erasmus":"إيراسموس","opt.studySchengen":"تأشيرة دراسة — شينغن","opt.studyUSA":"تأشيرة دراسة — الولايات (F-1)","opt.studyCanada":"تصريح دراسة — كندا","opt.tourist":"تأشيرة سياحية","form.country":"بلد الوجهة","form.message":"الرسالة","form.submit":"أرسل الطلب","form.note":"نرد خلال 24–48 ساعة (أيام العمل).","form.privacy":"بإرسالك توافق على سياسة الخصوصية الخاصة بنا."
  }
};

/* ====== Simple i18n renderer ====== */
let currentLang = 'fr';
const els = Array.from(document.querySelectorAll('[data-i18n]'));
function renderLang(lang){
  const dict = translations[lang] || translations['fr'];
  document.documentElement.lang = (lang==='ar') ? 'ar' : (lang==='en' ? 'en' : 'fr');
  document.documentElement.dir = (lang==='ar') ? 'rtl' : 'ltr';
  // update text nodes
  els.forEach(el=>{
    const key = el.getAttribute('data-i18n');
    if(dict[key]) el.textContent = dict[key];
  });
  // update placeholders separately for inputs/select options
  const placeholders = {
    fr:{"name":"Ex: Ahmed Ben Ali","email":"nom@exemple.com","country":"Ex: France / USA / Canada","message":"Détails, dates, questions..."},
    en:{"name":"Ex: John Doe","email":"name@example.com","country":"Ex: France / USA / Canada","message":"Details, dates, questions..."},
    ar:{"name":"مثال: أحمد بن علي","email":"name@example.com","country":"مثال: فرنسا / الولايات / كندا","message":"التفاصيل، التواريخ، الأسئلة..."}
  };
  const ph = placeholders[lang]||placeholders['fr'];
  document.getElementById('name').placeholder = ph.name;
  document.getElementById('email').placeholder = ph.email;
  document.getElementById('country').placeholder = ph.country;
  document.getElementById('message').placeholder = ph.message;
}

/* ====== Language switch buttons ====== */
document.querySelectorAll('.lang-btn').forEach(btn=>{
  btn.addEventListener('click',()=>{
    document.querySelectorAll('.lang-btn').forEach(b=>b.classList.remove('active'));
    btn.classList.add('active');
    const lang = btn.getAttribute('data-lang');
    currentLang = lang;
    renderLang(lang);
  });
});

/* ====== contact triggers / simple UX ====== */
document.getElementById('ctaBtn').addEventListener('click',()=>{
  document.getElementById('country').focus();
});
document.getElementById('contactTrigger').addEventListener('click',()=>{
  location.hash = '#contact';
});

/* ====== On submit: show a friendly message (client-side) ====== */
document.getElementById('leadForm').addEventListener('submit', function(e){
  e.preventDefault();
  const sendBtn = document.getElementById('sendBtn');
  sendBtn.textContent = (currentLang==='fr') ? 'Envoi...' : (currentLang==='en' ? 'Sending...' : 'جاري الإرسال...');
  sendBtn.disabled = true;
  // TODO: replace with actual fetch to your backend endpoint
  // demo timeout to simulate send
  setTimeout(()=>{
    alert((currentLang==='fr') ? 'Demande envoyée — nous vous contacterons sous 24–48h.' : (currentLang==='en' ? 'Request sent — we will contact you in 24–48h.' : 'تم إرسال الطلب — سنتواصل معك خلال 24–48 ساعة.'));
    sendBtn.disabled = false;
    sendBtn.textContent = (currentLang==='fr') ? 'Envoyer la demande' : (currentLang==='en' ? 'Send request' : 'أرسل الطلب');
    document.getElementById('leadForm').reset();
  },1200);
});

/* ====== Init ====== */
document.getElementById('year').textContent = new Date().getFullYear();
renderLang('fr');

</script>
</body>
</html>
