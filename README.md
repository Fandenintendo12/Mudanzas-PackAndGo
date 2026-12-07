<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<meta name="theme-color" content="#351078">
<meta name="description" content="PackAndGo: mudanzas con un servicio cercano, precios razonables y la satisfacción del cliente como prioridad.">
<title>PackAndGo | Tu mudanza, en buenas manos</title>
<style>
:root{--purple:#351078;--purple2:#5120a0;--orange:#f18400;--ink:#201b2b;--muted:#6d6877;--cream:#fffaf5;--line:#eee8f3}
*{box-sizing:border-box}html{scroll-behavior:smooth}body{margin:0;font-family:Inter,ui-sans-serif,system-ui,-apple-system,"Segoe UI",sans-serif;color:var(--ink);background:#fff;line-height:1.6}
a{color:inherit;text-decoration:none}.wrap{width:min(1160px,92%);margin:auto}
header{position:sticky;top:0;z-index:10;background:#ffffffed;backdrop-filter:blur(12px);border-bottom:1px solid #eee9f2}
.nav{height:82px;display:flex;align-items:center;justify-content:space-between;gap:24px}.brand img{width:148px;height:72px;object-fit:contain;display:block}.links{display:flex;align-items:center;gap:30px;font-size:14px;font-weight:650}.links a:hover{color:var(--purple2)}
.btn{display:inline-flex;align-items:center;justify-content:center;padding:13px 22px;border-radius:999px;background:var(--purple);color:white;font-weight:750;border:0;transition:.2s;box-shadow:0 8px 22px #35107825}.btn:hover{background:var(--purple2);transform:translateY(-2px)}.btn.orange{background:var(--orange);box-shadow:0 8px 22px #f1840030}.btn.outline{background:transparent;color:var(--purple);border:1.5px solid #cfc0e6;box-shadow:none}
.hero{background:linear-gradient(100deg,#fffaf5 0%,#fffaf5 38%,#f7f1ff 100%);overflow:hidden}
.hero-grid{min-height:600px;display:grid;grid-template-columns: .92fr 1.08fr;align-items:center;gap:30px;padding:62px 0}
.eyebrow{display:inline-flex;align-items:center;gap:9px;color:var(--purple);font-size:12px;font-weight:850;letter-spacing:1.8px;text-transform:uppercase}.dot{width:8px;height:8px;border-radius:50%;background:var(--orange)}
h1{font-size:clamp(42px,5vw,68px);line-height:1.04;letter-spacing:-2.7px;margin:18px 0;color:var(--purple);max-width:570px}h1 em{font-style:normal;color:var(--orange)}
.lead{font-size:18px;color:#625b6c;max-width:520px;margin:0 0 28px}.hero-actions{display:flex;gap:12px;flex-wrap:wrap}.trust{display:flex;gap:22px;flex-wrap:wrap;margin-top:30px;color:#696273;font-size:13px;font-weight:650}.trust span{display:flex;align-items:center;gap:7px}.check{color:var(--orange);font-weight:900}
.hero-photo{position:relative}.hero-photo img{width:100%;height:440px;object-fit:cover;border-radius:28px 28px 90px 28px;box-shadow:0 28px 65px #29134a25}.photo-tag{position:absolute;left:-18px;bottom:25px;background:white;border-radius:16px;padding:14px 18px;box-shadow:0 12px 35px #24113c20;font-size:13px;font-weight:750;color:var(--purple)}
section{padding:88px 0}.section-head{text-align:center;max-width:680px;margin:0 auto 42px}.kicker{color:var(--orange);font-size:12px;letter-spacing:1.8px;text-transform:uppercase;font-weight:850}.section-head h2{font-size:clamp(30px,4vw,43px);line-height:1.13;color:var(--purple);letter-spacing:-1.3px;margin:10px 0 13px}.section-head p{color:var(--muted);margin:0}
.features{display:grid;grid-template-columns:repeat(3,1fr);gap:20px}.feature{padding:28px;border:1px solid var(--line);border-radius:20px;background:#fff;box-shadow:0 10px 32px #29134a08}.feature-icon{width:48px;height:48px;border-radius:14px;background:#f3ecff;color:var(--purple);display:grid;place-items:center;font-size:23px;margin-bottom:18px}.feature h3{margin:0 0 8px;color:var(--purple);font-size:19px}.feature p{margin:0;color:var(--muted);font-size:14px}
.promise{background:var(--cream)}.promise-grid{display:grid;grid-template-columns:1fr 1fr;gap:55px;align-items:center}.promise-art{background:#f1e8ff;border-radius:28px;padding:36px;min-height:330px;display:flex;align-items:center;justify-content:center;position:relative;overflow:hidden}.promise-art:before,.promise-art:after{content:"";position:absolute;border:1px solid #d5c4ef;border-radius:50%;width:300px;height:300px}.promise-art:after{width:420px;height:420px}.big-box{position:relative;z-index:1;background:white;border-radius:22px;padding:28px 34px;text-align:center;box-shadow:0 20px 50px #35107818;color:var(--purple)}.big-box strong{display:block;font-size:35px;line-height:1.1}.big-box span{font-size:13px;color:var(--muted)}
.promise-copy h2{font-size:clamp(30px,4vw,42px);line-height:1.15;color:var(--purple);margin:10px 0 16px}.promise-copy p{color:var(--muted)}.promise-list{padding:0;list-style:none;margin:24px 0}.promise-list li{margin:12px 0;display:flex;gap:12px;align-items:flex-start}.tick{flex:none;color:var(--orange);font-weight:900}
.cta{padding:76px 0;background:linear-gradient(115deg,#351078,#5120a0);color:white;text-align:center}.cta h2{font-size:clamp(30px,4vw,44px);line-height:1.1;margin:0 0 12px}.cta p{color:#e2d9f3;margin:0 auto 25px;max-width:600px}.cta .btn{background:var(--orange);color:white}
footer{background:#201333;color:#ddd4eb;padding:30px 0}.foot{display:flex;justify-content:space-between;align-items:center;gap:20px;flex-wrap:wrap}.foot img{width:115px;height:62px;object-fit:contain;background:white;border-radius:8px}.foot small{color:#bcb0ce}.social{font-weight:750;color:white}.social:hover{color:#ffb24d}
@media(max-width:800px){.links{gap:14px}.links a:not(.btn){display:none}.hero-grid{grid-template-columns:1fr;padding:48px 0}.hero-photo img{height:340px}.photo-tag{left:10px}.features{grid-template-columns:1fr 1fr}.promise-grid{grid-template-columns:1fr;gap:32px}.promise-art{min-height:270px}}
@media(max-width:520px){.nav{height:70px}.brand img{width:120px}.nav>.btn{padding:10px 15px;font-size:13px}.hero-grid{padding:38px 0}.hero-photo img{height:260px;border-radius:20px 20px 55px 20px}h1{letter-spacing:-1.6px}.lead{font-size:16px}.features{grid-template-columns:1fr}section{padding:65px 0}.trust{gap:12px}.foot{justify-content:center;text-align:center}}
/* Panel visual de planificación */
.plan-dashboard{margin:0 auto 34px;padding:clamp(20px,4vw,36px);border:1px solid #e8ddf5;border-radius:26px;background:linear-gradient(145deg,#fff,#fbf8ff 68%,#fff5e8);box-shadow:0 18px 55px #35107812}.plan-top{display:flex;justify-content:space-between;align-items:flex-start;gap:24px;margin-bottom:26px}.plan-top h3{margin:5px 0;color:var(--purple);font-size:clamp(22px,3vw,30px);line-height:1.15}.plan-top p{max-width:620px;margin:0;color:var(--muted);font-size:14px}.demo-badge{flex:none;padding:7px 11px;border-radius:99px;background:#fff0d9;color:#754200;font-weight:800;font-size:11px;text-transform:uppercase}.plan-grid{display:grid;grid-template-columns:1fr 1fr;gap:24px}.plan-controls,.plan-results{padding:22px;border:1px solid #eee7f5;border-radius:20px;background:#ffffffd9}.plan-controls h4,.plan-results h4{margin:0 0 15px;color:var(--purple)}.control-grid{display:grid;grid-template-columns:1fr 1fr;gap:14px}.plan-control label{display:flex;justify-content:space-between;gap:8px;margin-bottom:6px;color:#40374c;font-size:13px;font-weight:750}.plan-control input,.plan-control select{width:100%;min-height:44px;padding:10px 12px;border:1px solid #dcd1e9;border-radius:11px;background:white;color:var(--ink);font:inherit}.plan-control input:focus,.plan-control select:focus{outline:3px solid #5120a033;border-color:var(--purple2)}.plan-help{font-size:11px;color:var(--muted);margin:7px 0 0}.estimate-total{display:flex;align-items:center;justify-content:space-between;gap:14px;padding:15px 16px;margin-bottom:18px;border-radius:15px;background:linear-gradient(110deg,#f3ecff,#fff5e8)}.estimate-total span{color:#5d5369;font-size:13px;font-weight:700}.estimate-total strong{color:var(--purple);font-size:clamp(19px,2.7vw,27px)}.estimate-total small{display:block;color:var(--muted);font-size:11px;font-weight:500}.circle-grid{display:grid;grid-template-columns:repeat(4,1fr);gap:10px}.metric{text-align:center}.metric-ring{--value:25;position:relative;width:min(76px,18vw);height:min(76px,18vw);margin:0 auto 8px;border-radius:50%;display:grid;place-items:center;background:conic-gradient(var(--orange) calc(var(--value)*1%),#eee8f5 0)}.metric-ring:before{content:"";position:absolute;inset:6px;border-radius:50%;background:#fff}.metric-ring strong{position:relative;color:var(--purple);font-size:16px}.metric label{display:block;color:#554b60;font-size:10px;line-height:1.25;font-weight:750}.plan-explain{margin:18px 0 0;padding:13px 15px;border-left:3px solid var(--orange);border-radius:0 12px 12px 0;background:#fffaf2;color:#635b6d;font-size:12px}.plan-explain strong{color:var(--purple)}.form-progress{display:flex;align-items:center;gap:14px;padding:14px 16px;margin:0 0 20px;border:1px solid #eee7f5;border-radius:16px;background:white}.form-progress-ring{--value:0;width:54px;height:54px;flex:none;border-radius:50%;display:grid;place-items:center;background:conic-gradient(var(--purple2) calc(var(--value)*1%),#eee8f5 0);position:relative}.form-progress-ring:before{content:"";position:absolute;inset:5px;background:white;border-radius:50%}.form-progress-ring strong{position:relative;color:var(--purple);font-size:12px}.form-progress-copy{flex:1}.form-progress-copy strong{display:block;color:var(--purple);font-size:13px}.form-progress-copy span{color:var(--muted);font-size:11px}.form-progress-track{height:6px;margin-top:6px;background:#eee8f5;border-radius:9px;overflow:hidden}.form-progress-track i{height:100%;width:0;display:block;background:linear-gradient(90deg,var(--purple2),var(--orange));transition:width .35s ease}.service-summary{display:grid;grid-template-columns:repeat(3,1fr);gap:12px;margin:26px 0}.summary-chip{padding:15px;border:1px solid var(--line);border-radius:16px;background:white;text-align:center}.summary-chip strong{display:block;color:var(--purple);font-size:16px}.summary-chip span{color:var(--muted);font-size:11px}.floating-quote{position:fixed;right:22px;bottom:22px;z-index:9;padding:12px 17px;border-radius:99px;background:var(--orange);color:white;font-weight:800;box-shadow:0 10px 28px #35107830;transition:transform .2s,opacity .2s}.floating-quote:hover{transform:translateY(-3px)}.floating-quote.is-hidden{opacity:0;pointer-events:none;transform:translateY(12px)}@media(max-width:700px){.plan-top{display:block}.demo-badge{display:inline-flex;margin-top:14px}.plan-grid{grid-template-columns:1fr}.circle-grid{gap:4px}.metric label{font-size:9px}.control-grid{gap:10px}.floating-quote{right:12px;bottom:12px;padding:11px 14px;font-size:13px}.service-summary{grid-template-columns:1fr}}@media(max-width:380px){.control-grid{grid-template-columns:1fr}.plan-controls,.plan-results{padding:16px}.metric-ring{width:62px;height:62px}}@media(prefers-reduced-motion:reduce){*,*::before,*::after{scroll-behavior:auto!important;animation-duration:.01ms!important;transition-duration:.01ms!important}}</style>

<style id="packandgo-animations">
/* Animaciones suaves de PackAndGo */
@keyframes fadeUp {
  from { opacity: 0; transform: translateY(28px); }
  to   { opacity: 1; transform: translateY(0); }
}
@keyframes floatSoft {
  0%, 100% { transform: translateY(0) rotate(0deg); }
  50%      { transform: translateY(-10px) rotate(.35deg); }
}
@keyframes drift {
  0%, 100% { transform: translateX(0); }
  50%      { transform: translateX(7px); }
}
@keyframes pulseDot {
  0%, 100% { box-shadow: 0 0 0 0 #f1840040; }
  50%      { box-shadow: 0 0 0 8px #f1840000; }
}
@keyframes underlineIn {
  from { transform: scaleX(0); transform-origin: left; }
  to   { transform: scaleX(1); transform-origin: left; }
}
.hero .eyebrow { animation: fadeUp .7s both .08s; }
.hero h1 { animation: fadeUp .8s both .18s; }
.hero .lead { animation: fadeUp .8s both .3s; }
.hero .hero-actions { animation: fadeUp .8s both .42s; }
.hero .trust { animation: fadeUp .8s both .54s; }
.hero-photo { animation: fadeUp .95s both .2s; }
.hero-photo img { animation: floatSoft 6s ease-in-out 1.2s infinite; }
.photo-tag { animation: drift 5s ease-in-out 1.5s infinite; }
.dot { animation: pulseDot 2.4s ease-in-out infinite; }
.btn { transition: transform .25s ease, box-shadow .25s ease, background .25s ease; }
.btn:hover { box-shadow: 0 13px 28px #35107835; }
.feature { transition: transform .3s ease, box-shadow .3s ease, border-color .3s ease; }
.feature:hover { transform: translateY(-8px); box-shadow: 0 18px 42px #29134a14; border-color: #d8c8ed; }
.feature-icon { transition: transform .3s ease, background .3s ease; }
.feature:hover .feature-icon { transform: rotate(-7deg) scale(1.08); background: #eadfff; }
.promise-art .big-box { animation: floatSoft 5.5s ease-in-out infinite; }
.links a:not(.btn) { position: relative; }
.links a:not(.btn)::after { content: ""; position: absolute; left: 0; right: 0; bottom: -7px; height: 2px; background: var(--orange); transform: scaleX(0); transition: transform .25s ease; }
.links a:not(.btn):hover::after { transform: scaleX(1); }
.reveal { opacity: 0; transform: translateY(24px); transition: opacity .7s ease, transform .7s cubic-bezier(.2,.7,.2,1); }
.reveal.is-visible { opacity: 1; transform: translateY(0); }
@media (prefers-reduced-motion: reduce) {
  *, *::before, *::after { animation-duration: .01ms !important; animation-iteration-count: 1 !important; scroll-behavior: auto !important; transition-duration: .01ms !important; }
  .reveal { opacity: 1; transform: none; }
}
/* Panel visual de planificación */
.plan-dashboard{margin:0 auto 34px;padding:clamp(20px,4vw,36px);border:1px solid #e8ddf5;border-radius:26px;background:linear-gradient(145deg,#fff,#fbf8ff 68%,#fff5e8);box-shadow:0 18px 55px #35107812}.plan-top{display:flex;justify-content:space-between;align-items:flex-start;gap:24px;margin-bottom:26px}.plan-top h3{margin:5px 0;color:var(--purple);font-size:clamp(22px,3vw,30px);line-height:1.15}.plan-top p{max-width:620px;margin:0;color:var(--muted);font-size:14px}.demo-badge{flex:none;padding:7px 11px;border-radius:99px;background:#fff0d9;color:#754200;font-weight:800;font-size:11px;text-transform:uppercase}.plan-grid{display:grid;grid-template-columns:1fr 1fr;gap:24px}.plan-controls,.plan-results{padding:22px;border:1px solid #eee7f5;border-radius:20px;background:#ffffffd9}.plan-controls h4,.plan-results h4{margin:0 0 15px;color:var(--purple)}.control-grid{display:grid;grid-template-columns:1fr 1fr;gap:14px}.plan-control label{display:flex;justify-content:space-between;gap:8px;margin-bottom:6px;color:#40374c;font-size:13px;font-weight:750}.plan-control input,.plan-control select{width:100%;min-height:44px;padding:10px 12px;border:1px solid #dcd1e9;border-radius:11px;background:white;color:var(--ink);font:inherit}.plan-control input:focus,.plan-control select:focus{outline:3px solid #5120a033;border-color:var(--purple2)}.plan-help{font-size:11px;color:var(--muted);margin:7px 0 0}.estimate-total{display:flex;align-items:center;justify-content:space-between;gap:14px;padding:15px 16px;margin-bottom:18px;border-radius:15px;background:linear-gradient(110deg,#f3ecff,#fff5e8)}.estimate-total span{color:#5d5369;font-size:13px;font-weight:700}.estimate-total strong{color:var(--purple);font-size:clamp(19px,2.7vw,27px)}.estimate-total small{display:block;color:var(--muted);font-size:11px;font-weight:500}.circle-grid{display:grid;grid-template-columns:repeat(4,1fr);gap:10px}.metric{text-align:center}.metric-ring{--value:25;position:relative;width:min(76px,18vw);height:min(76px,18vw);margin:0 auto 8px;border-radius:50%;display:grid;place-items:center;background:conic-gradient(var(--orange) calc(var(--value)*1%),#eee8f5 0)}.metric-ring:before{content:"";position:absolute;inset:6px;border-radius:50%;background:#fff}.metric-ring strong{position:relative;color:var(--purple);font-size:16px}.metric label{display:block;color:#554b60;font-size:10px;line-height:1.25;font-weight:750}.plan-explain{margin:18px 0 0;padding:13px 15px;border-left:3px solid var(--orange);border-radius:0 12px 12px 0;background:#fffaf2;color:#635b6d;font-size:12px}.plan-explain strong{color:var(--purple)}.form-progress{display:flex;align-items:center;gap:14px;padding:14px 16px;margin:0 0 20px;border:1px solid #eee7f5;border-radius:16px;background:white}.form-progress-ring{--value:0;width:54px;height:54px;flex:none;border-radius:50%;display:grid;place-items:center;background:conic-gradient(var(--purple2) calc(var(--value)*1%),#eee8f5 0);position:relative}.form-progress-ring:before{content:"";position:absolute;inset:5px;background:white;border-radius:50%}.form-progress-ring strong{position:relative;color:var(--purple);font-size:12px}.form-progress-copy{flex:1}.form-progress-copy strong{display:block;color:var(--purple);font-size:13px}.form-progress-copy span{color:var(--muted);font-size:11px}.form-progress-track{height:6px;margin-top:6px;background:#eee8f5;border-radius:9px;overflow:hidden}.form-progress-track i{height:100%;width:0;display:block;background:linear-gradient(90deg,var(--purple2),var(--orange));transition:width .35s ease}.service-summary{display:grid;grid-template-columns:repeat(3,1fr);gap:12px;margin:26px 0}.summary-chip{padding:15px;border:1px solid var(--line);border-radius:16px;background:white;text-align:center}.summary-chip strong{display:block;color:var(--purple);font-size:16px}.summary-chip span{color:var(--muted);font-size:11px}.floating-quote{position:fixed;right:22px;bottom:22px;z-index:9;padding:12px 17px;border-radius:99px;background:var(--orange);color:white;font-weight:800;box-shadow:0 10px 28px #35107830;transition:transform .2s,opacity .2s}.floating-quote:hover{transform:translateY(-3px)}.floating-quote.is-hidden{opacity:0;pointer-events:none;transform:translateY(12px)}@media(max-width:700px){.plan-top{display:block}.demo-badge{display:inline-flex;margin-top:14px}.plan-grid{grid-template-columns:1fr}.circle-grid{gap:4px}.metric label{font-size:9px}.control-grid{gap:10px}.floating-quote{right:12px;bottom:12px;padding:11px 14px;font-size:13px}.service-summary{grid-template-columns:1fr}}@media(max-width:380px){.control-grid{grid-template-columns:1fr}.plan-controls,.plan-results{padding:16px}.metric-ring{width:62px;height:62px}}@media(prefers-reduced-motion:reduce){*,*::before,*::after{scroll-behavior:auto!important;animation-duration:.01ms!important;transition-duration:.01ms!important}}</style>


<style id="packandgo-extra-css">
/* Secciones y microinteracciones adicionales */
.steps{display:grid;grid-template-columns:repeat(4,1fr);gap:16px;counter-reset:step}
.step{border:1px solid var(--line);border-radius:18px;padding:24px;background:#fff;position:relative;overflow:hidden}
.step:before{counter-increment:step;content:"0" counter(step);display:grid;place-items:center;width:42px;height:42px;border-radius:13px;background:#f2eaff;color:var(--purple);font-weight:900;margin-bottom:16px}
.step h3{margin:0 0 7px;color:var(--purple);font-size:17px}.step p{margin:0;color:var(--muted);font-size:14px}
.testimonials{background:#fbf8ff}.quote-grid{display:grid;grid-template-columns:repeat(3,1fr);gap:18px}
.quote{background:#fff;border:1px solid var(--line);border-radius:20px;padding:25px;box-shadow:0 10px 28px #29134a08}
.stars{color:#f18400;letter-spacing:3px}.quote p{color:#5f5869;font-size:14px}.quote strong{color:var(--purple)}.quote small{display:block;color:#8a8294}
.faq-list{max-width:820px;margin:auto;display:grid;gap:12px}
.faq-list details{border:1px solid var(--line);border-radius:15px;padding:17px 20px;background:#fff}
.faq-list summary{cursor:pointer;font-weight:750;color:var(--purple);list-style:none;display:flex;justify-content:space-between;gap:16px}
.faq-list summary:after{content:"＋";color:var(--orange);font-size:20px;line-height:1}
.faq-list details[open] summary:after{content:"−"}
.faq-list details p{margin:12px 0 0;color:var(--muted);font-size:14px}
.quote-section{background:linear-gradient(135deg,#f8f3ff,#fffaf5)}
.quote-form{max-width:760px;margin:auto;background:white;border:1px solid var(--line);border-radius:24px;padding:clamp(22px,4vw,38px);box-shadow:0 20px 55px #35107812}
.form-grid{display:grid;grid-template-columns:1fr 1fr;gap:16px}
.form-field{display:flex;flex-direction:column;gap:7px}.form-field.full{grid-column:1/-1}
.form-field label{font-size:13px;font-weight:750;color:var(--purple)}
.form-field input,.form-field select,.form-field textarea{width:100%;border:1px solid #ded5e8;border-radius:11px;padding:13px 14px;font:inherit;color:var(--ink);background:#fff;outline:none}
.form-field input:focus,.form-field select:focus,.form-field textarea:focus{border-color:var(--purple2);box-shadow:0 0 0 3px #5120a018}
.form-field textarea{min-height:100px;resize:vertical}
.form-note{font-size:12px;color:#8a8294;margin:12px 0 0}
.toast{position:fixed;right:22px;bottom:22px;z-index:30;max-width:min(390px,calc(100% - 44px));padding:16px 19px;background:#241333;color:white;border-radius:14px;box-shadow:0 15px 40px #160c2550;opacity:0;transform:translateY(15px);pointer-events:none;transition:.3s}
.toast.show{opacity:1;transform:translateY(0)}
.top-link{position:fixed;right:22px;bottom:90px;z-index:20;width:44px;height:44px;border-radius:50%;display:grid;place-items:center;background:var(--orange);color:white;font-size:21px;font-weight:900;box-shadow:0 8px 22px #f1840040;opacity:0;pointer-events:none;transform:translateY(8px);transition:.25s}
.top-link.visible{opacity:1;pointer-events:auto;transform:translateY(0)}
section[id]{scroll-margin-top:90px}
@media(max-width:850px){.steps{grid-template-columns:1fr 1fr}.quote-grid{grid-template-columns:1fr}}
@media(max-width:540px){.steps,.form-grid{grid-template-columns:1fr}.form-field.full{grid-column:auto}.quote-form{padding:20px}}
/* Panel visual de planificación */
.plan-dashboard{margin:0 auto 34px;padding:clamp(20px,4vw,36px);border:1px solid #e8ddf5;border-radius:26px;background:linear-gradient(145deg,#fff,#fbf8ff 68%,#fff5e8);box-shadow:0 18px 55px #35107812}.plan-top{display:flex;justify-content:space-between;align-items:flex-start;gap:24px;margin-bottom:26px}.plan-top h3{margin:5px 0;color:var(--purple);font-size:clamp(22px,3vw,30px);line-height:1.15}.plan-top p{max-width:620px;margin:0;color:var(--muted);font-size:14px}.demo-badge{flex:none;padding:7px 11px;border-radius:99px;background:#fff0d9;color:#754200;font-weight:800;font-size:11px;text-transform:uppercase}.plan-grid{display:grid;grid-template-columns:1fr 1fr;gap:24px}.plan-controls,.plan-results{padding:22px;border:1px solid #eee7f5;border-radius:20px;background:#ffffffd9}.plan-controls h4,.plan-results h4{margin:0 0 15px;color:var(--purple)}.control-grid{display:grid;grid-template-columns:1fr 1fr;gap:14px}.plan-control label{display:flex;justify-content:space-between;gap:8px;margin-bottom:6px;color:#40374c;font-size:13px;font-weight:750}.plan-control input,.plan-control select{width:100%;min-height:44px;padding:10px 12px;border:1px solid #dcd1e9;border-radius:11px;background:white;color:var(--ink);font:inherit}.plan-control input:focus,.plan-control select:focus{outline:3px solid #5120a033;border-color:var(--purple2)}.plan-help{font-size:11px;color:var(--muted);margin:7px 0 0}.estimate-total{display:flex;align-items:center;justify-content:space-between;gap:14px;padding:15px 16px;margin-bottom:18px;border-radius:15px;background:linear-gradient(110deg,#f3ecff,#fff5e8)}.estimate-total span{color:#5d5369;font-size:13px;font-weight:700}.estimate-total strong{color:var(--purple);font-size:clamp(19px,2.7vw,27px)}.estimate-total small{display:block;color:var(--muted);font-size:11px;font-weight:500}.circle-grid{display:grid;grid-template-columns:repeat(4,1fr);gap:10px}.metric{text-align:center}.metric-ring{--value:25;position:relative;width:min(76px,18vw);height:min(76px,18vw);margin:0 auto 8px;border-radius:50%;display:grid;place-items:center;background:conic-gradient(var(--orange) calc(var(--value)*1%),#eee8f5 0)}.metric-ring:before{content:"";position:absolute;inset:6px;border-radius:50%;background:#fff}.metric-ring strong{position:relative;color:var(--purple);font-size:16px}.metric label{display:block;color:#554b60;font-size:10px;line-height:1.25;font-weight:750}.plan-explain{margin:18px 0 0;padding:13px 15px;border-left:3px solid var(--orange);border-radius:0 12px 12px 0;background:#fffaf2;color:#635b6d;font-size:12px}.plan-explain strong{color:var(--purple)}.form-progress{display:flex;align-items:center;gap:14px;padding:14px 16px;margin:0 0 20px;border:1px solid #eee7f5;border-radius:16px;background:white}.form-progress-ring{--value:0;width:54px;height:54px;flex:none;border-radius:50%;display:grid;place-items:center;background:conic-gradient(var(--purple2) calc(var(--value)*1%),#eee8f5 0);position:relative}.form-progress-ring:before{content:"";position:absolute;inset:5px;background:white;border-radius:50%}.form-progress-ring strong{position:relative;color:var(--purple);font-size:12px}.form-progress-copy{flex:1}.form-progress-copy strong{display:block;color:var(--purple);font-size:13px}.form-progress-copy span{color:var(--muted);font-size:11px}.form-progress-track{height:6px;margin-top:6px;background:#eee8f5;border-radius:9px;overflow:hidden}.form-progress-track i{height:100%;width:0;display:block;background:linear-gradient(90deg,var(--purple2),var(--orange));transition:width .35s ease}.service-summary{display:grid;grid-template-columns:repeat(3,1fr);gap:12px;margin:26px 0}.summary-chip{padding:15px;border:1px solid var(--line);border-radius:16px;background:white;text-align:center}.summary-chip strong{display:block;color:var(--purple);font-size:16px}.summary-chip span{color:var(--muted);font-size:11px}.floating-quote{position:fixed;right:22px;bottom:22px;z-index:9;padding:12px 17px;border-radius:99px;background:var(--orange);color:white;font-weight:800;box-shadow:0 10px 28px #35107830;transition:transform .2s,opacity .2s}.floating-quote:hover{transform:translateY(-3px)}.floating-quote.is-hidden{opacity:0;pointer-events:none;transform:translateY(12px)}@media(max-width:700px){.plan-top{display:block}.demo-badge{display:inline-flex;margin-top:14px}.plan-grid{grid-template-columns:1fr}.circle-grid{gap:4px}.metric label{font-size:9px}.control-grid{gap:10px}.floating-quote{right:12px;bottom:12px;padding:11px 14px;font-size:13px}.service-summary{grid-template-columns:1fr}}@media(max-width:380px){.control-grid{grid-template-columns:1fr}.plan-controls,.plan-results{padding:16px}.metric-ring{width:62px;height:62px}}@media(prefers-reduced-motion:reduce){*,*::before,*::after{scroll-behavior:auto!important;animation-duration:.01ms!important;transition-duration:.01ms!important}}</style>


<style id="packandgo-decor-css">
/* Fondo decorativo: formas suaves, puntos y brillos en los colores de marca */
body {
  background-image:
    radial-gradient(circle at 7% 15%, rgba(241,132,0,.055) 0 2px, transparent 3px),
    radial-gradient(circle at 92% 38%, rgba(81,32,160,.06) 0 2px, transparent 3px),
    radial-gradient(ellipse at 0% 48%, rgba(241,132,0,.045), transparent 28%),
    radial-gradient(ellipse at 100% 78%, rgba(81,32,160,.045), transparent 30%);
  background-size: 34px 34px, 42px 42px, auto, auto;
}
.hero, .promise, .testimonials, .quote-section { position:relative; isolation:isolate; }
.hero::before, .promise::after, .testimonials::before, .quote-section::after {
  content:""; position:absolute; z-index:-1; pointer-events:none; border-radius:50%;
  filter:blur(1px); opacity:.75;
}
.hero::before {
  width:260px;height:260px;right:-95px;top:-105px;
  border:1px solid rgba(81,32,160,.13);
  box-shadow:0 0 0 22px rgba(81,32,160,.025),0 0 0 46px rgba(241,132,0,.025);
}
.promise::after {
  width:190px;height:190px;left:-95px;bottom:-80px;
  border:1px solid rgba(241,132,0,.2);
  box-shadow:0 0 0 18px rgba(241,132,0,.035),0 0 0 38px rgba(81,32,160,.025);
}
.testimonials::before {
  width:170px;height:170px;right:-80px;top:15px;
  border:1px dashed rgba(81,32,160,.18);
}
.quote-section::after {
  width:220px;height:220px;left:-110px;bottom:-100px;
  border:1px solid rgba(241,132,0,.16);
  box-shadow:0 0 0 24px rgba(241,132,0,.025);
}
.section-head h2 { position:relative; display:inline-block; }
.section-head h2::after {
  content:"";position:absolute;left:50%;bottom:-9px;width:54px;height:3px;
  border-radius:9px;background:var(--orange);transform:translateX(-50%);
}
.feature, .step, .quote, .faq-list details, .promise-art, .hero-photo img {
  transform:translateZ(0);
}
.feature, .step, .quote {
  position:relative;overflow:hidden;
}
.feature::after, .step::after, .quote::after {
  content:"";position:absolute;top:-130%;left:-55%;width:35%;height:300%;
  transform:rotate(24deg);background:linear-gradient(90deg,transparent,rgba(255,255,255,.7),transparent);
  transition:left .65s ease;
  pointer-events:none;
}
.feature:hover::after, .step:hover::after, .quote:hover::after { left:135%; }
.feature:hover { transform:translateY(-9px) scale(1.015); }
.step { transition:transform .28s ease, box-shadow .28s ease, border-color .28s ease; }
.step:hover { transform:translateY(-7px);box-shadow:0 16px 34px #35107816;border-color:#d7c6ee; }
.step:before { transition:transform .3s ease,background .3s ease,color .3s ease; }
.step:hover:before { transform:rotate(-8deg) scale(1.12);background:var(--orange);color:white; }
.quote { transition:transform .3s ease,box-shadow .3s ease; }
.quote:hover { transform:translateY(-7px) rotate(-.4deg);box-shadow:0 18px 38px #35107816; }
.faq-list details { transition:border-color .25s ease,box-shadow .25s ease,transform .25s ease; }
.faq-list details:hover { border-color:#cdb9e8;box-shadow:0 8px 22px #3510780c;transform:translateX(4px); }
.faq-list summary:after { transition:transform .25s ease; }
.faq-list details[open] summary:after { transform:rotate(180deg); }
.hero-photo { perspective:900px; }
.hero-photo img { transition:transform .55s cubic-bezier(.2,.7,.2,1),box-shadow .4s ease; }
.hero-photo:hover img { transform:scale(1.025) rotateY(-2deg);box-shadow:0 34px 75px #29134a30; }
.photo-tag { transition:transform .35s ease,box-shadow .35s ease; }
.hero-photo:hover .photo-tag { transform:translateY(-7px) rotate(-1deg);box-shadow:0 18px 38px #24113c28; }
.btn { position:relative;overflow:hidden; }
.btn::after {
  content:"";position:absolute;inset:0;transform:translateX(-120%);
  background:linear-gradient(105deg,transparent 35%,rgba(255,255,255,.24) 50%,transparent 65%);
  transition:transform .55s ease;pointer-events:none;
}
.btn:hover::after { transform:translateX(120%); }
.btn:hover { transform:translateY(-3px) scale(1.025); }
.btn:active { transform:translateY(0) scale(.985); }
.big-box { transition:transform .35s ease,box-shadow .35s ease; }
.promise-art:hover .big-box { transform:translateY(-7px) scale(1.035);box-shadow:0 26px 58px #35107825; }
.form-field input:hover,.form-field select:hover,.form-field textarea:hover { border-color:#bca7dc; }
.social { transition:color .25s ease,letter-spacing .25s ease; }
.social:hover { letter-spacing:.4px; }
@media (prefers-reduced-motion: reduce) {
  .feature,.step,.quote,.faq-list details,.hero-photo img,.photo-tag,.big-box,.btn { transition:none !important; }
  .feature:hover,.step:hover,.quote:hover,.faq-list details:hover,.hero-photo:hover img,.hero-photo:hover .photo-tag,.promise-art:hover .big-box,.btn:hover { transform:none !important; }
  .feature::after,.step::after,.quote::after,.btn::after { display:none !important; }
}
/* Panel visual de planificación */
.plan-dashboard{margin:0 auto 34px;padding:clamp(20px,4vw,36px);border:1px solid #e8ddf5;border-radius:26px;background:linear-gradient(145deg,#fff,#fbf8ff 68%,#fff5e8);box-shadow:0 18px 55px #35107812}.plan-top{display:flex;justify-content:space-between;align-items:flex-start;gap:24px;margin-bottom:26px}.plan-top h3{margin:5px 0;color:var(--purple);font-size:clamp(22px,3vw,30px);line-height:1.15}.plan-top p{max-width:620px;margin:0;color:var(--muted);font-size:14px}.demo-badge{flex:none;padding:7px 11px;border-radius:99px;background:#fff0d9;color:#754200;font-weight:800;font-size:11px;text-transform:uppercase}.plan-grid{display:grid;grid-template-columns:1fr 1fr;gap:24px}.plan-controls,.plan-results{padding:22px;border:1px solid #eee7f5;border-radius:20px;background:#ffffffd9}.plan-controls h4,.plan-results h4{margin:0 0 15px;color:var(--purple)}.control-grid{display:grid;grid-template-columns:1fr 1fr;gap:14px}.plan-control label{display:flex;justify-content:space-between;gap:8px;margin-bottom:6px;color:#40374c;font-size:13px;font-weight:750}.plan-control input,.plan-control select{width:100%;min-height:44px;padding:10px 12px;border:1px solid #dcd1e9;border-radius:11px;background:white;color:var(--ink);font:inherit}.plan-control input:focus,.plan-control select:focus{outline:3px solid #5120a033;border-color:var(--purple2)}.plan-help{font-size:11px;color:var(--muted);margin:7px 0 0}.estimate-total{display:flex;align-items:center;justify-content:space-between;gap:14px;padding:15px 16px;margin-bottom:18px;border-radius:15px;background:linear-gradient(110deg,#f3ecff,#fff5e8)}.estimate-total span{color:#5d5369;font-size:13px;font-weight:700}.estimate-total strong{color:var(--purple);font-size:clamp(19px,2.7vw,27px)}.estimate-total small{display:block;color:var(--muted);font-size:11px;font-weight:500}.circle-grid{display:grid;grid-template-columns:repeat(4,1fr);gap:10px}.metric{text-align:center}.metric-ring{--value:25;position:relative;width:min(76px,18vw);height:min(76px,18vw);margin:0 auto 8px;border-radius:50%;display:grid;place-items:center;background:conic-gradient(var(--orange) calc(var(--value)*1%),#eee8f5 0)}.metric-ring:before{content:"";position:absolute;inset:6px;border-radius:50%;background:#fff}.metric-ring strong{position:relative;color:var(--purple);font-size:16px}.metric label{display:block;color:#554b60;font-size:10px;line-height:1.25;font-weight:750}.plan-explain{margin:18px 0 0;padding:13px 15px;border-left:3px solid var(--orange);border-radius:0 12px 12px 0;background:#fffaf2;color:#635b6d;font-size:12px}.plan-explain strong{color:var(--purple)}.form-progress{display:flex;align-items:center;gap:14px;padding:14px 16px;margin:0 0 20px;border:1px solid #eee7f5;border-radius:16px;background:white}.form-progress-ring{--value:0;width:54px;height:54px;flex:none;border-radius:50%;display:grid;place-items:center;background:conic-gradient(var(--purple2) calc(var(--value)*1%),#eee8f5 0);position:relative}.form-progress-ring:before{content:"";position:absolute;inset:5px;background:white;border-radius:50%}.form-progress-ring strong{position:relative;color:var(--purple);font-size:12px}.form-progress-copy{flex:1}.form-progress-copy strong{display:block;color:var(--purple);font-size:13px}.form-progress-copy span{color:var(--muted);font-size:11px}.form-progress-track{height:6px;margin-top:6px;background:#eee8f5;border-radius:9px;overflow:hidden}.form-progress-track i{height:100%;width:0;display:block;background:linear-gradient(90deg,var(--purple2),var(--orange));transition:width .35s ease}.service-summary{display:grid;grid-template-columns:repeat(3,1fr);gap:12px;margin:26px 0}.summary-chip{padding:15px;border:1px solid var(--line);border-radius:16px;background:white;text-align:center}.summary-chip strong{display:block;color:var(--purple);font-size:16px}.summary-chip span{color:var(--muted);font-size:11px}.floating-quote{position:fixed;right:22px;bottom:22px;z-index:9;padding:12px 17px;border-radius:99px;background:var(--orange);color:white;font-weight:800;box-shadow:0 10px 28px #35107830;transition:transform .2s,opacity .2s}.floating-quote:hover{transform:translateY(-3px)}.floating-quote.is-hidden{opacity:0;pointer-events:none;transform:translateY(12px)}@media(max-width:700px){.plan-top{display:block}.demo-badge{display:inline-flex;margin-top:14px}.plan-grid{grid-template-columns:1fr}.circle-grid{gap:4px}.metric label{font-size:9px}.control-grid{gap:10px}.floating-quote{right:12px;bottom:12px;padding:11px 14px;font-size:13px}.service-summary{grid-template-columns:1fr}}@media(max-width:380px){.control-grid{grid-template-columns:1fr}.plan-controls,.plan-results{padding:16px}.metric-ring{width:62px;height:62px}}@media(prefers-reduced-motion:reduce){*,*::before,*::after{scroll-behavior:auto!important;animation-duration:.01ms!important;transition-duration:.01ms!important}}</style>


<style id="packandgo-personalization-css">
:root{--accent:#351078;--accent-strong:#5120a0;--accent-soft:#f1e8ff;--accent-border:#d5c4ef}
.settings-trigger{border:1px solid #d9cce9;background:#fff;color:var(--purple);padding:10px 14px;border-radius:999px;font:700 13px inherit;cursor:pointer;white-space:nowrap;transition:.2s}
.settings-trigger:hover{background:#f4edff;transform:translateY(-2px)}
.design-panel{position:fixed;z-index:60;right:0;top:0;height:100dvh;width:min(410px,94vw);overflow:auto;background:#fff;color:#241b30;padding:25px;box-shadow:-20px 0 70px #1e10302a;transform:translateX(110%);transition:transform .35s cubic-bezier(.2,.8,.2,1)}
.design-panel.open{transform:translateX(0)}
.panel-backdrop{position:fixed;inset:0;background:#160c28a0;z-index:59;opacity:0;pointer-events:none;transition:opacity .3s}
.panel-backdrop.open{opacity:1;pointer-events:auto}
.panel-head{display:flex;justify-content:space-between;align-items:center;gap:15px}.panel-head h2{margin:4px 0 0;color:#351078;font-size:25px}
.panel-close{border:0;background:#f1ebf8;color:#351078;width:38px;height:38px;border-radius:50%;font-size:25px;cursor:pointer}
.panel-intro{font-size:13px;color:#777080;margin:14px 0 22px}
.setting-group{padding:18px 0;border-top:1px solid #eee8f3}.setting-group h3{font-size:14px;color:#34234c;margin:0 0 12px;display:flex;justify-content:space-between}
.choice-row{display:flex;gap:7px;flex-wrap:wrap}.choice-button{border:1px solid #e3dbea;background:#fff;border-radius:10px;padding:10px 12px;font-size:12px;font-weight:700;color:#51465f;cursor:pointer;transition:.2s}
.choice-button.active,.choice-button:hover{border-color:#5120a0;background:#f3edfc;color:#351078}
.swatch-row{display:grid;grid-template-columns:repeat(4,1fr);gap:8px}.swatch{border:1px solid #e8e1ee;background:#fff;border-radius:11px;padding:9px 5px;display:grid;justify-items:center;gap:6px;font-size:11px;color:#51465f;cursor:pointer}
.swatch span{width:26px;height:26px;border-radius:50%;display:block;box-shadow:inset 0 0 0 2px #ffffffaa}
.swatch.active{outline:2px solid #5120a0;outline-offset:2px}
.range-control{width:100%;accent-color:#5120a0}.range-labels{display:flex;justify-content:space-between;font-size:11px;color:#91889b}
.switch-line{display:flex;justify-content:space-between;align-items:center;font-size:13px;color:#51465f;cursor:pointer}
.switch-line input{width:40px;height:22px;accent-color:#5120a0}
.panel-actions{display:flex;gap:9px;flex-wrap:wrap;padding-top:16px}.panel-actions .btn{font-size:12px;padding:11px 15px;cursor:pointer}
.panel-footnote{font-size:11px;color:#91889b;margin-top:18px}
.concept-note{text-align:center;color:#8b8295;font-size:12px;margin:22px 0 0}
.service-grid{display:grid;grid-template-columns:repeat(3,1fr);gap:20px}
.service-card{border:1px solid var(--line);border-radius:22px;padding:27px;background:#fff;box-shadow:0 10px 32px #29134a08;transition:transform .3s,box-shadow .3s,border-color .3s}
.service-card:hover{transform:translateY(-8px);box-shadow:0 20px 45px #29134a17;border-color:#cdb9e8}
.featured-service{border-color:#d6c5ed;background:linear-gradient(150deg,#fff,#faf6ff)}
.service-top{display:flex;justify-content:space-between;align-items:center;margin-bottom:16px}
.service-icon{font-size:28px;width:54px;height:54px;display:grid;place-items:center;background:#f2eaff;border-radius:16px}
.service-label{font-size:10px;letter-spacing:1.5px;color:var(--orange);font-weight:900}
.service-card h3{color:var(--purple);font-size:20px;margin:0 0 8px}
.service-card p{color:var(--muted);font-size:14px;min-height:66px}
.service-card ul{padding-left:19px;color:var(--muted);font-size:13px;line-height:2}
.service-card>a{display:inline-flex;gap:12px;color:var(--purple);font-weight:800;font-size:13px;margin-top:10px}
.service-card>a b{color:var(--orange);transition:transform .2s}.service-card>a:hover b{transform:translateX(5px)}
/* Paletas de color */
body[data-accent="blue"]{--accent:#124d86;--accent-strong:#1764a5;--accent-soft:#e8f2fc;--accent-border:#c3d9ee}
body[data-accent="green"]{--accent:#105d49;--accent-strong:#16745b;--accent-soft:#e6f4ee;--accent-border:#c0e0d1}
body[data-accent="coral"]{--accent:#a83e36;--accent-strong:#c34d42;--accent-soft:#fff0ec;--accent-border:#f0c9c1}
body[data-accent="purple"]{--accent:#351078;--accent-strong:#5120a0;--accent-soft:#f1e8ff;--accent-border:#d5c4ef}
body[data-accent="blue"] .eyebrow,body[data-accent="blue"] h1,body[data-accent="blue"] .section-head h2,body[data-accent="blue"] .feature h3,body[data-accent="blue"] .promise-copy h2,body[data-accent="blue"] .step h3,body[data-accent="blue"] .service-card h3{color:var(--accent)}
body[data-accent="green"] .eyebrow,body[data-accent="green"] h1,body[data-accent="green"] .section-head h2,body[data-accent="green"] .feature h3,body[data-accent="green"] .promise-copy h2,body[data-accent="green"] .step h3,body[data-accent="green"] .service-card h3{color:var(--accent)}
body[data-accent="coral"] .eyebrow,body[data-accent="coral"] h1,body[data-accent="coral"] .section-head h2,body[data-accent="coral"] .feature h3,body[data-accent="coral"] .promise-copy h2,body[data-accent="coral"] .step h3,body[data-accent="coral"] .service-card h3{color:var(--accent)}
body[data-accent] .btn:not(.orange){background:var(--accent);color:white}
body[data-accent] .btn.outline{background:transparent;color:var(--accent);border-color:var(--accent-border)}
body[data-accent] .feature-icon,body[data-accent] .step:before,body[data-accent] .service-icon{background:var(--accent-soft);color:var(--accent)}
body[data-accent] .links a:hover,body[data-accent] .service-card>a{color:var(--accent)}
body[data-accent] .section-head h2:after{background:var(--orange)}
/* Fondos */
body[data-bg="soft"]{background-image:radial-gradient(ellipse at 10% 12%,rgba(81,32,160,.035),transparent 30%),radial-gradient(ellipse at 90% 80%,rgba(241,132,0,.035),transparent 32%)}
body[data-bg="plain"]{background-image:none}
body[data-bg="plain"] .hero,body[data-bg="plain"] .promise,body[data-bg="plain"] .testimonials,body[data-bg="plain"] .quote-section{background-image:none}
/* Tema oscuro */
body[data-theme="dark"]{background-color:#17131f;color:#eee9f5;background-image:radial-gradient(circle at 8% 12%,rgba(153,111,220,.08) 0 2px,transparent 3px),radial-gradient(ellipse at 95% 70%,rgba(241,132,0,.055),transparent 30%)}
body[data-theme="dark"] header{background:#1d1728ed;border-color:#342a42}
body[data-theme="dark"] .hero{background:linear-gradient(110deg,#20192d,#251d35 65%,#21182d)}
body[data-theme="dark"] .promise,body[data-theme="dark"] .testimonials,body[data-theme="dark"] .quote-section{background:#1c1726}
body[data-theme="dark"] .lead,body[data-theme="dark"] .trust,body[data-theme="dark"] .section-head p,body[data-theme="dark"] .feature p,body[data-theme="dark"] .promise-copy p,body[data-theme="dark"] .promise-list,body[data-theme="dark"] .step p,body[data-theme="dark"] .service-card p,body[data-theme="dark"] .service-card ul,body[data-theme="dark"] .quote p,body[data-theme="dark"] .faq-list details p{color:#c4bacf}
body[data-theme="dark"] .feature,body[data-theme="dark"] .step,body[data-theme="dark"] .quote,body[data-theme="dark"] .service-card,body[data-theme="dark"] .faq-list details,body[data-theme="dark"] .quote-form{background:#282135;border-color:#40344f;color:#eee9f5}
body[data-theme="dark"] .featured-service{background:linear-gradient(150deg,#2c243a,#251e32)}
body[data-theme="dark"] .feature h3,body[data-theme="dark"] .step h3,body[data-theme="dark"] .service-card h3,body[data-theme="dark"] .faq-list summary{color:#d9c6ff}
body[data-theme="dark"] .promise-art{background:#302542}
body[data-theme="dark"] .big-box{background:#211a2d;color:#e5d8ff}
body[data-theme="dark"] .big-box span{color:#c4bacf}
body[data-theme="dark"] .photo-tag{background:#282135;color:#e6dcf3}
body[data-theme="dark"] .form-field label{color:#d9c6ff}
body[data-theme="dark"] .form-field input,body[data-theme="dark"] .form-field select,body[data-theme="dark"] .form-field textarea{background:#1e1929;border-color:#4b3d5d;color:#f4effa}
body[data-theme="dark"] .btn.outline{color:#e2d4f7;border-color:#76628f}
body[data-theme="dark"] .settings-trigger{background:#282135;color:#e7dcf6;border-color:#514263}
body[data-theme="dark"] .cta{background:linear-gradient(115deg,#25163f,#392064)}
body[data-theme="dark"] footer{background:#100d17}
body[data-theme="dark"] .service-icon{background:#3a2d4d}
body[data-theme="dark"] .faq-list details:hover{border-color:#79619b}
body[data-theme="dark"] .panel-backdrop{background:#07050bd9}
body[data-theme="dark"] .section-head h2:after{background:var(--orange)}
body[data-theme="dark"] .hero h1{color:#e5d8ff}
body[data-theme="dark"] .kicker{color:#ffb24d}
body[data-theme="dark"] .form-note,body[data-theme="dark"] .concept-note{color:#a99db8}
body[data-theme="dark"] .service-card>a{color:#d9c6ff}
body[data-theme="dark"] .service-card.featured-service{border-color:#655080}
body[data-theme="dark"] .faq-list details[open]{background:#30263f}
body[data-theme="dark"] .top-link{background:var(--orange)}
body.text-large{font-size:1.08rem}
body.text-small{font-size:.96rem}
body.no-motion *,body.no-motion *:before,body.no-motion *:after{animation:none!important;transition:none!important;scroll-behavior:auto!important}
@media(max-width:850px){.service-grid{grid-template-columns:1fr 1fr}.settings-trigger{font-size:11px;padding:9px 10px}}
@media(max-width:620px){.service-grid{grid-template-columns:1fr}.service-card p{min-height:0}.settings-trigger{padding:8px 9px}.nav{gap:8px}}
/* Panel visual de planificación */
.plan-dashboard{margin:0 auto 34px;padding:clamp(20px,4vw,36px);border:1px solid #e8ddf5;border-radius:26px;background:linear-gradient(145deg,#fff,#fbf8ff 68%,#fff5e8);box-shadow:0 18px 55px #35107812}.plan-top{display:flex;justify-content:space-between;align-items:flex-start;gap:24px;margin-bottom:26px}.plan-top h3{margin:5px 0;color:var(--purple);font-size:clamp(22px,3vw,30px);line-height:1.15}.plan-top p{max-width:620px;margin:0;color:var(--muted);font-size:14px}.demo-badge{flex:none;padding:7px 11px;border-radius:99px;background:#fff0d9;color:#754200;font-weight:800;font-size:11px;text-transform:uppercase}.plan-grid{display:grid;grid-template-columns:1fr 1fr;gap:24px}.plan-controls,.plan-results{padding:22px;border:1px solid #eee7f5;border-radius:20px;background:#ffffffd9}.plan-controls h4,.plan-results h4{margin:0 0 15px;color:var(--purple)}.control-grid{display:grid;grid-template-columns:1fr 1fr;gap:14px}.plan-control label{display:flex;justify-content:space-between;gap:8px;margin-bottom:6px;color:#40374c;font-size:13px;font-weight:750}.plan-control input,.plan-control select{width:100%;min-height:44px;padding:10px 12px;border:1px solid #dcd1e9;border-radius:11px;background:white;color:var(--ink);font:inherit}.plan-control input:focus,.plan-control select:focus{outline:3px solid #5120a033;border-color:var(--purple2)}.plan-help{font-size:11px;color:var(--muted);margin:7px 0 0}.estimate-total{display:flex;align-items:center;justify-content:space-between;gap:14px;padding:15px 16px;margin-bottom:18px;border-radius:15px;background:linear-gradient(110deg,#f3ecff,#fff5e8)}.estimate-total span{color:#5d5369;font-size:13px;font-weight:700}.estimate-total strong{color:var(--purple);font-size:clamp(19px,2.7vw,27px)}.estimate-total small{display:block;color:var(--muted);font-size:11px;font-weight:500}.circle-grid{display:grid;grid-template-columns:repeat(4,1fr);gap:10px}.metric{text-align:center}.metric-ring{--value:25;position:relative;width:min(76px,18vw);height:min(76px,18vw);margin:0 auto 8px;border-radius:50%;display:grid;place-items:center;background:conic-gradient(var(--orange) calc(var(--value)*1%),#eee8f5 0)}.metric-ring:before{content:"";position:absolute;inset:6px;border-radius:50%;background:#fff}.metric-ring strong{position:relative;color:var(--purple);font-size:16px}.metric label{display:block;color:#554b60;font-size:10px;line-height:1.25;font-weight:750}.plan-explain{margin:18px 0 0;padding:13px 15px;border-left:3px solid var(--orange);border-radius:0 12px 12px 0;background:#fffaf2;color:#635b6d;font-size:12px}.plan-explain strong{color:var(--purple)}.form-progress{display:flex;align-items:center;gap:14px;padding:14px 16px;margin:0 0 20px;border:1px solid #eee7f5;border-radius:16px;background:white}.form-progress-ring{--value:0;width:54px;height:54px;flex:none;border-radius:50%;display:grid;place-items:center;background:conic-gradient(var(--purple2) calc(var(--value)*1%),#eee8f5 0);position:relative}.form-progress-ring:before{content:"";position:absolute;inset:5px;background:white;border-radius:50%}.form-progress-ring strong{position:relative;color:var(--purple);font-size:12px}.form-progress-copy{flex:1}.form-progress-copy strong{display:block;color:var(--purple);font-size:13px}.form-progress-copy span{color:var(--muted);font-size:11px}.form-progress-track{height:6px;margin-top:6px;background:#eee8f5;border-radius:9px;overflow:hidden}.form-progress-track i{height:100%;width:0;display:block;background:linear-gradient(90deg,var(--purple2),var(--orange));transition:width .35s ease}.service-summary{display:grid;grid-template-columns:repeat(3,1fr);gap:12px;margin:26px 0}.summary-chip{padding:15px;border:1px solid var(--line);border-radius:16px;background:white;text-align:center}.summary-chip strong{display:block;color:var(--purple);font-size:16px}.summary-chip span{color:var(--muted);font-size:11px}.floating-quote{position:fixed;right:22px;bottom:22px;z-index:9;padding:12px 17px;border-radius:99px;background:var(--orange);color:white;font-weight:800;box-shadow:0 10px 28px #35107830;transition:trans... (4 MB left)
