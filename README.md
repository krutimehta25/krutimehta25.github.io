# krutimehta25.github.io
Daily Habit Tracker 2027

<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="utf-8">
<title>2027 habit tracker</title>
<meta name="claude:search" content="A personal habit tracker for the year 2027. Add habits, tick them off each day, write notes and a daily journal, and watch a year-long grid fill with color. Includes monthly review charts, streaks, milestones and a year in review, on an off-white page with muted textile colors. Similar to a GitHub contribution heatmap, streak counter or bullet journal habit grid.">
<meta name="viewport" content="width=device-width,initial-scale=1">
<link rel="manifest" href="manifest.webmanifest">
<link rel="icon" href="icon-192.png"><link rel="apple-touch-icon" href="icon-180.png">
<meta name="apple-mobile-web-app-capable" content="yes"><meta name="mobile-web-app-capable" content="yes"><meta name="apple-mobile-web-app-title" content="2027">
<meta name="theme-color" content="#f7f6f3" media="(prefers-color-scheme:light)"><meta name="theme-color" content="#161614" media="(prefers-color-scheme:dark)">
<style>
@font-face{font-family:"Red Hat Display";src:url(fonts/display.woff2) format("woff2");font-weight:300 900;font-display:swap}
@font-face{font-family:"Red Hat Text";src:url(fonts/text.woff2) format("woff2");font-weight:300 700;font-display:swap}
:root{color-scheme:light dark;
--bg:light-dark(#f7f6f3,#161614);--panel:light-dark(#fff,#1f1f1c);--ink:light-dark(#20211e,#efeee9);--mute:light-dark(#66675f,#a3a298);
--line:light-dark(#e6e4dd,#32322d);--cell:light-dark(#dfdcd3,#3b3b35);--future:light-dark(#f1efea,#262622);--wash:light-dark(#efede7,#292925);
--acc:light-dark(#414f8c,#94a2e0);--today:light-dark(#d2452c,#ff8266);--shadow:0 1px 2px #0000000a,0 12px 40px #00000014;
--disp:"Red Hat Display","Avenir Next","Segoe UI",system-ui,sans-serif}
:root[data-theme=light]{color-scheme:light}:root[data-theme=dark]{color-scheme:dark}
*{box-sizing:border-box;min-width:0}
[hidden]{display:none!important}
html,body{height:100%}
body{margin:0;background:var(--bg);color:var(--ink);font:16px/1.5 "Red Hat Text","Avenir Next","Segoe UI",system-ui,sans-serif;overflow-x:clip;-webkit-tap-highlight-color:transparent}
h1,h2,h3,p,ul{margin:0}ul{padding:0;list-style:none}
h1{font:600 clamp(30px,4.4vw,46px)/1.06 var(--disp);letter-spacing:-.022em;text-wrap:balance}
h2{font:600 20px/1.25 var(--disp);letter-spacing:-.01em}
h3{font:600 16px/1.3 var(--disp)}
.mute{color:var(--mute)}.sm{font-size:14px}.num{font-variant-numeric:tabular-nums}
button,input,select,textarea{font:inherit;color:inherit}
button{cursor:pointer;background:none;border:0;padding:0}
button:disabled{cursor:not-allowed}
:focus-visible{outline:2px solid var(--acc);outline-offset:2px}
.btn{text-decoration:none;color:inherit;min-height:44px;padding:0 18px;border-radius:10px;border:1px solid var(--line);background:var(--panel);font-weight:500;display:inline-flex;align-items:center;justify-content:center;gap:8px;transition:background .15s,transform .1s}
.btn:hover{background:var(--wash)}.btn:active{transform:scale(.98)}
.btn.pri{background:var(--ink);color:var(--bg);border-color:var(--ink)}.btn.pri:hover{opacity:.88}
.btn.bad{color:var(--today)}
.ib{width:44px;height:44px;border-radius:10px;display:inline-grid;place-items:center;color:var(--mute);flex:none}.ib:hover{background:var(--wash);color:var(--ink)}
.ib:disabled{opacity:.3}
.row{display:flex;align-items:center;gap:12px}.wrap{flex-wrap:wrap}.sp{justify-content:space-between}
.panel{background:var(--panel);border:1px solid var(--line);border-radius:14px;padding:clamp(18px,2.4vw,28px)}
svg.i{width:20px;height:20px;fill:none;stroke:currentColor;stroke-width:1.7;stroke-linecap:round;stroke-linejoin:round;flex:none;display:block}
.dot{width:12px;height:12px;border-radius:4px;background:var(--h,var(--acc));flex:none}
@media (prefers-reduced-motion:reduce){*,*::before,*::after{animation:none!important;transition:none!important}}

/* shell */
.top{position:sticky;top:0;z-index:20;background:var(--bg);border-bottom:1px solid var(--line)}
.top>div{max-width:1320px;margin:auto;padding:0 max(20px,3vw);height:60px;display:flex;align-items:center;gap:20px}
.brand{font:700 22px/1 var(--disp);letter-spacing:-.03em;text-decoration:none;color:inherit}
.tabs{display:flex;gap:2px;flex:1}
.tabs a{color:var(--mute);text-decoration:none;font-size:15px;font-weight:500;padding:0 12px;height:40px;display:flex;align-items:center;gap:8px;border-radius:9px;white-space:nowrap}
.tabs a svg,.tabs a .s{display:none}
.tabs a:hover{color:var(--ink)}.tabs a[aria-current]{color:var(--ink);background:var(--wash)}
.stat-save{font-size:13px;color:var(--mute);white-space:nowrap;margin-left:auto}
main{max-width:1320px;margin:auto;padding:clamp(24px,3.4vw,48px) max(20px,3vw) 80px}
.view>*+*{margin-top:clamp(22px,2.8vw,36px)}
.head{display:flex;justify-content:space-between;align-items:end;gap:16px 24px;flex-wrap:wrap}
.head p{margin-top:8px;color:var(--mute);max-width:60ch}
.demo{background:var(--acc);color:light-dark(#fff,#161614);font-size:14px}
.demo>div{max-width:1320px;margin:auto;padding:6px max(20px,3vw);display:flex;align-items:center;justify-content:space-between;gap:12px}
.demo span{flex:1}.demo button{flex:none;min-height:44px;font-weight:600;text-decoration:underline;text-underline-offset:3px;white-space:nowrap}
@media(max-width:940px){
 body{padding-bottom:calc(66px + env(safe-area-inset-bottom,0px))}
 .top{border:0}.top>div{height:52px}
 .tabs{position:fixed;inset:auto 0 0;z-index:30;background:var(--panel);border-top:1px solid var(--line);padding:5px 4px calc(5px + env(safe-area-inset-bottom,0px));justify-content:space-around;gap:0}
 .tabs a{flex:1;flex-direction:column;gap:3px;height:54px;padding:0;justify-content:center;font-size:12px;line-height:1}
 .tabs a svg,.tabs a .s{display:block}.tabs a .l{display:none}
 .tabs a[aria-current]{background:none;color:var(--acc)}
 main{padding:14px 16px 48px}
}

/* dashboard */
.cols{display:grid;grid-template-columns:minmax(0,1.55fr) minmax(0,1fr);gap:clamp(20px,2.6vw,36px);align-items:start}
.weave{position:relative}
.weave canvas{display:block;width:100%;cursor:pointer;touch-action:pan-y}
.wk{display:grid;grid-template-columns:repeat(7,1fr);gap:4px;margin:0 -6px 14px}
.wk button{display:grid;justify-items:center;gap:6px;padding:8px 0;border-radius:12px;font-size:13px;color:var(--mute);min-height:76px}
.wk button:hover{background:var(--wash)}
.wk button[aria-pressed=true]{background:var(--wash);color:var(--ink)}
.wk .r{width:36px;height:36px;border-radius:50%;display:grid;place-items:center;font:600 14px var(--disp);color:var(--ink);background:conic-gradient(var(--acc) calc(var(--p)*1%),var(--cell) 0);position:relative;isolation:isolate}
.wk .r::before{content:"";position:absolute;inset:3px;border-radius:50%;background:var(--panel);z-index:-1}
.wk .fut .r{background:var(--future);color:var(--mute)}
.wk .now .r{color:var(--today)}
.check{display:flex;align-items:center;gap:4px;border-top:1px solid var(--line)}
.check:first-child{border-top:0}
.tick{flex:1;display:flex;align-items:center;gap:16px;min-height:66px;text-align:left;padding:8px 0;border-radius:10px}
.tick .bx{width:32px;height:32px;border-radius:9px;background:var(--cell);flex:none;display:grid;place-items:center;color:var(--panel);transition:background .18s,transform .18s}
.tick .bx svg{opacity:0;transform:scale(.5);transition:.18s;stroke-width:2.6}
.tick[aria-checked=true] .bx{background:var(--h)}.tick[aria-checked=true] .bx svg{opacity:1;transform:none}
.tick:not(:disabled):hover .bx{transform:scale(1.07)}
.tick:disabled .bx{background:var(--future)}
.tick b{font-weight:600;display:block;line-height:1.3;overflow-wrap:anywhere}.tick small{font-size:14px;color:var(--mute);display:block;overflow-wrap:anywhere}
.tick[aria-checked=true] b{color:var(--mute)}
.pop .bx{animation:pop .35s}
@keyframes pop{40%{transform:scale(1.2)}}
.stk{font:600 15px var(--disp);white-space:nowrap;color:var(--mute)}
.has{color:var(--acc)}
.big{font:500 clamp(52px,6.4vw,84px)/.95 var(--disp);letter-spacing:-.045em}
.kp{display:grid;grid-template-columns:repeat(auto-fit,minmax(130px,1fr));gap:22px 24px}
.kp dt{font-size:14px;color:var(--mute)}.kp dd{margin:2px 0 0;font:600 30px/1.1 var(--disp);letter-spacing:-.02em;overflow-wrap:anywhere}
.kp dd small{font:400 14px/1.4 "Red Hat Text",sans-serif;letter-spacing:0;display:block;color:var(--mute);margin-top:5px}
dl{margin:0}
.list>li{display:flex;gap:12px;align-items:center;min-height:48px;border-top:1px solid var(--line);padding:6px 0}.list>li:first-child{border:0}
.list .g{flex:1;overflow-wrap:anywhere}
.chips{display:flex;flex-wrap:wrap;gap:8px}
.chip{min-height:44px;padding:0 16px;border-radius:22px;border:1px solid var(--line);background:var(--panel);font-size:15px;display:inline-flex;gap:9px;align-items:center}
.chip:hover{background:var(--wash)}.chip[aria-pressed=true]{background:var(--ink);color:var(--bg);border-color:var(--ink)}

/* annual grid */
.seg{display:inline-flex;background:var(--wash);padding:3px;border-radius:12px}
.seg button{min-height:40px;padding:0 14px;border-radius:9px;font-size:15px;font-weight:500;color:var(--mute)}
.seg button[aria-pressed=true]{background:var(--panel);color:var(--ink);box-shadow:0 1px 3px #0000001c}
.jump{display:flex;gap:2px;overflow-x:auto;scrollbar-width:none;margin-top:20px!important}
.jump button{min-height:44px;padding:0 12px;border-radius:9px;font-size:15px;color:var(--mute);flex:none}.jump button:hover{background:var(--wash);color:var(--ink)}
.gw{overflow:auto;max-height:max(420px,calc(100vh - 290px));background:var(--panel);border:1px solid var(--line);border-radius:14px;margin-top:10px!important;overscroll-behavior-x:contain}
#g{--c:20px;--gap:3px;width:max-content;padding-bottom:14px}
.gr,.gh{display:flex}
.nm{position:sticky;left:0;z-index:2;width:210px;flex:none;background:var(--panel);padding:0 14px 0 18px;display:flex;align-items:center;gap:10px;border-right:1px solid var(--line)}
.gr .nm button{flex:1;text-align:left;font-size:15px;font-weight:500;overflow:hidden;text-overflow:ellipsis;white-space:nowrap;min-height:28px}
.gr .nm button:hover{text-decoration:underline;text-underline-offset:3px}
.nm .st{font:600 13px var(--disp);color:var(--mute)}
.gh{position:sticky;top:0;z-index:3;background:var(--panel)}.gh .nm{z-index:4;align-items:end;padding-bottom:6px;font-size:13px;color:var(--mute)}
.mo{display:grid;grid-auto-flow:column;grid-auto-columns:var(--c);gap:var(--gap);padding:calc(var(--gap)/2) 9px;align-content:center;border-right:1px solid var(--line)}
.gh .mo{padding-top:12px;padding-bottom:6px;gap:0 var(--gap)}
.gh .mo b{grid-row:1;grid-column:1/-1;font:600 15px var(--disp);padding-bottom:5px;position:sticky;left:222px;justify-self:start}
.gh .mo button{grid-row:2;font-size:12px;line-height:1.25;color:var(--mute);border-radius:6px;padding:2px 0;text-align:center;overflow:visible;white-space:nowrap}
.gh .mo button:hover{background:var(--wash);color:var(--ink)}
.gh .mo button i{display:block;font-style:normal;color:var(--ink);font-weight:500}
.gh .mo button.wknd{opacity:.62}
.gh .mo button.now{background:var(--today);color:light-dark(#fff,#161614);opacity:1}.gh .mo button.now i{color:inherit}
.c{height:var(--c);border-radius:calc(var(--c)*.2);background:var(--cell);cursor:pointer;position:relative;transition:background .15s,transform .12s}
.gr .c:hover{transform:scale(1.12);z-index:1}
.c.done{background:var(--h)}
.c.rest{background:radial-gradient(circle,var(--cell) 0 26%,transparent 28%)}
.c.pause{background:repeating-linear-gradient(135deg,var(--cell) 0 2px,transparent 2px 5px)}
.c.future{background:var(--future);cursor:not-allowed}
.c.before,.c.after{background:none;cursor:default}
.c.before::before,.c.after::before{content:"";position:absolute;inset:47% 25%;background:var(--line)}
.c.now{box-shadow:0 0 0 2px var(--panel),0 0 0 3.5px var(--today);z-index:1}
.c.n::after{content:"";position:absolute;right:12%;top:12%;width:max(3px,26%);aspect-ratio:1;border-radius:50%;background:var(--ink)}
.c.before.now,.c.after.now{box-shadow:none}
.c.done.n::after{background:var(--panel)}
.leg{display:flex;flex-wrap:wrap;gap:8px 18px;font-size:14px;color:var(--mute);margin-top:14px!important}
.leg span{display:flex;gap:7px;align-items:center}.leg .c{--c:14px;width:14px;cursor:default;--h:var(--acc)}
.mos{display:grid;grid-template-columns:repeat(auto-fill,minmax(310px,1fr));gap:26px 32px}
.mos h3{display:flex;justify-content:space-between;margin-bottom:8px}.mos h3 span{color:var(--mute);font-weight:500;font-size:14px}
.mos section{scroll-margin-top:70px}.mos h3{align-items:center;margin-bottom:2px!important}.mos h3 button{display:flex;align-items:center;gap:4px;min-height:44px;font-weight:600}.mos h3 svg{width:16px;color:var(--mute)}
.key{display:flex;flex-wrap:wrap;gap:0 18px;font-size:14px;margin-top:8px!important}.key button{display:flex;gap:8px;align-items:center;min-height:44px}
.mb{display:grid;grid-template-columns:repeat(31,minmax(0,1fr));gap:2px}
.mb .c{height:auto;aspect-ratio:1;border-radius:2.5px}.mb .c.now{box-shadow:0 0 0 1.5px var(--today)}
.mb .c.n::after{display:none}
.mb small{font-size:11px;line-height:1.5;color:var(--mute);text-align:center;overflow:visible;white-space:nowrap}
.mb button{display:block;padding:0}
@media(max-width:940px){
 .gr{display:block}.gr .nm{width:max-content;max-width:calc(100vw - 40px);border:0;padding:6px 12px 0;background:none;min-height:34px}
 .gr .cells{display:flex}.gh .nm{display:none}.gh .mo b{left:12px}
 .gw{max-height:none}
 .mos{grid-template-columns:minmax(0,1fr)}
}
.cells{display:flex}

/* charts */
.ch{--n:31;display:grid;grid-template-columns:repeat(var(--n),minmax(0,1fr));gap:2px;height:170px;align-items:end;border-bottom:1px solid var(--line);position:relative;background:linear-gradient(var(--line),var(--line)) 0 0/100% 1px no-repeat,linear-gradient(var(--line),var(--line)) 0 50%/100% 1px no-repeat}
.ch>*{height:100%;display:flex;flex-direction:column;justify-content:end;align-items:center;width:100%;position:relative}
.ch i{display:block;width:100%;max-width:24px;border-radius:4px 4px 0 0;background:var(--acc);height:calc(var(--p)*1%);min-height:1px;transition:opacity .15s}
.ch .dim i{opacity:.38}.ch>*:hover i{opacity:.75}
.ch.lab{margin-top:34px}.ch em{font:600 13px var(--disp);position:absolute;bottom:calc(var(--p)*1% + 4px)}
.ax{display:grid;grid-template-columns:repeat(var(--n),minmax(0,1fr));gap:2px;font-size:13px;color:var(--mute);text-align:center;margin-top:6px}.ax span{overflow:visible;white-space:nowrap}
.yax{display:flex;justify-content:space-between;font-size:13px;color:var(--mute);margin:14px 0 4px}
.two{display:grid;grid-template-columns:repeat(2,minmax(0,1fr));gap:clamp(18px,2.2vw,28px)}
.two>.panel>h2+*{margin-top:4px}
.bar{height:10px;border-radius:0 4px 4px 0;background:var(--cell);overflow:hidden;flex:1}.bar i{display:block;height:100%;width:calc(var(--p)*1%);background:var(--h,var(--acc));border-radius:0 4px 4px 0}
.tb{width:100%;border-collapse:collapse;font-size:15px}
.tb th{font-weight:500;font-size:13px;color:var(--mute);text-align:right;padding:8px 0 8px 12px;border-bottom:1px solid var(--line);white-space:nowrap}
.tb td{padding:11px 0 11px 12px;border-bottom:1px solid var(--line);text-align:right;font-variant-numeric:tabular-nums;white-space:nowrap}
.tb tr:last-child td{border:0}
.tb :is(th,td):first-child{text-align:left;padding-left:0;white-space:normal;width:32%}
.tb .barc{width:34%;min-width:80px}
.tb button{text-align:left;display:flex;gap:10px;align-items:center;min-height:28px;font-weight:500;overflow-wrap:anywhere}.tb button:hover{text-decoration:underline}
.heat{display:grid;grid-template-rows:repeat(7,1fr);grid-auto-flow:column;grid-auto-columns:minmax(0,1fr);gap:3px}
.heat button,.heat span{aspect-ratio:1;border-radius:22%;width:100%;background:color-mix(in oklab,var(--acc) var(--p),var(--cell))}
.heat .future{background:var(--future)}.heat .non{background:var(--future)}
.heat .now{box-shadow:0 0 0 1.5px var(--today)}.heat button:hover{outline:2px solid var(--ink)}
.hml{display:grid;grid-template-columns:repeat(53,minmax(0,1fr));gap:3px;font-size:13px;color:var(--mute);margin-bottom:6px}.hml span{white-space:nowrap;overflow:visible}
.scroll{overflow-x:auto}
.mx{display:grid;grid-template-columns:minmax(110px,1.6fr) repeat(12,minmax(34px,1fr)) 56px;gap:3px;align-items:center;min-width:640px;font-size:14px}
.mx .k{height:34px;border-radius:6px;display:grid;place-items:center;font-variant-numeric:tabular-nums;font-size:13px;background:color-mix(in oklab,var(--h) calc(var(--p)*.62%),var(--panel))}
.mx .no{background:var(--future);color:transparent}
.mx .hd{color:var(--mute);font-size:13px;text-align:center}.mx .nmx{display:flex;gap:9px;align-items:center;overflow-wrap:anywhere;padding-right:8px}
.mx .tot{text-align:right;font-weight:600}
@media(max-width:940px){.cols,.two{grid-template-columns:minmax(0,1fr)}.heat,.hml{width:760px}}
@media(max-width:560px){.tb .opt{display:none}.tb :is(th,td):first-child{width:44%}.ch{gap:1.5px}.stk .w{display:none}}

/* notes + manage */
textarea,input[type=text],input[type=search],input[type=number],input[type=date],select{width:100%;min-height:46px;border:1px solid var(--line);border-radius:10px;background:var(--panel);padding:10px 14px;font-size:16px}
textarea{min-height:120px;resize:vertical;line-height:1.55;display:block}
.nc{display:grid;grid-template-columns:minmax(0,1.1fr) minmax(0,1fr);gap:clamp(20px,2.6vw,36px);align-items:start}
@media(max-width:940px){.nc{grid-template-columns:minmax(0,1fr)}}
.jr textarea{min-height:240px;border:0;padding:4px 0;background:none;border-radius:0;font-size:17px;outline-offset:8px}
.nt{border-top:1px solid var(--line);padding:16px 0;display:block;width:100%;text-align:left}
.nt:hover p{color:var(--acc)}
.nt .mt{display:flex;gap:8px;align-items:center;font-size:14px;color:var(--mute);margin-bottom:4px;flex-wrap:wrap}
.nt p{white-space:pre-wrap;overflow-wrap:anywhere;display:-webkit-box;-webkit-line-clamp:5;-webkit-box-orient:vertical;overflow:hidden}
mark{background:color-mix(in oklab,var(--acc) 28%,transparent);color:inherit;border-radius:3px}
.hb{display:flex;align-items:center;gap:12px;padding:12px 0;border-top:1px solid var(--line)}.hb:first-child{border:0}
.hb .g{flex:1}.hb .g b{font-weight:600;overflow-wrap:anywhere}.hb .g small{display:block;font-size:14px;color:var(--mute);overflow-wrap:anywhere}
.hb.drag{opacity:.45}.grip{cursor:grab;touch-action:none}
@media(max-width:640px){.hb{flex-wrap:wrap;gap:4px 8px}.hb .g{flex:1 1 calc(100% - 100px)}.hb .ops{width:100%;justify-content:end;display:flex;gap:0}}
.ops{display:flex;align-items:center}

/* dialog, toast, tip */
dialog{border:0;padding:0;background:var(--panel);color:var(--ink);border-radius:18px;width:min(560px,calc(100vw - 32px));max-height:min(86vh,860px);box-shadow:var(--shadow);overflow:auto}
dialog::backdrop{background:#14141266}
dialog[open]{animation:up .22s ease-out}@keyframes up{from{transform:translateY(14px);opacity:0}}
.dh{position:sticky;top:0;background:var(--panel);display:flex;justify-content:space-between;align-items:center;padding:16px 12px 10px 24px;z-index:3;gap:8px}
.db{padding:6px 24px 24px}.db>*+*{margin-top:18px}
@media(max-width:640px){dialog{width:100vw;max-width:100vw;margin:auto 0 0;border-radius:20px 20px 0 0;max-height:90vh}}
.f label,.f legend{display:block;font-size:14px;font-weight:500;margin-bottom:6px;padding:0}fieldset{border:0;padding:0;margin:0}
.f .hint{font-size:14px;color:var(--mute);margin-top:6px}
.sw{display:flex;flex-wrap:wrap;gap:6px}.sw label{margin:0;cursor:pointer}.sw input{position:absolute;opacity:0}
.sw span{display:block;width:44px;height:44px;border-radius:12px;background:var(--h);background-clip:content-box;padding:5px;border:2px solid transparent}.sw input:checked+span{border-color:var(--ink)}.sw input:focus-visible+span{outline:2px solid var(--acc)}
.wd{display:grid;grid-template-columns:repeat(7,1fr);gap:4px;margin-top:10px}.wd label{margin:0;cursor:pointer}.wd input{position:absolute;opacity:0}.wd span{display:grid;place-items:center;height:44px;border-radius:10px;background:var(--wash);font-weight:500}.wd input:checked+span{background:var(--ink);color:var(--bg)}.wd input:focus-visible+span{outline:2px solid var(--acc)}
.g2{display:grid;grid-template-columns:1fr 1fr;gap:14px}
.toast{position:fixed;left:50%;bottom:28px;transform:translateX(-50%);z-index:60;background:var(--ink);color:var(--bg);border-radius:14px;padding:6px 8px 6px 18px;display:flex;align-items:center;gap:6px;box-shadow:var(--shadow);width:max-content;max-width:calc(100vw - 24px);font-size:15px;animation:tin .2s ease-out;border:0;margin:0;inset-inline-end:auto;inset-block-start:auto;overflow:visible}
.toast button{min-height:44px;padding:0 12px;font-weight:600;border-radius:9px;white-space:nowrap}.toast button:hover{background:#8883}
.toast span{padding:10px 10px 10px 0}
@keyframes tin{from{opacity:0;translate:0 10px}}
@media(max-width:940px){.toast{bottom:calc(80px + env(safe-area-inset-bottom,0px))}}
.party{padding:16px 22px;gap:16px}.party b{font:600 30px/1 var(--disp)}
.party .q{position:absolute;bottom:60%;width:9px;height:9px;border-radius:3px;background:var(--h);opacity:0;animation:rise 1.5s ease-out var(--dl) both}
@keyframes rise{15%{opacity:1}to{opacity:0;transform:translate(var(--dx),-130px) rotate(var(--rt))}}
#tip{position:fixed;z-index:70;pointer-events:none;background:var(--ink);color:var(--bg);font-size:13px;line-height:1.4;padding:6px 10px;border-radius:8px;max-width:240px;white-space:pre-line;opacity:0;transition:opacity .1s;left:0;top:0}
.boot{min-height:50vh;display:grid;place-content:center;text-align:center;gap:18px;color:var(--mute)}
.boot div{display:grid;grid-template-columns:repeat(12,14px);gap:4px;justify-content:center}.boot i{height:14px;border-radius:3px;background:var(--cell);animation:pl 1.4s infinite;animation-delay:calc(var(--k)*70ms)}
@keyframes pl{40%{background:var(--acc)}}
</style>
</head>
<body>
<div id="demobar"></div>
<header class="top"><div>
 <a class="brand" href="#dashboard" aria-label="2027, go to dashboard">2027</a>
 <nav class="tabs" id="tabs" aria-label="Main"></nav>
 <span class="stat-save" id="save" role="status"></span>
</div></header>
<main id="main"><div class="boot"><div id="bootsq"></div><p id="bootmsg">Opening your year</p></div></main>
<dialog id="dlg" aria-labelledby="dlgt"></dialog>
<div id="toasts" aria-live="polite"></div>
<div id="tip" role="tooltip"></div>

<script>
/* ===== 1. Dates. Everything is a day index into YEAR, so leap years only change N. ===== */
const DAY=864e5, YEAR=2027;
const isLeap=y=>(y%4===0&&y%100!==0)||y%400===0;
function calendar(year){
  const y0=Date.UTC(year,0,1), n=isLeap(year)?366:365, iso=[],mon=[],dom=[],dow=[],ms=[],ml=Array(12).fill(0);
  for(let i=0;i<n;i++){const d=new Date(y0+i*DAY);iso.push(d.toISOString().slice(0,10));const m=d.getUTCMonth();mon.push(m);dom.push(d.getUTCDate());dow.push(d.getUTCDay());if(d.getUTCDate()===1)ms.push(i);ml[m]++}
  return {year,y0,n,iso,mon,dom,dow,ms,ml};
}
const C=calendar(YEAR), N=C.n;
const idx=s=>Math.round((Date.parse(s+'T00:00:00Z')-C.y0)/DAY);
const MON=['January','February','March','April','May','June','July','August','September','October','November','December'], MS3=MON.map(m=>m.slice(0,3));
const DOW=['Sunday','Monday','Tuesday','Wednesday','Thursday','Friday','Saturday'], D1='SMTWTFS';
const DEMO_TODAY=idx(YEAR+'-12-12');
let demo=false;
const realToday=()=>{const d=new Date();return Math.round((Date.UTC(d.getFullYear(),d.getMonth(),d.getDate())-C.y0)/DAY)};
const today=()=>demo?DEMO_TODAY:realToday();
const fmt=(i,long)=>`${long?DOW[C.dow[i]]:DOW[C.dow[i]].slice(0,3)}, ${long?MON[C.mon[i]]:MS3[C.mon[i]]} ${C.dom[i]}`;

/* ===== 2. Tracking logic (pure). ===== */
const MILES=[7,30,60,100,365];
const planAt=(h,i)=>{let p=h.plan[0];for(const q of h.plan)if(idx(q.from)<=i)p=q;return p};
// Status for every day: done, miss, rest, pause, today, future, before, after
function statuses(h,ch,T,cal=C){
  const s=new Array(cal.n), st=idx(h.start), ar=h.archivedOn?idx(h.archivedOn):Infinity;
  const pz=(h.pauses||[]).map(p=>[idx(p.from),p.to?idx(p.to):Infinity]);
  const groups=new Map();
  for(let i=0;i<cal.n;i++){
    const done=!!ch[cal.iso[i]];
    if(i<st){s[i]='before';continue}
    if(i>T){s[i]=i>=ar?'after':'future'}
    else if(done)s[i]='done';
    else if(i>=ar)s[i]='after';
    if(s[i]==='after')continue;
    if(s[i]!=='done'&&pz.some(p=>i>=p[0]&&i<=p[1])){if(i<=T)s[i]='pause';continue}
    const p=planAt(h,i);
    if(p.type==='weekly'){
      const k=(i-cal.dow[i])+'|'+p.from;(groups.get(k)||groups.set(k,{n:p.n,d:[]}).get(k)).d.push(i);
    }else if(!s[i]){
      const on=p.type==='daily'||p.days.includes(cal.dow[i]);
      s[i]=!on?'rest':i===T?'today':'miss';
    }
  }
  // "n times a week": empty days only become missed once the week can no longer reach its target
  for(const {n,d} of groups.values()){
    let short=Math.min(d.length,Math.round(n*d.length/7))-d.filter(i=>s[i]==='done').length;
    for(let k=d.length-1;k>=0;k--){const i=d[k];if(s[i]==='done')continue;const need=short-->0;if(i<=T)s[i]=!need?'rest':i===T?'today':'miss'}
  }
  return s;
}
function tally(s,a=0,b=s.length-1){let done=0,miss=0,run=0,best=0,bestEnd=-1;for(let i=a;i<=b;i++){if(s[i]==='done'){done++;run++;if(run>best){best=run;bestEnd=i}}else if(s[i]==='miss'){miss++;run=0}}return{done,miss,cur:run,best,bestEnd,due:done+miss,pct:done+miss?100*done/(done+miss):null}}
function reached(s,goal){const want=[...new Set([...MILES,...(goal?[goal]:[])])].sort((a,b)=>a-b),out=[];let run=0;for(let i=0;i<s.length;i++){if(s[i]==='done'){run++;if(want.includes(run)&&!out.some(o=>o.n===run))out.push({n:run,i})}else if(s[i]==='miss')run=0}return{want,out}}
const pc=v=>v==null?'–':Math.round(v)+'%';
const pl=(n,w,p)=>`${n.toLocaleString('en-US')} ${n===1?w:p||w+'s'}`;

/* ===== 3. Storage. One interface (put / merge / del), two backends. A new cloud backend only needs write() and a feed into Store.load(). ===== */
const COLS=['habits','checks','notes'];
const blank=()=>({habits:{},checks:{},notes:{}});
const clone=o=>JSON.parse(JSON.stringify(o));
const deep=(a,b)=>{const o={...a};for(const k in b)o[k]=b[k]&&typeof b[k]==='object'&&!Array.isArray(b[k])&&o[k]&&typeof o[k]==='object'&&!Array.isArray(o[k])?deep(o[k],b[k]):b[k];return o};
const ls={get(k){try{return JSON.parse(localStorage.getItem(k))}catch{return null}},set(k,v){try{localStorage.setItem(k,JSON.stringify(v));return true}catch{return false}}};

const Local={ // IndexedDB, one record per document; localStorage if IndexedDB is blocked
  db:null,
  open(){return new Promise(r=>{try{const q=indexedDB.open('habits-'+YEAR,1);q.onupgradeneeded=()=>q.result.createObjectStore('docs');q.onsuccess=()=>{this.db=q.result;r()};q.onerror=()=>r();q.onblocked=()=>r();setTimeout(r,4000)}catch{r()}})},
  async all(){const out=blank();const add=(k,v)=>{const j=k.indexOf('/'),c=k.slice(0,j);if(out[c])out[c][k.slice(j+1)]=v};
    if(!this.db){const o=ls.get('h27.docs')||{};for(const k in o)add(k,o[k]);return out}
    return new Promise((res,rej)=>{const q=this.db.transaction('docs').objectStore('docs').openCursor();q.onsuccess=()=>{const c=q.result;if(!c)return res(out);add(c.key,c.value);c.continue()};q.onerror=()=>rej(q.error)})},
  async write(k,op){
    const full=op.kind==='del'?null:Store.real[op.col][op.id];
    if(!this.db){const o=ls.get('h27.docs')||{};if(full)o[k]=full;else delete o[k];if(!ls.set('h27.docs',o))throw{code:'quota_exceeded'};return}
    return new Promise((res,rej)=>{const t=this.db.transaction('docs','readwrite'),s=t.objectStore('docs');full?s.put(clone(full),k):s.delete(k);t.oncomplete=()=>res();t.onerror=()=>rej({code:'unavailable'});t.onabort=()=>rej({code:'quota_exceeded'})})}
};
const Cloud={ // the viewer's private branch of the artifact database, live across devices
  db:null,root:'',
  ref(op){return this.db.collection(this.root+'/'+op.col).doc(op.id)},
  async write(k,op){const r=this.ref(op);
    if(op.kind==='del')return r.delete();
    if(op.kind==='set')return r.set(op.data);
    try{await r.update(op.data)}catch(e){if(e.code!=='invalid_argument')throw e;const g=await r.get();if(g.exists)throw e;await r.set(clone(Store.real[op.col][op.id]||op.data))}},
  subscribe(){let first=new Set(),t=setTimeout(()=>{const m=document.getElementById('bootmsg');if(m)m.textContent='Still connecting. Your data is safe; this can take a moment on a slow network.';else setSave('Offline, showing last copy')},10000);
    for(const col of COLS)this.db.collection(this.root+'/'+col).onSnapshot(q=>{
      const o={};q.docs.forEach(d=>o[d.id]=clone(d.data()));
      if(!q.metadata.fromCache||q.docs.length)first.add(col);
      Store.load(col,o);
      if(!q.metadata.fromCache){(this.live??=new Set()).add(col);if(this.live.size===3)clearTimeout(t)}
      if(first.size===3||this.live?.size===3)start();
    },e=>{clearTimeout(t);setSave('Sync stopped. Reload to reconnect.');toast('Lost the connection to your saved data. Reload the page to reconnect.');if(!started)start()})}
};
const Store={
  real:blank(),backend:Local,box:{},busy:false,wait:0,
  load(col,docs){const o=clean(col,docs);for(const k in this.box){const b=this.box[k];if(b.col!==col)continue;if(b.kind==='del')delete o[b.id];else o[b.id]=b.kind==='set'?clone(b.data):deep(o[b.id]||{},b.data)}this.real[col]=o;if(!demo){S=this.real;refresh()}},
  change(col,id,kind,data){
    const tgt=S[col];
    if(kind==='del')delete tgt[id];else tgt[id]=kind==='set'?clone(data):deep(tgt[id]||{},data);
    if(demo)return;
    const k=col+'/'+id,b=this.box[k];
    this.box[k]=kind==='merge'&&b&&b.kind!=='del'?{col,id,kind:b.kind,data:deep(b.data,data)}:{col,id,kind,data:data&&clone(data)};
    this.keep();this.flush();
  },
  keep(){if(this.backend===Cloud)ls.set('h27.box.'+Cloud.root,this.box)},
  async flush(){
    if(this.busy)return;this.busy=true;setSave('Saving');
    try{for(let k;k=Object.keys(this.box)[0];){const op=this.box[k];
      try{await this.backend.write(k,op);if(this.box[k]===op)delete this.box[k];else{const n=this.box[k];delete this.box[k];this.box[k]=n}this.wait=0;this.keep()}
      catch(e){const c=e&&e.code;
        if(c==='invalid_argument'){delete this.box[k];this.keep();toast('That change could not be saved. You may have view-only access to this copy.');continue}
        if(c==='quota_exceeded')toast('Storage is full, so the last change is not saved yet. Export a backup from Manage habits.');
        this.wait=Math.min(60000,(this.wait||1500)*2);setSave('Not saved yet, retrying');setTimeout(()=>this.flush(),this.wait);return}
    }setSave(this.backend===Cloud?'Saved and synced':'Saved on this device')}
    finally{this.busy=false}
  }
};
let S=Store.real;
function setSave(t){const e=document.getElementById('save');if(e)e.textContent=demo?'Sample data':t;setSave.last=t}

/* Anything read from storage or a backup file is checked before it is used */
const okId=s=>typeof s==='string'&&/^[\w.:-]{1,120}$/.test(s), okDate=s=>typeof s==='string'&&/^\d{4}-\d\d-\d\d$/.test(s)&&C.iso.includes(s), str=(s,n)=>typeof s==='string'?s.slice(0,n):'';
const COLORS={indigo:['#4a5a9c','#8d9bdc'],madder:['#b3524a','#dd8a80'],turmeric:['#c08a2b','#dfb258'],leaf:['#5f8259','#93b88b'],plum:['#85507f','#c08eba'],teal:['#34808a','#6cb7c0'],clay:['#b26a41','#d99a72'],rose:['#c06a87','#e29fb5'],slate:['#5f7186','#98a9bd'],olive:['#80803f','#b5b46e'],lapis:['#3e78b2','#7fb0e0'],umber:['#7a5c4b','#b69482']};
const CK=Object.keys(COLORS), hc=h=>`--h:light-dark(${COLORS[h.color][0]},${COLORS[h.color][1]})`;
const CATS=['Health','Fitness','Personal growth','Work','Relationships','Finance','Creativity','Mindfulness','Home'];
function cleanPlan(p){const o={from:okDate(p&&p.from)?p.from:C.iso[0],type:'daily'};if(p&&p.type==='days'&&Array.isArray(p.days)){const d=[...new Set(p.days.filter(x=>Number.isInteger(x)&&x>=0&&x<7))];if(d.length&&d.length<7){o.type='days';o.days=d}}else if(p&&p.type==='weekly'&&p.n>=1&&p.n<=6){o.type='weekly';o.n=Math.round(p.n)}return o}
function clean(col,docs){const o={};for(const id in docs){const d=docs[id];if(!okId(id)||!d||typeof d!=='object')continue;
  if(col==='habits'){const plan=(Array.isArray(d.plan)&&d.plan.length?d.plan:[{}]).map(cleanPlan).sort((a,b)=>a.from<b.from?-1:1);
    o[id]={id,name:str(d.name,80)||'Untitled habit',desc:str(d.desc,300),cat:str(d.cat,40),color:COLORS[d.color]?d.color:'indigo',start:okDate(d.start)?d.start:C.iso[0],plan,goal:Number.isInteger(d.goal)&&d.goal>0&&d.goal<=366?d.goal:null,order:Number.isFinite(d.order)?d.order:0,archivedOn:okDate(d.archivedOn)?d.archivedOn:null,pauses:(Array.isArray(d.pauses)?d.pauses:[]).filter(p=>p&&okDate(p.from)).map(p=>({from:p.from,to:okDate(p.to)?p.to:null}))}}
  if(col==='checks'){const m={};for(const k in d.d||{})if(okDate(k))m[k]=d.d[k]?1:0;o[id]={d:m}}
  if(col==='notes'&&typeof d.text==='string')o[id]={id,habit:okId(d.habit)?d.habit:null,date:okDate(d.date)?d.date:null,text:d.text.slice(0,20000),at:Number.isFinite(d.at)?d.at:0}}
  return o}

/* ===== 4. Reading the state ===== */
const $=(s,r=document)=>r.querySelector(s), $$=(s,r=document)=>[...r.querySelectorAll(s)];
const esc=s=>String(s??'').replace(/[&<>"']/g,c=>'&#'+c.charCodeAt(0)+';');
const uid=()=>Date.now().toString(36)+Math.random().toString(36).slice(2,8);
const ticks=id=>(S.checks[id]&&S.checks[id].d)||{};
const byOrder=(a,b)=>a.order-b.order||(a.id<b.id?-1:1);
const allH=()=>Object.values(S.habits).sort(byOrder);
const liveH=()=>allH().filter(h=>!h.archivedOn);
const isPaused=h=>(h.pauses||[]).some(p=>!p.to);
const st=h=>statuses(h,ticks(h.id),today());
const board=()=>allH().map(h=>({h,s:st(h)}));
const gridRows=()=>board().filter(r=>!r.h.archivedOn||r.s.includes('done')||r.s.includes('miss')).sort((a,b)=>!!a.h.archivedOn-!!b.h.archivedOn||byOrder(a.h,b.h));
function dayAll(B,i){let done=0,due=0;for(const {s} of B){if(s[i]==='done'){done++;due++}else if(s[i]==='miss'||s[i]==='today')due++}return{done,due,pct:due?100*done/due:null}}
function span(B,a,b){let done=0,miss=0,best=0,who=null,n=0;for(const r of B){const t=tally(r.s,a,b);done+=t.done;miss+=t.miss;if(t.best>best){best=t.best;who=r.h}let act=0;for(let i=a;i<=b;i++)if(!['before','after','future'].includes(r.s[i])){act=1;break}n+=act}return{done,miss,best,who,n,pct:done+miss?100*done/(done+miss):null}}
const month=(B,m)=>span(B,C.ms[m],C.ms[m]+C.ml[m]-1);
const freq=h=>{const p=h.plan[h.plan.length-1];return p.type==='daily'?'Every day':p.type==='weekly'?(p.n===1?'Once a week':`${p.n} times a week`):p.days.length===5&&!p.days.includes(0)&&!p.days.includes(6)?'Weekdays':p.days.slice().sort().map(d=>DOW[d].slice(0,3)).join(', ')};
const noteFor=(h,i)=>S.notes[`d-${h||'journal'}-${C.iso[i]}`];
function noteIndex(){const o=new Set();for(const n of Object.values(S.notes))if(n.habit&&n.date)o.add(n.habit+n.date);return o}

/* ===== 5. Changing the state ===== */
function toggle(id,i){
  const h=S.habits[id],T=today();if(!h)return;
  if(i>T)return toast(`${fmt(i)} hasn't happened yet.`);
  if(i<idx(h.start))return toast(`${h.name} starts ${fmt(idx(h.start))}. Change the start date in Manage habits.`);
  if(h.archivedOn&&i>=idx(h.archivedOn)&&!ticks(id)[C.iso[i]])return toast(`${h.name} was archived by then.`);
  const was=reached(st(h),h.goal).out.length,on=!ticks(id)[C.iso[i]],key=C.iso[i];
  const all0=dayAll(board(),T);
  if(S.checks[id])Store.change('checks',id,'merge',{d:{[key]:on?1:0}});else Store.change('checks',id,'set',{d:{[key]:on?1:0}});
  if(navigator.vibrate&&on)try{navigator.vibrate(8)}catch{}
  const now=reached(st(h),h.goal).out,ms=now.length>was?now[now.length-1]:null;
  const all1=dayAll(board(),T);
  return{on,ms:on?ms:null,all:on&&i===T&&all1.due>1&&all1.done===all1.due&&all0.done<all0.due};
}
function saveNote(id,habit,date,text){const old=S.notes[id];text=text.replace(/\s+$/,'');if(!text.trim()){if(old)Store.change('notes',id,'del');return}if(old&&old.text===text)return;Store.change('notes',id,'set',{id,habit:habit||null,date:date||null,text,at:Date.now()})}
const clampT=()=>Math.min(N-1,Math.max(0,today()));
function pause(h){const t=C.iso[clampT()];if(isPaused(h)){const y=C.iso[clampT()-1];const ps=h.pauses.map(p=>p.to?p:{from:p.from,to:y}).filter(p=>p.to&&p.from<=p.to);Store.change('habits',h.id,'merge',{pauses:ps})}else Store.change('habits',h.id,'merge',{pauses:[...h.pauses,{from:t,to:null}]})}
function archive(h){if(h.archivedOn){const f=h.archivedOn,y=C.iso[clampT()-1];const ps=h.pauses.filter(p=>p.to);if(y&&f<=y)ps.push({from:f,to:y});Store.change('habits',h.id,'merge',{archivedOn:null,pauses:ps})}
  else Store.change('habits',h.id,'merge',{archivedOn:C.iso[clampT()]})}
function removeHabit(id){const keep=[['habits',S.habits[id]],['checks',S.checks[id]]].filter(x=>x[1]).map(([c,d])=>[c,id,clone(d)]);for(const n of Object.values(S.notes))if(n.habit===id)keep.push(['notes',n.id,clone(n)]);
  keep.forEach(([c,i])=>Store.change(c,i,'del'));render();toast('Habit deleted.',[['Undo',()=>{keep.forEach(([c,i,d])=>Store.change(c,i,'set',d));render()}]],9000)}
function reorder(ids){ids.forEach((id,k)=>{if(S.habits[id].order!==k)Store.change('habits',id,'merge',{order:k})})}

/* ===== 6. UI helpers ===== */
const P={home:'M4 11l8-7 8 7v8a1 1 0 0 1-1 1h-5v-6h-4v6H5a1 1 0 0 1-1-1z',grid:'M4 4h6v6H4zM14 4h6v6h-6zM4 14h6v6H4zM14 14h6v6h-6z',month:'M5 5h14a1 1 0 0 1 1 1v13a1 1 0 0 1-1 1H5a1 1 0 0 1-1-1V6a1 1 0 0 1 1-1zM4 10h16M8 3v4M16 3v4',year:'M5 20V11M12 20V4M19 20v-6',note:'M5 4h14v16H5zM9 9h6M9 13h6',list:'M9 6h11M9 12h11M9 18h11M4.5 6h.01M4.5 12h.01M4.5 18h.01',check:'M5 12.5l4.5 4.5L19 7.5',pen:'M4 20l1-4L16.5 4.500l3 3L8 19zM14.500 6.500l3 3',x:'M6 6l12 12M18 6L6 18',up:'M6 15l6-6 6 6',down:'M6 9l6 6 6-6',left:'M15 6l-6 6 6 6',right:'M9 6l6 6-6 6',grip:'M9 6h.01M15 6h.01M9 12h.01M15 12h.01M9 18h.01M15 18h.01',pause:'M9 6v12M15 6v12',play:'M8 5l11 7-11 7z',box:'M4 5h16v4H4zM5 9v10h14V9M10 13h4',trash:'M5 7h14M10 7V4h4v3M7 7l1 13h8l1-13',plus:'M12 5v14M5 12h14',flame:'M12 3c1 4 5 5.500 5 10a5 5 0 0 1-10 0c0-2 1-3 2-4 .5 1.500 1.500 2 2 2 1-2 0-5 1-8z'};
const ic=n=>`<svg class="i" viewBox="0 0 24 24" aria-hidden="true"><path d="${P[n]}"/></svg>`;
const ib=(n,label,act,arg='',x='')=>`<button class="ib" ${x} data-act="${act}" data-arg="${esc(arg)}" aria-label="${esc(label)}" data-tip="${esc(label)}">${ic(n)}</button>`;
let toastT;
function toast(msg,acts=[],ms=4200){const w=$('#toasts'),host=$('#dlg').open?$('#dlg'):w;$$('.toast').forEach(e=>e.remove());const d=document.createElement('div');d.className='toast';const s=document.createElement('span');s.textContent=msg;d.append(s);
  acts.forEach(([l,f])=>{const b=document.createElement('button');b.textContent=l;b.onclick=()=>{d.remove();f()};d.append(b)});(host===w?w:host).append(d);clearTimeout(toastT);toastT=setTimeout(()=>d.remove(),ms)}
function party(h,n){$$('.toast').forEach(e=>e.remove());const d=document.createElement('div');d.className='toast party';d.style.cssText=hc(h);
  d.innerHTML=`<b class="num">${n}</b><span style="padding:0">${n===365?'The whole year.':'days in a row.'}<br>${esc(h.name)}</span>`+Array.from({length:16},(_,k)=>`<i class="q" style="left:${4+k*6}%;--dx:${(k*37%60)-30}px;--rt:${k*53%180}deg;--dl:${k*41%400}ms"></i>`).join('');
  ($('#dlg').open?$('#dlg'):$('#toasts')).append(d);clearTimeout(toastT);toastT=setTimeout(()=>d.remove(),5200)}
function after(r,h){if(!r)return;if(r.ms)party(h,r.ms.n);else if(r.all)toast('Everything done for today.')}

/* ===== 7. Views ===== */
const ROUTES=[['dashboard','Dashboard','Today','home'],['grid','Annual grid','Grid','grid'],['month','Monthly review','Month','month'],['year','Year in review','Year','year'],['notes','Notes & journal','Notes','note'],['habits','Manage habits','Habits','list']];
const pref=Object.assign({cell:null,layout:null},ls.get('h27.pref'));const savePref=()=>ls.set('h27.pref',pref);
const phone=()=>innerWidth<=940;
const ui={day:null,month:null,q:'',nh:'',jday:null};
const selDay=()=>ui.day??clampT();
let route='dashboard',started=false,dirty=false;

function tickRow(h,i,s,extra=''){
  const x=s[i],on=x==='done',dis=i>today(),t=tally(s),p=planAt(h,i),n=noteFor(h.id,i);let sub=h.desc;
  if(p.type==='weekly'){const a=i-C.dow[i];let k=0;for(let j=Math.max(0,a);j<=Math.min(N-1,a+6);j++)if(s[j]==='done')k++;sub=`${k} of ${p.n} this week`+(h.desc?`. ${h.desc}`:'')}
  if(x==='pause')sub='Paused';
  return `<li class="check" style="${hc(h)}"><button class="tick" role="checkbox" id="t-${h.id}" aria-checked="${on}" ${dis?'disabled':''} data-act="tick" data-arg="${h.id}" data-i="${i}"><span class="bx">${ic('check')}</span><span><b>${esc(h.name)}</b>${sub?`<small>${esc(sub)}</small>`:''}</span></button>
  ${t.cur>1&&!h.archivedOn?`<span class="stk num" data-tip="Current streak">${t.cur}<span class="w"> days</span></span>`:''}<button class="ib ${n?'has':''}" data-act="${extra||'daynote'}" data-arg="${h.id}" data-i="${i}" aria-label="${n?'Edit':'Add'} note for ${esc(h.name)}" data-tip="${n?esc(n.text.slice(0,120)):'Add a note'}">${ic('note')}</button></li>`}
const visibleOn=(r,i)=>r.s[i]!=='before'&&r.s[i]!=='after';

const V={};
V.dashboard=()=>{
  const T=today(),B=board(),H=liveH(),i=selDay();
  if(!H.length&&!B.length)return empty();
  const L=B.filter(r=>visibleOn(r,i)&&!(r.h.archivedOn&&r.s[i]!=='done')),isOn=r=>{const p=planAt(r.h,i);return r.s[i]!=='pause'&&(p.type!=='days'||p.days.includes(C.dow[i])||r.s[i]==='done')};
  const main=L.filter(isOn),off=L.filter(r=>!isOn(r)),d=main.filter(r=>r.s[i]==='done').length;
  const y=span(B,0,N-1),mm=C.mon[clampT()],mth=month(B,mm);
  const title=T<0?`${pl(-T,'day')} until your year starts`:T>=N?`That was your ${YEAR}`:`${fmt(T,1)}`;
  const sub=T<0?'Set up your habits now. You can start ticking them off on Friday, January 1.':T>=N?'Every square below is a day you lived. The full story is in Year in review.':`Day ${T+1} of ${N}. ${pl(y.done,'square')} filled so far.`;
  const w0=i<=T?T-6-7*Math.floor((T-i)/7):T+1+7*Math.floor((i-T-1)/7),a=Math.max(0,Math.min(N-7,T<0||T>=N?i-C.dow[i]:w0)),wk=Array.from({length:7},(_,k)=>a+k);
  const ss=B.filter(r=>!r.h.archivedOn).map(r=>({h:r.h,...tally(r.s)})).sort((p,q)=>q.cur-p.cur||q.best-p.best);
  const next=ss.map(r=>{const m=[...new Set([...MILES,...(r.h.goal?[r.h.goal]:[])])].sort((x,z)=>x-z).find(m=>m>r.cur);return{...r,m,left:m-r.cur}}).filter(r=>r.cur>0&&r.m&&r.cur+(N-1-T)>=r.m).sort((p,q)=>p.left-q.left).slice(0,3);
  const weave=`<section class="weave"><div class="row sp" style="margin-bottom:12px"><h2>Your year so far</h2><a href="#grid" class="btn">Open the grid</a></div><canvas id="weave" role="img" aria-label="Your ${YEAR} as one strip: each row is a habit, each stripe is a day"></canvas></section>`;
  const check=`<section class="panel"><div class="wk">${wk.map(k=>{const p=dayAll(B,k);return`<button data-act="pick" data-arg="${k}" id="w-${k}" aria-pressed="${k===i}" class="${k>T?'fut':k===T?'now':''}" style="--p:${p.pct||0}" aria-label="${fmt(k,1)}, ${p.done} of ${p.due} done">${DOW[C.dow[k]].slice(0,3)}<span class="r num">${C.dom[k]}</span></button>`}).join('')}</div>
   <div class="row sp"><h2>${i===T?'Today':fmt(i,1)}</h2><div class="row" style="gap:0">${main.length?`<span class="mute num" style="margin-right:6px">${d} of ${main.length} done</span>`:''}${ib('left','Previous week','week',-7,a<=0?'disabled':'')}${ib('right','Next week','week',7,a>=N-7?'disabled':'')}</div></div>
   <ul>${main.map(r=>tickRow(r.h,i,r.s)).join('')||`<li class="mute" style="padding:18px 0">Nothing scheduled for this day.</li>`}</ul>
   ${off.length?`<h3 class="mute" style="margin:18px 0 0">Not scheduled</h3><ul>${off.map(r=>tickRow(r.h,i,r.s)).join('')}</ul>`:''}
   <div class="row wrap" style="margin-top:16px"><button class="btn" data-act="day" data-arg="${i}">${ic('pen')}${noteFor(null,i)?'Edit journal entry':'Write in journal'}</button><button class="btn" data-act="add">${ic('plus')}Add habit</button></div></section>`;
  const side=`<section class="view"><dl class="kp"><div><dt>${MON[mm]}</dt><dd class="num">${pc(mth.pct)}<small>${pl(mth.done,'habit-day')} done</small></dd></div><div><dt>${YEAR} overall</dt><dd class="num">${pc(y.pct)}<small>${pl(y.miss,'missed day')}</small></dd></div></dl>
   <div><h2 style="margin-bottom:6px">Streaks</h2><ul class="list">${ss.slice(0,6).map(r=>`<li style="${hc(r.h)}"><i class="dot"></i><button class="g" style="text-align:left;min-height:44px" data-act="habit" data-arg="${r.h.id}">${esc(r.h.name)}</button><span class="num"><b style="font-weight:600">${r.cur}</b> <span class="mute sm">best ${r.best}</span></span></li>`).join('')}</ul></div>
   ${next.length?`<div><h2 style="margin-bottom:6px">Coming up</h2><ul class="list">${next.map(r=>`<li style="${hc(r.h)}"><i class="dot"></i><span class="g">${esc(r.h.name)}</span><span class="mute sm num">${pl(r.left,'day')} to ${r.m}</span></li>`).join('')}</ul></div>`:''}</section>`;
  const head=`<div class="head"><div><h1>${title}</h1><p>${sub}</p></div>${T<0&&!demo?`<button class="btn" data-act="demo">See a sample year</button>`:''}</div>`;
  return phone()?head+check+weave+side:head+weave+`<div class="cols">${check}${side}</div>`;
};
const IDEAS=[['Read','Personal growth','indigo'],['Move for 30 minutes','Fitness','madder'],['Sleep by 11','Health','slate'],['Draw something','Creativity','turmeric'],['Call family','Relationships','rose'],['Meditate','Mindfulness','teal'],['Log spending','Finance','olive'],['Drink enough water','Health','lapis']];
function empty(){const T=today();return `<div class="head"><div><h1>${T<0?`${pl(-T,'day')} until your year starts`:'Your year is a blank grid'}</h1><p>Add the habits you want to keep. Each gets a row, each day gets a square, and the squares fill with color as you go.</p></div></div>
  <section class="weave"><canvas id="weave" role="img" aria-label="An empty year"></canvas></section>
  <section><h2 style="margin-bottom:12px">Start with one of these, or write your own</h2><div class="chips">${IDEAS.map((x,k)=>`<button class="chip" data-act="idea" data-arg="${k}" style="${hc({color:x[2]})}"><i class="dot"></i>${x[0]}</button>`).join('')}</div>
  <div class="row wrap" style="margin-top:22px"><button class="btn pri" data-act="add">${ic('plus')}Add a habit</button><button class="btn" data-act="demo">See a sample year</button><button class="btn" data-act="import">Restore a backup</button></div></section>`}

const layout=()=>pref.layout||(phone()?'months':'strip');
const cell=()=>pref.cell||(phone()?30:20);
function cellHTML(r,i,T,nx){const s=r.s[i];return`<i class="c ${s==='today'?'':s}${i===T?' now':''}${nx.has(r.h.id+C.iso[i])?' n':''}" data-i="${i}"></i>`}
V.grid=()=>{
  const T=today(),R=gridRows(),nx=noteIndex();
  if(!R.length)return empty();
  const months=layout()==='months';
  const ctl=`<div class="head"><div><h1>My ${YEAR}</h1><p>${months?'Tap any square to open that day.':`${phone()?'Tap':'Click'} a square to mark it, a date to open the whole day, or a habit name for its story.`}</p></div>
   <div class="row wrap"><div class="seg" role="group" aria-label="Layout"><button data-act="layout" data-arg="strip" aria-pressed="${!months}">One long strip</button><button data-act="layout" data-arg="months" aria-pressed="${months}">By month</button></div>${months?'':`<div class="row" style="gap:0">${`<button class="ib" data-act="zoom" data-arg="-4" aria-label="Smaller squares" style="font-size:24px">&minus;</button><button class="ib" data-act="zoom" data-arg="4" aria-label="Larger squares" style="font-size:24px">+</button>`}</div>`}</div></div>`;
  const leg=`<div class="leg"><span><i class="c done"></i>Done</span><span><i class="c"></i>Missed</span><span><i class="c now"></i>Today</span><span><i class="c rest"></i>Rest day</span><span><i class="c pause"></i>Paused</span><span><i class="c future"></i>Still ahead</span><span><i class="c n"></i>Has a note</span></div>`;
  if(months)return ctl+`<div class="jump" role="group" aria-label="Jump to">${MS3.map((n,m)=>`<button data-act="tomonth" data-arg="${m}" ${T>=0&&T<N&&m===C.mon[T]?'style="color:var(--today);font-weight:600"':''}>${n}</button>`).join('')}</div><div class="key">${R.map(r=>`<button data-act="habit" data-arg="${r.h.id}" style="${hc(r.h)}"><i class="dot"></i>${esc(r.h.name)}</button>`).join('')}</div><div class="mos">${MON.map((n,m)=>{const a=C.ms[m],p=month(R,m);return`<section id="mo-${m}"><h3><button data-act="gomonth" data-arg="${m}" aria-label="Review ${n}">${n}${ic('right')}</button><span class="num">${p.pct==null?'':pc(p.pct)}</span></h3><div class="mb" data-mb>${Array.from({length:31},(_,k)=>k<C.ml[m]?`<small>${[0,6,13,20,27].includes(k)?k+1:''}</small>`:'<small></small>').join('')}${R.map(r=>Array.from({length:31},(_,k)=>k<C.ml[m]?`<button aria-label="${esc(r.h.name)}, ${fmt(a+k)}" tabindex="-1" data-h="${r.h.id}" style="${hc(r.h)}" class="c ${r.s[a+k]==='today'?'':r.s[a+k]}${a+k===T?' now':''}" data-i="${a+k}"></button>`:'<span></span>').join('')).join('')}${Array.from({length:C.ml[m]},(_,k)=>`<small ${a+k===T?'style="color:var(--today);font-weight:600"':''}>${D1[C.dow[a+k]]}</small>`).join('')}</div></section>`}).join('')}</div>`+leg;
  return ctl+`<div class="jump" role="group" aria-label="Jump to">${T>=0&&T<N?`<button data-act="jump" data-arg="${T}" style="color:var(--today);font-weight:600">Today</button>`:''}${MS3.map((n,m)=>`<button data-act="jump" data-arg="${C.ms[m]}">${n}</button>`).join('')}</div>
  <div class="gw" id="gw" tabindex="-1"><div class="g" id="g" style="--c:${cell()}px" role="grid" aria-label="${YEAR} habit grid" aria-rowcount="${R.length+1}" aria-colcount="${N}">
   <div class="gh" role="row"><div class="nm">Streak now</div>${MON.map((n,m)=>`<div class="mo"><b>${n}</b>${Array.from({length:C.ml[m]},(_,k)=>{const i=C.ms[m]+k;return`<button tabindex="-1" class="${i===T?'now':C.dow[i]%6===0?'wknd':''}" data-act="day" data-arg="${i}" aria-label="Open ${fmt(i,1)}">${D1[C.dow[i]]}<i class="num">${k+1}</i></button>`}).join('')}</div>`).join('')}</div>
   ${R.map(r=>rowHTML(r,T,nx)).join('')}</div></div>`+leg;
};
function rowHTML(r,T,nx){const t=tally(r.s);return`<div class="gr" role="row" data-h="${r.h.id}" style="${hc(r.h)}"><div class="nm" role="rowheader"><i class="dot"></i><button data-act="habit" data-arg="${r.h.id}">${esc(r.h.name)}</button><span class="st num">${r.h.archivedOn?'Archived':t.cur}</span></div><div class="cells">${MON.map((_,m)=>`<div class="mo">${Array.from({length:C.ml[m]},(_,k)=>cellHTML(r,C.ms[m]+k,T,nx)).join('')}</div>`).join('')}</div></div>`}
function patchRow(id){const el=$(`#g .gr[data-h="${CSS.escape(id)}"]`);if(!el)return;const h=S.habits[id],s=st(h),T=today(),nx=noteIndex();$$('.c',el).forEach((c,i)=>{const k=`c ${s[i]==='today'?'':s[i]}${i===T?' now':''}${nx.has(id+C.iso[i])?' n':''}`;if(c.className!==k)c.className=k});if(!h.archivedOn)$('.st',el).textContent=tally(s).cur}
let focusCell=null;
function jump(i,smooth){const w=$('#gw'),c=w&&w.querySelectorAll('.gh .mo button')[i];if(!c)return;const left=phone()?16:226;w.scrollTo({left:w.scrollLeft+c.getBoundingClientRect().left-w.getBoundingClientRect().left-left-(i===today()?(w.clientWidth-left)*.62:0),behavior:smooth?'smooth':'auto'})}

const bars=(arr,n)=>`<div class="ch ${arr.some(b=>b.cap)?'lab':''}" style="--n:${n}">${arr.map(b=>`<div class="${b.dim?'dim':''}" data-tip="${esc(b.tip)}" style="--p:${b.p??0}">${b.cap?`<em class="num">${b.cap}</em>`:''}${b.p==null?'':'<i></i>'}</div>`).join('')}</div>`;
const yax=`<div class="yax"><span>100%</span></div>`;
function monthBars(B,sel){const T=today();return bars(MON.map((n,m)=>{const p=month(B,m);return{p:p.pct,dim:sel!=null&&m!==sel,cap:p.pct==null?'':phone()?Math.round(p.pct):pc(p.pct),tip:`${n}: ${p.pct==null?(C.ms[m]>T?'still ahead':'nothing tracked'):`${pc(p.pct)}, ${p.done} done, ${p.miss} missed`}`}}),12)+`<div class="ax" style="--n:12">${MS3.map(n=>`<span>${phone()?n[0]:n}</span>`).join('')}</div>`}
V.month=()=>{
  const T=today(),B=board(),m=ui.month??C.mon[clampT()],a=C.ms[m],b=a+C.ml[m]-1,p=month(B,m),prev=m?month(B,m-1):null;
  const R=B.map(r=>({h:r.h,s:r.s,...tally(r.s,a,b)})).filter(r=>r.due).sort((x,y)=>y.pct-x.pct||y.done-x.done);
  const best=R.filter(r=>r.pct>=60).slice(0,3),low=R.filter(r=>r.pct<80&&!best.includes(r)).slice(-3).reverse();
  const dl=p.pct!=null&&prev&&prev.pct!=null?Math.round(p.pct)-Math.round(prev.pct):null;
  const story=p.pct==null?(a>T?`${MON[m]} is still ahead.`:`Nothing tracked in ${MON[m]} yet.`):dl==null?`You kept ${pc(p.pct)} of your habits.`:dl===0?`Level with ${MON[m-1]} at ${pc(p.pct)}.`:`${Math.abs(dl)} ${Math.abs(dl)===1?'point':'points'} ${dl>0?'up':'down'} on ${MON[m-1]}.`;
  const wd=DOW.map((n,k)=>{let d=0,u=0;for(let i=a;i<=b;i++)if(C.dow[i]===k)for(const r of B){if(r.s[i]==='done'){d++;u++}else if(r.s[i]==='miss')u++}return{n,p:u?100*d/u:null,d,u}});
  const li=r=>`<li style="${hc(r.h)}"><i class="dot"></i><button class="g" style="text-align:left;min-height:44px" data-act="habit" data-arg="${r.h.id}">${esc(r.h.name)}</button><span class="num" style="font-weight:600">${pc(r.pct)}</span></li>`;
  return `<div class="head"><div><h1>${MON[m]}</h1><p>${story}</p></div><div class="row" style="gap:4px">${ib('left','Previous month','month',m-1,m?'':'disabled')}${ib('right','Next month','month',m+1,m<11?'':'disabled')}</div></div>
  <div class="jump" role="group" aria-label="Choose a month">${MS3.map((n,k)=>`<button data-act="month" data-arg="${k}" id="m-${k}" ${k===m?'style="background:var(--wash);color:var(--ink);font-weight:600" aria-pressed="true"':'aria-pressed="false"'}>${n}</button>`).join('')}</div>`+
  (p.pct==null?`<section class="panel"><p class="mute">${a>T?'Charts for this month appear once it begins.':'Tick off a day this month and the charts fill in.'}</p></section>`:`
  <dl class="kp"><div><dt>Completion</dt><dd class="num">${pc(p.pct)}</dd></div><div><dt>Habit-days done</dt><dd class="num">${p.done}</dd></div><div><dt>Missed</dt><dd class="num">${p.miss}</dd></div><div><dt>Habits tracked</dt><dd class="num">${p.n}</dd></div><div><dt>Longest streak</dt><dd class="num">${pl(p.best,'day')}${p.who?`<small>${esc(p.who.name)}</small>`:''}</dd></div></dl>
  <section class="panel"><h2>Day by day</h2><p class="mute sm">Share of that day's habits you completed</p>${yax}${bars(Array.from({length:C.ml[m]},(_,k)=>{const d=dayAll(B,a+k);return{p:a+k>T?null:d.pct,tip:`${fmt(a+k)}: ${a+k>T?'still ahead':d.due?`${d.done} of ${d.due} done`:'nothing scheduled'}`}}),C.ml[m])}<div class="ax" style="--n:${C.ml[m]}">${Array.from({length:C.ml[m]},(_,k)=>`<span>${k===0||(k+1)%5===0?k+1:''}</span>`).join('')}</div></section>
  <div class="two"><section class="panel"><h2>Going well</h2><ul class="list">${best.map(li).join('')||'<li class="mute">No habit above 60% yet.</li>'}</ul></section><section class="panel"><h2>Harder to keep</h2><ul class="list">${low.map(li).join('')||'<li class="mute">Nothing slipped this month.</li>'}</ul></section></div>
  <section class="panel"><h2 style="margin-bottom:8px">Every habit</h2><table class="tb"><thead><tr><th>Habit</th><th class="barc opt"></th><th>Rate</th><th>Done</th><th>Missed</th><th class="opt">Best streak</th></tr></thead><tbody>${R.map(r=>`<tr style="${hc(r.h)}"><td><button data-act="habit" data-arg="${r.h.id}"><i class="dot"></i>${esc(r.h.name)}</button></td><td class="barc opt"><div class="bar" style="--p:${r.pct}"><i></i></div></td><td>${pc(r.pct)}</td><td>${r.done}</td><td>${r.miss}</td><td class="opt">${r.best}</td></tr>`).join('')}</tbody></table></section>
  <div class="two"><section class="panel"><h2>Month against month</h2><p class="mute sm">Are you getting steadier?</p>${monthBars(B,m)}</section><section class="panel"><h2>By day of the week</h2><p class="mute sm">Where ${MON[m]} held up and where it slipped</p>${bars(wd.map(w=>({p:w.p,cap:w.p==null?'':pc(w.p),tip:`${w.n}s: ${w.d} of ${w.u} done`})),7)}<div class="ax" style="--n:7">${DOW.map(n=>`<span>${n.slice(0,3)}</span>`).join('')}</div></section></div>`);
};
function yearFacts(B){const y=span(B,0,N-1);const R=B.map(r=>({h:r.h,s:r.s,...tally(r.s)})).filter(r=>r.due);const e=R.filter(r=>r.due>=7),pool=(e.length?e:R).slice().sort((a,b)=>b.pct-a.pct||b.done-a.done);
  const ms=MON.map((_,m)=>({m,...month(B,m)})).filter(x=>x.pct!=null&&(x.done+x.miss)>=5).sort((a,b)=>b.pct-a.pct);const pf=C.iso.reduce((n,_,i)=>{const d=dayAll(B,i);return n+(i<=today()&&d.due>0&&d.done===d.due)},0);
  return{y,R,top:pool[0],low:pool.length>1?pool[pool.length-1]:null,bm:ms[0],pf}}
V.year=()=>{
  const T=today(),B=gridRows(),F=yearFacts(B),{y}=F;
  if(!B.length)return empty();
  const off=C.dow[0],wks=53,ml=Array(wks+1).fill('');C.ms.forEach((s,m)=>ml[Math.floor((s+off)/7)+(m?((s+off)%7?1:0):0)]=MS3[m]);
  const mil=B.flatMap(r=>reached(r.s,r.h.goal).out.map(o=>({...o,h:r.h}))).sort((a,b)=>b.n-a.n||a.i-b.i);
  return `<div class="head"><div><h1>${T<N-1?`Your ${YEAR}, so far`:`Your ${YEAR}`}</h1><p>${y.pct==null?'Your review writes itself as you tick off days.':`${pl(y.done,'square')} filled across ${pl(y.n,'habit')}. ${pl(F.pf,'day')} where you did everything.`}</p></div><button class="btn" data-act="poster">Save as image</button></div>
  <section class="weave"><canvas id="weave" data-names="1" role="img" aria-label="Every habit across ${YEAR}"></canvas></section>`+(y.pct==null?'':`
  <section class="cols" style="align-items:center"><div><p class="big num">${pc(y.pct)}</p><p class="mute" style="margin-top:8px">of everything you planned to do</p></div>
  <dl class="kp"><div><dt>Habit-days done</dt><dd class="num">${y.done.toLocaleString('en-US')}</dd></div><div><dt>Habits tracked</dt><dd class="num">${y.n}</dd></div><div><dt>Longest streak</dt><dd class="num">${pl(y.best,'day')}<small>${y.who?esc(y.who.name):''}</small></dd></div></dl></section>
  <dl class="kp panel"><div><dt>Most consistent</dt><dd style="font-size:22px">${esc(F.top.h.name)}<small>${pc(F.top.pct)} kept</small></dd></div>${F.low?`<div><dt>Least consistent</dt><dd style="font-size:22px">${esc(F.low.h.name)}<small>${pc(F.low.pct)} kept</small></dd></div>`:''}${F.bm?`<div><dt>Best month</dt><dd style="font-size:22px">${MON[F.bm.m]}<small>${pc(F.bm.pct)} kept</small></dd></div>`:''}</dl>
  <section class="panel"><h2>Every day at a glance</h2><p class="mute sm" style="margin-bottom:16px">Deeper color means more of that day's habits done. Click a day to open it.</p><div class="scroll"><div class="hml">${ml.slice(0,wks).map(x=>`<span>${x}</span>`).join('')}</div><div class="heat">${'<span style="visibility:hidden"></span>'.repeat(off)}${C.iso.map((_,i)=>{const d=dayAll(B,i);return`<button data-act="day" data-arg="${i}" tabindex="-1" class="${i>T?'future':d.pct==null?'non':''}${i===T?' now':''}" style="--p:${d.pct?12+d.pct*.88:0}%" aria-label="${fmt(i)}" data-tip="${fmt(i)}${i>T?'':d.due?`\n${d.done} of ${d.due} done`:'\nNothing scheduled'}"></button>`}).join('')}</div></div></section>
  <section class="panel"><h2>Month by month</h2><p class="mute sm">Share of planned habits completed</p>${monthBars(B)}</section>
  <section class="panel"><h2 style="margin-bottom:12px">Every habit, side by side</h2><div class="scroll"><div class="mx"><span></span>${MS3.map(n=>`<span class="hd">${n}</span>`).join('')}<span class="hd" style="text-align:right">Year</span>${F.R.slice().sort((a,b)=>b.pct-a.pct).map(r=>`<button class="nmx" style="${hc(r.h)};text-align:left" data-act="habit" data-arg="${r.h.id}"><i class="dot"></i>${esc(r.h.name)}</button>${MON.map((n,m)=>{const t=tally(r.s,C.ms[m],C.ms[m]+C.ml[m]-1);return t.pct==null?'<span class="k no">0</span>':`<span class="k" style="${hc(r.h)};--p:${t.pct}" data-tip="${esc(r.h.name)}, ${n}\n${t.done} done, ${t.miss} missed">${Math.round(t.pct)}</span>`}).join('')}<span class="tot num">${pc(r.pct)}</span>`).join('')}</div></div></section>
  <section class="panel"><h2 style="margin-bottom:6px">Milestones</h2>${mil.length?`<ul class="list">${mil.map(o=>`<li style="${hc(o.h)}"><i class="dot"></i><span class="g">${esc(o.h.name)}</span><span class="num" style="font-weight:600">${o.n} days</span><span class="mute sm num" style="width:52px;text-align:right">${MS3[C.mon[o.i]]} ${C.dom[o.i]}</span></li>`).join('')}</ul>`:'<p class="mute">Your first one arrives at 7 days in a row.</p>'}</section>`);
};
V.notes=()=>{
  const i=ui.jday??clampT(),j=noteFor(null,i),H=allH();
  return `<div class="head"><h1>Notes & journal</h1></div><div class="nc">
  <section class="panel jr"><div class="row sp"><h2><label for="jt">${fmt(i,1)}</label></h2><div class="row" style="gap:0">${ib('left','Previous day','jday',i-1,i?'':'disabled')}${ib('right','Next day','jday',i+1,i<N-1?'':'disabled')}</div></div>
  <input type="date" id="jd" aria-label="Journal date" value="${C.iso[i]}" min="${C.iso[0]}" max="${C.iso[N-1]}" style="width:auto;margin:8px 0 14px">
  <textarea id="jt" data-note="d-journal-${C.iso[i]}" data-date="${C.iso[i]}" placeholder="How was the day? What made it easier or harder?">${esc(j&&j.text)}</textarea><p class="mute sm">Saves as you type.</p>
  <button class="btn" style="margin-top:14px" data-act="newnote">${ic('plus')}Note about a habit</button></section>
  <section><div class="row wrap"><input type="search" id="nq" placeholder="Search notes" aria-label="Search notes" value="${esc(ui.q)}" style="flex:2 1 180px"><select id="nh" aria-label="Filter by habit" style="flex:1 1 150px"><option value="">All notes</option><option value="_" ${ui.nh==='_'?'selected':''}>Journal only</option>${H.map(h=>`<option value="${h.id}" ${ui.nh===h.id?'selected':''}>${esc(h.name)}</option>`).join('')}</select></div><div id="nl" style="margin-top:14px">${noteList()}</div></section></div>`;
};
function noteList(only){
  const q=(only?'':ui.q).trim().toLowerCase(),f=only||ui.nh;
  const hit=s=>{const t=String(s);if(!q)return esc(t);let o='',p=0,l=t.toLowerCase(),k;while((k=l.indexOf(q,p))>=0){o+=esc(t.slice(p,k))+'<mark>'+esc(t.slice(k,k+q.length))+'</mark>';p=k+q.length}return o+esc(t.slice(p))};
  const A=Object.values(S.notes).map(n=>({...n,h:n.habit&&S.habits[n.habit],w:n.date?fmt(idx(n.date))+', '+MON[C.mon[idx(n.date)]]:'General'})).filter(n=>(!f||(f==='_'?!n.habit:n.habit===f))&&(!q||(n.text+' '+(n.h?n.h.name:'journal')+' '+n.w).toLowerCase().includes(q))).sort((a,b)=>(b.date||'9')>(a.date||'9')?1:(b.date||'9')<(a.date||'9')?-1:b.at-a.at);
  if(!A.length)return `<p class="mute" style="padding:18px 0">${q||(f&&!only)?'No notes match.':only?'No notes yet.':'Nothing written yet. Your entries and habit notes collect here.'}</p>`;
  return (q?`<p class="mute sm" style="padding-bottom:10px">${pl(A.length,'match','matches')}</p>`:'')+A.slice(0,400).map(n=>`<button class="nt" data-act="opennote" data-arg="${n.id}"><span class="mt" ${n.h?`style="${hc(n.h)}"`:''}>${n.habit?'<i class="dot"></i>':''}${n.habit?hit(n.h?n.h.name:'Deleted habit'):'Journal'}<span>${n.date?hit(fmt(idx(n.date))):'General'}</span></span><p>${hit(n.text)}</p></button>`).join('')}
V.habits=()=>{
  const L=liveH(),A=allH().filter(h=>h.archivedOn),T=today();
  const row=(h,k,ar)=>{const t=tally(st(h));return`<li class="hb" data-hb="${h.id}" style="${hc(h)}">${ar?'':`<button class="ib grip" aria-label="Drag to reorder ${esc(h.name)}" data-grip="${h.id}">${ic('grip')}</button>`}<i class="dot"></i><div class="g"><b>${esc(h.name)}</b><small>${esc([h.cat,freq(h),ar?`archived ${fmt(idx(h.archivedOn))}`:isPaused(h)?'paused':idx(h.start)>T?`starts ${fmt(idx(h.start))}`:`${t.done} days done, ${pc(t.pct)}`].filter(Boolean).join(' · '))}</small></div><div class="ops">${ar?'':ib('up','Move up','move',h.id+'|-1',(k?'':'disabled ')+`id="u-${h.id}"`)+ib('down','Move down','move',h.id+'|1',(k<L.length-1?'':'disabled ')+`id="n-${h.id}"`)}${ib('pen','Edit','edit',h.id)}${ar?'':ib(isPaused(h)?'play':'pause',isPaused(h)?'Resume':'Pause','pause',h.id)}${ar?`<button class="btn" data-act="archive" data-arg="${h.id}">Restore</button>`:ib('box','Archive','archive',h.id)}${ib('trash','Delete','delete',h.id)}</div></li>`};
  return `<div class="head"><div><h1>Manage habits</h1><p>Paused and archived time never counts against you, and everything you already did stays in your year.</p></div><button class="btn pri" data-act="add">${ic('plus')}Add habit</button></div>
  ${L.length?`<section class="panel"><ul id="hl">${L.map((h,k)=>row(h,k)).join('')}</ul></section>`:`<section class="panel"><p class="mute">No active habits. Add one and it gets its own row in the grid.</p></section>`}
  ${A.length?`<section><h2 style="margin-bottom:10px">Archived</h2><div class="panel"><ul>${A.map(h=>row(h,0,1)).join('')}</ul></div></section>`:''}
  <section class="panel"><h2>Your data</h2><p class="mute" style="margin:4px 0 16px;max-width:66ch">${Store.backend===Cloud?'Saved to your Claude account as you go, so your phone and computer show the same year. Only you can read it.':'Saved in this browser as you go. Export a backup now and then, because clearing browser data erases it.'} A backup file holds everything: habits, every ticked day and all notes.</p>
  <div class="row wrap"><button class="btn" data-act="xjson">Back up everything (JSON)</button><button class="btn" data-act="xcsv">Export days (CSV)</button><button class="btn" data-act="xnotes">Export notes (CSV)</button><button class="btn" data-act="import">Restore a backup</button>${demo?'':`<button class="btn" data-act="demo">See a sample year</button>`}</div></section>`;
};

/* ===== 8. The woven year strip (canvas) ===== */
const css=(v,el=document.body)=>{const t=document.createElement('i');t.style.cssText=`display:none;color:${v}`;el.append(t);const c=getComputedStyle(t).color;t.remove();return c};
function strip(x,R,o){ // x: 2d context in device pixels
  const {left,top,w,rh,gap,col,pals}=o,mg=o.mg,cw=(w-mg*11)/N;
  R.forEach((r,k)=>{const y=top+k*(rh+gap);for(let i=0;i<N;i++){const s=r.s[i],a=Math.round(left+i*cw+C.mon[i]*mg),b=Math.round(left+(i+1)*cw+C.mon[i]*mg),g=b-a>=3?1:0;
    if(s==='before'||s==='after'){x.fillStyle=col.line;x.fillRect(a,Math.round(y+rh/2),b-a,Math.max(1,rh*.05));continue}
    if(s==='rest'||s==='pause'){x.fillStyle=col.cell;x.fillRect(a,Math.round(y+rh*.38),b-a-g,Math.round(rh*.24));continue}
    x.fillStyle=s==='done'?pals[k]:s==='future'?col.future:col.cell;x.fillRect(a,y,Math.max(1,b-a-g),rh)}});
  return i=>left+(i+.5)*cw+C.mon[i]*mg}
let wv=null;
function drawWeave(){
  const c=$('#weave');if(!c||!c.clientWidth)return;const names=c.dataset.names,B=gridRows(),ghost=!B.length,R=ghost?Array.from({length:7},()=>({h:{color:'slate',name:''},s:Array(N).fill('future')})):B;
  const q=devicePixelRatio||1,W=c.clientWidth,ph=phone(),rh=ph?(R.length>10?14:20):R.length>12?18:26,gap=ph?3:4,H=24+R.length*(rh+gap)+4;
  c.style.height=H+'px';c.width=Math.round(W*q);c.height=Math.round(H*q);const x=c.getContext('2d');
  const col={line:css('var(--line)'),cell:css('var(--cell)'),future:css('var(--future)')},pals=R.map(r=>css(hc(r.h).slice(4)));
  const left=names&&!ph?150*q:0;
  const at=strip(x,R,{left,top:24*q,w:W*q-left,rh:rh*q,gap:gap*q,mg:(ph?3:5)*q,col,pals});
  x.fillStyle=css('var(--mute)');x.font=`500 ${13*q}px "Red Hat Text",sans-serif`;x.textBaseline='alphabetic';
  MS3.forEach((n,m)=>x.fillText(ph?n[0]:n,at(C.ms[m])-2*q,14*q));
  if(left){x.fillStyle=css('var(--ink)');x.textBaseline='middle';R.forEach((r,k)=>{let n=r.h.name;while(n.length>3&&x.measureText(n).width>left-14*q)n=n.slice(0,-2).trimEnd()+'…';x.fillText(n,0,(24+k*(rh+gap)+rh/2+1)*q)})}
  const T=today();if(T>=0&&T<N){x.fillStyle=css('var(--today)');x.fillRect(Math.round(at(T)-q),20*q,2*q,(H-22)*q)}
  wv={R:ghost?[]:R,at:e=>{const b=c.getBoundingClientRect(),px=(e.clientX-b.left)*q;if(px<left)return null;let best=0,bd=1e9;for(let i=0;i<N;i++){const d=Math.abs(at(i)-px);if(d<bd){bd=d;best=i}}return{i:best,k:Math.min(R.length-1,Math.max(0,Math.floor((e.clientY-b.top-24)/(rh+gap))))}}};
}
const LB={done:'Done',miss:'Missed',rest:'Rest day',pause:'Paused',today:'Open today',future:'Still ahead',before:'Before it started',after:'Archived'};
async function poster(){
  const B=gridRows(),F=yearFacts(B),c=document.createElement('canvas'),W=c.width=2000,rh=Math.max(26,Math.min(64,900/B.length)),H=c.height=Math.round(760+B.length*(rh+10)),x=c.getContext('2d');
  await Promise.all(['600 60px "Red Hat Display"','400 30px "Red Hat Text"'].map(f=>document.fonts.load(f))).catch(()=>{});
  x.fillStyle='#f7f6f3';x.fillRect(0,0,W,H);x.fillStyle='#20211e';x.font='600 220px "Red Hat Display",sans-serif';x.fillText(String(YEAR),108,300);
  const top=430,L=400;x.font='500 26px "Red Hat Text",sans-serif';
  const at=strip(x,B,{left:L,top,w:W-L-120,rh:Math.round(rh),gap:10,mg:8,col:{line:'#e6e4dd',cell:'#e5e3db',future:'#efede7'},pals:B.map(r=>COLORS[r.h.color][0])});
  x.fillStyle='#66675f';MS3.forEach((n,m)=>x.fillText(n,at(C.ms[m])-2,top-22));
  x.fillStyle='#20211e';x.textBaseline='middle';B.forEach((r,k)=>{let n=r.h.name;while(n.length>3&&x.measureText(n).width>L-140)n=n.slice(0,-2).trimEnd()+'…';x.fillText(n,120,top+k*(Math.round(rh)+10)+rh/2)});
  x.textBaseline='alphabetic';const y=H-190;[[pc(F.y.pct),'kept'],[F.y.done.toLocaleString('en-US'),'habit-days'],[F.y.best+'','longest streak'],[F.bm?MON[F.bm.m]:'–','best month']].forEach(([a,b],k)=>{x.fillStyle='#20211e';x.font='600 76px "Red Hat Display",sans-serif';x.fillText(a,120+k*450,y);x.fillStyle='#66675f';x.font='400 30px "Red Hat Text",sans-serif';x.fillText(b,120+k*450,y+48)});
  c.toBlob(b=>save(`my-${YEAR}.png`,b),'image/png');
}

/* ===== 9. Dialogs ===== */
const dlg=$('#dlg');let dlgRe=null;
const D=(title,body,re)=>{dlg.innerHTML=`<div class="dh"><h2 id="dlgt">${title}</h2>${ib('x','Close','close')}</div><div class="db">${body}</div>`;dlgRe=re||null;if(!dlg.open)dlg.showModal();dlg.scrollTop=0;hideTip()};
function closeD(){flushNotes();if(dlg.open)dlg.close()}
function openDay(i,focus){
  const B=board().filter(r=>visibleOn(r,i)),j=noteFor(null,i),T=today();
  D(fmt(i,1),`${i>T?`<p class="mute">Still ahead. You can plan here, and tick habits off when the day comes.</p>`:''}<ul>${B.map(r=>{const n=noteFor(r.h.id,i),open=n||focus===r.h.id;return tickRow(r.h,i,r.s,'shownote')+`<li id="nb-${r.h.id}" ${open?'':'hidden'} style="padding:0 0 14px 48px"><textarea style="min-height:76px" aria-label="Note for ${esc(r.h.name)}" data-note="d-${r.h.id}-${C.iso[i]}" data-habit="${r.h.id}" data-date="${C.iso[i]}" placeholder="What happened? What helped or got in the way?">${esc(n&&n.text)}</textarea></li>`}).join('')||'<li class="mute">No habits on this day.</li>'}</ul>
  <div class="f"><label for="dj">Journal</label><textarea id="dj" data-note="d-journal-${C.iso[i]}" data-date="${C.iso[i]}" placeholder="Anything about the day as a whole">${esc(j&&j.text)}</textarea></div><p class="mute sm">Notes save as you type.</p>`,()=>openDay(i));
  dlg.dataset.day=i;const t=focus&&$(`#nb-${CSS.escape(focus)} textarea`);if(t){t.focus();t.scrollIntoView({block:'center'})}}
function openHabit(id){
  const h=S.habits[id];if(!h)return;const s=st(h),t=tally(s),R=reached(s,h.goal);
  D(esc(h.name),`<div style="${hc(h)}">${h.desc?`<p>${esc(h.desc)}</p>`:''}<p class="mute sm">${esc([h.cat,freq(h),`since ${fmt(idx(h.start))}`].filter(Boolean).join(' · '))}</p></div>
  <dl class="kp" style="grid-template-columns:repeat(auto-fit,minmax(104px,1fr))"><div><dt>Streak now</dt><dd class="num">${t.cur}</dd></div><div><dt>Longest</dt><dd class="num">${t.best}</dd></div><div><dt>Days done</dt><dd class="num">${t.done}</dd></div><div><dt>Kept</dt><dd class="num">${pc(t.pct)}</dd></div></dl>
  <div class="mb" style="${hc(h)}">${MON.map((_,m)=>Array.from({length:31},(_,k)=>k<C.ml[m]?`<i class="c ${s[C.ms[m]+k]==='today'?'':s[C.ms[m]+k]}${C.ms[m]+k===today()?' now':''}" data-act="day" data-arg="${C.ms[m]+k}" data-tip="${fmt(C.ms[m]+k)}"></i>`:'<span></span>').join('')).join('')}</div>
  <div><h3 style="margin-bottom:4px">Milestones</h3><ul class="list">${R.want.map(n=>{const o=R.out.find(x=>x.n===n);return`<li style="${hc(h)};min-height:40px"><i class="dot" ${o?'':'style="background:var(--cell)"'}></i><span class="g ${o?'':'mute'}">${n} days in a row${n===h.goal&&!MILES.includes(n)?', your own goal':''}</span><span class="mute sm">${o?fmt(o.i):''}</span></li>`}).join('')}</ul></div>
  <div class="f"><label for="hn">New note about this habit</label><textarea id="hn" style="min-height:76px" data-note="g-${uid()}" data-habit="${id}" placeholder="Observations, progress, anything not tied to one day"></textarea></div>
  <div><h3>Notes</h3>${noteList(id)}</div><button class="btn" data-act="edit" data-arg="${id}">${ic('pen')}Edit habit</button>`,()=>openHabit(id))}
function openForm(id,pre){
  const h=id?S.habits[id]:null,v=pre||(h?{...h,...h.plan[h.plan.length-1]}:{color:CK.find(c=>!liveH().some(x=>x.color===c))||CK[allH().length%CK.length],start:C.iso[clampT()],type:'daily'});
  const days=v.days||[1,2,3,4,5];
  D(h?'Edit habit':'New habit',`<form id="hf" class="f db" style="padding:0" data-id="${id||''}" novalidate>
  <div><label for="fn">Name</label><input type="text" id="fn" maxlength="80" value="${esc(v.name)}" placeholder="Read 20 pages" autocomplete="off"><p class="hint" id="fe" style="color:var(--today)" hidden></p></div>
  <div><label for="fd">Why it matters, or a goal (optional)</label><input type="text" id="fd" maxlength="300" value="${esc(v.desc)}" autocomplete="off"></div>
  <div class="g2"><div><label for="fc">Category</label><input type="text" id="fc" list="cats" maxlength="40" value="${esc(v.cat)}" placeholder="Pick or type" autocomplete="off"><datalist id="cats">${[...new Set([...CATS,...allH().map(x=>x.cat)])].filter(Boolean).map(c=>`<option value="${esc(c)}">`).join('')}</datalist></div><div><label for="fs">Start date</label><input type="date" id="fs" value="${esc(v.start)}" min="${C.iso[0]}" max="${C.iso[N-1]}"></div></div>
  <fieldset><legend>Color</legend><div class="sw">${CK.map(c=>`<label data-tip="${c[0].toUpperCase()+c.slice(1)}"><input type="radio" name="fcol" value="${c}" aria-label="${c}" ${v.color===c?'checked':''}><span style="${hc({color:c})}"></span></label>`).join('')}</div></fieldset>
  <div><label for="ff">How often</label><select id="ff"><option value="daily">Every day</option><option value="days" ${v.type==='days'?'selected':''}>On certain days</option>${[1,2,3,4,5,6].map(n=>`<option value="w${n}" ${v.type==='weekly'&&v.n===n?'selected':''}>${n===1?'Once a week':n+' times a week'}</option>`).join('')}</select><div class="wd" id="fw" ${v.type==='days'?'':'hidden'}>${DOW.map((n,k)=>`<label><input type="checkbox" value="${k}" aria-label="${n}" ${days.includes(k)?'checked':''}><span>${D1[k]}</span></label>`).join('')}</div><p class="hint">${h&&idx(h.start)<today()?'A new target applies from today. Past days keep the old one.':'Rest days never break a streak. Weeks run Sunday to Saturday.'}</p></div>
  <div><label for="fg">Your own milestone, in days (optional)</label><input type="number" id="fg" min="2" max="365" inputmode="numeric" value="${v.goal||''}" placeholder="21"><p class="hint">Added to the usual 7, 30, 60, 100 and 365.</p></div>
  <button class="btn pri" type="submit" style="width:100%">${h?'Save changes':'Add habit'}</button></form>`);
  if(!pre||!pre.name)$('#fn').focus()}
function readForm(){const t=$('#ff').value,o={name:$('#fn').value.trim(),desc:$('#fd').value.trim(),cat:$('#fc').value.trim(),color:($('[name=fcol]:checked')||{}).value||'indigo',start:$('#fs').value,goal:parseInt($('#fg').value,10)||null,type:t==='daily'?'daily':t==='days'?'days':'weekly'};if(o.type==='days')o.days=$$('#fw input:checked').map(x=>+x.value);if(o.type==='weekly')o.n=+t.slice(1);return o}
function submitForm(e){e.preventDefault();const id=e.target.dataset.id,o=readForm(),er=m=>{const p=$('#fe');p.textContent=m;p.hidden=false;p.scrollIntoView({block:'center'})};
  if(!o.name)return er('Give the habit a name.');if(!okDate(o.start))return er(`Pick a start date in ${YEAR}.`);if(o.type==='days'&&!o.days.length)return er('Pick at least one day of the week.');if(o.goal!=null&&(o.goal<2||o.goal>365))return er('Your own milestone needs to be between 2 and 365 days.');
  const {type,days,n,...base}=o,h=id&&S.habits[id];let plan=cleanPlan({type,days,n,from:o.start});
  if(h){const last=h.plan[h.plan.length-1],same=JSON.stringify({...cleanPlan(last),from:0})===JSON.stringify({...plan,from:0});let ps=h.plan.map(p=>({...p}));
    if(!same){const now=C.iso[clampT()];if(idx(h.start)>=today())ps=[plan];else{ps=ps.filter(p=>p.from<now);ps.push({...plan,from:now})}}
    if(ps[0].from>o.start)ps[0].from=o.start;
    Store.change('habits',id,'merge',{...base,plan:ps})}
  else{const nid='h'+uid();Store.change('habits',nid,'set',{id:nid,...base,plan:[plan],order:Math.max(-1,...allH().map(x=>x.order))+1,archivedOn:null,pauses:[]});Store.change('checks',nid,'set',{d:{}})}
  closeD();render();toast(h?'Saved.':`${o.name} added.`)}
function confirmD(t,body,acts){D(t,`<p>${body}</p><div class="row wrap" id="cf"></div>`);acts.forEach(([l,c,f])=>{const b=document.createElement('button');b.className='btn '+c;b.textContent=l;b.onclick=()=>{closeD();f&&f()};$('#cf').append(b)})}
function openNote(id){const n=S.notes[id];if(!n)return;if(n.date)return openDay(idx(n.date),n.habit||undefined);const h=S.habits[n.habit];
  D(h?esc(h.name):'Note',`<textarea id="gn" aria-label="Note" data-note="${n.id}" data-habit="${n.habit||''}" style="min-height:200px">${esc(n.text)}</textarea><p class="mute sm">Saves as you type. Clear the text to delete the note.</p>`)}
function newNote(){const H=allH();if(!H.length)return toast('Add a habit first, then you can write about it.');const i=clampT();
  D('Note about a habit',`<div class="f"><label for="xh">Habit</label><select id="xh">${H.map(h=>`<option value="${h.id}">${esc(h.name)}</option>`).join('')}</select></div><div class="f"><label for="xd">Date (clear it for a general note)</label><input type="date" id="xd" value="${C.iso[i]}" min="${C.iso[0]}" max="${C.iso[N-1]}"></div><div class="f"><label for="xt">Note</label><textarea id="xt"></textarea></div><button class="btn pri" data-act="savenew" style="width:100%">Save note</button>`)}

/* Notes save while you type */
let nT;const pend=new Map();
document.addEventListener('input',e=>{const t=e.target;
  if(t.dataset&&t.dataset.note){pend.set(t.dataset.note,t);clearTimeout(nT);nT=setTimeout(flushNotes,500);setSave('Saving')}
  if(t.id==='nq'){ui.q=t.value;$('#nl').innerHTML=noteList()}});
function flushNotes(){clearTimeout(nT);if(!pend.size)return;for(const t of pend.values())saveNote(t.dataset.note,t.dataset.habit,t.dataset.date,t.value);pend.clear();if(!Object.keys(Store.box).length)setSave(Store.backend===Cloud?'Saved and synced':'Saved on this device');if($('#nl')&&route==='notes')$('#nl').innerHTML=noteList()}
addEventListener('pagehide',flushNotes);document.addEventListener('visibilitychange',()=>{if(document.hidden)flushNotes();else rollover()});
dlg.addEventListener('close',()=>{if(dlg.open)return;flushNotes();dlg.innerHTML='';delete dlg.dataset.day;render()});
dlg.addEventListener('click',e=>{if(e.target===dlg)closeD()});

/* ===== 10. Export, import, sample year ===== */
async function save(filename,data){
  let dl=null;try{dl=window.claude&&await window.claude.use('downloads')}catch{}
  if(dl){try{await dl.save({filename,data});toast('File saved.')}catch(e){if(e.code!=='declined')fallback(data,filename)}return}
  if(window.claude)return fallback(data,filename);
  const u=URL.createObjectURL(data instanceof Blob?data:new Blob([data]));const a=document.createElement('a');a.href=u;a.download=filename;document.body.append(a);a.click();a.remove();setTimeout(()=>URL.revokeObjectURL(u),5000);toast('File saved.')}
function fallback(data,filename){if(data instanceof Blob)return toast('This view cannot save images. Try it on a computer.');D('Copy your export',`<p class="mute">This view cannot save files. Copy the text and paste it into a file named ${esc(filename)}.</p><textarea id="cp" readonly style="min-height:220px">${esc(data)}</textarea><button class="btn pri" data-act="copy">Copy</button>`)}
const csv=r=>'\ufeff'+r.map(l=>l.map(v=>{v=String(v??'');if(/^[=+\-@\t]/.test(v))v="'"+v;return/[",\n\r]/.test(v)?'"'+v.replace(/"/g,'""')+'"':v}).join(',')).join('\r\n');
const stamp=()=>{const d=new Date();return`${d.getFullYear()}-${String(d.getMonth()+1).padStart(2,'0')}-${String(d.getDate()).padStart(2,'0')}`};
const backup=()=>JSON.stringify({app:'habits',year:YEAR,version:1,exported:new Date().toISOString(),habits:allH(),checks:Object.fromEntries(Object.entries(S.checks).map(([k,v])=>[k,Object.keys(v.d).filter(d=>v.d[d]).sort()])),notes:Object.values(S.notes)},null,1);
function csvDays(){const B=board(),T=today(),out=[['date','weekday',...B.map(r=>r.h.name)]];for(let i=0;i<N;i++)out.push([C.iso[i],DOW[C.dow[i]],...B.map(r=>({done:'done',miss:'missed',rest:'rest',pause:'paused',today:'open'})[r.s[i]]||'')]);return csv(out)}
const csvNotes=()=>csv([['date','habit','note','last edited'],...Object.values(S.notes).sort((a,b)=>(a.date||'')<(b.date||'')?-1:1).map(n=>[n.date||'',n.habit?(S.habits[n.habit]||{}).name||'':'Journal',n.text,n.at?new Date(n.at).toISOString():''])]);
function pickFile(){const f=document.createElement('input');f.type='file';f.id='imp';f.accept='.json,application/json';f.hidden=true;document.body.append(f);f.onchange=async()=>{const t=f.files[0]&&await f.files[0].text();f.remove();if(t)readBackup(t)};f.click()}
function parseBackup(text){let j;try{j=JSON.parse(text)}catch{return null}if(!j||j.app!=='habits'||!Array.isArray(j.habits)||j.year!==YEAR)return null;const by=a=>Object.fromEntries((Array.isArray(a)?a:[]).filter(x=>x&&okId(x.id)).map(x=>[x.id,x]));const ck={};for(const k in j.checks||{})if(Array.isArray(j.checks[k]))ck[k]={d:Object.fromEntries(j.checks[k].map(d=>[d,1]))};
  return{habits:clean('habits',by(j.habits)),checks:clean('checks',ck),notes:clean('notes',by(j.notes))}}
function readBackup(text){const b=parseBackup(text);if(!b)return toast(`That file isn't a ${YEAR} backup from this tracker. Choose the .json file you exported.`);
  const n=Object.values(b.checks).reduce((s,c)=>s+Object.values(c.d).filter(Boolean).length,0),has=allH().length;
  const go=rep=>{if(rep)for(const c of COLS)for(const id of Object.keys(S[c]))if(!b[c][id])Store.change(c,id,'del');for(const c of COLS)for(const id in b[c]){if(!rep&&c==='notes'&&S.notes[id]&&S.notes[id].at>=b.notes[id].at)continue;Store.change(c,id,!rep&&c==='checks'&&S.checks[id]?'merge':'set',b[c][id])}render();toast('Backup restored.')};
  confirmD('Restore this backup?',`It holds ${pl(Object.keys(b.habits).length,'habit')}, ${pl(n,'completed day')} and ${pl(Object.keys(b.notes).length,'note')}.${has?' Merging adds it to what you have. Replacing removes anything that is not in the file.':''}`,has?[['Merge','pri',()=>go(false)],['Replace everything','bad',()=>go(true)],['Cancel','']]:[['Restore','pri',()=>go(false)],['Cancel','']])}
function sample(){const o=blank();let seed=7;const rnd=()=>(seed=(seed*16807)%2147483647)/2147483647;
  const mk=(id,name,cat,color,rate,x={})=>{const h=o.habits[id]={id,name,desc:'',cat,color,start:C.iso[0],plan:[{from:C.iso[0],type:'daily'}],goal:null,order:Object.keys(o.habits).length,archivedOn:null,pauses:[],...x};const d={};for(let i=idx(h.start);i<=DEMO_TODAY;i++){if(h.archivedOn&&C.iso[i]>=h.archivedOn)break;if(h.pauses.some(p=>C.iso[i]>=p.from&&C.iso[i]<=p.to))continue;const p=h.plan[0];if(p.type==='days'&&!p.days.includes(C.dow[i]))continue;const r=rate(i)*(p.type==='weekly'?p.n/6.6:1);if(rnd()<r&&!(i===DEMO_TODAY&&rnd()<.5))d[C.iso[i]]=1}o.checks[id]={d}};
  const Y=YEAR+'-',up=i=>.62+.34*i/N,wave=i=>.78+.18*Math.sin(i/22);
  mk('s1','Read before bed','Personal growth','indigo',i=>i>40&&i<152?1:up(i),{desc:'Twenty pages, no phone'});
  mk('s2','Walk outside','Fitness','leaf',wave);mk('s3','Strength training','Fitness','madder',i=>.9,{plan:[{from:C.iso[0],type:'weekly',n:3}]});
  mk('s4','Sketchbook','Creativity','turmeric',i=>i>70&&i<110?.35:.8);mk('s5','Meditate','Mindfulness','teal',i=>.5+.45*i/N,{pauses:[{from:Y+'06-18',to:Y+'07-04'}]});
  mk('s6','Call family','Relationships','rose',i=>.88,{plan:[{from:C.iso[0],type:'days',days:[0,3]}]});mk('s7','No spend day','Finance','olive',i=>.55,{archivedOn:Y+'08-15'});
  mk('s8','Learn Portuguese','Personal growth','plum',i=>i>200?.95:.8,{start:Y+'05-03',desc:'Fifteen minutes'});
  [['s4','03-22','Deadline week. Skipped the sketchbook and missed it more than I expected.'],['s1','06-01','A hundred nights in a row. The trick was leaving the book on the pillow.'],['s5','06-18','Pausing this while I travel.'],[null,'05-03','Started Portuguese today. Felt silly saying the sounds out loud, which is probably the point.'],[null,'12-12','Cold, bright morning. Walked the long way.']].forEach(([h,d,t],k)=>{const id=`d-${h||'journal'}-${Y+d}`;o.notes[id]={id,habit:h,date:Y+d,text:t,at:k+1}});return o}
function setDemo(on){flushNotes();demo=on;S=on?sample():Store.real;Object.assign(ui,{day:null,month:null,jday:null,q:'',nh:''});$('#demobar').innerHTML=on?`<div class="demo"><div><span>Sample year, set on December 12. Nothing you do here is saved.</span><button data-act="undemo">Back to mine</button></div></div>`:'';setSave(setSave.last||'');if(location.hash.slice(1)!=='dashboard')location.hash='dashboard';render();scrollTo(0,0)}

/* ===== 11. Rendering and events ===== */
const typing=()=>{const a=document.activeElement;return a&&/TEXTAREA|INPUT|SELECT/.test(a.tagName)&&$('#main').contains(a)};
function render(){if(!started)return;dirty=false;const a=document.activeElement,id=a&&a.id&&$('#main').contains(a)?a.id:null,gw=$('#gw'),keep=gw&&route==='grid'&&gw.dataset.c===String(cell())?[gw.scrollLeft,gw.scrollTop]:null;
  $('#main').innerHTML=`<div class="view">${V[route]()}</div>`;
  $$('#tabs a').forEach(t=>t.hash==='#'+route?t.setAttribute('aria-current','page'):t.removeAttribute('aria-current'));
  if(id){const e=document.getElementById(id);e&&!e.disabled&&e.focus({preventScroll:true})}
  const g=$('#gw');if(g){g.dataset.c=cell();if(keep)g.scrollTo(...keep);else jump(clampT())}
  const mj=route==='month'&&$('.jump [aria-pressed=true]');if(mj)mj.parentNode.scrollLeft=mj.offsetLeft-mj.parentNode.offsetLeft-120;
  drawWeave()}
let rq;function refresh(){if(!started)return;clearTimeout(rq);rq=setTimeout(()=>{if(typing()||dlg.open||pend.size){dirty=true;return}render()},30)}
document.addEventListener('focusout',()=>setTimeout(()=>{if(dirty&&!typing()&&!dlg.open)render()},50));
function go(){const h=location.hash.slice(1);const r=ROUTES.some(x=>x[0]===h)?h:'dashboard';const ch=r!==route;flushNotes();route=r;if(dlg.open)dlg.close();render();if(ch)scrollTo(0,0)}
addEventListener('hashchange',go);
let lastT=realToday();function rollover(){const t=realToday();if(t!==lastT){lastT=t;ui.day=null;ui.jday=null;refresh()}}setInterval(rollover,30000);

const A={
  tick(id,b){const h=S.habits[id],i=+b.dataset.i,r=toggle(id,i);if(!r)return;if(dlg.open){const s=st(h);b.setAttribute('aria-checked',s[i]==='done');if(r.on)b.classList.add('pop')}else{render();const n=document.getElementById('t-'+id);if(n&&r.on)n.classList.add('pop')}after(r,h)},
  pick(k){ui.day=+k;render()},week(d){ui.day=Math.max(0,Math.min(N-1,selDay()+ +d));render()},
  daynote(id,b){openDay(+b.dataset.i,id)},shownote(id){const n=$('#nb-'+CSS.escape(id));n.hidden=!n.hidden;if(!n.hidden)$('textarea',n).focus()},
  day(i){openDay(+i)},habit:openHabit,add(){openForm()},edit(id){openForm(id)},idea(k){const [name,cat,color]=IDEAS[k];openForm(null,{name,cat,color,start:C.iso[clampT()],type:'daily'})},
  close:closeD,demo(){setDemo(true)},undemo(){setDemo(false)},
  layout(v){pref.layout=v;savePref();render()},zoom(d){pref.cell=Math.max(12,Math.min(44,cell()+ +d));savePref();const w=$('#gw'),f=(w.scrollLeft+w.clientWidth/2)/w.scrollWidth;$('#g').style.setProperty('--c',cell()+'px');w.dataset.c=cell();w.scrollLeft=f*w.scrollWidth-w.clientWidth/2},
  jump(i){jump(+i,true)},month(m){ui.month=+m;render()},tomonth(m){$('#mo-'+m).scrollIntoView({behavior:'smooth'})},gomonth(m){ui.month=+m;location.hash='month'},
  jday(i){flushNotes();ui.jday=+i;render()},opennote(id){flushNotes();openNote(id)},newnote:newNote,
  savenew(){const h=$('#xh').value,d=$('#xd').value,t=$('#xt').value;if(!t.trim())return toast('Write something first.');if(d&&!okDate(d))return toast(`Pick a date in ${YEAR}.`);const id=d?`d-${h}-${d}`:'g-'+uid(),o=S.notes[id];saveNote(id,h,d,o?o.text+'\n\n'+t:t);closeD()},
  move(a){const [id,d]=a.split('|'),L=liveH().map(h=>h.id),k=L.indexOf(id),j=k+ +d;if(j<0||j>=L.length)return;[L[k],L[j]]=[L[j],L[k]];reorder(L);render()},
  pause(id){const h=S.habits[id];pause(h);render();toast(isPaused(S.habits[id])?`${h.name} is paused from today.`:`${h.name} is back on.`)},
  archive(id){const h=S.habits[id],was=h.archivedOn;archive(h);render();toast(was?`${h.name} restored. The gap counts as paused.`:`${h.name} archived. Its history stays in your year.`,was?[]:[['Undo',()=>{Store.change('habits',id,'merge',{archivedOn:null});render()}]])},
  delete(id){const h=S.habits[id],n=Object.values(ticks(id)).filter(Boolean).length,m=Object.values(S.notes).filter(x=>x.habit===id).length;confirmD(`Delete ${esc(h.name)}?`,`This removes ${pl(n,'completed day')} and ${pl(m,'note')} from your year.${h.archivedOn?'':' Archive it instead to stop tracking and keep the history.'}`,[...(h.archivedOn?[]:[['Archive instead','pri',()=>A.archive(id)]]),['Delete','bad',()=>removeHabit(id)],['Cancel','']])},
  xjson(){save(`habits-${YEAR}-backup-${stamp()}.json`,backup())},xcsv(){save(`habits-${YEAR}-days.csv`,csvDays())},xnotes(){save(`habits-${YEAR}-notes.csv`,csvNotes())},import:pickFile,poster,
  copy(){const t=$('#cp');t.select();navigator.clipboard.writeText(t.value).then(()=>toast('Copied.'),()=>toast('Press Ctrl or Cmd + C to copy.'))}
};
document.addEventListener('click',e=>{
  const b=e.target.closest('[data-act]');if(b&&!b.disabled){A[b.dataset.act](b.dataset.arg,b);return}
  const c=e.target.closest('.c[data-i]');if(!c)return;const i=+c.dataset.i;
  if(c.closest('[data-mb]'))return openDay(i);
  const row=c.closest('.gr');if(row)clickCell(row.dataset.h,i)});
function clickCell(id,i){const h=S.habits[id],r=toggle(id,i);if(!r)return;patchRow(id);if(r.ms)after(r,h);else toast(`${h.name}, ${fmt(i)}: ${r.on?'done':'not done'}.`,[[noteFor(id,i)?'Edit note':'Add note',()=>openDay(i,id)]])}
document.addEventListener('contextmenu',e=>{const c=e.target.closest('.gr .c');if(c){e.preventDefault();openDay(+c.dataset.i,c.closest('.gr').dataset.h)}});
document.addEventListener('submit',e=>{if(e.target.id==='hf')submitForm(e)});
document.addEventListener('change',e=>{const t=e.target;if(t.id==='ff')$('#fw').hidden=t.value!=='days';if(t.id==='nh'){ui.nh=t.value;$('#nl').innerHTML=noteList()}if(t.id==='jd'&&okDate(t.value)){flushNotes();ui.jday=idx(t.value);render()}});
/* Keyboard: Tab into the grid, arrows to move, Space to mark, N for a note */
const cellAt=(r,i)=>$$('.c',$$('#g .gr')[r])[i];
document.addEventListener('keydown',e=>{const w=$('#gw');if(!w||dlg.open)return;const a=document.activeElement;
  if(a!==w&&!a.matches?.('.gr .c'))return;const R=$$('#g .gr');let r=a===w?0:R.indexOf(a.closest('.gr')),i=a===w?clampT():+a.dataset.i;
  const k={ArrowLeft:[0,-1],ArrowRight:[0,1],ArrowUp:[-1,0],ArrowDown:[1,0],PageUp:[0,-30],PageDown:[0,30]}[e.key];
  if(k){e.preventDefault();if(a!==w){r=Math.max(0,Math.min(R.length-1,r+k[0]));i=Math.max(0,Math.min(N-1,i+k[1]))}const c=cellAt(r,i),h=S.habits[R[r].dataset.h];c.tabIndex=-1;c.setAttribute('role','gridcell');c.setAttribute('aria-label',`${h.name}, ${fmt(i,1)}, ${LB[st(h)[i]]}`);c.focus({preventScroll:true});c.scrollIntoView({block:'nearest',inline:'center'})}
  else if(a!==w&&(e.key===' '||e.key==='Enter')){e.preventDefault();clickCell(a.closest('.gr').dataset.h,i)}else if(a!==w&&e.key==='n'){e.preventDefault();openDay(i,a.closest('.gr').dataset.h)}});
/* Drag to reorder */
document.addEventListener('pointerdown',e=>{const g=e.target.closest('[data-grip]');if(!g)return;e.preventDefault();const li=g.closest('.hb'),ul=li.parentNode;li.classList.add('drag');
  const mv=v=>{const o=$$('.hb',ul).filter(x=>x!==li).find(x=>{const b=x.getBoundingClientRect();return v.clientY<b.top+b.height/2});ul.insertBefore(li,o||null)};
  const up=()=>{removeEventListener('pointermove',mv);removeEventListener('pointerup',up);removeEventListener('pointercancel',up);li.classList.remove('drag');reorder($$('.hb',ul).map(x=>x.dataset.hb));render()};
  addEventListener('pointermove',mv);addEventListener('pointerup',up);addEventListener('pointercancel',up)});
/* Tooltips */
const tip=$('#tip');function hideTip(){tip.style.opacity=0}
function showTip(t,x,y){tip.textContent=t;const w=tip.offsetWidth,h=tip.offsetHeight;tip.style.transform=`translate(${Math.max(8,Math.min(innerWidth-w-8,x-w/2))}px,${y-h-14<4?y+20:y-h-14}px)`;tip.style.opacity=1}
document.addEventListener('pointermove',e=>{if(e.pointerType==='touch')return;const t=e.target;if(!t.closest)return;const d=t.closest('[data-tip]');if(d&&!dlg.open)return showTip(d.dataset.tip,e.clientX,e.clientY);
  const c=t.closest('.gr .c,[data-mb] .c');if(c){const id=(c.closest('.gr')||c).dataset.h,h=S.habits[id],i=+c.dataset.i;if(h){const n=noteFor(id,i);return showTip(`${h.name}\n${fmt(i)}: ${LB[st(h)[i]]}${n?'\n'+n.text.slice(0,90):''}`,e.clientX,e.clientY)}}
  if(t.id==='weave'&&wv&&wv.R.length){const p=wv.at(e);if(p){const r=wv.R[p.k];return showTip(`${r.h.name}\n${fmt(p.i)}: ${LB[r.s[p.i]]}`,e.clientX,e.clientY)}}hideTip()});
addEventListener('scroll',hideTip,true);
document.addEventListener('click',e=>{if(e.target.id==='weave'&&wv&&wv.R.length){if(phone())location.hash='grid';else{const p=wv.at(e);if(p)openDay(p.i)}}});
let lw=innerWidth;addEventListener('resize',()=>{if(innerWidth===lw)return;const was=lw<=940;lw=innerWidth;if(was!==phone()&&!typing()&&!dlg.open)render();else drawWeave()});
new MutationObserver(drawWeave).observe(document.documentElement,{attributes:true,attributeFilter:['data-theme']});matchMedia('(prefers-color-scheme:dark)').addEventListener('change',drawWeave);

/* ===== 12. Start ===== */
$('#tabs').innerHTML=ROUTES.map(([k,l,s,i])=>`<a href="#${k}" aria-label="${l}">${ic(i)}<span class="l">${esc(l)}</span><span class="s">${s}</span></a>`).join('');
$('#bootsq').innerHTML=Array.from({length:36},(_,k)=>`<i style="--k:${k%12+Math.floor(k/12)}"></i>`).join('');
let hotState=null;
function start(){if(started)return;started=true;const h=location.hash.slice(1);if(ROUTES.some(x=>x[0]===h))route=h;render();document.fonts&&document.fonts.ready.then(drawWeave);if(hotState&&hotState.form)openForm(hotState.id&&S.habits[hotState.id]?hotState.id:null,hotState.form)}
async function startLocal(){await Local.open();try{Store.real=Object.fromEntries(Object.entries(await Local.all()).map(([c,d])=>[c,clean(c,d)]))}catch{}S=Store.real;Store.backend=Local;setSave('Saved on this device');try{navigator.storage&&navigator.storage.persist&&navigator.storage.persist()}catch{}start()}
async function boot(){
  if(!window.claude||!window.claude.use)return startLocal();
  let db=null,me=null;try{const [d,u]=await Promise.all([claude.use('db'),claude.use('user')]);db=d;me=u&&await u.id()}catch{}
  if(!db||!me)return startLocal();
  Cloud.db=db;Cloud.root=`data/users/${me}/y${YEAR}`;Store.backend=Cloud;Store.box=ls.get('h27.box.'+Cloud.root)||{};setSave('Saved and synced');Cloud.subscribe();if(Object.keys(Store.box).length)Store.flush();
}
try{const hot=window.claude&&window.claude.hot;hot&&hot.snapshot&&hot.snapshot(()=>$('#hf')?{form:readForm(),id:$('#hf').dataset.id}:{});hot&&hot.ready&&hot.ready(d=>{hotState=d||null;if(started&&hotState&&hotState.form)openForm(hotState.id&&S.habits[hotState.id]?hotState.id:null,hotState.form)})}catch{}
boot();
if('serviceWorker' in navigator)navigator.serviceWorker.register('sw.js').catch(()=>{});
</script>
</body>
</html>

{"name":"2027 habit tracker","short_name":"2027","id":"./","start_url":"./","scope":"./","display":"standalone","background_color":"#f7f6f3","theme_color":"#f7f6f3","icons":[{"src":"icon-192.png","sizes":"192x192","type":"image/png"},{"src":"icon-512.png","sizes":"512x512","type":"image/png"},{"src":"icon-512.png","sizes":"512x512","type":"image/png","purpose":"maskable"}]}
# 2027 habit tracker, installable version

This folder is the whole app. There is nothing to build.

## Put it on your phone
1. Upload this folder to any static host with https (Netlify Drop, Vercel, Cloudflare Pages or GitHub Pages).
2. Open the address on your phone.
3. iPhone: in Safari, tap Share, then Add to Home Screen. Android: in Chrome, open the menu and tap Install app.

It then opens full screen and works offline.

## Where your data lives
In that browser, on that device (IndexedDB). Two devices do not sync in this version. Move data between them with Back up everything and Restore a backup, under Manage habits.

## Adding cloud sync later
Section 3 of the script in index.html holds storage. Every change goes through Store.change(). A backend needs a write(key, op) function, plus a feed that calls Store.load(collection, docs). The Cloud object there is a working example.

// Works offline: newest copy when online, saved copy when not. Bump V when you change any file.
const V='h27-1',F=['./','index.html','manifest.webmanifest','fonts/display.woff2','fonts/text.woff2','icon-192.png','icon-512.png'];
self.addEventListener('install',e=>e.waitUntil(caches.open(V).then(c=>c.addAll(F)).then(()=>self.skipWaiting())));
self.addEventListener('activate',e=>e.waitUntil(caches.keys().then(k=>Promise.all(k.filter(x=>x.startsWith('h27-')&&x!==V).map(x=>caches.delete(x)))).then(()=>self.clients.claim())));
self.addEventListener('fetch',e=>{if(e.request.method!=='GET'||new URL(e.request.url).origin!==location.origin)return;
  e.respondWith(fetch(e.request).then(r=>{if(r.ok){const c=r.clone();caches.open(V).then(k=>k.put(e.request,c))}return r}).catch(()=>caches.match(e.request).then(r=>r||caches.match('index.html'))))});
