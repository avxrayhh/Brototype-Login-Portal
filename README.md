<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Log in | Brocamp Campus</title>
<style>
:root{--mid:#0B1D3A;--frost:#EAF4FF;--gold:#E0A526;--berry:#9B1B4B;--mute:#a9bdd8;--serif:Georgia,"Times New Roman",serif;--sans:"Segoe UI",system-ui,-apple-system,Roboto,Arial,sans-serif}
*{box-sizing:border-box;margin:0;padding:0}
html{background:var(--mid)}
body{font-family:var(--sans);color:var(--frost);min-height:100vh;overflow-x:hidden;background:var(--mid)}
#halt{position:absolute;opacity:0;pointer-events:none}
.page{display:grid;grid-template-columns:minmax(0,1.15fr) minmax(0,1fr);min-height:100vh}
a:focus-visible,input:focus-visible,button:focus-visible{outline:2px solid var(--gold);outline-offset:3px}
/* Left: festive panel */
.panel{position:relative;overflow:hidden;display:flex;flex-direction:column;align-items:center;text-align:center;padding:150px 6% 90px;background:radial-gradient(circle at 70% 12%,#fff4 0 3%,#EAF4FF18 4% 14%,#0000 28%),radial-gradient(ellipse at 50% 100%,#1d4378,#10295a 55%,#0B1D3A)}
.panel:before{content:"";position:absolute;inset:0;background:radial-gradient(1.5px 1.5px at 12% 30%,#fff,#0000),radial-gradient(1px 1px at 30% 12%,#fff,#0000),radial-gradient(1.5px 1.5px at 55% 40%,#fff,#0000),radial-gradient(1px 1px at 80% 55%,#fff,#0000),radial-gradient(1.5px 1.5px at 90% 28%,#fff,#0000),radial-gradient(1px 1px at 20% 62%,#fff,#0000);animation:twinkle 4s ease-in-out infinite alternate}
@keyframes twinkle{to{opacity:.35}}
.lights{position:absolute;top:0;left:0;width:100%;height:auto;z-index:2}
.wire{fill:none;stroke:#5d7599;stroke-width:1.6}
.bulb{fill:#27406c;stroke:#EAF4FF22;stroke-width:1;transition:fill .5s calc(var(--i)*80ms),filter .5s calc(var(--i)*80ms)}
.s1 .bulb{--c:var(--gold)}.s2 .bulb{--c:#ff7aa8}
.page:has(#ph:valid) .s1 .bulb,.page:has(#pw:valid) .s2 .bulb{fill:var(--c);filter:drop-shadow(0 0 7px var(--c));animation:glow 1.6s calc(var(--i)*.2s) ease-in-out infinite alternate}
@keyframes glow{to{opacity:.6}}
.panel h2{position:relative;font:400 clamp(30px,3.4vw,52px)/1.15 var(--serif);max-width:15ch}
.panel h2 em{font-style:normal;color:var(--gold)}
.panel p{position:relative;color:var(--mute);margin-top:12px;font-size:15px;max-width:40ch;line-height:1.6}
.tree{position:relative;width:min(70%,320px);margin-top:22px;filter:drop-shadow(0 20px 30px #0008)}
.bauble{animation:twinkle 2.2s ease-in-out infinite alternate}.bauble:nth-child(even){animation-delay:-1s}
.hills{position:absolute;left:0;bottom:0;width:100%}
/* Right: form */
.side{display:flex;flex-direction:column;align-items:center;justify-content:center;padding:40px clamp(18px,5vw,72px) 110px;background:linear-gradient(160deg,#102a52,#0B1D3A 60%,#081529)}
.logo{align-self:flex-start;font-weight:800;font-size:22px;letter-spacing:-.02em;margin-bottom:auto}
.logo b{background:var(--frost);color:var(--mid);border-radius:4px;padding:0 5px;margin-right:1px}
.logo small{display:block;font-size:9px;letter-spacing:2px;font-weight:600;color:var(--mute)}
form{width:100%;max-width:430px;margin:auto 0;padding:38px 34px;border-radius:24px;border:1px solid #EAF4FF33;background:linear-gradient(160deg,#EAF4FF1f,#EAF4FF0a);backdrop-filter:blur(16px);box-shadow:0 30px 70px -30px #000,inset 0 1px 0 #EAF4FF55}
h1{font:400 clamp(28px,2.6vw,36px)/1.15 var(--serif)}
.sub{color:var(--mute);margin:8px 0 26px;font-size:14px}
label{display:block;font-size:13px;font-weight:700;margin:14px 0 7px}
.fld{display:flex;border:1px solid #EAF4FF40;border-radius:12px;background:#0B1D3A99;transition:.2s}
.fld:focus-within{border-color:var(--gold);box-shadow:0 0 0 4px #E0A52626}
.pre{display:grid;place-items:center;padding:0 14px;border-right:1px solid #EAF4FF30;font-weight:700}
input{flex:1;min-width:0;border:0;background:none;color:var(--frost);font:16px var(--sans);padding:15px;outline:0}
input::placeholder{color:#7f95b5}
.err{display:none;margin-top:8px;font-size:13px;font-weight:700;color:#ff9dbd;animation:pop .4s .8s backwards}
.fld:has(#ph:not(:placeholder-shown):invalid)+.err{display:block}.fld:has(#ph:not(:placeholder-shown):invalid){border-color:#ff9dbd}
@keyframes pop{from{opacity:0;translate:0 -4px}}
.forgot{display:block;text-align:right;margin:14px 0 22px;font-size:13px;font-weight:700;color:var(--gold);text-underline-offset:3px}
.go{width:100%;border:1px solid #ffd9e8aa;border-radius:12px;padding:16px;font:700 16px var(--sans);color:#fff;cursor:pointer;background:linear-gradient(180deg,#c42a67,var(--berry) 60%,#7a1239);box-shadow:inset 0 1px 0 #fff6,0 12px 24px -8px #9B1B4Bcc;transition:.3s}
.go:hover{transform:translateY(-2px)}
.page:not(:has(#ph:valid):has(#pw:valid)) .go{opacity:.4;filter:saturate(.25);cursor:not-allowed;pointer-events:none;box-shadow:none}
.note{margin-top:14px;text-align:center;font-size:12px;color:var(--mute)}
/* Snow: pure CSS, pauses while any input has focus */
.snow{position:fixed;left:0;right:0;top:calc(var(--t)*-1);height:calc(100% + var(--t));z-index:5;pointer-events:none;will-change:transform;background-size:var(--t) var(--t);animation:fall var(--d) linear infinite}
@keyframes fall{to{transform:translateY(var(--t))}}
.l1{--t:260px;--d:9s;background-image:radial-gradient(3px 3px at 30px 40px,#fff,#0000),radial-gradient(2px 2px at 170px 120px,#fffc,#0000),radial-gradient(3px 3px at 90px 210px,#fff,#0000)}
.l2{--t:340px;--d:15s;opacity:.75;background-image:radial-gradient(2px 2px at 60px 80px,#fff,#0000),radial-gradient(2.5px 2.5px at 250px 170px,#fff,#0000),radial-gradient(2px 2px at 140px 290px,#fffc,#0000)}
.l3{--t:420px;--d:24s;opacity:.55;background-image:radial-gradient(5px 5px at 100px 60px,#fff,#0000),radial-gradient(4px 4px at 320px 250px,#fff,#0000),radial-gradient(5px 5px at 180px 380px,#fffd,#0000)}
body:has(input:focus) .snow{animation-play-state:paused}
/* Santa: runs across the screen; click to stop or go */
.sleigh{position:fixed;left:0;bottom:6px;width:430px;z-index:4;cursor:pointer;animation:run 22s linear infinite;filter:drop-shadow(0 0 8px #E0A52666)}
.sleigh svg{display:block;width:100%;overflow:visible}
@keyframes run{from{transform:translateX(-450px)}to{transform:translateX(100vw)}}
.hop{transform-origin:50px 80px;animation:hop .8s ease-in-out var(--d) infinite}@keyframes hop{50%{transform:translateY(-16px) rotate(-4deg)}}
.leg{animation:gallop .4s ease-in-out infinite alternate}@keyframes gallop{from{transform:rotate(36deg)}to{transform:rotate(-36deg)}}
.rider{animation:hop .8s ease-in-out infinite}
#halt:checked~.sleigh,#halt:checked~.sleigh *{animation-play-state:paused}
@media(max-width:820px){
 .page{grid-template-columns:minmax(0,1fr)}
 .panel{padding:90px 20px 70px}.panel p{display:none}.tree{width:150px;margin-top:10px}.panel h2{font-size:26px}
 .side{padding:28px 14px 100px}.logo{margin-bottom:18px}form{padding:28px 20px}.sleigh{width:270px}}
@media(prefers-reduced-motion:reduce){.snow,.sleigh{animation:none}}
html{background:#020914}body{background:none}
#bg{position:fixed;inset:0;width:100%;height:100%;z-index:-2;pointer-events:none}
.au{animation:au 14s ease-in-out infinite alternate}.au.two{animation-delay:-7s}@keyframes au{to{transform:translate(60px,40px);opacity:.4}}
.stars circle{animation:twinkle 3s ease-in-out infinite alternate}
.panel,.side{background:none}.panel:before{opacity:.5}
.panel{padding-top:128px;padding-bottom:84px}
.panel h2{font-size:clamp(30px,3.3vw,50px);background:linear-gradient(100deg,#EAF4FF 30%,#E0A526 50%,#EAF4FF 70%) 0/250%;-webkit-background-clip:text;background-clip:text;color:transparent;animation:rise 1s .1s backwards,sheen 9s linear infinite}
.panel h2 em{color:transparent}@keyframes sheen{to{background-position:250%}}
.pill{position:relative;border:1px solid #E0A52666;border-radius:99px;padding:6px 16px;font-size:13px;font-weight:600;color:#f3c35a;background:#E0A52614;margin-bottom:14px;animation:rise 1s backwards}
.panel p{margin-top:8px}.panel p,.courses,.tree,form,.logo{animation:rise 1s .25s backwards}
@keyframes rise{from{opacity:0;translate:0 24px}}
.tree{width:min(46%,250px);margin-top:0;overflow:visible}
.dot{fill:none;stroke-linecap:round;stroke-width:4;stroke-dasharray:0 9;animation:flow 1.4s linear infinite}@keyframes flow{to{stroke-dashoffset:-9}}
.back{stroke:#EAF4FF;opacity:.3}.front{stroke:#EAF4FF;opacity:.5}
.st0 .front{stroke:#E0A526}.st1 .front{stroke:#EAF4FF}.st2 .front{stroke:#ff7aa8}
.strands{opacity:.5;transition:opacity .8s,filter .8s}
.page:has(#ph:valid) .strands{opacity:.8;filter:drop-shadow(0 0 4px #E0A52688)}
.page:has(#ph:valid):has(#pw:valid) .strands{opacity:1;filter:drop-shadow(0 0 7px #E0A526)}
.star{fill:#8d7a4a;transition:.8s}.page:has(#ph:valid):has(#pw:valid) .star{fill:#ffd36b;filter:drop-shadow(0 0 16px #E0A526)}
.courses{position:relative;display:flex;flex-wrap:wrap;justify-content:center;gap:8px;list-style:none;margin-top:12px;max-width:560px}
.courses li{font-size:11px;font-weight:600;padding:5px 11px;border:1px solid #E0A52644;border-radius:99px;background:#0B1D3A99;backdrop-filter:blur(8px);transition:.25s}
.courses li:hover{border-color:var(--gold);background:#E0A5262b;transform:translateY(-2px)}
form{border:1px solid transparent;border-radius:26px;background:linear-gradient(160deg,#122f5ad9,#071427e6) padding-box,linear-gradient(140deg,#E0A526,#EAF4FF1c 30%,#EAF4FF0d 70%,#E0A526) border-box;backdrop-filter:blur(22px);box-shadow:0 40px 80px -30px #000,0 0 70px -20px #E0A52666}
.fld{background:#EAF4FF0d}.fld:focus-within{box-shadow:0 0 0 4px #E0A52626,0 0 24px -6px #E0A526aa}
.go{position:relative;overflow:hidden;padding:18px;letter-spacing:.02em}
.go:after{content:"";position:absolute;top:0;bottom:0;left:-30%;width:20%;transform:skewX(-20deg);background:linear-gradient(90deg,#fff0,#ffffff55,#fff0);transition:left .7s}.go:hover:after{left:120%}
@media(max-width:820px){.courses{display:none}.panel{padding-top:100px}}
@media(prefers-reduced-motion:reduce){*{animation:none!important}}
.aur{position:fixed;left:-10%;width:120%;height:30vh;border-radius:50%;filter:blur(48px);pointer-events:none;z-index:-1;will-change:transform;animation:drift 16s ease-in-out infinite alternate}
.a1{top:6vh;background:linear-gradient(90deg,#0000,#E0A52638,#0000)}.a2{top:20vh;background:linear-gradient(90deg,#0000,#9B1B4B66,#0000);animation-delay:-8s}.a3{top:0;background:linear-gradient(90deg,#0000,#4d8fe030,#0000);animation-delay:-4s}
@keyframes drift{to{transform:translate(8vw,5vh) scaleY(1.25)}}
.trail circle{fill:#E0A526;animation:puff 1.4s linear infinite;animation-delay:calc(var(--i)*-.23s)}@keyframes puff{from{transform:translate(0,0);opacity:.9}to{transform:translate(-70px,12px) scale(.2);opacity:0}}
.sleigh svg{animation:arc 2.6s ease-in-out infinite alternate}@keyframes arc{to{transform:translateY(-9px)}}
.strands,.s1 .bulb{filter:none!important}.courses li{backdrop-filter:none}
.fld:hover{border-color:#EAF4FF88}.forgot{transition:.2s}.forgot:hover{letter-spacing:.02em}
.l4{--t:380px;--d:17s;opacity:.9;background-image:radial-gradient(2.5px 2.5px at 70px 90px,#E0A526,#0000),radial-gradient(2px 2px at 260px 190px,#ffd36b,#0000),radial-gradient(2.5px 2.5px at 150px 320px,#E0A526,#0000),radial-gradient(2px 2px at 330px 40px,#ffe9a8,#0000)}
.glints{position:fixed;inset:0;z-index:6;pointer-events:none}
.gl{position:absolute;width:var(--w);height:var(--w);background:radial-gradient(circle,#fff,#ffe9a8 45%,#0000 70%);clip-path:polygon(50% 0,58% 42%,100% 50%,58% 58%,50% 100%,42% 58%,0 50%,42% 42%);opacity:0;animation:glint var(--d) ease-in-out infinite}
@keyframes glint{0%,100%{opacity:0;transform:scale(.2) rotate(0)}50%{opacity:1;transform:scale(1) rotate(45deg)}}
.orn{position:absolute;top:0;width:2px;height:var(--h);background:#E0A526;z-index:3;transform-origin:top;animation:swing 3.2s ease-in-out infinite alternate}
.orn:after{content:"";position:absolute;top:100%;left:-12px;width:26px;height:26px;border-radius:50%;background:radial-gradient(circle at 35% 30%,#fffa,var(--c) 45%,#0007 130%)}
@keyframes swing{from{rotate:5deg}to{rotate:-5deg}}
.go:active{transform:scale(.97);box-shadow:inset 0 0 22px #ffffff66,0 0 34px #E0A526aa}
.fld:focus-within .pre{color:var(--gold)}
.nod{transform-origin:68px 68px;animation:nod .8s ease-in-out infinite alternate}@keyframes nod{to{transform:rotate(9deg)}}
.wave{transform-origin:84px 68px;animation:wave .5s ease-in-out infinite alternate}@keyframes wave{to{transform:rotate(28deg)}}
.bubble{opacity:0;transition:.3s}#halt:checked~.sleigh .bubble{opacity:1}
#halt:checked~.sleigh .hop,#halt:checked~.sleigh .leg,#halt:checked~.sleigh .rider{animation:none}
.bgm{position:fixed;top:14px;right:14px;z-index:8;width:230px;height:36px;color-scheme:dark}
@media(max-width:820px){.orn{display:none}.bgm{top:auto;bottom:70px;right:10px}}
.fall{position:fixed;inset:0;overflow:hidden;z-index:6;pointer-events:none}
.fs{position:absolute;top:-30px;width:var(--s);height:var(--s);background:radial-gradient(circle,#fff,#ffe9a8 45%,#0000 72%);clip-path:polygon(50% 0,58% 42%,100% 50%,58% 58%,50% 100%,42% 58%,0 50%,42% 42%);will-change:transform;animation:drop var(--d) linear infinite;animation-delay:var(--w)}
@keyframes drop{0%{transform:translate(0,0) rotate(0);opacity:0}10%{opacity:1}90%{opacity:.9}100%{transform:translate(70px,112vh) rotate(420deg);opacity:0}}
body:has(input:focus) .fs{animation-play-state:paused}
.shoot{position:fixed;left:var(--x);top:var(--y);width:170px;height:2px;border-radius:2px;background:linear-gradient(90deg,#fff,#ffe9a8 30%,#0000);rotate:-30deg;opacity:0;z-index:7;pointer-events:none;animation:shoot var(--d) ease-in infinite;animation-delay:var(--w)}
.shoot:before{content:"";position:absolute;left:-3px;top:-3px;width:8px;height:8px;border-radius:50%;background:#fff;box-shadow:0 0 12px 4px #ffd36b}
@keyframes shoot{0%,78%{opacity:0;translate:0 0}80%{opacity:1}100%{opacity:0;translate:-440px 260px}}
.bk{position:fixed;border-radius:50%;background:radial-gradient(circle,var(--c),#0000 68%);z-index:0;pointer-events:none;animation:floaty var(--d) ease-in-out infinite alternate}@keyframes floaty{to{transform:translate(34px,-56px) scale(1.25)}}
.beam{position:absolute;top:0;left:50%;width:560px;height:100%;translate:-50% 0;background:conic-gradient(from 166deg at 50% 0,#0000 0,#E0A52638 14deg,#0000 28deg);pointer-events:none;animation:beam 5s ease-in-out infinite alternate}@keyframes beam{from{opacity:.35}to{opacity:1}}
.aura{opacity:.25;transition:opacity .9s}.page:has(#ph:valid) .aura{opacity:.6}.page:has(#ph:valid):has(#pw:valid) .aura{opacity:1;animation:pulse 2.4s ease-in-out infinite alternate}@keyframes pulse{to{opacity:.6}}
.strands{opacity:.65!important}.page:has(#ph:valid) .strands{opacity:.85!important}.page:has(#ph:valid):has(#pw:valid) .strands{opacity:1!important}
.page:has(#ph:valid):has(#pw:valid) form{box-shadow:0 40px 80px -30px #000,0 0 90px -8px #E0A526dd}form{transition:box-shadow .9s}
.fld:has(#pw:not(:placeholder-shown):invalid)+.err{display:block}.fld:has(#pw:not(:placeholder-shown):invalid){border-color:#ff9dbd}
.page:has(#ph:valid) .s1 .bulb,.page:has(#pw:valid) .s2 .bulb{animation-name:glow2}@keyframes glow2{50%{opacity:.55;filter:drop-shadow(0 0 14px var(--c))}}
/* Calm login side: every effect runs behind it, and sparkles are smaller and softer */
.side{position:relative;z-index:8;background:linear-gradient(90deg,#07142a00,#07142ab8 34%,#07142ab8)}
.sleigh{z-index:9}.bgm{z-index:10}
.gl{width:calc(var(--w)*.45);height:calc(var(--w)*.45);background:radial-gradient(circle,#ffeeb8,#d9b45e 50%,#0000 72%)}
@keyframes glint{0%,100%{opacity:0;transform:scale(.2) rotate(0)}50%{opacity:.5;transform:scale(1) rotate(45deg)}}
.fs{width:calc(var(--s)*.45);height:calc(var(--s)*.45);background:radial-gradient(circle,#ffeeb8,#d9b45e 50%,#0000 72%)}
@keyframes drop{0%{transform:translate(0,0) rotate(0);opacity:0}10%{opacity:.55}90%{opacity:.45}100%{transform:translate(70px,112vh) rotate(420deg);opacity:0}}
.row{display:flex;justify-content:space-between;align-items:center;gap:10px;flex-wrap:wrap;margin:16px 0 22px}.row .forgot{margin:0}
.keep{display:flex;align-items:center;gap:8px;margin:0;font-size:13px;font-weight:600;color:#c4d4e8;cursor:pointer}
.keep input{flex:none;width:18px;height:18px;padding:0;margin:0;accent-color:#E0A526;cursor:pointer}
form{background:linear-gradient(160deg,#122f5af2,#071427f5) padding-box,linear-gradient(140deg,#E0A526,#EAF4FF1c 30%,#EAF4FF0d 70%,#E0A526) border-box}
@media(max-width:820px){.side{background:linear-gradient(#07142a00,#07142ab8 8%,#07142ab8)}}
/* Final: full-width top lights, glitter only on the festive side */
.lights{position:fixed;top:0;left:0;width:100%;height:110px;z-index:9;pointer-events:none}
.bulb{animation-delay:calc(var(--i)*-.37s)!important}
.side{padding-top:116px}.bgm{top:112px;right:18px}
.gl{width:calc(var(--w)*.7);height:calc(var(--w)*.7)}.fs{width:calc(var(--s)*.75);height:calc(var(--s)*.75)}
@keyframes glint{0%,100%{opacity:0;transform:scale(.2) rotate(0)}50%{opacity:.85;transform:scale(1) rotate(45deg)}}
@keyframes drop{0%{transform:translate(0,0) rotate(0);opacity:0}10%{opacity:.85}90%{opacity:.7}100%{transform:translate(70px,112vh) rotate(420deg);opacity:0}}
@media(min-width:821px){.fall,.glints{clip-path:inset(0 46.5% 0 0)}}
@media(max-width:820px){.fall,.glints{clip-path:inset(0 0 calc(100% - 360px) 0)}.side{padding-top:28px}.bgm{top:auto;bottom:70px;right:10px}}
@media(max-width:820px){#bg{top:-100px;height:calc(100% + 100px)}.sleigh{z-index:7;pointer-events:none}.bgm{top:102px;bottom:auto;right:6px;width:118px;height:30px}}
</style>
</head>
<body>
<input type="checkbox" id="halt" aria-label="Pause Santa">
<svg id="bg" viewBox="0 0 1440 900" preserveAspectRatio="xMidYMax slice" aria-hidden="true">
<defs><linearGradient id="sk" x1="0" y1="0" x2="0" y2="1"><stop stop-color="#020914"/><stop offset=".55" stop-color="#0B1D3A"/><stop offset="1" stop-color="#163a6b"/></linearGradient><radialGradient id="mg"><stop stop-color="#EAF4FF" stop-opacity=".4"/><stop offset="1" stop-color="#EAF4FF" stop-opacity="0"/></radialGradient><linearGradient id="dr" x1="0" y1="0" x2="0" y2="1"><stop stop-color="#fff"/><stop offset="1" stop-color="#9fbfe6"/></linearGradient><filter id="bl" x="-50%" y="-100%" width="200%" height="300%"><feGaussianBlur stdDeviation="38"/></filter></defs>
<rect width="1440" height="900" fill="url(#sk)"/>
<g fill="#EAF4FF" class="stars"><circle cx="663" cy="77" r="0.9" style="animation-delay:-2.6s"/><circle cx="148" cy="420" r="1.3" style="animation-delay:-0.4s"/><circle cx="1193" cy="29" r="1.3" style="animation-delay:-0.9s"/><circle cx="176" cy="222" r="0.9" style="animation-delay:-0.3s"/><circle cx="185" cy="282" r="0.9" style="animation-delay:-0.2s"/><circle cx="1158" cy="63" r="0.6" style="animation-delay:-2.5s"/><circle cx="1193" cy="31" r="1.3" style="animation-delay:-2.3s"/><circle cx="101" cy="113" r="0.6" style="animation-delay:-2.2s"/><circle cx="272" cy="148" r="0.9" style="animation-delay:-0.6s"/><circle cx="241" cy="292" r="0.9" style="animation-delay:-2.2s"/><circle cx="1396" cy="92" r="0.6" style="animation-delay:-2.3s"/><circle cx="1308" cy="96" r="0.9" style="animation-delay:-0.4s"/><circle cx="128" cy="288" r="0.6" style="animation-delay:-2.5s"/><circle cx="1016" cy="348" r="1.3" style="animation-delay:-1.7s"/><circle cx="643" cy="238" r="1.3" style="animation-delay:-3.7s"/><circle cx="740" cy="153" r="0.6" style="animation-delay:-3.2s"/><circle cx="1431" cy="399" r="0.6" style="animation-delay:-0.3s"/><circle cx="614" cy="268" r="0.9" style="animation-delay:-3.5s"/><circle cx="919" cy="147" r="1.3" style="animation-delay:-3.9s"/><circle cx="241" cy="262" r="0.9" style="animation-delay:-0.7s"/><circle cx="700" cy="77" r="0.9" style="animation-delay:-1.7s"/><circle cx="1368" cy="39" r="1.3" style="animation-delay:-2.3s"/><circle cx="642" cy="174" r="1.3" style="animation-delay:-1.4s"/><circle cx="1017" cy="296" r="0.9" style="animation-delay:-0.3s"/><circle cx="191" cy="138" r="0.9" style="animation-del
