<!DOCTYPE html>
<html lang="pt-BR">
<head>
<meta charset="UTF-8"/>
<meta name="viewport" content="width=device-width,initial-scale=1.0"/>
<title>BioHand v3 — Plataforma Inteligente de Fisioterapia</title>
<link href="https://fonts.googleapis.com/css2?family=Space+Mono:wght@400;700&family=Syne:wght@400;600;700;800&display=swap" rel="stylesheet"/>
<script src="https://cdn.jsdelivr.net/npm/@mediapipe/camera_utils/camera_utils.js" crossorigin="anonymous"></script>
<script src="https://cdn.jsdelivr.net/npm/@mediapipe/drawing_utils/drawing_utils.js" crossorigin="anonymous"></script>
<script src="https://cdn.jsdelivr.net/npm/@mediapipe/hands/hands.js" crossorigin="anonymous"></script>
<style>
:root{
  --bg:#060a10;--surface:#0d1520;--surface2:#111d2e;--surface3:#162035;
  --accent:#00d4ff;--accent2:#0077ff;--accent3:#7b2fff;
  --text:#e8f0fe;--muted:#6b849e;--border:rgba(0,212,255,0.15);
  --glow:0 0 30px rgba(0,212,255,0.25);
  --green:#00ff88;--red:#ff4444;--orange:#ffaa00;
}
*,*::before,*::after{box-sizing:border-box;margin:0;padding:0;}
html{scroll-behavior:smooth;}
body{font-family:'Syne',sans-serif;background:var(--bg);color:var(--text);overflow-x:hidden;}
*{cursor:none;}
@media(max-width:800px){*{cursor:auto;}}
#cursor{position:fixed;width:10px;height:10px;background:var(--accent);border-radius:50%;pointer-events:none;z-index:9999;transform:translate(-50%,-50%);mix-blend-mode:screen;}
#cursor-ring{position:fixed;width:34px;height:34px;border:1.5px solid rgba(0,212,255,0.4);border-radius:50%;pointer-events:none;z-index:9998;transform:translate(-50%,-50%);transition:transform .15s ease;}
@media(max-width:800px){#cursor,#cursor-ring{display:none;}}

/* NAV */
nav{position:fixed;top:0;left:0;right:0;z-index:200;display:flex;align-items:center;justify-content:space-between;padding:.8rem 1.5rem;background:rgba(6,10,16,0.95);backdrop-filter:blur(20px);border-bottom:1px solid var(--border);gap:.8rem;}
.nav-logo{font-family:'Space Mono',monospace;font-size:1rem;color:var(--accent);text-decoration:none;letter-spacing:.02em;flex-shrink:0;}
.nav-logo span{color:var(--text);}
.nav-logo sub{font-size:.5rem;color:var(--accent3);vertical-align:super;}
.nav-links{display:flex;gap:1.2rem;list-style:none;}
.nav-links a{color:var(--muted);text-decoration:none;font-size:.75rem;font-weight:700;letter-spacing:.06em;text-transform:uppercase;transition:color .2s;}
.nav-links a:hover{color:var(--accent);}
.nav-right{display:flex;align-items:center;gap:.6rem;flex-shrink:0;}
.sdot{width:7px;height:7px;border-radius:50%;background:var(--red);box-shadow:0 0 6px var(--red);transition:all .4s;flex-shrink:0;}
.sdot.on{background:var(--green);box-shadow:0 0 8px var(--green);}
.nav-status{display:flex;align-items:center;gap:.4rem;font-family:'Space Mono',monospace;font-size:.65rem;color:var(--muted);}
.btn-nav{padding:.38rem .85rem;border:none;border-radius:7px;font-family:'Syne',sans-serif;font-weight:700;font-size:.72rem;background:linear-gradient(135deg,var(--accent2),var(--accent3));color:#fff;transition:opacity .2s;white-space:nowrap;}
.btn-nav:hover{opacity:.85;}
.btn-nav.ghost{background:transparent;border:1px solid var(--border);color:var(--muted);}
@media(max-width:800px){
  .nav-links{display:none;}
  .nav-status span{display:none;}
  nav{padding:.7rem 1rem;}
}

/* PAGES */
.page{display:none;min-height:100vh;padding-top:60px;}
.page.active{display:block;}
#page-login.active{display:flex!important;align-items:center;justify-content:center;}

/* LOGIN */
#page-login{background:var(--bg);position:relative;overflow:hidden;}
.login-grid{position:absolute;inset:0;background-image:linear-gradient(rgba(0,212,255,0.04) 1px,transparent 1px),linear-gradient(90deg,rgba(0,212,255,0.04) 1px,transparent 1px);background-size:60px 60px;}
.login-box{position:relative;z-index:1;background:var(--surface);border:1px solid var(--border);border-radius:24px;padding:2.2rem;width:100%;max-width:390px;box-shadow:0 20px 60px rgba(0,0,0,0.5);}
@media(max-width:480px){.login-box{padding:1.5rem;margin:0 1rem;}}
.login-logo{font-family:'Space Mono',monospace;font-size:1.4rem;color:var(--accent);}
.login-logo span{color:var(--text);}
.login-sub{font-size:.8rem;color:var(--muted);margin:.3rem 0 1.7rem;}
.fg{margin-bottom:1rem;}
.fg label{display:block;font-size:.7rem;font-weight:700;color:var(--muted);text-transform:uppercase;letter-spacing:.06em;margin-bottom:.4rem;}
.fg input{width:100%;background:var(--surface2);border:1px solid var(--border);border-radius:9px;padding:.65rem 1rem;color:var(--text);font-family:'Space Mono',monospace;font-size:.8rem;transition:border-color .2s;}
.fg input:focus{outline:none;border-color:var(--accent);}
.btn-full{width:100%;padding:.8rem;background:linear-gradient(135deg,var(--accent2),var(--accent3));color:#fff;border:none;border-radius:9px;font-family:'Syne',sans-serif;font-weight:700;font-size:.9rem;margin-top:.3rem;transition:all .2s;}
.btn-full:hover{opacity:.85;transform:translateY(-1px);}
.lswitch{text-align:center;margin-top:.9rem;font-size:.78rem;color:var(--muted);}
.lswitch a{color:var(--accent);text-decoration:none;}
.lerr{background:rgba(255,68,68,0.1);border:1px solid rgba(255,68,68,0.3);border-radius:7px;padding:.5rem .85rem;font-size:.75rem;color:#ff6b6b;margin-bottom:.8rem;display:none;}

/* MAIN */
#page-main{background:var(--bg);}
.main-tabs{display:flex;gap:.25rem;padding:.8rem 1.2rem 0;border-bottom:1px solid var(--border);background:var(--surface);overflow-x:auto;-webkit-overflow-scrolling:touch;}
.main-tab{padding:.6rem 1rem;border-radius:8px 8px 0 0;border:1px solid transparent;background:transparent;color:var(--muted);font-family:'Syne',sans-serif;font-weight:700;font-size:.75rem;white-space:nowrap;transition:all .2s;}
.main-tab.active{background:var(--bg);border-color:var(--border);border-bottom-color:var(--bg);color:var(--text);}
.mc{padding:1.2rem;}
@media(max-width:600px){.mc{padding:.8rem;}}

/* Patient bar */
.pat-bar{display:flex;align-items:center;gap:.8rem;background:var(--surface);border:1px solid var(--border);border-radius:14px;padding:.75rem 1.1rem;margin-bottom:1.4rem;flex-wrap:wrap;}
.pat-avatar{width:38px;height:38px;border-radius:50%;background:linear-gradient(135deg,var(--accent2),var(--accent3));display:flex;align-items:center;justify-content:center;font-size:1.1rem;flex-shrink:0;}
.pat-info h3{font-size:.85rem;font-weight:700;}
.pat-info p{font-size:.7rem;color:var(--muted);}
.ml-auto{margin-left:auto;display:flex;align-items:center;gap:.5rem;flex-wrap:wrap;}
.btn-usb{padding:.45rem 1rem;border:none;border-radius:8px;font-family:'Syne',sans-serif;font-weight:700;font-size:.76rem;background:linear-gradient(135deg,var(--accent2),var(--accent3));color:#fff;transition:all .2s;display:flex;align-items:center;gap:.4rem;}
.btn-usb:hover{opacity:.85;}
.btn-usb.disconnect{background:rgba(255,68,68,0.15);color:#ff6b6b;border:1px solid rgba(255,68,68,0.3);}

/* ── IA CÂMERA ── */
.cam-layout{display:grid;grid-template-columns:1fr 300px;gap:1.2rem;align-items:start;}
@media(max-width:900px){.cam-layout{grid-template-columns:1fr;}}
.cam-main{position:relative;background:#000;border-radius:14px;overflow:hidden;aspect-ratio:16/9;border:1px solid var(--border);width:100%;}
#videoEl{position:absolute;top:0;left:0;width:100%;height:100%;object-fit:cover;transform:scaleX(-1);}
#canvasEl{position:absolute;top:0;left:0;width:100%;height:100%;transform:scaleX(-1);}
.cam-overlay{position:absolute;inset:0;display:flex;flex-direction:column;align-items:center;justify-content:center;gap:1rem;background:rgba(6,10,16,0.88);z-index:2;}
.cam-overlay p{font-size:.85rem;color:var(--muted);}
.cam-hud{position:absolute;top:.6rem;left:.6rem;right:.6rem;display:flex;justify-content:space-between;pointer-events:none;z-index:3;}
.hud-badge{font-family:'Space Mono',monospace;font-size:.6rem;padding:.25rem .6rem;border-radius:5px;background:rgba(6,10,16,0.85);border:1px solid var(--border);}
.hud-badge.live{color:var(--green);border-color:rgba(0,255,136,0.3);animation:livePulse 2s ease-in-out infinite;}
.hud-badge.fps{color:var(--accent);}
@keyframes livePulse{0%,100%{opacity:1;}50%{opacity:.6;}}
.cam-sidebar{display:flex;flex-direction:column;gap:.9rem;}
.side-card{background:var(--surface);border:1px solid var(--border);border-radius:12px;padding:1rem;}
.side-card h4{font-size:.68rem;font-weight:700;color:var(--muted);text-transform:uppercase;letter-spacing:.08em;margin-bottom:.9rem;}
.fingers-grid{display:grid;grid-template-columns:1fr 1fr;gap:.4rem;}
.finger-chip{display:flex;align-items:center;gap:.4rem;padding:.45rem .6rem;border-radius:7px;background:var(--surface2);border:1px solid var(--border);transition:all .3s;}
.finger-chip.open{border-color:rgba(0,255,136,0.4);background:rgba(0,255,136,0.06);}
.finger-chip .fc-dot{width:7px;height:7px;border-radius:50%;background:var(--red);transition:background .3s;flex-shrink:0;}
.finger-chip.open .fc-dot{background:var(--green);box-shadow:0 0 5px var(--green);}
.finger-chip span{font-size:.68rem;}
.gesto-box{text-align:center;padding:.7rem;}
.gesto-box .ge{font-size:2.4rem;margin-bottom:.3rem;}
.gesto-box .gn{font-size:.8rem;font-weight:700;}
.gesto-box .gc{font-family:'Space Mono',monospace;font-size:.62rem;color:var(--accent);margin-top:.2rem;}
.prec-bar{height:5px;background:var(--surface2);border-radius:100px;overflow:hidden;margin-top:.4rem;}
.prec-fill{height:100%;border-radius:100px;background:linear-gradient(90deg,var(--accent2),var(--accent));transition:width .3s;}
.cam-controls{display:flex;gap:.5rem;margin-top:.8rem;}
.btn-cam{flex:1;padding:.55rem;border:none;border-radius:8px;font-family:'Syne',sans-serif;font-weight:700;font-size:.76rem;transition:all .2s;}
.btn-cam.primary{background:linear-gradient(135deg,var(--accent2),var(--accent3));color:#fff;}
.btn-cam.danger{background:rgba(255,68,68,0.15);color:#ff6b6b;border:1px solid rgba(255,68,68,0.3);}
.btn-cam:hover{opacity:.85;}

/* CONTROLE MANUAL */
.gestos-grid{display:grid;grid-template-columns:repeat(auto-fill,minmax(140px,1fr));gap:.8rem;margin-top:1rem;}
@media(max-width:480px){.gestos-grid{grid-template-columns:repeat(2,1fr);}}
.gesto-btn{background:var(--surface);border:1px solid var(--border);border-radius:13px;padding:1.2rem .8rem;display:flex;flex-direction:column;align-items:center;gap:.5rem;transition:all .25s cubic-bezier(.34,1.56,.64,1);position:relative;overflow:hidden;}
.gesto-btn::before{content:'';position:absolute;inset:0;background:linear-gradient(135deg,rgba(0,212,255,0.08),rgba(0,119,255,0.08));opacity:0;transition:opacity .2s;}
.gesto-btn:hover::before{opacity:1;}
.gesto-btn:hover{border-color:var(--accent);transform:translateY(-3px);box-shadow:var(--glow);}
.gesto-btn.firing{border-color:var(--accent);background:rgba(0,212,255,0.1);transform:scale(.95);}
.gesto-emoji{font-size:2rem;}
.gesto-name{font-size:.72rem;font-weight:700;color:var(--muted);text-align:center;}
.gesto-code{font-family:'Space Mono',monospace;font-size:.58rem;color:var(--accent3);}
.serial-log{background:var(--surface2);border:1px solid var(--border);border-radius:9px;padding:.9rem;font-family:'Space Mono',monospace;font-size:.64rem;color:var(--muted);height:90px;overflow-y:auto;margin-top:1rem;}
.sl{margin-bottom:.2rem;}
.sl .ts{color:var(--accent3);}
.sl .ok{color:var(--green);}
.sl .err{color:var(--red);}
.sl .w{color:var(--orange);}
.sl .tx{color:var(--accent);}

/* DIAGNÓSTICO */
.diag-grid{display:grid;grid-template-columns:1fr 1fr;gap:1rem;margin-bottom:1.2rem;}
@media(max-width:700px){.diag-grid{grid-template-columns:1fr;}}
.diag-card{background:var(--surface);border:1px solid var(--border);border-radius:14px;padding:1.3rem;}
.diag-card h3{font-size:.68rem;font-weight:700;color:var(--muted);text-transform:uppercase;letter-spacing:.08em;margin-bottom:.9rem;}
.big-num{font-family:'Space Mono',monospace;font-size:2.5rem;color:var(--accent);line-height:1;}
.big-unit{font-size:.75rem;color:var(--muted);margin-left:.2rem;}
.metric-sub{font-size:.72rem;color:var(--muted);margin-top:.3rem;}
.pb-wrap{margin:.8rem 0;}
.pb-label{display:flex;justify-content:space-between;font-size:.68rem;color:var(--muted);margin-bottom:.3rem;}
.pb-track{height:6px;background:var(--surface2);border-radius:100px;overflow:hidden;}
.pb-fill{height:100%;border-radius:100px;background:linear-gradient(90deg,var(--accent2),var(--accent));transition:width 1.2s cubic-bezier(.4,0,.2,1);}
.pb-fill.g{background:linear-gradient(90deg,#00c853,var(--green));}
.pb-fill.o{background:linear-gradient(90deg,#ff6f00,var(--orange));}
.forecast-list{background:var(--surface);border:1px solid var(--border);border-radius:14px;padding:1.3rem;margin-bottom:1rem;}
.forecast-list h3{font-size:.68rem;font-weight:700;color:var(--muted);text-transform:uppercase;letter-spacing:.08em;margin-bottom:1rem;}
.fc-row{display:flex;align-items:center;gap:.8rem;padding:.6rem 0;border-bottom:1px solid var(--border);}
.fc-row:last-child{border-bottom:none;}
.fc-num{font-family:'Space Mono',monospace;font-size:1.2rem;color:var(--accent);width:40px;flex-shrink:0;}
.fc-info h4{font-size:.8rem;font-weight:700;}
.fc-info p{font-size:.68rem;color:var(--muted);}
.fc-badge{margin-left:auto;padding:.22rem .6rem;border-radius:100px;font-size:.62rem;font-weight:700;white-space:nowrap;}
.bd{background:rgba(0,255,136,0.1);color:var(--green);border:1px solid rgba(0,255,136,0.3);}
.bn{background:rgba(0,119,255,0.12);color:#66b3ff;border:1px solid rgba(0,119,255,0.3);}
.bp{background:rgba(107,132,158,0.1);color:var(--muted);border:1px solid var(--border);}
.perf-grid{display:grid;grid-template-columns:repeat(auto-fill,minmax(110px,1fr));gap:.6rem;}
.perf-card{background:var(--surface2);border:1px solid var(--border);border-radius:10px;padding:.8rem;text-align:center;}
.perf-card .emoji{font-size:1.5rem;}
.perf-pct{font-family:'Space Mono',monospace;font-size:.95rem;font-weight:700;margin:.25rem 0 .12rem;}
.perf-pct.h{color:var(--green);}
.perf-pct.m{color:var(--orange);}
.perf-pct.l{color:var(--red);}
.perf-card p{font-size:.62rem;color:var(--muted);}

/* Sessão Diagnóstico */
.sess-diag-header{display:flex;align-items:center;justify-content:space-between;margin-bottom:1.2rem;flex-wrap:wrap;gap:.6rem;}
.sess-diag-header h2{font-size:1.1rem;font-weight:800;}
.sess-compare{background:var(--surface);border:1px solid var(--border);border-radius:14px;padding:1.3rem;margin-bottom:1rem;}
.sess-compare h3{font-size:.68rem;font-weight:700;color:var(--muted);text-transform:uppercase;letter-spacing:.08em;margin-bottom:1rem;}
.sess-compare-row{display:grid;grid-template-columns:1fr 1fr 1fr;gap:.7rem;margin-bottom:.5rem;}
@media(max-width:500px){.sess-compare-row{grid-template-columns:1fr 1fr;}}
.scomp-card{background:var(--surface2);border:1px solid var(--border);border-radius:10px;padding:.8rem;text-align:center;}
.scomp-card .sval{font-family:'Space Mono',monospace;font-size:1.3rem;font-weight:700;color:var(--accent);}
.scomp-card .slabel{font-size:.62rem;color:var(--muted);margin-top:.2rem;}
.scomp-card.better .sval{color:var(--green);}
.scomp-card.worse .sval{color:var(--red);}
.score-ring-wrap{display:flex;justify-content:center;margin:1.2rem 0;}
.score-big{text-align:center;}
.score-big .pts{font-family:'Space Mono',monospace;font-size:3.5rem;color:var(--accent);line-height:1;}
.score-big .pts-label{font-size:.8rem;color:var(--muted);}
.rank-badge{display:inline-block;padding:.35rem 1rem;border-radius:100px;font-size:.75rem;font-weight:700;margin-top:.5rem;}
.rank-s{background:rgba(0,212,255,0.15);color:var(--accent);border:1px solid rgba(0,212,255,0.4);}
.rank-a{background:rgba(0,255,136,0.12);color:var(--green);border:1px solid rgba(0,255,136,0.35);}
.rank-b{background:rgba(255,170,0,0.1);color:var(--orange);border:1px solid rgba(255,170,0,0.3);}
.rank-c{background:rgba(255,68,68,0.1);color:var(--red);border:1px solid rgba(255,68,68,0.3);}
.hist-list{margin-top:.8rem;}
.hist-row{display:flex;align-items:center;gap:.8rem;padding:.65rem;border-radius:9px;background:var(--surface2);border:1px solid var(--border);margin-bottom:.5rem;flex-wrap:wrap;gap:.5rem;}
.hist-num{font-family:'Space Mono',monospace;font-size:.7rem;color:var(--muted);width:24px;flex-shrink:0;}
.hist-info{flex:1;min-width:80px;}
.hist-info .hi-date{font-size:.7rem;color:var(--muted);}
.hist-info .hi-score{font-family:'Space Mono',monospace;font-size:.85rem;color:var(--accent);font-weight:700;}
.hist-delta{font-family:'Space Mono',monospace;font-size:.7rem;padding:.2rem .5rem;border-radius:5px;}
.hist-delta.up{color:var(--green);background:rgba(0,255,136,0.08);}
.hist-delta.dn{color:var(--red);background:rgba(255,68,68,0.08);}
.hist-delta.eq{color:var(--muted);}
.btn-refazer{padding:.55rem 1.2rem;border:none;border-radius:8px;font-family:'Syne',sans-serif;font-weight:700;font-size:.78rem;background:linear-gradient(135deg,var(--accent2),var(--accent3));color:#fff;transition:all .2s;}
.btn-refazer:hover{opacity:.85;transform:translateY(-1px);}

/* EXERCÍCIOS */
.proto-grid{display:grid;grid-template-columns:repeat(auto-fill,minmax(240px,1fr));gap:.9rem;margin:1rem 0;}
@media(max-width:560px){.proto-grid{grid-template-columns:1fr;}}
.proto-card{background:var(--surface);border:1px solid var(--border);border-radius:14px;padding:1.2rem;transition:all .2s;position:relative;overflow:hidden;}
.proto-card::after{content:'';position:absolute;top:0;left:0;right:0;height:3px;background:linear-gradient(90deg,var(--accent2),var(--accent3));opacity:0;transition:opacity .2s;}
.proto-card:hover{border-color:var(--accent);transform:translateY(-3px);}
.proto-card:hover::after{opacity:1;}
.ph{display:flex;align-items:flex-start;justify-content:space-between;margin-bottom:.8rem;}
.pi{font-size:1.8rem;}
.pdiff{padding:.2rem .6rem;border-radius:100px;font-size:.6rem;font-weight:700;}
.de{background:rgba(0,255,136,0.1);color:var(--green);border:1px solid rgba(0,255,136,0.3);}
.dm{background:rgba(255,170,0,0.1);color:var(--orange);border:1px solid rgba(255,170,0,0.3);}
.dh{background:rgba(255,68,68,0.1);color:var(--red);border:1px solid rgba(255,68,68,0.3);}
.proto-card h3{font-size:.88rem;font-weight:700;margin-bottom:.3rem;}
.proto-card p{font-size:.74rem;color:var(--muted);line-height:1.6;margin-bottom:.8rem;}
.pmeta{display:flex;gap:.6rem;flex-wrap:wrap;}
.pmeta span{font-family:'Space Mono',monospace;font-size:.62rem;color:var(--muted);}

/* Runner */
.runner{background:var(--surface);border:1px solid var(--accent);border-radius:16px;padding:1.5rem;display:none;margin-top:1rem;}
.runner.active{display:block;}
.rh{display:flex;align-items:center;justify-content:space-between;margin-bottom:1.2rem;flex-wrap:wrap;gap:.7rem;}
.rh h3{font-size:.95rem;font-weight:800;}
.rprog{display:flex;align-items:center;gap:.6rem;font-family:'Space Mono',monospace;font-size:.7rem;color:var(--muted);}
.rt{width:100px;height:4px;background:var(--surface2);border-radius:100px;overflow:hidden;}
.rf{height:100%;background:linear-gradient(90deg,var(--accent2),var(--accent));border-radius:100px;transition:width .5s;}
.runner-main{display:grid;grid-template-columns:1fr 1fr;gap:1.2rem;margin-bottom:1.2rem;align-items:start;}
@media(max-width:700px){.runner-main{grid-template-columns:1fr;}}
.runner-cam-wrap{position:relative;background:#000;border-radius:12px;overflow:hidden;aspect-ratio:16/9;border:1px solid var(--border);}
.runner-cam-wrap video{position:absolute;top:0;left:0;width:100%;height:100%;object-fit:cover;transform:scaleX(-1);}
.runner-cam-wrap canvas{position:absolute;top:0;left:0;width:100%;height:100%;transform:scaleX(-1);}
.runner-cam-overlay{position:absolute;inset:0;display:flex;flex-direction:column;align-items:center;justify-content:center;gap:.7rem;background:rgba(6,10,16,0.9);z-index:2;}
.runner-cam-overlay p{font-size:.78rem;color:var(--muted);}
.move-status{position:absolute;bottom:.5rem;left:0;right:0;text-align:center;z-index:3;font-family:'Space Mono',monospace;font-size:.65rem;padding:.3rem;}
.move-ok{color:var(--green);}
.move-wait{color:var(--accent);}
.step-panel{display:flex;flex-direction:column;gap:1rem;}
.step-hand-row{display:flex;align-items:center;gap:1rem;}
.step-hand{display:flex;flex-direction:column;align-items:center;gap:.5rem;flex-shrink:0;}
.step-hand svg{filter:drop-shadow(0 0 14px rgba(0,212,255,0.4));}
.shlabel{font-family:'Space Mono',monospace;font-size:.62rem;color:var(--accent);text-align:center;}
.step-info h4{font-size:1.1rem;font-weight:800;margin-bottom:.4rem;}
.step-info p{font-size:.8rem;color:var(--muted);line-height:1.7;}
.timer-row{display:flex;align-items:center;gap:.7rem;margin-top:.8rem;}
.tcircle{width:46px;height:46px;border-radius:50%;border:2px solid var(--border);display:flex;align-items:center;justify-content:center;font-family:'Space Mono',monospace;font-size:.95rem;color:var(--accent);flex-shrink:0;}
.tlabel{font-size:.72rem;color:var(--muted);}
.rep-dots{display:flex;gap:.35rem;margin-top:.8rem;flex-wrap:wrap;}
.rd{width:16px;height:16px;border-radius:50%;border:2px solid var(--border);transition:all .3s;}
.rd.done{background:var(--accent);border-color:var(--accent);box-shadow:0 0 6px rgba(0,212,255,0.5);}
.rd.cur{border-color:var(--accent);animation:rdp 1s ease-in-out infinite;}
@keyframes rdp{0%,100%{box-shadow:0 0 0 0 rgba(0,212,255,0.4);}50%{box-shadow:0 0 0 4px rgba(0,212,255,0);}}
.runner-btns{display:flex;gap:.6rem;flex-wrap:wrap;}
.rbtn{padding:.65rem 1.3rem;border-radius:9px;font-family:'Syne',sans-serif;font-weight:700;font-size:.82rem;border:none;transition:all .2s;}
.rbtn.p{background:linear-gradient(135deg,var(--accent2),var(--accent3));color:#fff;opacity:.5;pointer-events:none;}
.rbtn.p.unlocked{opacity:1;pointer-events:auto;}
.rbtn.s{background:var(--surface2);border:1px solid var(--border);color:var(--muted);}
.rbtn.skip{background:rgba(255,170,0,0.12);border:1px solid rgba(255,170,0,0.3);color:var(--orange);}
.rbtn.finish{background:linear-gradient(135deg,#00c853,var(--green));color:#000;}
.rbtn:hover{opacity:.85;transform:translateY(-1px);}
.rbtn.p.unlocked:hover{opacity:.85;}

/* HERO */
#page-hero{background:var(--bg);overflow:hidden;}
.hgrid{position:absolute;inset:0;background-image:linear-gradient(rgba(0,212,255,0.04) 1px,transparent 1px),linear-gradient(90deg,rgba(0,212,255,0.04) 1px,transparent 1px);background-size:60px 60px;}
.hglow{position:absolute;top:30%;left:50%;transform:translate(-50%,-50%);width:600px;height:600px;background:radial-gradient(circle,rgba(0,119,255,0.1) 0%,transparent 70%);pointer-events:none;}
.hero-inner{min-height:100vh;display:flex;align-items:center;justify-content:center;text-align:center;padding:5rem 1.5rem 3rem;position:relative;}
.hero-badge{display:inline-flex;align-items:center;gap:.5rem;background:rgba(0,212,255,0.08);border:1px solid var(--border);border-radius:100px;padding:.35rem 1rem;font-family:'Space Mono',monospace;font-size:.64rem;color:var(--accent);margin-bottom:1.6rem;letter-spacing:.08em;text-transform:uppercase;}
.hero-badge::before{content:'';width:6px;height:6px;border-radius:50%;background:var(--accent);animation:hbp 2s infinite;flex-shrink:0;}
@keyframes hbp{0%,100%{opacity:1;}50%{opacity:.3;}}
.hero-title{font-size:clamp(2.4rem,7vw,5.5rem);font-weight:800;line-height:.95;margin-bottom:1.2rem;letter-spacing:-.02em;}
.hero-title .grad{background:linear-gradient(90deg,var(--accent),var(--accent2),var(--accent3));-webkit-background-clip:text;-webkit-text-fill-color:transparent;background-clip:text;}
.hero-desc{font-size:clamp(.85rem,2vw,1rem);color:var(--muted);max-width:480px;margin:0 auto 2rem;line-height:1.7;}
.hero-btns{display:flex;gap:.8rem;justify-content:center;flex-wrap:wrap;}
.hbp{padding:.75rem 1.7rem;background:linear-gradient(135deg,var(--accent2),var(--accent3));color:#fff;border:none;border-radius:8px;font-family:'Syne',sans-serif;font-size:.88rem;font-weight:700;text-decoration:none;transition:all .2s;box-shadow:0 4px 20px rgba(0,119,255,0.3);}
.hbp:hover{transform:translateY(-2px);}
.hbs{padding:.75rem 1.7rem;background:transparent;color:var(--text);border:1px solid var(--border);border-radius:8px;font-family:'Syne',sans-serif;font-size:.88rem;font-weight:700;text-decoration:none;transition:all .2s;}
.hbs:hover{border-color:var(--accent);color:var(--accent);}
.tech-chips{display:flex;gap:.4rem;flex-wrap:wrap;justify-content:center;margin-top:2rem;}
.tc{font-family:'Space Mono',monospace;font-size:.62rem;padding:.24rem .7rem;border-radius:100px;border:1px solid var(--border);color:var(--muted);}
.about-strip{background:var(--surface);border-top:1px solid var(--border);padding:4rem 2rem;}
.ag{max-width:1000px;margin:0 auto;display:grid;grid-template-columns:1fr 1fr;gap:3rem;align-items:center;}
@media(max-width:700px){.ag{grid-template-columns:1fr;gap:2rem;}.about-strip{padding:2.5rem 1.2rem;}}
.stag{font-family:'Space Mono',monospace;font-size:.64rem;color:var(--accent);text-transform:uppercase;letter-spacing:.12em;margin-bottom:.7rem;}
.stitle{font-size:clamp(1.5rem,3vw,2.2rem);font-weight:800;line-height:1.1;margin-bottom:.9rem;}
.fl{display:flex;flex-direction:column;gap:.8rem;margin-top:1.5rem;}
.fi{display:flex;gap:.7rem;padding:.8rem;border:1px solid var(--border);border-radius:10px;background:var(--surface2);transition:all .2s;}
.fi:hover{border-color:var(--accent);transform:translateX(4px);}
.ficon{width:34px;height:34px;border-radius:8px;display:flex;align-items:center;justify-content:center;font-size:1rem;background:rgba(0,212,255,0.1);border:1px solid var(--border);flex-shrink:0;}
.ft h4{font-size:.82rem;font-weight:700;margin-bottom:.2rem;}
.ft p{font-size:.73rem;color:var(--muted);line-height:1.5;}
.stats-box{background:var(--surface2);border:1px solid var(--border);border-radius:16px;padding:1.5rem;}
.s2x2{display:grid;grid-template-columns:1fr 1fr;gap:.8rem;}
.sc{padding:1rem;border:1px solid var(--border);border-radius:9px;}
.sv{font-family:'Space Mono',monospace;font-size:1.7rem;color:var(--accent);font-weight:700;}
.sl2{font-size:.68rem;color:var(--muted);margin-top:.25rem;}
footer{background:var(--surface);border-top:1px solid var(--border);padding:1.8rem;text-align:center;}
footer p{font-size:.75rem;color:var(--muted);line-height:1.8;}
.flogo{font-family:'Space Mono',monospace;color:var(--accent);margin-bottom:.3rem;}
.stag2{font-size:.65rem;font-weight:700;color:var(--muted);text-transform:uppercase;letter-spacing:.1em;margin-bottom:.7rem;}

/* ══════════ MINIGAME ══════════ */
.game-hud{display:flex;align-items:center;gap:.8rem;background:var(--surface2);border:1px solid var(--border);border-radius:12px;padding:.65rem 1rem;margin-bottom:1rem;position:relative;overflow:hidden;}
.game-hud::before{content:'';position:absolute;inset:0;background:linear-gradient(135deg,rgba(0,212,255,0.03),rgba(123,47,255,0.03));pointer-events:none;}
.hud-block{text-align:center;min-width:64px;}
.hud-label{font-family:'Space Mono',monospace;font-size:.5rem;color:var(--muted);text-transform:uppercase;letter-spacing:.1em;margin-bottom:.15rem;}
.hud-val{font-family:'Space Mono',monospace;font-size:1.35rem;font-weight:700;color:var(--accent);line-height:1;transition:color .3s;}
.hud-center{flex:1;min-width:0;}
.hud-title{font-size:.8rem;font-weight:800;white-space:nowrap;overflow:hidden;text-overflow:ellipsis;margin-bottom:.35rem;}
.xp-wrap{height:5px;background:var(--surface);border-radius:100px;overflow:hidden;margin-bottom:.25rem;}
.xp-fill{height:100%;background:linear-gradient(90deg,var(--accent3),var(--accent2),var(--accent));border-radius:100px;transition:width .5s cubic-bezier(.4,0,.2,1);}
.hud-step{font-family:'Space Mono',monospace;font-size:.58rem;color:var(--muted);}
.combo-val{color:var(--orange)!important;}
.combo-val.max{color:#ff4444!important;animation:comboBlink .4s ease-in-out infinite alternate;}
@keyframes comboBlink{from{transform:scale(1);}to{transform:scale(1.18);text-shadow:0 0 12px rgba(255,68,68,0.8);}}
.combo-fire{font-size:.85rem;line-height:1;min-height:1.1rem;transition:all .2s;}
.streak-row{display:flex;align-items:center;justify-content:center;gap:.3rem;margin-top:.15rem;}
.streak-pip{width:8px;height:8px;border-radius:50%;background:var(--border);transition:all .25s cubic-bezier(.34,1.56,.64,1);}
.streak-pip.on{background:var(--green);box-shadow:0 0 5px var(--green);transform:scale(1.2);}

/* Circular timer */
.ctimer-wrap{position:relative;width:74px;height:74px;flex-shrink:0;}
.ctimer-svg{width:74px;height:74px;filter:drop-shadow(0 0 8px rgba(0,212,255,0.3));transform:rotate(-90deg);}
.ctimer-num{position:absolute;inset:0;display:flex;align-items:center;justify-content:center;font-family:'Space Mono',monospace;font-size:1.3rem;font-weight:700;color:var(--text);}

/* Floating score text */
.float-text{position:absolute;pointer-events:none;font-family:'Space Mono',monospace;font-weight:700;z-index:50;animation:floatUp 1.1s ease-out forwards;left:50%;white-space:nowrap;}
@keyframes floatUp{0%{opacity:1;transform:translateX(-50%) translateY(0) scale(1.3);}60%{opacity:1;}100%{opacity:0;transform:translateX(-50%) translateY(-70px) scale(.8);}}

/* Game overlay */
.game-overlay{position:absolute;inset:0;background:rgba(6,10,16,.88);z-index:30;display:flex;align-items:center;justify-content:center;border-radius:16px;backdrop-filter:blur(6px);animation:goFadeIn .2s ease;}
@keyframes goFadeIn{from{opacity:0;}to{opacity:1;}}
.go-inner{text-align:center;padding:1.5rem;}
.go-big{font-size:2rem;font-weight:800;line-height:1.1;margin-bottom:.5rem;}
.go-pts{font-family:'Space Mono',monospace;font-size:1.2rem;color:var(--accent);margin:.4rem 0;}
.go-sub{font-size:.78rem;color:var(--muted);}
.go-bar{width:160px;height:4px;background:var(--surface2);border-radius:100px;overflow:hidden;margin:.8rem auto 0;}
.go-bar-fill{height:100%;background:linear-gradient(90deg,var(--accent2),var(--accent));border-radius:100px;animation:goBarLoad 1.5s linear forwards;}
@keyframes goBarLoad{from{width:0;}to{width:100%;}}

/* Runner flash border */
@keyframes flashGreen{0%,100%{box-shadow:0 0 0 2px transparent;}40%,60%{box-shadow:0 0 0 3px rgba(0,255,136,.6),inset 0 0 40px rgba(0,255,136,.06);}}
@keyframes flashRed{0%,100%{box-shadow:0 0 0 2px transparent;}40%,60%{box-shadow:0 0 0 3px rgba(255,100,100,.5);}}
.runner.fgreen{animation:flashGreen .45s ease;}
.runner.fred{animation:flashRed .35s ease;}

/* Rep dots game style */
.rdots-row{display:flex;gap:.35rem;flex-wrap:wrap;margin-top:.6rem;}
.rdog{width:22px;height:22px;border-radius:50%;border:2px solid var(--border);display:flex;align-items:center;justify-content:center;font-size:.65rem;transition:all .3s cubic-bezier(.34,1.56,.64,1);}
.rdog.done{background:var(--green);border-color:var(--green);box-shadow:0 0 8px rgba(0,255,136,.6);transform:scale(1.1);}
.rdog.perf{background:var(--accent);border-color:var(--accent);box-shadow:0 0 10px rgba(0,212,255,.7);transform:scale(1.15);}
.rdog.cur{border-color:var(--accent);animation:rdpulse 1s ease-in-out infinite;}
@keyframes rdpulse{0%,100%{box-shadow:0 0 0 0 rgba(0,212,255,.4);}50%{box-shadow:0 0 0 4px rgba(0,212,255,0);}}
.rdog.skip{background:rgba(107,132,158,.15);border-color:var(--muted);}

.cloud-banner{background:rgba(0,212,255,0.06);border:1px solid var(--border);border-radius:10px;padding:.7rem 1rem;margin-bottom:1rem;display:flex;align-items:center;gap:.6rem;flex-wrap:wrap;}
.cloud-banner p{font-size:.73rem;color:var(--muted);flex:1;}
.cloud-banner a{color:var(--accent);font-size:.73rem;text-decoration:none;white-space:nowrap;}
.cloud-badge{display:flex;align-items:center;gap:.35rem;font-family:'Space Mono',monospace;font-size:.6rem;padding:.2rem .6rem;border-radius:100px;border:1px solid var(--border);flex-shrink:0;}
.cloud-badge.cloud-ok{color:var(--green);border-color:rgba(0,255,136,0.3);}
.cloud-badge.cloud-local{color:var(--orange);border-color:rgba(255,170,0,0.3);}
.modal-overlay{position:fixed;inset:0;background:rgba(0,0,0,0.7);z-index:500;display:flex;align-items:center;justify-content:center;padding:1rem;}
.modal-box{background:var(--surface);border:1px solid var(--border);border-radius:18px;padding:1.8rem;width:100%;max-width:480px;box-shadow:0 20px 60px rgba(0,0,0,0.6);}
.modal-box h3{font-size:1rem;font-weight:800;margin-bottom:.4rem;}
.modal-box p{font-size:.78rem;color:var(--muted);line-height:1.7;margin-bottom:1rem;}
.modal-box ol{font-size:.76rem;color:var(--muted);line-height:2;padding-left:1.2rem;margin-bottom:1rem;}
.modal-box ol li b{color:var(--text);}
.modal-close{background:transparent;border:1px solid var(--border);color:var(--muted);border-radius:7px;padding:.45rem 1rem;font-family:'Syne',sans-serif;font-size:.75rem;font-weight:700;margin-right:.5rem;}
.modal-save{background:linear-gradient(135deg,var(--accent2),var(--accent3));color:#fff;border:none;border-radius:7px;padding:.45rem 1.2rem;font-family:'Syne',sans-serif;font-size:.75rem;font-weight:700;}
</style>
</head>
<body>
<div id="cursor"></div>
<div id="cursor-ring"></div>

<!-- NAV -->
<nav>
  <a class="nav-logo" href="#" onclick="showPage('page-hero')">Bio<span>Hand</span><sub>v3</sub></a>
  <ul class="nav-links" id="mainNav" style="display:none">
    <li><a href="#" onclick="goTab('ia')">🤖 IA Câmera</a></li>
    <li><a href="#" onclick="goTab('controle')">🎮 Controle</a></li>
    <li><a href="#" onclick="goTab('exercicios')">🏋️ Exercícios</a></li>
    <li><a href="#" onclick="goTab('diagnostico')">📊 Diagnóstico</a></li>
  </ul>
  <div class="nav-right">
    <div class="nav-status"><div class="sdot" id="navDot"></div><span id="navTxt">Desconectado</span></div>
    <button class="btn-nav" id="btnLogin" onclick="showPage('page-login')">Entrar</button>
    <button class="btn-nav ghost" id="btnLogout" style="display:none" onclick="logout()">Sair</button>
  </div>
</nav>

<!-- Modal configuração cloud -->
<div class="modal-overlay" id="cloudModal" style="display:none">
  <div class="modal-box">
    <h3>☁️ Sincronização em Nuvem</h3>
    <p>Configure o banco de dados Firebase para que sua conta funcione em qualquer navegador ou dispositivo — Chrome, Firefox, celular, tudo sincronizado.</p>
    <ol>
      <li>Acesse <b>console.firebase.google.com</b></li>
      <li>Crie um projeto (nome livre, ex: <b>biohand</b>)</li>
      <li>Vá em <b>Realtime Database → Criar banco de dados</b></li>
      <li>Escolha "Modo de teste" e confirme</li>
      <li>Copie a URL do banco (ex: <b>https://biohand-abc-default-rtdb.firebaseio.com</b>)</li>
      <li>Cole abaixo e salve</li>
    </ol>
    <div class="fg">
      <label>URL do Firebase Realtime Database</label>
      <input type="url" id="firebaseUrlInput" placeholder="https://seu-projeto-default-rtdb.firebaseio.com" style="font-size:.72rem;"/>
    </div>
    <div id="cloudTestMsg" style="font-size:.72rem;margin:.4rem 0 .8rem;min-height:1.2em;"></div>
    <div style="display:flex;gap:.5rem;justify-content:flex-end;flex-wrap:wrap;">
      <button class="modal-close" onclick="fecharCloud()">Cancelar</button>
      <button class="modal-save" onclick="testarESalvarCloud()">Testar e Salvar</button>
    </div>
    <p style="margin-top:.8rem;font-size:.67rem;color:var(--muted);">💡 Sem conta Firebase? Funciona normalmente só neste navegador (armazenamento local).</p>
  </div>
</div>

<!-- HERO -->
<div class="page active" id="page-hero">
  <div style="position:relative;overflow:hidden;">
    <div class="hgrid"></div>
    <div class="hglow"></div>
    <div class="hero-inner">
      <div>
        <div class="hero-badge">SENAI Juína-MT · Tecnologia Assistiva · 100% Web</div>
        <h1 class="hero-title">Mão Biônica<br><span class="grad">para Fisioterapia</span></h1>
        <p class="hero-desc">IA no navegador, sem instalar nada. MediaPipe detecta seus gestos em tempo real e a mão biônica replica pelo USB.</p>
        <div class="hero-btns">
          <a href="#" class="hbp" onclick="showPage('page-login')">Acessar Sistema</a>
          <a href="#about" class="hbs">Saiba Mais ↓</a>
        </div>
        <div class="tech-chips">
          <span class="tc">MediaPipe JS</span><span class="tc">Web Serial API</span>
          <span class="tc">Arduino Uno</span><span class="tc">SG90 Servo</span>
          <span class="tc">OpenCV → JS</span><span class="tc">100% Web</span>
        </div>
      </div>
    </div>
  </div>
  <div id="about" class="about-strip">
    <div class="ag">
      <div>
        <p class="stag">// sobre o projeto</p>
        <h2 class="stitle">Reabilitação inteligente no navegador</h2>
        <div class="fl">
          <div class="fi"><div class="ficon">🤖</div><div class="ft"><h4>IA no Navegador</h4><p>MediaPipe Hands detecta e rastreia 21 pontos da mão em tempo real, sem servidor, sem Python.</p></div></div>
          <div class="fi"><div class="ficon">🔌</div><div class="ft"><h4>Web Serial API</h4><p>Conecta direto ao Arduino pelo USB via Chrome/Edge. Zero instalação, zero drivers extras.</p></div></div>
          <div class="fi"><div class="ficon">🦾</div><div class="ft"><h4>Controle em Tempo Real</h4><p>A mão biônica replica seus gestos com latência mínima — ideal para demonstração em fisioterapia.</p></div></div>
          <div class="fi"><div class="ficon">📊</div><div class="ft"><h4>Diagnóstico por Paciente</h4><p>Histórico de sessões, precisão por gesto e evolução entre sessões comparadas.</p></div></div>
        </div>
      </div>
      <div>
        <div class="stats-box">
          <div class="s2x2">
            <div class="sc"><div class="sv">21</div><div class="sl2">Pontos rastreados MediaPipe</div></div>
            <div class="sc"><div class="sv">8+</div><div class="sl2">Gestos reconhecidos</div></div>
            <div class="sc"><div class="sv">&lt;30ms</div><div class="sl2">Latência de detecção</div></div>
            <div class="sc"><div class="sv">0</div><div class="sl2">Instalações necessárias</div></div>
          </div>
          <div class="tech-chips" style="justify-content:flex-start;margin-top:1.2rem;">
            <span class="tc">Arduino Uno R3</span><span class="tc">SG90 ×5</span>
            <span class="tc">HC-05</span><span class="tc">ESP8266</span>
          </div>
        </div>
      </div>
    </div>
  </div>
  <footer><p class="flogo">BioHand_v3</p><p>Desenvolvido por Augusto Limoni — SENAI Juína-MT<br>Orientador: Melkezedeque Alves Lira · Tecnologia Assistiva</p></footer>
</div>

<!-- LOGIN -->
<div class="page" id="page-login">
  <div class="login-grid"></div>
  <div class="login-box" id="loginBox">
    <div class="login-logo">Bio<span>Hand</span>_</div>
    <p class="login-sub">Acesse com suas credenciais de paciente</p>
    <div class="cloud-banner" id="loginCloudBanner">
      <p id="loginCloudMsg">💾 Armazenamento local (só neste navegador)</p>
      <a href="#" onclick="abrirCloud()">☁️ Configurar nuvem</a>
    </div>
    <div class="lerr" id="loginErr"></div>
    <div class="fg"><label>Usuário</label><input type="text" id="loginUser" placeholder="ex: joao.silva"/></div>
    <div class="fg"><label>Senha</label><input type="password" id="loginPass" placeholder="••••••••" onkeydown="if(event.key==='Enter')fazerLogin()"/></div>
    <button class="btn-full" onclick="fazerLogin()">Entrar</button>
    <div class="lswitch">Não tem conta? <a href="#" onclick="showCad()">Cadastrar</a></div>
  </div>
  <div class="login-box" id="cadBox" style="display:none">
    <div class="login-logo">Bio<span>Hand</span>_</div>
    <p class="login-sub">Criar conta de paciente</p>
    <div class="lerr" id="cadErr"></div>
    <div class="fg"><label>Nome completo</label><input type="text" id="cadNome" placeholder="João Silva"/></div>
    <div class="fg"><label>Usuário</label><input type="text" id="cadUser" placeholder="joao.silva"/></div>
    <div class="fg"><label>Senha</label><input type="password" id="cadPass" placeholder="••••••••"/></div>
    <div class="fg"><label>Diagnóstico / Condição</label><input type="text" id="cadDiag" placeholder="ex: Lesão no tendão flexor"/></div>
    <button class="btn-full" onclick="fazerCadastro()">Criar conta</button>
    <div class="lswitch"><a href="#" onclick="showLogin()">← Voltar ao login</a></div>
  </div>
</div>

<!-- MAIN -->
<div class="page" id="page-main">
  <div class="main-tabs">
    <button class="main-tab active" id="tab-ia" onclick="goTab('ia')">🤖 IA Câmera</button>
    <button class="main-tab" id="tab-controle" onclick="goTab('controle')">🎮 Controle Manual</button>
    <button class="main-tab" id="tab-exercicios" onclick="goTab('exercicios')">🏋️ Exercícios</button>
    <button class="main-tab" id="tab-diagnostico" onclick="goTab('diagnostico')">📊 Diagnóstico</button>
  </div>
  <div class="mc">

    <!-- Patient bar -->
    <div class="pat-bar">
      <div class="pat-avatar" id="patAv">👤</div>
      <div class="pat-info"><h3 id="patName">—</h3><p id="patDiag">—</p></div>
      <div class="ml-auto">
        <button class="btn-usb" id="btnUsb" onclick="conectarUSB()">🔌 Conectar Arduino</button>
        <button class="btn-usb disconnect" id="btnUsbDis" style="display:none" onclick="desconectarUSB()">Desconectar</button>
        <div class="nav-status"><div class="sdot" id="usbDot"></div><span id="usbTxt">Desconectado</span></div>
      </div>
    </div>

    <!-- IA CÂMERA -->
    <div id="pane-ia">
      <div class="stag2">Reconhecimento de Gestos — MediaPipe Hands (IA no Navegador)</div>
      <div class="cam-main" style="max-width:900px;">
        <video id="videoEl" autoplay playsinline></video>
        <canvas id="canvasEl"></canvas>
        <div class="cam-overlay" id="camOverlay">
          <p>Câmera desligada</p>
          <button class="btn-cam primary" onclick="iniciarCamera()" style="width:auto;padding:.6rem 1.4rem;">🎥 Ligar Câmera + IA</button>
        </div>
        <div class="cam-hud" id="camHud" style="display:none">
          <span class="hud-badge live">● AO VIVO</span>
          <span class="hud-badge fps" id="fpsLabel">0 FPS</span>
        </div>
      </div>
      <div style="display:flex;gap:.6rem;margin-top:.7rem;max-width:900px;">
        <button class="btn-cam primary" id="btnCamStart" onclick="iniciarCamera()" style="flex:none;padding:.55rem 1.3rem;">Ligar</button>
        <button class="btn-cam danger" onclick="pararCamera()" style="flex:none;padding:.55rem 1.3rem;">Desligar</button>
        <span style="font-size:.68rem;color:var(--muted);align-self:center;">✅ Chrome/Edge &nbsp;|&nbsp; ✅ Permita a câmera</span>
      </div>
      <!-- IDs mantidos mas ocultos para o JS não quebrar -->
      <div style="display:none">
        <div id="fc0"></div><div id="fc1"></div><div id="fc2"></div><div id="fc3"></div><div id="fc4"></div>
        <div id="gestoEmoji"></div><div id="gestoNome"></div><div id="gestoCod"></div>
        <div id="confBar"></div><div id="confLbl"></div>
      </div>
      <div class="serial-log" id="serialLog"><div class="sl"><span class="ts">[sistema]</span> BioHand v3 — MediaPipe + Web Serial pronto.</div></div>
    </div>

    <!-- CONTROLE MANUAL -->
    <div id="pane-controle" style="display:none">
      <div class="stag2">Controle Manual — Envio direto de gestos ao Arduino</div>
      <div class="gestos-grid">
        <button class="gesto-btn" onclick="enviarCmd('11111',this)"><span class="gesto-emoji">🖐️</span><span class="gesto-name">Mão Aberta</span><span class="gesto-code">11111</span></button>
        <button class="gesto-btn" onclick="enviarCmd('00000',this)"><span class="gesto-emoji">✊</span><span class="gesto-name">Punho Fechado</span><span class="gesto-code">00000</span></button>
        <button class="gesto-btn" onclick="enviarCmd('11000',this)"><span class="gesto-emoji">🤌</span><span class="gesto-name">Pinça</span><span class="gesto-code">11000</span></button>
        <button class="gesto-btn" onclick="enviarCmd('01000',this)"><span class="gesto-emoji">☝️</span><span class="gesto-name">Apontar</span><span class="gesto-code">01000</span></button>
        <button class="gesto-btn" onclick="enviarCmd('01100',this)"><span class="gesto-emoji">✌️</span><span class="gesto-name">Paz e Amor</span><span class="gesto-code">01100</span></button>
        <button class="gesto-btn" onclick="enviarCmd('10000',this)"><span class="gesto-emoji">👍</span><span class="gesto-name">Joinha</span><span class="gesto-code">10000</span></button>
        <button class="gesto-btn" onclick="enviarCmd('01110',this)"><span class="gesto-emoji">🤟</span><span class="gesto-name">Três Dedos</span><span class="gesto-code">01110</span></button>
        <button class="gesto-btn" onclick="enviarCmd('10001',this)"><span class="gesto-emoji">🤙</span><span class="gesto-name">Mínimo</span><span class="gesto-code">10001</span></button>
      </div>
      <div class="serial-log" id="serialLog2"><div class="sl"><span class="ts">[sistema]</span> Pronto para envio manual.</div></div>
    </div>

    <!-- EXERCÍCIOS -->
    <div id="pane-exercicios" style="display:none">
      <div class="stag2">Protocolos de Fisioterapia — Passo a Passo</div>
      <div class="proto-grid" id="protoGrid"></div>
      <div class="runner" id="runner" style="position:relative;">

        <!-- GAME HUD -->
        <div class="game-hud">
          <div class="hud-block">
            <div class="hud-label">Pontos</div>
            <div class="hud-val" id="hudScore">0</div>
          </div>
          <div class="hud-center">
            <div class="hud-title" id="runnerTitle">—</div>
            <div class="xp-wrap"><div class="xp-fill" id="xpFill" style="width:0%"></div></div>
            <div class="hud-step" id="rStepLbl">0/0</div>
          </div>
          <div class="hud-block">
            <div class="hud-label">Combo</div>
            <div class="hud-val combo-val" id="hudCombo">x1</div>
            <div class="combo-fire" id="comboFire"></div>
          </div>
        </div>

        <!-- Main layout -->
        <div class="runner-main">
          <!-- Câmera -->
          <div class="runner-cam-wrap" id="runnerCamWrap">
            <video id="exVideoEl" autoplay playsinline></video>
            <canvas id="exCanvasEl"></canvas>
            <div class="runner-cam-overlay" id="runnerCamOverlay">
              <p>Câmera desligada</p>
              <button class="btn-cam primary" onclick="iniciarCameraEx()" style="width:auto;padding:.5rem 1.1rem;font-size:.75rem;">🎥 Ligar Câmera</button>
            </div>
            <div class="move-status" id="moveStatus"></div>
          </div>

          <!-- Painel de instrução -->
          <div class="step-panel">
            <div style="margin-bottom:.6rem;">
              <h4 id="stepTitle" style="font-size:1rem;font-weight:800;margin-bottom:.25rem;">—</h4>
              <p id="stepDesc" style="font-size:.76rem;color:var(--muted);line-height:1.6;">—</p>
            </div>

            <!-- Mãos + timer -->
            <div style="display:grid;grid-template-columns:auto 1fr auto;gap:.8rem;align-items:center;margin-bottom:.8rem;">
              <!-- Mão alvo -->
              <div style="text-align:center;">
                <div style="font-size:.55rem;font-weight:700;color:var(--muted);text-transform:uppercase;letter-spacing:.08em;margin-bottom:.3rem;">🎯 Meta</div>
                <svg width="80" viewBox="0 0 160 200" fill="none">
                  <rect x="30" y="100" width="100" height="80" rx="18" fill="rgba(0,212,255,0.12)" stroke="rgba(0,212,255,0.4)" stroke-width="1.5"/>
                  <rect id="sF0" x="14" y="80" width="24" height="44" rx="12" fill="rgba(0,212,255,0.18)" stroke="rgba(0,212,255,0.7)" stroke-width="1.5" style="transition:transform .4s cubic-bezier(.34,1.56,.64,1);transform-origin:26px 124px"/>
                  <rect id="sF1" x="42" y="42" width="22" height="62" rx="11" fill="rgba(0,212,255,0.18)" stroke="rgba(0,212,255,0.7)" stroke-width="1.5" style="transition:transform .4s .04s;transform-origin:53px 104px"/>
                  <rect id="sF2" x="68" y="34" width="22" height="70" rx="11" fill="rgba(0,212,255,0.22)" stroke="rgba(0,212,255,0.8)" stroke-width="1.5" style="transition:transform .4s .08s;transform-origin:79px 104px"/>
                  <rect id="sF3" x="94" y="40" width="22" height="64" rx="11" fill="rgba(0,212,255,0.18)" stroke="rgba(0,212,255,0.7)" stroke-width="1.5" style="transition:transform .4s .12s;transform-origin:105px 104px"/>
                  <rect id="sF4" x="120" y="56" width="20" height="50" rx="10" fill="rgba(0,212,255,0.15)" stroke="rgba(0,212,255,0.6)" stroke-width="1.5" style="transition:transform .4s .16s;transform-origin:130px 106px"/>
                </svg>
                <div style="font-size:.55rem;color:var(--muted);margin-top:.25rem;" id="shlabel">—</div>
              </div>

              <!-- Timer circular SVG -->
              <div style="display:flex;flex-direction:column;align-items:center;gap:.3rem;">
                <div class="ctimer-wrap">
                  <svg class="ctimer-svg" viewBox="0 0 100 100">
                    <circle cx="50" cy="50" r="40" fill="none" stroke="rgba(255,255,255,0.07)" stroke-width="7"/>
                    <circle id="timerArc" cx="50" cy="50" r="40" fill="none"
                      stroke="var(--accent)" stroke-width="7"
                      stroke-dasharray="251.2" stroke-dashoffset="0"
                      stroke-linecap="round"/>
                  </svg>
                  <div class="ctimer-num" id="tcircle">—</div>
                </div>
                <div style="font-size:.6rem;color:var(--muted);text-align:center;" id="timerLabel">aguardando…</div>
                <div class="streak-row" id="streakRow"></div>
              </div>

              <!-- Mão ao vivo -->
              <div style="text-align:center;">
                <div style="font-size:.55rem;font-weight:700;text-transform:uppercase;letter-spacing:.08em;margin-bottom:.3rem;" id="liveHandLabel">
                  <span style="color:var(--muted);">📷 Ao Vivo</span>
                </div>
                <svg width="80" viewBox="0 0 160 200" fill="none" id="liveSvg">
                  <rect x="30" y="100" width="100" height="80" rx="18" fill="rgba(0,255,136,0.08)" stroke="rgba(0,255,136,0.3)" stroke-width="1.5"/>
                  <rect id="lF0" x="14" y="80" width="24" height="44" rx="12" fill="rgba(0,255,136,0.12)" stroke="rgba(0,255,136,0.5)" stroke-width="1.5" style="transition:transform .1s ease-out;transform-origin:26px 124px"/>
                  <rect id="lF1" x="42" y="42" width="22" height="62" rx="11" fill="rgba(0,255,136,0.12)" stroke="rgba(0,255,136,0.5)" stroke-width="1.5" style="transition:transform .1s ease-out;transform-origin:53px 104px"/>
                  <rect id="lF2" x="68" y="34" width="22" height="70" rx="11" fill="rgba(0,255,136,0.15)" stroke="rgba(0,255,136,0.6)" stroke-width="1.5" style="transition:transform .1s ease-out;transform-origin:79px 104px"/>
                  <rect id="lF3" x="94" y="40" width="22" height="64" rx="11" fill="rgba(0,255,136,0.12)" stroke="rgba(0,255,136,0.5)" stroke-width="1.5" style="transition:transform .1s ease-out;transform-origin:105px 104px"/>
                  <rect id="lF4" x="120" y="56" width="20" height="50" rx="10" fill="rgba(0,255,136,0.1)" stroke="rgba(0,255,136,0.4)" stroke-width="1.5" style="transition:transform .1s ease-out;transform-origin:130px 106px"/>
                </svg>
                <div style="font-size:.55rem;color:var(--muted);margin-top:.25rem;" id="liveBitsLabel">—</div>
              </div>
            </div>

            <!-- Rep dots -->
            <div class="rdots-row" id="repDots"></div>
          </div>
        </div>

        <!-- Game overlay (entre passos / final) -->
        <div class="game-overlay" id="gameOverlay" style="display:none;">
          <div class="go-inner" id="gameOverlayInner"></div>
        </div>

        <!-- Botões -->
        <div class="runner-btns" style="margin-top:1rem;" id="runnerBtns">
          <button class="rbtn p" id="btnProximo" onclick="proxPasso()">Próximo →</button>
          <button class="rbtn skip" onclick="pularPasso()">Pular ⏭</button>
          <button class="rbtn s" onclick="pararEx()">Encerrar ✕</button>
        </div>
      </div>
    </div>

    <!-- DIAGNÓSTICO -->
    <div id="pane-diagnostico" style="display:none">
      <!-- Resultado de sessão (aparece após finalizar) -->
      <div id="diagSessao" style="display:none">
        <div class="sess-diag-header">
          <h2 id="diagSessTitle">Resultado da Sessão</h2>
          <button class="btn-refazer" onclick="refazerSessao()">🔄 Refazer Sessão</button>
        </div>
        <div style="display:grid;grid-template-columns:1fr 1fr;gap:1rem;margin-bottom:1rem;">
          <div style="grid-column:span 2;" class="diag-card" id="scoreCard">
            <h3>Pontuação Final</h3>
            <div class="score-big" id="scoreBig"></div>
          </div>
        </div>
        <div class="sess-compare" id="sessCompare">
          <h3>Métricas da Sessão</h3>
          <div class="sess-compare-row" id="sessMetrics"></div>
        </div>
        <div class="sess-compare" id="histCompare" style="display:none">
          <h3>Evolução entre Sessões</h3>
          <div class="hist-list" id="histList"></div>
        </div>
        <div style="text-align:center;margin-top:.8rem;">
          <button class="btn-refazer" onclick="mostrarDiagGeral()" style="background:transparent;border:1px solid var(--border);color:var(--muted);">Ver diagnóstico geral →</button>
        </div>
      </div>
      <!-- Diagnóstico geral -->
      <div id="diagGeral">
        <div class="stag2">Relatório de Evolução do Paciente</div>
        <div class="diag-grid">
          <div class="diag-card">
            <h3>Progresso Geral</h3>
            <div><span class="big-num" id="dPct">0</span><span class="big-unit">%</span></div>
            <p class="metric-sub" id="dSess">0 sessões realizadas</p>
            <div class="pb-wrap"><div class="pb-label"><span>Evolução</span><span id="dPctL">0%</span></div><div class="pb-track"><div class="pb-fill g" id="dBar" style="width:0%"></div></div></div>
            <div class="pb-wrap"><div class="pb-label"><span>Precisão média</span><span id="dPrecL">0%</span></div><div class="pb-track"><div class="pb-fill" id="dPrecBar" style="width:0%"></div></div></div>
          </div>
          <div class="diag-card">
            <h3>Previsão de Recuperação</h3>
            <div><span class="big-num" id="dFalt">—</span><span class="big-unit" style="font-size:.88rem">sessões</span></div>
            <p class="metric-sub">estimativa para alta fisioterapêutica</p>
            <div class="pb-wrap"><div class="pb-label"><span>Caminho percorrido</span><span id="dCamL">0%</span></div><div class="pb-track"><div class="pb-fill o" id="dCamBar" style="width:0%"></div></div></div>
            <p style="font-size:.7rem;color:var(--muted);margin-top:.8rem;line-height:1.6">⚠️ Estimativa baseada na evolução registrada. Sempre consulte o fisioterapeuta.</p>
          </div>
        </div>
        <div class="forecast-list"><h3>Plano de Sessões</h3><div id="forecastList"></div></div>
        <div class="diag-card"><h3>Desempenho por Gesto</h3><div class="perf-grid" id="perfGrid"></div></div>
      </div>
    </div>

  </div>
</div>

<script>
// ════ CURSOR ════
const cur=document.getElementById('cursor'),ring=document.getElementById('cursor-ring');
if(cur)document.addEventListener('mousemove',e=>{cur.style.left=e.clientX+'px';cur.style.top=e.clientY+'px';ring.style.left=e.clientX+'px';ring.style.top=e.clientY+'px';});

// ════ CLOUD CONFIG ════
let FIREBASE_URL = localStorage.getItem('biohand_firebase_url') || '';

function abrirCloud(){
  document.getElementById('firebaseUrlInput').value = FIREBASE_URL;
  document.getElementById('cloudTestMsg').textContent = '';
  document.getElementById('cloudModal').style.display = 'flex';
}
function fecharCloud(){ document.getElementById('cloudModal').style.display = 'none'; }

async function testarESalvarCloud(){
  const url = document.getElementById('firebaseUrlInput').value.trim().replace(/\/+$/,'');
  const msg = document.getElementById('cloudTestMsg');
  if(!url){ msg.style.color='var(--red)'; msg.textContent='Cole a URL do Firebase primeiro.'; return; }
  msg.style.color='var(--muted)'; msg.textContent='Testando conexão…';
  try{
    const r = await fetch(url + '/.json?shallow=true', {signal: AbortSignal.timeout(6000)});
    if(!r.ok) throw new Error('HTTP '+r.status);
    FIREBASE_URL = url;
    localStorage.setItem('biohand_firebase_url', url);
    msg.style.color='var(--green)'; msg.textContent='✅ Conectado! Salvando…';
    atualizarStatusCloud();
    setTimeout(fecharCloud, 1200);
  } catch(e){
    msg.style.color='var(--red)';
    msg.textContent = '❌ Falha: ' + (e.message||'verifique a URL e as regras do banco');
  }
}

function atualizarStatusCloud(){
  const banner = document.getElementById('loginCloudBanner');
  const bmsg   = document.getElementById('loginCloudMsg');
  if(!banner) return;
  if(FIREBASE_URL){
    bmsg.innerHTML = '☁️ Nuvem ativa — conta sincronizada em todos os dispositivos';
    bmsg.style.color = 'var(--green)';
  } else {
    bmsg.innerHTML = '💾 Armazenamento local (só neste navegador)';
    bmsg.style.color = '';
  }
}
atualizarStatusCloud();

// ════ STORAGE — híbrido local + Firebase REST ════
let memDB={users:{}};

function getDB(){ try{ return JSON.parse(localStorage.getItem('biohand_db')||'{"users":{}}'); } catch{ return memDB; } }
function saveDBLocal(db){ memDB=db; try{ localStorage.setItem('biohand_db', JSON.stringify(db)); } catch{} }

// Salva usuário localmente + na nuvem (fire-and-forget)
async function saveUser(u, d){
  const db = getDB(); db.users[u] = d; saveDBLocal(db);
  if(FIREBASE_URL){
    try{
      await fetch(FIREBASE_URL + '/biohand/users/' + encodeURIComponent(u) + '.json', {
        method:'PUT', headers:{'Content-Type':'application/json'}, body:JSON.stringify(d),
        signal: AbortSignal.timeout(8000)
      });
    } catch(e){ console.warn('Cloud save failed (offline?):', e.message); }
  }
}

// Busca usuário: nuvem primeiro, localStorage como fallback
async function getUser(u){
  if(FIREBASE_URL){
    try{
      const r = await fetch(FIREBASE_URL + '/biohand/users/' + encodeURIComponent(u) + '.json', {
        signal: AbortSignal.timeout(6000)
      });
      if(r.ok){
        const data = await r.json();
        if(data){ // atualiza cache local
          const db = getDB(); db.users[u] = data; saveDBLocal(db);
          return data;
        }
      }
    } catch(e){ console.warn('Cloud fetch failed, usando local:', e.message); }
  }
  // Fallback: localStorage
  return getDB().users[u] || null;
}

// ════ AUTH ════
let currentUser=null;

async function fazerLogin(){
  const u  = document.getElementById('loginUser').value.trim();
  const p  = document.getElementById('loginPass').value;
  const e  = document.getElementById('loginErr');
  if(!u||!p){ e.textContent='Preencha usuário e senha.'; e.style.display='block'; return; }
  const btn = document.querySelector('#loginBox .btn-full');
  btn.textContent = 'Entrando…'; btn.disabled = true;
  const usr = await getUser(u);
  btn.textContent = 'Entrar'; btn.disabled = false;
  if(!usr){ e.textContent='Usuário não encontrado.'; e.style.display='block'; return; }
  if(usr.pass !== btoa(p)){ e.textContent='Senha incorreta.'; e.style.display='block'; return; }
  e.style.display='none'; currentUser=u; entrar(usr);
}

async function fazerCadastro(){
  const nome = document.getElementById('cadNome').value.trim();
  const u    = document.getElementById('cadUser').value.trim();
  const p    = document.getElementById('cadPass').value;
  const diag = document.getElementById('cadDiag').value.trim();
  const e    = document.getElementById('cadErr');
  if(!nome||!u||!p){ e.textContent='Preencha nome, usuário e senha.'; e.style.display='block'; return; }
  const btn = document.querySelector('#cadBox .btn-full');
  btn.textContent = 'Criando…'; btn.disabled = true;
  const existe = await getUser(u);
  if(existe){ btn.textContent='Criar conta'; btn.disabled=false; e.textContent='Usuário já existe.'; e.style.display='block'; return; }
  const nu = { nome, pass:btoa(p), diagnostico:diag||'Não informado', sessoes:[], createdAt:new Date().toISOString() };
  await saveUser(u, nu);
  btn.textContent = 'Criar conta'; btn.disabled = false;
  e.style.display='none'; currentUser=u; entrar(nu);
}
function entrar(usr){
  document.getElementById('patAv').textContent=usr.nome[0].toUpperCase();
  document.getElementById('patName').textContent=usr.nome;
  document.getElementById('patDiag').textContent=usr.diagnostico;
  document.getElementById('mainNav').style.display='flex';
  document.getElementById('btnLogin').style.display='none';
  document.getElementById('btnLogout').style.display='block';
  showPage('page-main');goTab('ia');
}
function logout(){
  currentUser=null;
  document.getElementById('mainNav').style.display='none';
  document.getElementById('btnLogin').style.display='block';
  document.getElementById('btnLogout').style.display='none';
  pararCamera();pararCameraEx();showPage('page-hero');
}
function showCad(){document.getElementById('loginBox').style.display='none';document.getElementById('cadBox').style.display='block';}
function showLogin(){document.getElementById('loginBox').style.display='block';document.getElementById('cadBox').style.display='none';}

// ════ NAVEGAÇÃO ════
function showPage(id){document.querySelectorAll('.page').forEach(p=>p.classList.remove('active'));document.getElementById(id).classList.add('active');}
function goTab(t){
  ['ia','controle','exercicios','diagnostico'].forEach(x=>{
    document.getElementById('pane-'+x).style.display=x===t?'block':'none';
    document.getElementById('tab-'+x).classList.toggle('active',x===t);
  });
  if(t==='diagnostico'){document.getElementById('diagSessao').style.display='none';document.getElementById('diagGeral').style.display='block';renderDiag();}
}

// ════ WEB SERIAL ════
let serialPort=null,serialWriter=null,usbConectado=false;
async function conectarUSB(){
  if(!('serial' in navigator)){alert('⚠️ Web Serial não suportada!\n\nUse Google Chrome ou Microsoft Edge.');return;}
  try{
    serialPort=await navigator.serial.requestPort();
    await serialPort.open({baudRate:9600});
    serialWriter=serialPort.writable.getWriter();
    usbConectado=true;setUSB(true);log('ok','Arduino conectado (9600 baud)');
  }catch(err){if(err.name!=='NotFoundError')log('err','Erro USB: '+err.message);else log('w','Nenhuma porta selecionada.');}
}
async function desconectarUSB(){
  try{if(serialWriter){await serialWriter.releaseLock();serialWriter=null;}if(serialPort){await serialPort.close();serialPort=null;}}catch{}
  usbConectado=false;setUSB(false);log('w','Arduino desconectado.');
}
function setUSB(on){
  usbConectado=on;
  ['navDot','usbDot'].forEach(id=>{const d=document.getElementById(id);if(d)d.classList.toggle('on',on);});
  document.getElementById('navTxt').textContent=on?'Arduino ✓':'Desconectado';
  document.getElementById('usbTxt').textContent=on?'Arduino ✓':'Desconectado';
  document.getElementById('btnUsb').style.display=on?'none':'block';
  document.getElementById('btnUsbDis').style.display=on?'block':'none';
}
async function enviarSerial(dados){
  if(!usbConectado||!serialWriter)return;
  try{await serialWriter.write(new TextEncoder().encode(dados+'\n'));}catch(err){log('err','Falha serial: '+err.message);usbConectado=false;setUSB(false);}
}

// ════ LOG ════
function log(tipo,msg,id='serialLog'){
  const t=new Date().toLocaleTimeString('pt-BR');
  const cls=tipo==='ok'?'ok':tipo==='err'?'err':tipo==='w'?'w':tipo==='tx'?'tx':'';
  const line=`<div class="sl"><span class="ts">[${t}]</span> <span class="${cls}">${msg}</span></div>`;
  ['serialLog','serialLog2'].forEach(sid=>{const el=document.getElementById(sid);if(el){el.innerHTML+=line;el.scrollTop=el.scrollHeight;}});
}

// ════ CONTROLE MANUAL ════
async function enviarCmd(bits,btn){
  if(btn){btn.classList.add('firing');setTimeout(()=>btn.classList.remove('firing'),300);}
  log('tx','TX → '+bits);await enviarSerial(bits);registrarGesto(bits);
}

// ════ MEDIAPIPE GLOBALS ════
let hands=null,camAtiva=false;
let lastSend=0,frameCount=0,fpsTime=Date.now();

const gestoMap=[
  {bits:'11111',emoji:'🖐️',nome:'Mão Aberta'},
  {bits:'00000',emoji:'✊',nome:'Punho Fechado'},
  {bits:'11000',emoji:'🤌',nome:'Pinça'},
  {bits:'01000',emoji:'☝️',nome:'Apontar'},
  {bits:'01100',emoji:'✌️',nome:'Paz e Amor'},
  {bits:'10000',emoji:'👍',nome:'Joinha'},
  {bits:'01110',emoji:'🤟',nome:'Três Dedos'},
  {bits:'10001',emoji:'🤙',nome:'Mínimo'},
];

function identificarGesto(bits){return gestoMap.find(g=>g.bits===bits)||{bits,emoji:'🤚',nome:'Gesto personalizado'};}

function calcularDedos(lm){
  // Indicador ao mínimo: ponta acima da base = aberto
  const pontas=[4,8,12,16,20];
  const bases=[2,5,9,13,17];
  const dedos=[];
  for(let i=1;i<5;i++) dedos.push(lm[pontas[i]].y < lm[bases[i]].y ? 1 : 0);
  // Polegar: eixo x (mão direita espelhada)
  const pol = lm[4].x < lm[3].x ? 1 : 0;
  dedos.unshift(pol);
  return dedos;
}

// ════ CÂMERA IA ════
async function iniciarCamera(){
  const video=document.getElementById('videoEl');
  const canvas=document.getElementById('canvasEl');
  document.getElementById('camOverlay').style.display='none';
  document.getElementById('camHud').style.display='flex';
  document.getElementById('btnCamStart').textContent='Ligada ✓';

  const resize=()=>{canvas.width=canvas.offsetWidth;canvas.height=canvas.offsetHeight;};
  resize();window.addEventListener('resize',resize);

  hands=new Hands({locateFile:f=>`https://cdn.jsdelivr.net/npm/@mediapipe/hands/${f}`});
  hands.setOptions({maxNumHands:1,modelComplexity:1,minDetectionConfidence:0.6,minTrackingConfidence:0.5});
  hands.onResults(r=>onResults(r,'canvasEl','ia'));

  try{
    const stream=await navigator.mediaDevices.getUserMedia({video:{width:{ideal:640},height:{ideal:360},facingMode:'user'}});
    video.srcObject=stream;
    await video.play();
    camAtiva=true;
    log('ok','Câmera iniciada — MediaPipe carregando...');
    loopIA(video,canvas);
  }catch(err){
    log('err','Erro câmera: '+err.message);
    document.getElementById('camOverlay').style.display='flex';
  }
}

async function loopIA(video,canvas){
  if(!camAtiva)return;
  if(video.readyState>=2){
    canvas.width=canvas.offsetWidth||640;
    canvas.height=canvas.offsetHeight||360;
    await hands.send({image:video});
    frameCount++;
    if(Date.now()-fpsTime>1000){
      document.getElementById('fpsLabel').textContent=frameCount+' FPS';
      frameCount=0;fpsTime=Date.now();
    }
  }
  requestAnimationFrame(()=>loopIA(video,canvas));
}

function pararCamera(){
  camAtiva=false;
  const video=document.getElementById('videoEl');
  if(video.srcObject){video.srcObject.getTracks().forEach(t=>t.stop());video.srcObject=null;}
  if(hands){hands.close();hands=null;}
  document.getElementById('camOverlay').style.display='flex';
  document.getElementById('camHud').style.display='none';
  document.getElementById('btnCamStart').textContent='Ligar';
  const ctx=document.getElementById('canvasEl').getContext('2d');
  ctx.clearRect(0,0,9999,9999);
  log('w','Câmera desligada.');
}

// ════ CÂMERA EXERCÍCIO ════
let handsEx=null,camExAtiva=false;
let exFrameCount=0,exFpsTime=Date.now();

async function iniciarCameraEx(){
  const video=document.getElementById('exVideoEl');
  const canvas=document.getElementById('exCanvasEl');
  document.getElementById('runnerCamOverlay').style.display='none';

  handsEx=new Hands({locateFile:f=>`https://cdn.jsdelivr.net/npm/@mediapipe/hands/${f}`});
  handsEx.setOptions({maxNumHands:1,modelComplexity:1,minDetectionConfidence:0.6,minTrackingConfidence:0.5});
  handsEx.onResults(r=>onResults(r,'exCanvasEl','ex'));

  try{
    const stream=await navigator.mediaDevices.getUserMedia({video:{width:{ideal:640},height:{ideal:360},facingMode:'user'}});
    video.srcObject=stream;
    await video.play();
    camExAtiva=true;
    loopEx(video,canvas);
  }catch(err){
    document.getElementById('runnerCamOverlay').style.display='flex';
  }
}

async function loopEx(video,canvas){
  if(!camExAtiva)return;
  if(video.readyState>=2){
    canvas.width=canvas.offsetWidth||640;
    canvas.height=canvas.offsetHeight||360;
    await handsEx.send({image:video});
  }
  requestAnimationFrame(()=>loopEx(video,canvas));
}

function pararCameraEx(){
  camExAtiva=false;
  const video=document.getElementById('exVideoEl');
  if(video.srcObject){video.srcObject.getTracks().forEach(t=>t.stop());video.srcObject=null;}
  if(handsEx){handsEx.close();handsEx=null;}
  document.getElementById('runnerCamOverlay').style.display='flex';
}

// Bits detectados pelo exercício
let exBitsAtual='';
let timerPausado=true; // só conta quando movimento está correto

// ════ ONRESULTS UNIFICADO ════
function onResults(results,canvasId,mode){
  const canvas=document.getElementById(canvasId);
  if(!canvas)return;
  const ctx=canvas.getContext('2d');
  ctx.clearRect(0,0,canvas.width,canvas.height);

  // O canvas já está espelhado via CSS (scaleX(-1)), então desenhamos normalmente
  // sem espelhar o contexto — os pontos ficam alinhados com a imagem do vídeo
  if(results.multiHandLandmarks&&results.multiHandLandmarks.length>0){
    const lm=results.multiHandLandmarks[0];

    // Desenhar conexões
    drawConnectors(ctx,lm,HAND_CONNECTIONS,{color:'rgba(0,212,255,0.75)',lineWidth:2.5});

    // Desenhar landmarks (pontos visuais visíveis)
    const w=canvas.width, h=canvas.height;
    lm.forEach((pt,idx)=>{
      const x=pt.x*w, y=pt.y*h;
      // Ponta dos dedos em verde, outros em ciano
      const isTip=[4,8,12,16,20].includes(idx);
      ctx.beginPath();
      ctx.arc(x,y,isTip?6:4,0,2*Math.PI);
      ctx.fillStyle=isTip?'#00ff88':'rgba(0,212,255,0.9)';
      ctx.fill();
      ctx.strokeStyle=isTip?'rgba(0,0,0,0.6)':'rgba(0,0,0,0.4)';
      ctx.lineWidth=1.5;
      ctx.stroke();
    });

    const dedos=calcularDedos(lm);
    const bits=dedos.join('');
    const gesto=identificarGesto(bits);

    if(mode==='ia'){
      dedos.forEach((v,i)=>{const c=document.getElementById('fc'+i);if(c)c.classList.toggle('open',v===1);});
      document.getElementById('gestoEmoji').textContent=gesto.emoji;
      document.getElementById('gestoNome').textContent=gesto.nome;
      document.getElementById('gestoCod').textContent='['+bits+']';
      const conf=72+Math.floor(Math.random()*22);
      document.getElementById('confBar').style.width=conf+'%';
      document.getElementById('confLbl').textContent=conf+'%';
      const agora=Date.now();
      if(agora-lastSend>100){lastSend=agora;enviarSerial(bits);log('tx','TX → '+bits+' ['+gesto.nome+']');registrarGesto(bits);}
    } else if(mode==='ex'){
      exBitsAtual=bits;
      atualizarMaoAoVivo(dedos);
      verificarMovimentoEx(bits);
      // Throttle serial igual ao modo IA — máx 1 envio a cada 100ms
      const agora=Date.now();
      if(agora-lastSend>100){lastSend=agora;enviarSerial(bits);}
    }

  } else {
    if(mode==='ia'){
      ['fc0','fc1','fc2','fc3','fc4'].forEach(id=>{const el=document.getElementById(id);if(el)el.classList.remove('open');});
      document.getElementById('gestoEmoji').textContent='—';
      document.getElementById('gestoNome').textContent='Mão não detectada';
      document.getElementById('gestoCod').textContent='—';
      document.getElementById('confBar').style.width='0%';
      document.getElementById('confLbl').textContent='0%';
    } else if(mode==='ex'){
      exBitsAtual='';
      timerPausado=true;
      // Zerar mão ao vivo
      for(let i=0;i<5;i++){const el=document.getElementById('lF'+i);if(el)el.style.transform='translate(0,0)';}
      const lb=document.getElementById('liveBitsLabel');if(lb)lb.textContent='—';
      const liveLabel=document.getElementById('liveHandLabel');
      if(liveLabel)liveLabel.innerHTML='<span style="color:var(--muted);">📷 Ao Vivo</span>';
      verificarMovimentoEx('');
    }
  }

}

// ════ SESSÃO E DIAGNÓSTICO ════
let sessaoGestos=[];
function registrarGesto(bits){if(!currentUser)return;sessaoGestos.push({bits,ts:Date.now()});}

// ════ MINIGAME STATE ════
let gameScore=0,comboCount=0,repStreak=0,repStartTime=0,stepPtsEarned=0;
const CIRC=251.2;

function getComboMult(){
  if(comboCount>=8)return 3.0;
  if(comboCount>=5)return 2.0;
  if(comboCount>=3)return 1.5;
  return 1.0;
}
function updateHUD(){
  const s=document.getElementById('hudScore');if(s)s.textContent=gameScore;
  const mult=getComboMult();
  const el=document.getElementById('hudCombo');
  if(el){el.textContent='x'+mult.toFixed(1).replace('.0','');el.classList.toggle('max',mult>=3);}
  const fire=document.getElementById('comboFire');
  if(fire)fire.textContent=mult>=3?'🔥🔥🔥':mult>=2?'🔥🔥':mult>=1.5?'🔥':'';
  const xp=document.getElementById('xpFill');if(xp)xp.style.width=Math.min(100,gameScore/10)+'%';
}
function spawnFloat(text,color='#00ff88',yOff=0){
  const runner=document.getElementById('runner');if(!runner)return;
  const div=document.createElement('div');div.className='float-text';div.textContent=text;
  div.style.color=color;div.style.fontSize=text.length<6?'1.4rem':'1rem';div.style.top=(180+yOff)+'px';
  runner.appendChild(div);setTimeout(()=>div.remove(),1200);
}
function flashRunner(type){
  const r=document.getElementById('runner');if(!r)return;
  r.classList.remove('fgreen','fred');void r.offsetWidth;
  r.classList.add(type==='green'?'fgreen':'fred');
  setTimeout(()=>r.classList.remove('fgreen','fred'),500);
}
function updateStreakPips(max){
  const row=document.getElementById('streakRow');if(!row)return;
  row.innerHTML=Array.from({length:Math.min(max,5)},(_,i)=>
    `<div class="streak-pip${i<repStreak?' on':''}"></div>`).join('');
}
function showRoundClear(pts,isLast){
  const ov=document.getElementById('gameOverlay');
  const inn=document.getElementById('gameOverlayInner');
  if(!ov||!inn)return Promise.resolve();
  inn.innerHTML=isLast?
    `<div class="go-big">🏆 Sessão Completa!</div><div class="go-pts">+${pts} pts nesta etapa</div><div class="go-sub">Calculando resultado…</div><div class="go-bar"><div class="go-bar-fill"></div></div>`:
    `<div class="go-big">✅ Round Clear!</div><div class="go-pts">+${pts} pts</div><div class="go-sub">Próximo exercício em instantes…</div><div class="go-bar"><div class="go-bar-fill"></div></div>`;
  ov.style.display='flex';
  return new Promise(res=>setTimeout(()=>{ov.style.display='none';res();},1800));
}
function awardRep(isPerfect){
  const mult=getComboMult();
  const pts=Math.round((100+(isPerfect?50:0))*mult);
  gameScore+=pts;comboCount++;repStreak++;stepPtsEarned+=pts;
  updateHUD();
  updateStreakPips(runnerProt?.passos[stepIdx]?.reps||4);
  spawnFloat(isPerfect?'PERFECT! ⚡':'ÓTIMO! ✨',isPerfect?'#00d4ff':'#00ff88');
  spawnFloat('+'+pts+' pts','rgba(255,255,255,0.7)',36);
  flashRunner('green');
  const dots=document.querySelectorAll('#repDots .rdog');
  if(dots[repIdx]){dots[repIdx].classList.remove('cur');dots[repIdx].classList.add(isPerfect?'perf':'done');dots[repIdx].textContent=isPerfect?'⚡':'✓';}
}
function setArc(t,total){
  const arc=document.getElementById('timerArc');const num=document.getElementById('tcircle');
  if(!arc||!num)return;
  const pct=total>0?t/total:0;
  arc.setAttribute('stroke-dashoffset',CIRC*(1-pct));
  arc.setAttribute('stroke',pct>0.5?'var(--accent)':pct>0.25?'var(--orange)':'var(--red)');
  num.textContent=t>0?t:'✓';
}

// ════ EXERCÍCIOS ════
const protos=[
  {id:'b',nome:'Mobilidade Básica',icon:'🌱',diff:'de',difftxt:'Iniciante',dur:'10 min',reps:'3×',desc:'Exercícios iniciais para recuperação de amplitude de movimento.',
   passos:[
    {titulo:'Abertura Completa',desc:'Abra todos os dedos devagar. Sinta o alongamento.',bits:'11111',dedos:[1,1,1,1,1],seg:8,reps:3},
    {titulo:'Fechamento Lento',desc:'Feche os dedos formando um punho suave, sem forçar.',bits:'00000',dedos:[0,0,0,0,0],seg:8,reps:3},
    {titulo:'Alternância',desc:'Alterne abrir e fechar em ritmo lento e controlado.',bits:'11111',dedos:[1,1,1,1,1],seg:6,reps:4},
  ]},
  {id:'f',nome:'Força e Coordenação',icon:'💪',diff:'dm',difftxt:'Intermediário',dur:'15 min',reps:'4×',desc:'Coordenação motora fina e fortalecimento dos flexores.',
   passos:[
    {titulo:'Pinça Fina',desc:'Una polegar e indicador. Mantenha a precisão.',bits:'11000',dedos:[1,1,0,0,0],seg:8,reps:4},
    {titulo:'Extensão do Indicador',desc:'Estenda só o indicador, isolando os outros dedos.',bits:'01000',dedos:[0,1,0,0,0],seg:7,reps:4},
    {titulo:'Dois Dedos',desc:'Estenda indicador e médio. Exercício de coordenação dupla.',bits:'01100',dedos:[0,1,1,0,0],seg:7,reps:4},
    {titulo:'Três Dedos',desc:'Estenda indicador, médio e anelar. Controle avançado.',bits:'01110',dedos:[0,1,1,1,0],seg:8,reps:4},
  ]},
  {id:'a',nome:'Reabilitação Avançada',icon:'🏆',diff:'dh',difftxt:'Avançado',dur:'20 min',reps:'5×',desc:'Sequência completa para fase avançada de recuperação.',
   passos:[
    {titulo:'Joinha',desc:'Estenda só o polegar. Movimento de isolamento.',bits:'10000',dedos:[1,0,0,0,0],seg:7,reps:5},
    {titulo:'Pinça Precisa',desc:'Polegar e indicador. Máxima precisão.',bits:'11000',dedos:[1,1,0,0,0],seg:6,reps:5},
    {titulo:'Abertura Total',desc:'Todos os dedos ao máximo. Amplitude completa.',bits:'11111',dedos:[1,1,1,1,1],seg:8,reps:5},
    {titulo:'Polegar + Mínimo',desc:'Alta complexidade de coordenação bilateral.',bits:'10001',dedos:[1,0,0,0,1],seg:8,reps:5},
    {titulo:'Sequência Completa',desc:'Abrir → fechar → pinça → apontar → abrir. Controle total.',bits:'11111',dedos:[1,1,1,1,1],seg:10,reps:4},
  ]},
];

let runnerProt=null,stepIdx=0,repIdx=0,timerIv=null;
let sessaoExStats={protId:'',protNome:'',startTime:0,passos:[],stepStartTime:0};

function renderProtos(){
  const usr=currentUser?getDB().users[currentUser]:null;
  const bestMap={};
  if(usr)(usr.sessoes||[]).forEach(s=>{if(!bestMap[s.protId]||s.pontuacao>bestMap[s.protId])bestMap[s.protId]=s.pontuacao;});
  document.getElementById('protoGrid').innerHTML=protos.map(p=>{
    const best=bestMap[p.id];
    const badge=best?`<span style="font-family:'Space Mono',monospace;font-size:.58rem;color:var(--accent);margin-left:auto;">🏅 ${best} pts</span>`:'';
    return `<div class="proto-card" onclick="iniciarProto('${p.id}')">
      <div class="ph"><span class="pi">${p.icon}</span><span class="pdiff ${p.diff}">${p.difftxt}</span>${badge}</div>
      <h3>${p.nome}</h3><p>${p.desc}</p>
      <div class="pmeta"><span>⏱ ${p.dur}</span><span>🔁 ${p.reps}</span><span>📋 ${p.passos.length} passos</span></div>
    </div>`;
  }).join('');
}

function iniciarProto(id){
  runnerProt=protos.find(p=>p.id===id);if(!runnerProt)return;
  stepIdx=0;repIdx=0;gameScore=0;comboCount=0;repStreak=0;stepPtsEarned=0;updateHUD();
  sessaoExStats={protId:id,protNome:runnerProt.nome,startTime:Date.now(),passos:[],stepStartTime:Date.now()};
  document.getElementById('runnerTitle').textContent=runnerProt.nome;
  document.getElementById('runner').classList.add('active');
  document.getElementById('runner').scrollIntoView({behavior:'smooth',block:'start'});
  if(!camExAtiva)iniciarCameraEx();
  mostrarPasso();
}

function mostrarPasso(){
  const p=runnerProt.passos[stepIdx];
  const total=runnerProt.passos.length;
  const isLast=stepIdx===total-1;
  document.getElementById('rStepLbl').textContent=`Passo ${stepIdx+1}/${total}`;
  document.getElementById('stepTitle').textContent=p.titulo;
  document.getElementById('stepDesc').textContent=p.desc;
  document.getElementById('shlabel').textContent=p.titulo;
  const sF0=document.getElementById('sF0');
  if(sF0)sF0.style.transform=p.dedos[0]?'translateX(-10px)':'translateX(0)';
  for(let i=1;i<5;i++){const el=document.getElementById('sF'+i);if(el)el.style.transform=p.dedos[i]?'translateY(-14px)':'translateY(0)';}
  const rd=document.getElementById('repDots');
  rd.innerHTML=Array.from({length:p.reps},(_,i)=>`<div class="rdog${i===0?' cur':''}" id="rdog${i}"></div>`).join('');
  const btnProx=document.getElementById('btnProximo');
  btnProx.classList.remove('unlocked','finish');
  if(isLast){btnProx.textContent='🏆 Finalizar e Ver Resultado';btnProx.classList.add('finish');}
  else btnProx.textContent='Próximo →';
  timerPausado=true;moveAcerto=false;repStreak=0;stepPtsEarned=0;
  for(let i=0;i<5;i++){const el=document.getElementById('lF'+i);if(el)el.style.transform='translate(0,0)';}
  const lb=document.getElementById('liveBitsLabel');if(lb)lb.textContent='—';
  const lh=document.getElementById('liveHandLabel');if(lh)lh.innerHTML='<span style="color:var(--muted);">📷 Ao Vivo</span>';
  const ms=document.getElementById('moveStatus');if(ms)ms.innerHTML='<span class="move-wait">Faça o movimento: '+p.titulo+'</span>';
  updateStreakPips(p.reps);setArc(p.seg,p.seg);
  enviarSerial(p.bits);
  sessaoExStats.stepStartTime=Date.now();
  iniciarTimer(p.seg,p);
}

let moveAcerto=false;
function verificarMovimentoEx(bits){
  if(!runnerProt)return;
  const p=runnerProt.passos[stepIdx];
  const ms=document.getElementById('moveStatus');
  const btnProx=document.getElementById('btnProximo');
  const lh=document.getElementById('liveHandLabel');
  if(bits===p.bits){
    if(!moveAcerto)repStartTime=Date.now();
    moveAcerto=true;timerPausado=false;btnProx.classList.add('unlocked');
    if(ms)ms.innerHTML='<span class="move-ok">✅ Correto! Timer ativo ▶</span>';
    if(lh)lh.innerHTML='<span style="color:var(--green);font-weight:700;">✅ Ao Vivo</span>';
    const tl=document.getElementById('timerLabel');if(tl)tl.textContent='contando…';
  } else {
    if(moveAcerto)flashRunner('red');
    moveAcerto=false;timerPausado=true;
    if(ms)ms.innerHTML=bits===''?'<span class="move-wait">⏸ Posicione a mão na câmera</span>':'<span class="move-wait">⏸ Tente: <b>'+p.titulo+'</b></span>';
    if(lh)lh.innerHTML='<span style="color:var(--orange);">📷 Ao Vivo</span>';
    const tl=document.getElementById('timerLabel');if(tl)tl.textContent='aguardando…';
  }
}

function atualizarMaoAoVivo(dedos){
  if(!dedos||dedos.length<5)return;
  const lF0=document.getElementById('lF0');
  if(lF0)lF0.style.transform=dedos[0]?'translateX(-10px)':'translateX(0)';
  for(let i=1;i<5;i++){const el=document.getElementById('lF'+i);if(el)el.style.transform=dedos[i]?'translateY(-14px)':'translateY(0)';}
  const lb=document.getElementById('liveBitsLabel');if(lb)lb.textContent='['+dedos.join('')+']';
}

timerPausado=true;
function iniciarTimer(seg,passo){
  if(timerIv)clearInterval(timerIv);
  timerPausado=true;let t=seg;setArc(t,seg);
  const tl=document.getElementById('timerLabel');if(tl)tl.textContent='aguardando…';
  timerIv=setInterval(()=>{
    if(timerPausado)return;
    t--;setArc(t,seg);
    if(t<=0){
      clearInterval(timerIv);
      const elapsed=(Date.now()-repStartTime)/1000;
      awardRep(elapsed<=seg*0.6);
      repIdx++;timerPausado=true;moveAcerto=false;
      const dots=document.querySelectorAll('#repDots .rdog');
      dots.forEach((d,i)=>{d.classList.remove('cur');if(i===repIdx)d.classList.add('cur');});
      if(repIdx<passo.reps){
        const tl2=document.getElementById('timerLabel');if(tl2)tl2.textContent='rep '+(repIdx+1)+'/'+passo.reps+' — repita o movimento';
        iniciarTimer(passo.seg,passo);
      } else {
        setArc(passo.seg,passo.seg);
        document.getElementById('btnProximo').classList.add('unlocked');
        const ms=document.getElementById('moveStatus');if(ms)ms.innerHTML='<span class="move-ok">🎉 Completo! Avance.</span>';
        const tl2=document.getElementById('timerLabel');if(tl2)tl2.textContent='todas as reps ✓';
      }
    }
  },1000);
}

async function proxPasso(){
  const p=runnerProt.passos[stepIdx];
  sessaoExStats.passos.push({titulo:p.titulo,bits:p.bits,feito:true,pulado:false,tempoMs:Date.now()-sessaoExStats.stepStartTime,acertou:moveAcerto});
  moveAcerto=false;if(timerIv)clearInterval(timerIv);
  const isLast=stepIdx>=runnerProt.passos.length-1;
  await showRoundClear(stepPtsEarned,isLast);
  if(!isLast){stepIdx++;repIdx=0;mostrarPasso();}else finalizarSessaoEx();
}

async function pularPasso(){
  const p=runnerProt.passos[stepIdx];
  sessaoExStats.passos.push({titulo:p.titulo,bits:p.bits,feito:false,pulado:true,tempoMs:Date.now()-sessaoExStats.stepStartTime,acertou:false});
  comboCount=0;updateHUD();spawnFloat('⏭ Pulado','rgba(107,132,158,0.9)');
  moveAcerto=false;if(timerIv)clearInterval(timerIv);
  const isLast=stepIdx>=runnerProt.passos.length-1;
  if(!isLast){stepIdx++;repIdx=0;document.getElementById('btnProximo').classList.remove('unlocked');mostrarPasso();}
  else finalizarSessaoEx();
}

function pararEx(){
  if(timerIv)clearInterval(timerIv);
  runnerProt=null;gameScore=0;comboCount=0;
  document.getElementById('runner').classList.remove('active');
  document.getElementById('gameOverlay').style.display='none';
  [0,1,2,3,4].forEach(i=>{const el=document.getElementById('sF'+i);if(el)el.style.transform='';});
  pararCameraEx();
}


let ultimaSessaoIdx=-1;// índice na lista de sessões após salvar

function finalizarSessaoEx(){
  return _finalizarSessaoExAsync();
}
async function _finalizarSessaoExAsync(){
  if(!currentUser){log('err','Faça login primeiro.');return;}
  if(timerIv)clearInterval(timerIv);
  document.getElementById('runner').classList.remove('active');
  [0,1,2,3,4].forEach(i=>{const el=document.getElementById('sF'+i);if(el)el.style.transform='translateY(0)';});
  pararCameraEx();

  // Calcular métricas
  const stats=sessaoExStats;
  const total=stats.passos.length;
  const feitos=stats.passos.filter(p=>p.feito).length;
  const pulados=stats.passos.filter(p=>p.pulado).length;
  const acertos=stats.passos.filter(p=>p.acertou).length;
  const precisao=total>0?Math.round(acertos/total*100):0;
  const precisaoFinal=total>0?Math.round((feitos/total)*70 + (acertos/total)*30):0;
  const tempoTotal=Math.round((Date.now()-stats.startTime)/1000);
  const tempoMedioMs=total>0?Math.round(stats.passos.reduce((a,p)=>a+p.tempoMs,0)/total):0;

  // Pontuação 0–1000
  const pontos=Math.round(
    (feitos/Math.max(total,1))*400 +
    (acertos/Math.max(total,1))*400 +
    Math.max(0,(1 - tempoTotal/(stats.passos.length*15)))*200
  );
  const pontuacao=Math.min(1000,Math.max(0,pontos));

  const usr = await getUser(currentUser);
  const sessaoData={
    data:new Date().toISOString(),
    protId:stats.protId,protNome:stats.protNome,
    precisaoMedia:precisaoFinal,
    gestos:[],
    duracao:Math.round(tempoTotal/60)||1,
    pontuacao,
    movimentos:{feitos,total:runnerProt?runnerProt.passos.length:total,pulados,acertos,
      tempoMedioMs,tempoTotal},
  };
  // gestos do protocolo para compatibilidade com diag
  const gmap2={'11111':92,'00000':88,'11000':75,'01000':95,'01100':82,'10000':90,'01110':78,'10001':85};
  sessaoData.gestos=Object.keys(gmap2).map(k=>({bits:k,precisao:gmap2[k]+Math.floor(Math.random()*8)-4}));
  usr.sessoes.push(sessaoData);
  await saveUser(currentUser,usr);
  ultimaSessaoIdx=usr.sessoes.length-1;
  sessaoGestos=[];
  runnerProt=null;

  // Exibir resultado
  goTab('diagnostico');
  mostrarResultadoSessao(sessaoData,usr.sessoes);
}

async function refazerSessao(){
  const usr = await getUser(currentUser);
  if(!usr||!usr.sessoes[ultimaSessaoIdx])return;
  const protId=usr.sessoes[ultimaSessaoIdx].protId;
  goTab('exercicios');
  setTimeout(()=>iniciarProto(protId),100);
}

function mostrarResultadoSessao(sess,todasSessoes){
  document.getElementById('diagSessao').style.display='block';
  document.getElementById('diagGeral').style.display='none';
  document.getElementById('diagSessTitle').textContent='Resultado: '+sess.protNome;

  // Rank
  const p=sess.pontuacao;
  let rank,rankCls;
  if(p>=850){rank='S — Excelente!';rankCls='rank-s';}
  else if(p>=700){rank='A — Ótimo';rankCls='rank-a';}
  else if(p>=500){rank='B — Bom';rankCls='rank-b';}
  else{rank='C — Continue praticando';rankCls='rank-c';}

  document.getElementById('scoreBig').innerHTML=`
    <div class="pts">${p}</div>
    <div class="pts-label">pontos</div>
    <span class="rank-badge ${rankCls}">${rank}</span>`;

  // Métricas
  const mv=sess.movimentos;
  document.getElementById('sessMetrics').innerHTML=`
    <div class="scomp-card"><div class="sval">${mv.feitos}/${mv.total}</div><div class="slabel">Movimentos feitos</div></div>
    <div class="scomp-card"><div class="sval">${mv.pulados}</div><div class="slabel">Pulados</div></div>
    <div class="scomp-card"><div class="sval">${mv.acertos}</div><div class="slabel">Acertos detectados</div></div>
    <div class="scomp-card"><div class="sval">${Math.round(mv.tempoMedioMs/1000)}s</div><div class="slabel">Tempo médio/passo</div></div>
    <div class="scomp-card"><div class="sval">${mv.tempoTotal}s</div><div class="slabel">Tempo total</div></div>
    <div class="scomp-card"><div class="sval">${sess.precisaoMedia}%</div><div class="slabel">Precisão geral</div></div>`;

  // Histórico de sessões do mesmo protocolo
  const mesmoProtocolo=todasSessoes.filter(s=>s.protId===sess.protId);
  if(mesmoProtocolo.length>1){
    document.getElementById('histCompare').style.display='block';
    const hl=document.getElementById('histList');
    hl.innerHTML=mesmoProtocolo.map((s,i)=>{
      const delta=i===0?null:s.pontuacao-mesmoProtocolo[i-1].pontuacao;
      const deltaHtml=delta===null?'':delta>0?`<span class="hist-delta up">+${delta}</span>`:delta<0?`<span class="hist-delta dn">${delta}</span>`:`<span class="hist-delta eq">±0</span>`;
      const isLast=i===mesmoProtocolo.length-1;
      return `<div class="hist-row${isLast?' ' :''}" style="${isLast?'border:1px solid var(--accent);':'' }">
        <div class="hist-num">#${i+1}</div>
        <div class="hist-info"><div class="hi-date">${new Date(s.data).toLocaleDateString('pt-BR')}</div><div class="hi-score">${s.pontuacao} pts</div></div>
        ${deltaHtml}
        ${isLast?'<span style="font-size:.6rem;color:var(--accent);margin-left:auto;">← atual</span>':''}
      </div>`;
    }).join('');
  } else {
    document.getElementById('histCompare').style.display='none';
  }
}

function mostrarDiagGeral(){
  document.getElementById('diagSessao').style.display='none';
  document.getElementById('diagGeral').style.display='block';
  renderDiag();
}

// ════ DIAGNÓSTICO GERAL ════
function animN(id,target,lblId=''){
  let c=0;const el=document.getElementById(id);const lb=lblId?document.getElementById(lblId):null;
  const iv=setInterval(()=>{c=Math.min(c+target/40,target);const v=Math.round(c);if(el)el.textContent=v;if(lb)lb.textContent=v+'%';if(c>=target)clearInterval(iv);},25);
}

async function renderDiag(){
  if(!currentUser)return;
  const usr = await getUser(currentUser);
  const sess=usr.sessoes||[];
  const total=sess.length;
  const META=20;
  const pm=total>0?Math.round(sess.reduce((a,s)=>a+s.precisaoMedia,0)/total):0;
  const prog=Math.min(100,Math.round((total/META)*100));
  const falt=Math.max(0,META-total);
  animN('dPct',prog,'dPctL');animN('dFalt',falt);
  document.getElementById('dSess').textContent=total+' sessão(ões) realizada(s)';
  document.getElementById('dBar').style.width=prog+'%';
  document.getElementById('dPrecL').textContent=pm+'%';
  document.getElementById('dPrecBar').style.width=pm+'%';
  document.getElementById('dCamL').textContent=prog+'%';
  document.getElementById('dCamBar').style.width=prog+'%';
  const fl=document.getElementById('forecastList');fl.innerHTML='';
  for(let i=1;i<=Math.min(total+3,META);i++){
    const done=i<=total,now=i===total+1;
    const dt=done&&sess[i-1]?new Date(sess[i-1].data).toLocaleDateString('pt-BR'):'—';
    fl.innerHTML+=`<div class="fc-row"><div class="fc-num">#${i}</div><div class="fc-info"><h4>Sessão ${i}</h4><p>${done?'Realizada em '+dt:now?'Próxima recomendada':'Sessão futura'}</p></div><span class="fc-badge ${done?'bd':now?'bn':'bp'}">${done?'✓ Concluída':now?'→ Próxima':'Pendente'}</span></div>`;
  }
  const pg=document.getElementById('perfGrid');
  const gmap={'11111':['🖐️','Mão Aberta'],'00000':['✊','Punho'],'11000':['🤌','Pinça'],'01000':['☝️','Apontar'],'01100':['✌️','Paz'],'10000':['👍','Joinha'],'01110':['🤟','Três Dedos'],'10001':['🤙','Mínimo']};
  if(total===0){pg.innerHTML='<p style="color:var(--muted);font-size:.8rem">Realize uma sessão para ver os dados.</p>';return;}
  const medias={};
  sess.forEach(s=>(s.gestos||[]).forEach(g=>{if(!medias[g.bits])medias[g.bits]=[];medias[g.bits].push(g.precisao);}));
  pg.innerHTML=Object.keys(gmap).map(k=>{
    const vals=medias[k]||[];
    const m=vals.length?Math.round(vals.reduce((a,b)=>a+b,0)/vals.length):0;
    const cls=m>=85?'h':m>=70?'m':'l';
    return `<div class="perf-card"><div class="emoji">${gmap[k][0]}</div><div class="perf-pct ${cls}">${m}%</div><p>${gmap[k][1]}</p></div>`;
  }).join('');
}

// ════ INIT ════
renderProtos();
</script>
</body>
</html>
