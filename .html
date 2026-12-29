<html lang="mn"><head><meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<style>
*{box-sizing:border-box;-webkit-tap-highlight-color:transparent}
html,body{margin:0;width:100%;height:100%;overflow:hidden;background:#060913;color:#fff;font-family:-apple-system,"Segoe UI",Roboto,Arial,sans-serif;user-select:none}
canvas{display:block;width:100%;height:100%;cursor:grab;touch-action:none}
.heading,.subtitle,.hint{position:fixed;left:0;width:100%;text-align:center;pointer-events:none}
.heading{top:4.5%;font-size:clamp(28px,5.2vw,54px);font-weight:700;letter-spacing:.04em;background:linear-gradient(#fff9e6,#f7d98b 55%,#d69d46);-webkit-background-clip:text;-webkit-text-fill-color:transparent;filter:drop-shadow(0 4px 20px rgba(247,200,90,.35))}
.subtitle{top:calc(4.5% + clamp(36px,6vw,62px));font-size:clamp(11px,1.8vw,14px);letter-spacing:.25em;text-transform:uppercase;color:rgba(255,240,200,.65)}
.hint{bottom:84px;padding:0 16px;font-size:12px;color:rgba(255,255,255,.62)}
.controls{position:fixed;left:50%;bottom:16px;transform:translateX(-50%);display:flex;flex-wrap:wrap;justify-content:center;gap:8px;padding:8px 12px;width:max-content;max-width:calc(100vw - 24px);border:1px solid rgba(255,255,255,.18);border-radius:28px;background:rgba(10,14,26,.6);backdrop-filter:blur(14px)}
button{color:#f8f9fc;background:rgba(255,255,255,.08);border:1px solid rgba(255,255,255,.18);border-radius:24px;padding:8px 14px;font-size:13px;cursor:pointer}
button:hover{background:rgba(255,255,255,.2)}
@media(max-width:560px){.hint{bottom:116px;font-size:11px}button{font-size:12px;padding:7px 11px}}
@media(max-height:600px){.subtitle{display:none}.hint{bottom:66px}}
</style></head><body>
<div class="heading">Happy New Year</div>
<div class="subtitle">✦ Шинэ жилийн мэнд, хөөрхнөө ❤️ ✦</div>
<canvas id="scene"></canvas>
<div class="hint">Чирж эргүүлэх эсвэл дэлгэц дээр дарж зогсоож/үргэлжлүүлж болно</div>
<div class="controls"><button id="pauseBtn"></button><button id="spinBtn"></button><button id="snowBtn"></button><button id="themeBtn"></button></div>
<script>
(() => {
const $ = id => document.getElementById(id);
const canvas = $('scene'), ctx = canvas.getContext('2d');
const TAU = Math.PI * 2, rand = (a, b) => a + Math.random() * (b - a);
const THEMES = [
  { label: '✨ Гэрэл: Алтлаг', colors: ['255,215,110','255,244,204','255,180,70','255,255,255'] },
  { label: '✨ Гэрэл: Солонгон', colors: ['255,95,109','255,215,90','70,225,165','90,185,255','210,120,255'] },
  { label: '✨ Гэрэл: Мөсөн цэнхэр', colors: ['165,230,255','225,248,255','100,180,255','255,255,255'] }
];
let w, h, running = true, spinning = true, snowOn = true, themeIndex = 0;
let angle = 0, velocity = 0, drag = false, lastX = 0, moved = 0, last = 0, clock = 0;
let stars, snow, needleClusters, sprites, ornaments, lights;
function build() {
  stars = Array.from({length:130}, () => ({x:Math.random(), y:rand(0,.72), r:rand(.5,1.8), f:rand(0,TAU), s:rand(.001,.0035)}));
  snow = Array.from({length:180}, () => { const d = rand(.3,1); return {x:rand(0,w), y:rand(0,h), r:d*rand(.9,2.8), s:d*rand(22,58), f:rand(0,TAU), a:d*rand(.35,.92)}; });
  sprites = [['#03150f','#0a3324','#145238',false], ['#08291b','#17603c','#3f9a62',false], ['#0a3020','#1d6e46','#63b57c',true]]
    .map(c => [makeBough(...c), makeBough(...c)]);
  needleClusters = [];
  const tiers = 23;
  for (let t = 0; t < tiers; t++) {
    const p = t / (tiers - 1);
    const count = Math.floor(6 + p * 13);
    for (let i = 0; i < count; i++) {
      needleClusters.push({v: 0.07 + p * 0.91 + rand(-0.014, 0.014), theta: (i / count) * TAU + t * 2.4 + rand(-0.12, 0.12), radial: rand(0.86, 1.1), variant: i % 2, snowy: Math.random() < 0.45});
    }
  }
  const pal = [['#d91e36','#ff8da1','#5e0512'],['#e5a93c','#fff2b2','#6e4506'],['#1ca3a3','#a6f7f7','#084245'],['#d65c8e','#ffd1e3','#5c1432']]
    .map(([base,light,dark]) => ({base,light,dark}));
  ornaments = Array.from({length:46}, (_, i) => ({v:.16+i/46*.8, theta:i*2.39996, radial:rand(.9,.98), size:rand(5,9), palette:pal[i%4]}));
  lights = Array.from({length:170}, (_, i) => ({v:.09+i/169*.87, theta:i/169*6.5*TAU+2, radial:rand(.94,1.02), size:rand(1.6,3.1), phase:rand(0,TAU), speed:rand(.0022,.0055), colorIdx:i}));
}
function project(v, theta, radial, geom) {
  const a = theta + geom.rot, r = geom.maxR * Math.pow(v,.92) * radial, z = Math.sin(a);
  return { x: geom.cx + Math.cos(a)*r, y: geom.top + v*geom.treeH + z*r*.14, z, r };
}
function makeBough(dark, mid, light, snow) {
  const c = document.createElement('canvas');
  c.width = 240; c.height = 120;
  const g = c.getContext('2d');
  g.lineCap = 'round';
  const line = (x1, y1, x2, y2, color, width) => {
    g.strokeStyle = color; g.lineWidth = width;
    g.beginPath(); g.moveTo(x1, y1); g.lineTo(x2, y2); g.stroke();
  };
  const sprig = (x, y, a, len) => {
    const ex = x + Math.cos(a) * len, ey = y + Math.sin(a) * len;
    line(x, y, ex, ey, '#2a1c10', 2);
    for (let d = 0; d < len; d += 2.6) {
      const px = x + Math.cos(a) * d, py = y + Math.sin(a) * d;
      const n = 15 * (1 - d / len * 0.55);
      for (const side of [-1, 1]) {
        const na = a + side * rand(0.5, 1.05);
        line(px, py, px + Math.cos(na) * n, py + Math.sin(na) * n, [dark, mid, mid, light][Math.floor(rand(0, 4))], 1.7);
      }
    }
    if (snow) for (let d = len * 0.35; d < len; d += 4) {
      g.fillStyle = `rgba(232,244,255,${rand(0.35, 0.85)})`;
      g.beginPath();
      g.arc(x + Math.cos(a) * d + rand(-3, 3), y + Math.sin(a) * d - rand(1, 5), rand(0.8, 2.6), 0, TAU);
      g.fill();
    }
  };
  for (let k = 0; k < 5; k++) {
    const x = 8 + k * 34;
    for (const side of [-1, 1]) sprig(x, 56, side * rand(0.45, 0.75), 68 - k * 8);
  }
  sprig(4, 56, 0.02, 222);
  return c;
}
function drawBough(n, p, geom) {
  const { cx, top, treeH, scale } = geom;
  const y0 = top + n.v * treeH - p.r * 0.3;
  const dx = p.x - cx, dy = p.y + p.r * 0.07 - y0;
  const len = Math.max(Math.hypot(dx, dy) * 1.12, p.r * 0.56, 22 * scale);
  const wid = Math.max(p.r * 0.5, 20 * scale);
  const tone = p.z < -0.25 ? 0 : (n.snowy && p.z > 0.1 ? 2 : 1);
  ctx.save();
  ctx.translate(cx, y0);
  ctx.rotate(Math.atan2(dy, dx));
  ctx.drawImage(sprites[tone][n.variant], 0, -wid / 2, len, wid);
  ctx.restore();
}
function drawTree(geom, time) {
  const { scale } = geom;
  const palette = THEMES[themeIndex].colors;
  const items = [];
  const add = (kind, o, p, bias) => items.push({ kind, o, p, key: p.z + bias });
  needleClusters.forEach(n => add(0, n, project(n.v, n.theta, n.radial, geom), 0));
  ornaments.forEach(o => add(1, o, project(o.v, o.theta, o.radial * 1.02, geom), 0.28));
  lights.forEach(l => add(2, l, project(l.v, l.theta, l.radial, geom), 0.22));
  for (let i = 0; i < 420; i++) {
    const q = i / 419;
    const v = 0.12 + q * 0.83 + Math.abs(Math.sin(q * 38)) * 0.022;
    add(3, i, project(v, q * 4.5 * TAU, 1.02, geom), 0.25);
  }
  items.sort((a, b) => a.key - b.key);
  for (const { kind, o, p } of items) {
    const front = p.z >= 0;
    if (kind === 0) drawBough(o, p, geom);
    else if (p.z < -0.45) continue;
    else if (kind === 1) drawBauble(o, p, scale);
    else if (kind === 3) {
      ctx.fillStyle = front ? (o % 2 ? '#f6cf6a' : '#fff0bd') : '#8a6a2c';
      ctx.beginPath();
      ctx.arc(p.x, p.y, 2.1 * scale, 0, TAU);
      ctx.fill();
    } else {
      const tw = 0.45 + 0.55 * (0.5 + 0.5 * Math.sin(time * o.speed + o.phase));
      const rgb = palette[o.colorIdx % palette.length];
      const R = o.size * scale * 4.2;
      ctx.globalCompositeOperation = 'screen';
      const halo = ctx.createRadialGradient(p.x, p.y, 0, p.x, p.y, R);
      halo.addColorStop(0, `rgba(${rgb},${0.9 * tw})`);
      halo.addColorStop(0.3, `rgba(${rgb},${0.3 * tw})`);
      halo.addColorStop(1, `rgba(${rgb},0)`);
      ctx.fillStyle = halo;
      ctx.beginPath(); ctx.arc(p.x, p.y, R, 0, TAU); ctx.fill();
      ctx.fillStyle = `rgba(255,255,240,${tw})`;
      ctx.beginPath(); ctx.arc(p.x, p.y, o.size * scale * 0.6, 0, TAU); ctx.fill();
      ctx.globalCompositeOperation = 'source-over';
    }
  }
}
function drawBauble(o, p, scale) {
  const r = o.size * scale * (1 + (p.z + 1) * 0.18);
  const g = ctx.createRadialGradient(p.x - r * 0.35, p.y - r * 0.35, r * 0.08, p.x, p.y, r);
  g.addColorStop(0, '#fff');
  g.addColorStop(0.18, o.palette.light);
  g.addColorStop(0.55, o.palette.base);
  g.addColorStop(1, o.palette.dark);
  ctx.fillStyle = '#d8b45a';
  ctx.fillRect(p.x - r * 0.25, p.y - r * 1.35, r * 0.5, r * 0.45);
  ctx.fillStyle = g;
  ctx.beginPath(); ctx.arc(p.x, p.y, r, 0, TAU); ctx.fill();
  ctx.strokeStyle = 'rgba(255,225,160,0.45)';
  ctx.lineWidth = Math.max(0.6, scale);
  ctx.beginPath(); ctx.arc(p.x, p.y, r * 0.78, 0.35, 2.3); ctx.stroke();
}
function oval(x, y, rx, ry, fill) { ctx.fillStyle = fill; ctx.beginPath(); ctx.ellipse(x,y,rx,ry,0,0,TAU); ctx.fill(); }
function glow(x, y, r, stops) {
  const g = ctx.createRadialGradient(x,y,0,x,y,r);
  stops.forEach((c, i) => g.addColorStop(i/(stops.length-1), c));
  return g;
}
function scene(geom, t) {
  const {cx, base, maxR, scale:s} = geom, R = Math.max(w,h);
  ctx.fillStyle = glow(w/2, h*.5, R*.8, ['#2a2450','#131838','#04060f']); ctx.fillRect(0,0,w,h);
  ctx.save(); ctx.globalCompositeOperation = 'screen';
  [['70,255,190',.2,0],['110,150,255',.27,2],['210,110,255',.34,4]].forEach(([c,y,f]) => {
    for (let x = 0; x <= w; x += 9) {
      const yy = h*y + Math.sin(x*.008+t*.0004+f)*h*.05 + Math.sin(x*.021-t*.0003)*h*.02;
      const g = ctx.createLinearGradient(0, yy-h*.11, 0, yy+h*.04);
      g.addColorStop(0, `rgba(${c},0)`); g.addColorStop(.75, `rgba(${c},${.07+.04*Math.sin(x*.03+t*.001+f)})`); g.addColorStop(1, `rgba(${c},0)`);
      ctx.fillStyle = g; ctx.fillRect(x, yy-h*.11, 9, h*.15);
    }
  });
  ctx.restore();
  stars.forEach(p => { ctx.globalAlpha = .55+.4*Math.sin(t*p.s+p.f); oval(p.x*w, p.y*h, p.r, p.r, '#fff9e8'); });
  ctx.globalAlpha = 1;
  const q = (t % 6000) / 900;
  if (q < 1) {
    const x = w*(.05+q*.4), y = h*(.08+q*.16), g = ctx.createLinearGradient(x-90, y-36, x, y);
    g.addColorStop(0,'rgba(255,255,255,0)'); g.addColorStop(1,`rgba(255,255,255,${1-q})`);
    ctx.strokeStyle = g; ctx.lineWidth = 2; ctx.beginPath(); ctx.moveTo(x-90,y-36); ctx.lineTo(x,y); ctx.stroke();
  }
  const mx = w*.84, my = h*.21, mr = Math.max(14, 26*s);
  oval(mx, my, mr*3.5, mr*3.5, glow(mx, my, mr*3.5, ['rgba(255,240,200,.35)','rgba(255,240,200,0)']));
  ctx.fillStyle = '#fff3cf'; ctx.beginPath();
  ctx.arc(mx, my, mr, -Math.PI/2, Math.PI/2);
  ctx.bezierCurveTo(mx+mr*.6, my+mr*.6, mx+mr*.6, my-mr*.6, mx, my-mr); ctx.fill();
  [[.69,'#182344',.5],[.74,'#22305a',2.6]].forEach(([y,color,f], layer) => {
    const hill = x => h*y + Math.sin(x/w*7+f)*h*.025;
    ctx.fillStyle = color; ctx.beginPath(); ctx.moveTo(0,h);
    for (let x = 0; x <= w+10; x += 10) ctx.lineTo(x, hill(x));
    ctx.lineTo(w,h); ctx.fill();
    ctx.fillStyle = layer ? '#0d1a33' : '#10193a';
    for (let i = 0, x = 6; x < w; i++, x += 17+(i*13)%23) {
      const th = (20+(i*29)%34)*s*(layer ? 1.2 : .8), y0 = hill(x)+4;
      for (let k = 0; k < 3; k++) {
        ctx.beginPath(); ctx.moveTo(x, y0-th+k*th*.22); ctx.lineTo(x-th*(.16+k*.06), y0-th*.45+k*th*.22);
        ctx.lineTo(x+th*(.16+k*.06), y0-th*.45+k*th*.22); ctx.fill();
      }
    }
  });
  const g = ctx.createLinearGradient(0, base-10, 0, h);
  g.addColorStop(0,'#cbd9f5'); g.addColorStop(.35,'#6f86bb'); g.addColorStop(1,'#1b2547');
  ctx.fillStyle = g; ctx.beginPath(); ctx.moveTo(0,h); ctx.lineTo(0,base+28*s);
  ctx.quadraticCurveTo(cx, base-22*s, w, base+28*s); ctx.lineTo(w,h); ctx.fill();
  oval(cx, base+18*s, maxR*1.7, 44*s, 'rgba(255,196,100,.22)');
  oval(cx, base+16*s, maxR*.92, 16*s, 'rgba(10,15,40,.45)');
  const seedGlow = ctx.createRadialGradient(cx, base+5*s, 1, cx, base+5*s, 48*s);
  seedGlow.addColorStop(0, 'rgba(255,224,145,.24)');
  seedGlow.addColorStop(1, 'rgba(255,224,145,0)');
  ctx.fillStyle = seedGlow;
  ctx.beginPath();
  ctx.ellipse(cx, base+5*s, 48*s, 17*s, 0, 0, TAU);
  ctx.fill();
  for (let i = 0; i < 70; i++) {
    ctx.globalAlpha = Math.max(0, Math.sin(t*.003+i*2.3));
    oval((i*137.5)%w, base+14*s+(i*53)%Math.max(1,h-base-14*s), 1.3, 1.3, '#fff');
  }
  ctx.globalAlpha = 1;
  ctx.fillStyle = '#3b2114'; ctx.fillRect(cx-11*s, base-14*s, 22*s, 34*s);
}
function star(geom, t) {
  const s = geom.scale, x = geom.cx, y = geom.top-2*s, k = 1+.08*Math.sin(t*.004);
  ctx.save(); ctx.translate(x,y); ctx.globalCompositeOperation = 'screen';
  oval(0, 0, 70*s*k, 70*s*k, glow(0,0,70*s*k, ['rgba(255,248,205,.95)','rgba(255,190,70,.28)','rgba(255,140,20,0)']));
  ctx.rotate(t*.0003);
  for (let i = 0; i < 8; i++) { ctx.rotate(TAU/8); oval(0, 0, (i%2 ? 46 : 75)*s*k, 1.3*s, 'rgba(255,230,160,.45)'); }
  ctx.restore();
  for (let i = 0; i < 24; i++) {
    const a = i*2.4+t*.0012, d = (26+(i*11)%32)*s;
    ctx.globalAlpha = .5+.5*Math.sin(t*.005+i);
    oval(x+Math.cos(a)*d, y+Math.sin(a)*d, 1.6*s, 1.6*s, '#ffeeb0');
  }
  ctx.globalAlpha = 1;
  for (let i = 0; i < 10; i++) {
    const a = i*Math.PI/5-Math.PI/2, b = a+Math.PI/5, r = (i%2 ? 10 : 25)*s*k, r2 = (i%2 ? 25 : 10)*s*k;
    ctx.fillStyle = i%2 ? '#e8a127' : '#fff0a8';
    ctx.beginPath(); ctx.moveTo(x,y); ctx.lineTo(x+Math.cos(a)*r, y+Math.sin(a)*r); ctx.lineTo(x+Math.cos(b)*r2, y+Math.sin(b)*r2); ctx.fill();
  }
}
function gifts(geom) {
  const {cx, base, maxR, scale:s} = geom;
  [[-.78,.3,42,34,'#c2182b','#ffd66b'],[-.4,.9,36,28,'#1d6590','#fff0c4'],[.4,.8,48,36,'#d9981f','#b0122a'],[.82,.25,36,30,'#237a52','#ff6b60'],[0,1.3,32,24,'#97306a','#ffdc80']]
  .forEach(([ox,oz,bw,bh,box,rib]) => {
    const x = cx+ox*maxR, y = base+(14+oz*16)*s; bw *= s; bh *= s;
    const d = bw*.22, l = x-bw/2, top = y-bh;
    const poly = (color, pts) => { ctx.fillStyle = color; ctx.beginPath(); pts.forEach(p => ctx.lineTo(...p)); ctx.fill(); };
    oval(x+d/2, y+2*s, bw*.75, 6*s, 'rgba(10,15,40,.45)');
    poly(box, [[l,top],[l+bw,top],[l+bw,y],[l,y]]);
    poly(box, [[l+bw,top],[l+bw+d,top-d],[l+bw+d,y-d],[l+bw,y]]);
    poly('rgba(0,0,0,.35)', [[l+bw,top],[l+bw+d,top-d],[l+bw+d,y-d],[l+bw,y]]);
    poly(box, [[l,top],[l+d,top-d],[l+bw+d,top-d],[l+bw,top]]);
    poly('rgba(255,255,255,.28)', [[l,top],[l+d,top-d],[l+bw+d,top-d],[l+bw,top]]);
    ctx.fillStyle = rib; ctx.fillRect(x-bw*.09, top, bw*.18, bh);
    poly(rib, [[x-bw*.09,top],[x-bw*.09+d,top-d],[x+bw*.09+d,top-d],[x+bw*.09,top]]);
    ctx.strokeStyle = rib; ctx.lineWidth = 3*s;
    [-1,1].forEach(n => { ctx.beginPath(); ctx.ellipse(x+d/2+n*7*s, top-d/2-5*s, 8*s, 4.5*s, n*.5, 0, TAU); ctx.stroke(); });
    oval(x+d/2, top-d/2-2*s, 3.5*s, 3.5*s, rib);
  });
}
function flake(p) {
  if (p.r < 2) return oval(p.x, p.y, p.r, p.r, '#fff');
  ctx.strokeStyle = '#fff'; ctx.lineWidth = .9; ctx.beginPath();
  for (let i = 0; i < 6; i++) { const a = i*TAU/6+clock*.0006+p.f; ctx.moveTo(p.x,p.y); ctx.lineTo(p.x+Math.cos(a)*p.r*2.4, p.y+Math.sin(a)*p.r*2.4); }
  ctx.stroke();
}
function fireworks(t) {
  ctx.save(); ctx.globalCompositeOperation = 'screen';
  for (let n = 0; n < 3; n++) {
    const T = t + n*1100, q = (T % 3300)/1500, id = Math.floor(T/3300)*3+n;
    if (q > 1) continue;
    const x = w*(.08+((id*.377)%1)*.84), y = h*(.16+((id*.213)%1)*.24);
    const R = Math.min(w,h)*.13*(1-Math.pow(1-q,3)), c = ['255,120,130','255,215,110','120,220,255','200,150,255','120,255,180'][id%5];
    for (let i = 0; i < 36; i++) {
      const a = i*TAU/36, r = R*(i%2 ? .65 : 1);
      oval(x+Math.cos(a)*r, y+Math.sin(a)*r+q*q*30, 1.8, 1.8, `rgba(${c},${1-q})`);
    }
  }
  ctx.restore();
}
function cabin(t) {
  const k = Math.min(w/600, h/750, 1.3), x = Math.max(48*k, w*.12), y = h*.74;
  const poly = (color, pts) => { ctx.fillStyle = color; ctx.beginPath(); pts.forEach(p => ctx.lineTo(x+p[0]*k, y+p[1]*k)); ctx.fill(); };
  for (let i = 0; i < 6; i++) { const q = (t*.00025+i/6)%1; oval(x+(22+q*26+Math.sin(q*9)*5)*k, y-(78+q*70)*k, (4+q*11)*k, (4+q*11)*k, `rgba(210,220,245,${.3*(1-q)})`); }
  poly('#4a2c22', [[14,-76],[28,-76],[28,-45],[14,-45]]);
  poly('#5b3527', [[-38,-42],[38,-42],[38,0],[-38,0]]);
  poly('#eaf2ff', [[-50,-38],[0,-82],[50,-38],[42,-34],[0,-68],[-42,-34]]);
  poly('#6d3f2d', [[-42,-36],[0,-70],[42,-36]]);
  [-24,24].forEach(dx => {
    oval(x+dx*k, y-22*k, 24*k, 24*k, glow(x+dx*k, y-22*k, 24*k, ['rgba(255,200,90,.55)','rgba(255,200,90,0)']));
    poly('#ffd574', [[dx-8,-30],[dx+8,-30],[dx+8,-14],[dx-8,-14]]);
    poly('#5b3527', [[dx-1,-30],[dx+1,-30],[dx+1,-14],[dx-1,-14]]);
  });
  poly('#2d1a12', [[-7,-24],[7,-24],[7,0],[-7,0]]);
}
function snowman(t) {
  const k = Math.min(w/600, h/750, 1.3), x = w-Math.max(40*k, w*.11), y = h*.78;
  const ball = (dy, r) => oval(x, y-dy*k, r*k, r*k, glow(x, y-dy*k, r*k, ['#ffffff','#eef4ff','#aebfe6']));
  oval(x, y, 36*k, 7*k, 'rgba(10,15,40,.35)');
  ball(24,28); ball(62,20); ball(90,14);
  ctx.strokeStyle = '#4a2c1c'; ctx.lineWidth = 3*k; ctx.lineCap = 'round';
  ctx.beginPath(); ctx.moveTo(x-17*k, y-65*k); ctx.lineTo(x-38*k, y-(84+Math.sin(t*.005)*8)*k);
  ctx.moveTo(x+17*k, y-65*k); ctx.lineTo(x+35*k, y-56*k); ctx.stroke();
  ctx.fillStyle = '#c4182f'; ctx.fillRect(x-15*k, y-80*k, 30*k, 7*k); ctx.fillRect(x+4*k, y-78*k, 8*k, 24*k);
  ctx.fillRect(x-13*k, y-112*k, 26*k, 13*k); oval(x, y-115*k, 6*k, 6*k, '#fff');
  [-5,5].forEach(dx => oval(x+dx*k, y-93*k, 2*k, 2*k, '#111'));
  ctx.fillStyle = '#ff8a1f'; ctx.beginPath(); ctx.moveTo(x, y-90*k); ctx.lineTo(x+17*k, y-86*k); ctx.lineTo(x, y-85*k); ctx.fill();
  [56,66].forEach(dy => oval(x, y-dy*k, 2.2*k, 2.2*k, '#222'));
}
function garland(t) {
  const spans = Math.max(2, Math.round(w/220)), sw = w/spans, c = THEMES[themeIndex].colors;
  for (let n = 0; n < spans; n++) {
    ctx.strokeStyle = '#1d4a36'; ctx.lineWidth = 2;
    ctx.beginPath(); ctx.moveTo(n*sw, 0); ctx.quadraticCurveTo((n+.5)*sw, 40, (n+1)*sw, 0); ctx.stroke();
    for (let i = 1; i < 8; i++) {
      const q = i/8, x = (n+q)*sw, y = 80*q*(1-q)+5, rgb = c[(n*7+i)%c.length], a = .65+.35*Math.sin(t*.004+i+n*3);
      oval(x, y, 11, 11, glow(x, y, 11, [`rgba(${rgb},${a*.7})`, `rgba(${rgb},0)`]));
      oval(x, y, 2.8, 4, `rgba(${rgb},1)`);
    }
  }
}
function frame(now) {
  const dt = Math.min(40, now-(last||now)); last = now;
  if (running) { clock += dt; if (!drag) { if (spinning) angle += dt*.00032; angle += velocity*dt; velocity *= .94; } }
  const scale = Math.min(w/520, h/710);
  const base = h*.76;
  const fullTop = h*.2;
  const fullTreeH = h*.56;
  const fullMaxR = Math.min(w*.36, 185*scale);
  const growRaw = Math.min(1, Math.max(0, clock / 7200));
  const growth = growRaw * growRaw * (3 - 2 * growRaw);
  const treeGeom = {cx:w/2, top:base - (base-fullTop)*growth, treeH:fullTreeH*growth, base, maxR:fullMaxR*growth, scale, rot:angle};
  const geom = {cx:w/2, top:fullTop, treeH:fullTreeH, base, maxR:fullMaxR, scale, rot:angle};
  scene(geom, clock);
  fireworks(clock);
  cabin(clock);
  if (growth > 0.001) drawTree(treeGeom, clock);
  if (growth > 0.82) {
    ctx.save();
    ctx.globalAlpha = Math.min(1, (growth-0.82)/0.18);
    star(treeGeom, clock);
    ctx.restore();
  }
  gifts(geom);
  snowman(clock);
  garland(clock);
  if (snowOn) snow.forEach(p => {
    if (running) { p.y += p.s*dt/1000; p.x += Math.sin(clock*.001+p.f)*dt*.012; if (p.y > h+8) { p.y = -8; p.x = rand(0,w); } }
    ctx.globalAlpha = p.a; flake(p);
  });
  ctx.globalAlpha = 1;
  requestAnimationFrame(frame);
}
function ui() {
  $('pauseBtn').textContent = running ? 'Ⅱ Түр зогсоох' : '▶ Үргэлжлүүлэх';
  $('spinBtn').textContent = spinning ? '⟳ Эргүүлэх' : '⟳ Зогссон';
  $('snowBtn').textContent = snowOn ? '❄ Цас: асаалттай' : '❄ Цас: унтраалттай';
  $('themeBtn').textContent = THEMES[themeIndex].label;
}
$('pauseBtn').onclick = () => {
  running = !running;
  ui();
  if (running) startMusic();
  else stopMusic();
};
$('spinBtn').onclick = () => { spinning = !spinning; ui(); };
$('snowBtn').onclick = () => { snowOn = !snowOn; ui(); };
$('themeBtn').onclick = () => { themeIndex = (themeIndex+1)%3; ui(); };

// === Зөөлөн хонх + аккордтой шинэ жилийн ая (MP3 шаардахгүй) ===
const SONG = [
  // [мелоди_Hz, урт_сек, аккорд_Hz_эсвэл_null]
  [659.25,.28,[261.63,329.63,392.00]], [659.25,.28,null], [659.25,.56,null],
  [659.25,.28,[261.63,329.63,392.00]], [659.25,.28,null], [659.25,.56,null],
  [659.25,.28,[261.63,329.63,392.00]], [783.99,.28,null], [523.25,.38,[261.63,329.63,392.00]], [587.33,.18,null], [659.25,.85,null],
  [698.46,.28,[293.66,349.23,440.00]], [698.46,.28,null], [698.46,.36,null], [698.46,.2,null],
  [698.46,.28,[261.63,329.63,392.00]], [659.25,.28,null], [659.25,.28,null], [659.25,.14,null], [659.25,.14,null],
  [659.25,.28,[196.00,293.66,392.00]], [587.33,.28,null], [587.33,.28,null], [659.25,.28,null], [587.33,.56,null], [783.99,.56,[196.00,246.94,392.00]]
];
let actx = null, masterGain = null, musicTimer = null, step = 0, musicActive = false;

function tone(freq, start, dur, vol, type = 'sine') {
  const osc = actx.createOscillator();
  const g = actx.createGain();
  osc.type = type;
  osc.frequency.setValueAtTime(freq, start);
  g.gain.setValueAtTime(0.0001, start);
  g.gain.linearRampToValueAtTime(vol, start + 0.018);
  g.gain.exponentialRampToValueAtTime(0.0001, start + dur);
  osc.connect(g);
  g.connect(masterGain);
  osc.start(start);
  osc.stop(start + dur + 0.03);
}

function tickSong() {
  if (!musicActive || !running || !actx) return;
  const [mel, dur, chord] = SONG[step % SONG.length];
  const now = actx.currentTime + 0.02;
  tone(mel, now, dur * 1.15, 0.14, 'triangle');
  tone(mel * 2, now, dur * 0.45, 0.025, 'sine'); // зөөлөн хонхны гялалзалт
  if (chord) chord.forEach(f => tone(f, now, dur * 2.2, 0.045, 'sine'));
  step++;
  musicTimer = setTimeout(tickSong, dur * 1000);
}

function startMusic() {
  const Ctx = window.AudioContext || window.webkitAudioContext;
  if (!Ctx) return;
  if (!actx) {
    actx = new Ctx();
    masterGain = actx.createGain();
    masterGain.gain.value = 0.7;
    masterGain.connect(actx.destination);
  }
  if (actx.state === 'suspended') actx.resume().catch(() => {});
  musicActive = true;
  clearTimeout(musicTimer);
  tickSong();
}

function stopMusic() {
  musicActive = false;
  clearTimeout(musicTimer);
}

startMusic();
addEventListener('pointerdown', () => { if (running) startMusic(); }, { once: true });

canvas.onpointerdown = e => { drag = true; lastX = e.clientX; moved = velocity = 0; canvas.setPointerCapture(e.pointerId); };
canvas.onpointermove = e => { if (!drag) return; const dx = e.clientX-lastX; lastX = e.clientX; moved += Math.abs(dx); angle += dx*.008; velocity = dx*.00055; };
canvas.onpointerup = () => { drag = false; if (moved < 6) { spinning = !spinning; ui(); } };
canvas.onpointercancel = () => { drag = false; };
function resize() {
  const d = Math.min(devicePixelRatio||1, 2); w = innerWidth; h = innerHeight;
  canvas.width = w*d; canvas.height = h*d; ctx.setTransform(d,0,0,d,0,0); build();
}
addEventListener('resize', resize); resize(); ui(); requestAnimationFrame(frame);
})();
</script></body></html>
