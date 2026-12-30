<!DOCTYPE html>
<html lang="ko">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1,maximum-scale=1,user-scalable=no,viewport-fit=cover">
<meta name="apple-mobile-web-app-capable" content="yes">
<title>3인 배틀 아레나</title>
<style>
  *{box-sizing:border-box;margin:0;padding:0;-webkit-tap-highlight-color:transparent}
  html,body{width:100%;height:100%;overflow:hidden;background:#0b0f17;font-family:-apple-system,BlinkMacSystemFont,'Segoe UI',Roboto,sans-serif;color:#e8eefc;touch-action:none;user-select:none;-webkit-user-select:none}
  #c{position:fixed;inset:0;display:block;touch-action:none}
  #lobby{position:fixed;inset:0;display:flex;flex-direction:column;align-items:center;justify-content:center;gap:14px;padding:24px;background:radial-gradient(circle at 50% 30%,#16233a,#0b0f17 70%);z-index:10;text-align:center}
  #lobby h1{font-size:24px;letter-spacing:1px}
  button{font:inherit;border:0;border-radius:12px;padding:14px 22px;background:#2b6cf6;color:#fff;font-weight:700;font-size:16px;cursor:pointer;min-width:180px}
  button:active{transform:scale(.97)}
  button.ghost{background:#1c2740;color:#9fb3d9}
  button:disabled{opacity:.45}
  input{font:inherit;font-size:20px;text-align:center;letter-spacing:6px;text-transform:uppercase;border-radius:12px;border:1px solid #2a3a5c;background:#0f1726;color:#e8eefc;padding:12px;width:200px;outline:none}
  #status{font-size:13px;color:#8ba3cc;min-height:18px}
  .hidden{display:none!important}
  #hud{position:fixed;inset:0;z-index:5;pointer-events:none;touch-action:none}
  #topbar{position:absolute;top:calc(env(safe-area-inset-top,0px) + 8px);left:0;right:0;display:flex;justify-content:space-between;padding:0 12px;font-size:12px;color:#9fb3d9;text-shadow:0 1px 3px #000}
  #topbar b{color:#ffd166;letter-spacing:1px}
  #joyBase{position:absolute;width:120px;height:120px;border-radius:50%;border:2px solid rgba(120,170,255,.35);background:rgba(40,70,120,.15);left:24px;bottom:calc(env(safe-area-inset-bottom,0px) + 24px);display:none;pointer-events:none}
  #joyKnob{position:absolute;width:52px;height:52px;border-radius:50%;background:rgba(120,170,255,.65);left:34px;top:34px;box-shadow:0 0 12px rgba(90,150,255,.6)}
  #btnFire{position:absolute;right:24px;bottom:calc(env(safe-area-inset-bottom,0px) + 24px);width:96px;height:96px;border-radius:50%;background:rgba(255,90,90,.28);border:2px solid rgba(255,120,120,.6);color:#fff;font-weight:800;font-size:15px;display:none;min-width:0;padding:0;pointer-events:none}
  #hint{position:absolute;bottom:calc(env(safe-area-inset-bottom,0px) + 8px);left:0;right:0;text-align:center;font-size:11px;color:#5d7397}
  #pickOverlay{position:fixed;inset:0;background:rgba(5,10,20,.9);z-index:30;display:flex;align-items:center;justify-content:center;padding:24px;touch-action:auto}
  #pickBox{background:#101a2b;border:2px solid #2b6cf6;border-radius:16px;padding:24px;max-width:420px;width:100%;text-align:center}
  #pickTitle{font-size:18px;margin-bottom:16px;color:#ffd166;font-weight:700;line-height:1.4}
  #pickBtns{display:flex;flex-direction:column;gap:8px}
  .pick-btn{display:block;width:100%;margin:0;padding:14px;background:#1c2740;border:1px solid #2a3a5c;border-radius:12px;text-align:left;color:#e8eefc;cursor:pointer;min-width:0}
  .pick-btn b{display:block;font-size:15px;margin-bottom:4px;color:#fff}
  .pick-btn span{font-size:12px;color:#9fb3d9}
  .pick-btn:active{background:#2b6cf6}
</style>
</head>
<body>
<canvas id="c"></canvas>

<div id="lobby">
  <h1>⚔️ 3인 배틀 아레나</h1>
  <button id="btnCreate">방 만들기</button>
  <input id="codeInput" placeholder="코드" maxlength="5" inputmode="text" autocomplete="off" autocapitalize="characters">
  <button id="btnJoin" class="ghost">코드로 참가</button>
  <div id="status">최대 3명 · 가로 화면 권장</div>
</div>

<div id="hud" class="hidden">
  <div id="topbar">
    <span>방 코드 <b id="hudCode">-----</b></span>
    <span id="hudStats">HP 100 · 킬 0</span>
  </div>
  <div id="joyBase"><div id="joyKnob"></div></div>
  <div id="btnFire">발사</div>
  <div id="hint">왼쪽 드래그 = 이동 · 오른쪽 화면 터치 = 발사</div>
</div>

<div id="pickOverlay" class="hidden">
  <div id="pickBox">
    <div id="pickTitle"></div>
    <div id="pickBtns"></div>
  </div>
</div>

<script src="https://unpkg.com/peerjs@1.5.4/dist/peerjs.min.js"></script>
<script>
(() => {
'use strict';

/* ================== 상수 ================== */
const WORLD = { w: 900, h: 900 };
const R = 20;
const SPEED = 250;
const MAX_HP = 100;
const DMG = 14;
const FIRE_CD = 0.32;
const BSPEED = 620;
const B_RAD = 6;
const RESPAWN_T = 3;
const WIN_KILLS = 10;
const COLORS = ['#ff5a5a', '#5aa8ff', '#5aff9a'];

/* 회복 아이템 */
const PICKUP_R = 16;
const HEAL_AMOUNT = 30;
const MAX_PICKUPS = 4;
const PICKUP_INTERVAL = 5;

/* 스킬 정의 */
const SKILLS = [
  { id: 'dmg',   name: '공격력 증가',   desc: '데미지 +40%',      apply: p => { p.dmgMult = (p.dmgMult || 1) * 1.4; } },
  { id: 'rate',  name: '연사 속도',     desc: '발사 간격 -30%',    apply: p => { p.fireCdMult = (p.fireCdMult || 1) * 0.7; } },
  { id: 'speed', name: '이동속도 증가', desc: '이동속도 +25%',     apply: p => { p.speedMult = (p.speedMult || 1) * 1.25; } },
  { id: 'hp',    name: '최대 체력',     desc: '최대 HP +50',       apply: p => { p.maxHp = (p.maxHp || 100) + 50; p.hp = Math.min(p.maxHp, p.hp + 50); } },
  { id: 'bspeed',name: '총알 속도',     desc: '총알 속도 +35%',    apply: p => { p.bulletSpeedMult = (p.bulletSpeedMult || 1) * 1.35; } },
  { id: 'multi', name: '멀티샷',        desc: '한 번에 2발 발사',   apply: p => { p.multishot = (p.multishot || 1) + 1; } },
  { id: 'heal',  name: '전체 회복',     desc: '즉시 풀 회복',       apply: p => { p.hp = p.maxHp || MAX_HP; } },
  { id: 'def',   name: '방어력 증가',   desc: '받는 데미지 -25%',   apply: p => { p.defMult = (p.defMult || 1) * 0.75; } },
];

/* ================== 상태 ================== */
let role = null;
let peer = null;
let conn = null;
const conns = new Map();
const players = new Map();
let myId = null;
let roomCode = null;
let bullets = [];
let pickups = [];
let nextPickupSpawn = 2;
let winner = null;

/* 스킬 픽 상태 (host) */
let pickingState = null; // { playerId, options, id }

/* UI 상태 */
let guestPickId = null;
let pickSent = false;

const view = new Map();
let viewBullets = [];
let viewPickups = [];

const joy = { active: false, id: null, ox: 0, oy: 0, dx: 0, dy: 0 };
let firePressed = false, fireTouchId = null;
const keys = {};

/* ================== 유틸 ================== */
const $ = id => document.getElementById(id);
const clamp = (v, a, b) => v < a ? a : v > b ? b : v;
const dist2 = (a, b) => { const dx = a.x - b.x, dy = a.y - b.y; return dx * dx + dy * dy; };

function makeCode() {
  const chars = 'ABCDEFGHJKLMNPQRSTUVWXYZ23456789';
  let s = '';
  for (let i = 0; i < 5; i++) s += chars[Math.floor(Math.random() * chars.length)];
  return s;
}

function spawnPos() {
  const pts = [
    { x: WORLD.w * 0.2, y: WORLD.h * 0.2 },
    { x: WORLD.w * 0.8, y: WORLD.h * 0.2 },
    { x: WORLD.w * 0.5, y: WORLD.h * 0.8 }
  ];
  return pts[Math.floor(Math.random() * pts.length)];
}

function findFreeIdx() {
  const used = new Set([...players.values()].map(p => p.idx));
  for (let i = 0; i < 3; i++) if (!used.has(i)) return i;
  return players.size;
}

function newPlayer(id, idx) {
  const sp = spawnPos();
  return {
    id, idx,
    x: sp.x, y: sp.y, angle: 0,
    hp: MAX_HP, maxHp: MAX_HP, alive: true, kills: 0, respawn: 0,
    cd: 0, color: COLORS[idx % COLORS.length],
    dmgMult: 1, fireCdMult: 1, speedMult: 1, bulletSpeedMult: 1,
    multishot: 1, defMult: 1,
    input: { mx: 0, my: 0, fire: false }
  };
}

function labelFor(playerId) {
  const p = players.get(playerId) || view.get(playerId);
  return p ? ('P' + (p.idx + 1)) : '플레이어';
}

/* ================== 캔버스 ================== */
const canvas = $('c');
const ctx = canvas.getContext('2d');
let scale = 1, offX = 0, offY = 0;

function resize() {
  const dpr = Math.min(window.devicePixelRatio || 1, 2);
  canvas.width = Math.floor(innerWidth * dpr);
  canvas.height = Math.floor(innerHeight * dpr);
  canvas.style.width = innerWidth + 'px';
  canvas.style.height = innerHeight + 'px';
  scale = Math.min(canvas.width / WORLD.w, canvas.height / WORLD.h);
  offX = (canvas.width - WORLD.w * scale) / 2;
  offY = (canvas.height - WORLD.h * scale) / 2;
}
addEventListener('resize', resize);
addEventListener('orientationchange', () => setTimeout(resize, 200));
resize();

/* ================== 입력 ================== */
function setupInput() {
  canvas.addEventListener('touchstart', e => {
    e.preventDefault();
    for (const t of e.changedTouches) {
      if (t.clientX < innerWidth * 0.5) {
        if (joy.id === null) {
          joy.id = t.identifier;
          joy.active = true;
          joy.ox = t.clientX; joy.oy = t.clientY;
          joy.dx = 0; joy.dy = 0;
          const base = $('joyBase');
          base.style.display = 'block';
          base.style.left = (t.clientX - 60) + 'px';
          base.style.top = (t.clientY - 60) + 'px';
          base.style.bottom = 'auto';
          $('joyKnob').style.left = '34px';
          $('joyKnob').style.top = '34px';
        }
      } else {
        if (fireTouchId === null) {
          fireTouchId = t.identifier;
          firePressed = true;
          $('btnFire').style.background = 'rgba(255,90,90,.55)';
        }
      }
    }
  }, { passive: false });

  canvas.addEventListener('touchmove', e => {
    e.preventDefault();
    for (const t of e.changedTouches) {
      if (t.identifier === joy.id) {
        let dx = t.clientX - joy.ox, dy = t.clientY - joy.oy;
        const len = Math.hypot(dx, dy);
        const maxLen = 50;
        if (len > maxLen) { dx = dx / len * maxLen; dy = dy / len * maxLen; }
        joy.dx = dx / maxLen; joy.dy = dy / maxLen;
        $('joyKnob').style.left = (34 + dx) + 'px';
        $('joyKnob').style.top = (34 + dy) + 'px';
      }
    }
  }, { passive: false });

  const endTouch = e => {
    e.preventDefault();
    for (const t of e.changedTouches) {
      if (t.identifier === joy.id) {
        joy.id = null; joy.active = false; joy.dx = 0; joy.dy = 0;
        $('joyBase').style.display = 'none';
      }
      if (t.identifier === fireTouchId) {
        fireTouchId = null; firePressed = false;
        $('btnFire').style.background = 'rgba(255,90,90,.28)';
      }
    }
  };
  canvas.addEventListener('touchend', endTouch, { passive: false });
  canvas.addEventListener('touchcancel', endTouch, { passive: false });

  addEventListener('mouseup', () => { if (fireTouchId === null) firePressed = false; });

  addEventListener('keydown', e => {
    keys[e.key.toLowerCase()] = true;
    if (e.key === ' ') e.preventDefault();
  });
  addEventListener('keyup', e => { keys[e.key.toLowerCase()] = false; });
}

function readLocalInput() {
  let mx = joy.dx, my = joy.dy;
  if (keys['a'] || keys['arrowleft']) mx = -1;
  if (keys['d'] || keys['arrowright']) mx = 1;
  if (keys['w'] || keys['arrowup']) my = -1;
  if (keys['s'] || keys['arrowdown']) my = 1;
  const fire = firePressed || !!keys[' '];
  return { mx, my, fire };
}

/* ================== 스킬 픽 UI ================== */
function showPickOptions(options) {
  pickSent = false;
  $('pickTitle').textContent = '스킬을 선택하세요!';
  const btns = $('pickBtns');
  btns.innerHTML = '';
  options.forEach(skillId => {
    const s = SKILLS.find(x => x.id === skillId);
    if (!s) return;
    const btn = document.createElement('button');
    btn.className = 'pick-btn';
    btn.innerHTML = '<b>' + s.name + '</b><span>' + s.desc + '</span>';
    btn.onclick = () => onPickClick(skillId);
    btns.appendChild(btn);
  });
  $('pickOverlay').classList.remove('hidden');
}

function showPickingWait(playerId) {
  pickSent = false;
  $('pickTitle').textContent = labelFor(playerId) + ' 스킬 뽑기 중...';
  $('pickBtns').innerHTML = '<div style="padding:14px;color:#9fb3d9;font-size:13px">다른 플레이어가 스킬을 고르는 동안 움직일 수 없습니다</div>';
  $('pickOverlay').classList.remove('hidden');
}

function hidePickOverlay() {
  $('pickOverlay').classList.add('hidden');
  $('pickBtns').innerHTML = '';
  pickSent = false;
}

function onPickClick(skillId) {
  if (pickSent) return;
  pickSent = true;
  if (role === 'host') {
    if (pickingState && pickingState.playerId === 'host') {
      applySkillAndContinue('host', skillId);
    }
  } else {
    if (conn && conn.open) conn.send({ t: 'pick', skill: skillId });
    $('pickBtns').innerHTML = '<div style="padding:14px;color:#9fb3d9">선택 완료! 잠시만 기다리세요...</div>';
  }
}

/* ================== 로비 / 네트워크 ================== */
function setStatus(msg) { $('status').textContent = msg; }

function enterGameUI(code) {
  $('lobby').classList.add('hidden');
  $('hud').classList.remove('hidden');
  $('hudCode').textContent = code;
  $('joyBase').style.display = 'block';
  $('btnFire').style.display = 'block';
}

function createRoom() {
  setStatus('방 생성 중...');
  $('btnCreate').disabled = true;
  const code = makeCode();

  peer = new Peer('ba-' + code, { debug: 0 });

  peer.on('open', () => {
    role = 'host';
    roomCode = code;
    myId = 'host';
    players.clear();
    players.set('host', newPlayer('host', 0));
    bullets = [];
    pickups = [];
    nextPickupSpawn = 2;
    winner = null;
    pickingState = null;
    enterGameUI(code);
    setStatus('');
    startHostLoop();
  });

  peer.on('connection', c => {
    if (players.size >= 3) { try { c.close(); } catch (e) {} return; }
    const idx = findFreeIdx();
    const p = newPlayer(c.peer, idx);
    players.set(c.peer, p);
    conns.set(c.peer, c);

    c.on('data', d => {
      if (!d) return;
      if (d.t === 'input') {
        p.input.mx = clamp(+d.mx || 0, -1, 1);
        p.input.my = clamp(+d.my || 0, -1, 1);
        p.input.fire = !!d.fire;
      } else if (d.t === 'pick') {
        if (pickingState && pickingState.playerId === c.peer) {
          applySkillAndContinue(c.peer, d.skill);
        }
      }
    });
    c.on('close', () => { players.delete(c.peer); conns.delete(c.peer); });
    c.on('error', () => { players.delete(c.peer); conns.delete(c.peer); });
  });

  peer.on('error', err => {
    if (err.type === 'unavailable-id') {
      try { peer.destroy(); } catch (e) {}
      $('btnCreate').disabled = false;
      createRoom();
    } else {
      setStatus('오류: ' + err.type);
      $('btnCreate').disabled = false;
    }
  });
}

function joinRoom() {
  const code = ($('codeInput').value || '').trim().toUpperCase();
  if (code.length !== 5) { setStatus('5자리 코드를 입력하세요'); return; }
  setStatus('접속 중...');
  $('btnJoin').disabled = true;

  peer = new Peer({ debug: 0 });
  peer.on('open', () => {
    conn = peer.connect('ba-' + code, { reliable: true, serialization: 'json' });
    conn.on('open', () => {
      role = 'guest';
      roomCode = code;
      myId = peer.id;
      view.clear();
      viewBullets = [];
      viewPickups = [];
      winner = null;
      guestPickId = null;
      enterGameUI(code);
      startGuestLoop();
    });
    conn.on('data', onGuestData);
    conn.on('close', () => setStatus('연결이 끊어졌습니다'));
    conn.on('error', () => setStatus('연결 오류'));
  });
  peer.on('error', err => {
    setStatus('접속 실패: ' + (err.type === 'peer-unavailable' ? '방을 찾을 수 없음' : err.type));
    $('btnJoin').disabled = false;
  });
}

/* ================== 스킬 적용 ================== */
function triggerSkillPick(playerId) {
  const pool = [...SKILLS];
  const options = [];
  while (options.length < 3 && pool.length) {
    const i = Math.floor(Math.random() * pool.length);
    options.push(pool[i].id);
    pool.splice(i, 1);
  }
  pickingState = {
    playerId,
    options,
    id: 'p' + Math.random().toString(36).slice(2, 10)
  };
  if (playerId === 'host') showPickOptions(options);
  else showPickingWait(playerId);
}

function applySkillAndContinue(playerId, skillId) {
  const p = players.get(playerId);
  const skill = SKILLS.find(s => s.id === skillId);
  if (p && skill) skill.apply(p);
  pickingState = null;
  hidePickOverlay();
}

/* ================== 호스트 시뮬레이션 ================== */
function hostUpdate(dt) {
  if (pickingState) return; // 전체 프리즈

  /* 회복 아이템 스폰 */
  nextPickupSpawn -= dt;
  if (nextPickupSpawn <= 0 && pickups.length < MAX_PICKUPS) {
    nextPickupSpawn = PICKUP_INTERVAL;
    pickups.push({
      id: 'k' + Math.random().toString(36).slice(2, 8),
      x: 60 + Math.random() * (WORLD.w - 120),
      y: 60 + Math.random() * (WORLD.h - 120),
      type: 'heal'
    });
  }

  /* 플레이어 업데이트 */
  for (const p of players.values()) {
    if (!p.alive) {
      p.respawn -= dt;
      if (p.respawn <= 0) {
        p.alive = true; p.hp = p.maxHp;
        const sp = spawnPos();
        p.x = sp.x; p.y = sp.y;
      }
      continue;
    }

    const inp = p.input;
    const len = Math.hypot(inp.mx, inp.my);
    if (len > 0.15) {
      const nx = inp.mx / len, ny = inp.my / len;
      p.angle = Math.atan2(ny, nx);
      const spd = SPEED * (p.speedMult || 1);
      p.x += nx * spd * dt;
      p.y += ny * spd * dt;
    }
    p.x = clamp(p.x, R, WORLD.w - R);
    p.y = clamp(p.y, R, WORLD.h - R);

    p.cd -= dt;
    if (inp.fire && p.cd <= 0 && !winner) {
      p.cd = FIRE_CD * (p.fireCdMult || 1);
      const a = p.angle;
      const bs = BSPEED * (p.bulletSpeedMult || 1);
      const shots = p.multishot || 1;
      const dmg = DMG * (p.dmgMult || 1);
      for (let i = 0; i < shots; i++) {
        const spread = shots > 1 ? (i - (shots - 1) / 2) * 0.16 : 0;
        const ang = a + spread;
        bullets.push({
          x: p.x + Math.cos(ang) * (R + 6),
          y: p.y + Math.sin(ang) * (R + 6),
          vx: Math.cos(ang) * bs,
          vy: Math.sin(ang) * bs,
          owner: p.id, life: 2.2, dmg
        });
      }
    }
  }

  /* 회복 아이템 획득 */
  for (let i = pickups.length - 1; i >= 0; i--) {
    const pk = pickups[i];
    for (const p of players.values()) {
      if (!p.alive) continue;
      const rr = (R + PICKUP_R) * (R + PICKUP_R);
      if (dist2(pk, p) < rr) {
        p.hp = Math.min(p.maxHp, p.hp + HEAL_AMOUNT);
        pickups.splice(i, 1);
        break;
      }
    }
  }

  /* 총알 업데이트 */
  for (let i = bullets.length - 1; i >= 0; i--) {
    const b = bullets[i];
    b.x += b.vx * dt; b.y += b.vy * dt; b.life -= dt;
    if (b.life <= 0 || b.x < 0 || b.x > WORLD.w || b.y < 0 || b.y > WORLD.h) {
      bullets.splice(i, 1); continue;
    }
    let hit = false;
    for (const p of players.values()) {
      if (!p.alive || p.id === b.owner) continue;
      const rr = (R + B_RAD) * (R + B_RAD);
      if (dist2(b, p) < rr) {
        p.hp -= (b.dmg || DMG) * (p.defMult || 1);
        hit = true;
        if (p.hp <= 0) {
          p.hp = 0; p.alive = false; p.respawn = RESPAWN_T;
          const killer = players.get(b.owner);
          if (killer) {
            killer.kills++;
            if (killer.kills >= WIN_KILLS && !winner) {
              winner = killer.id;
            } else if (!pickingState && !winner) {
              triggerSkillPick(killer.id);
            }
          }
        }
        break;
      }
    }
    if (hit) bullets.splice(i, 1);
  }
}

function hostStatePacket() {
  const ps = [];
  for (const p of players.values()) {
    ps.push({
      id: p.id, idx: p.idx,
      x: Math.round(p.x), y: Math.round(p.y),
      a: Math.round(p.angle * 100) / 100,
      hp: p.hp, mhp: p.maxHp, alive: p.alive, kills: p.kills,
      rs: Math.max(0, Math.round(p.respawn * 10) / 10),
      color: p.color
    });
  }
  return {
    t: 'state',
    players: ps,
    bullets: bullets.map(b => ({ x: Math.round(b.x), y: Math.round(b.y) })),
    pickups: pickups.map(pk => ({ x: Math.round(pk.x), y: Math.round(pk.y) })),
    pick: pickingState ? { playerId: pickingState.playerId, options: pickingState.options, id: pickingState.id } : null,
    win: winner
  };
}

let lastT = 0;

function startHostLoop() {
  lastT = performance.now();
  let snapAcc = 0;

  function frame(now) {
    const dt = Math.min((now - lastT) / 1000, 0.05);
    lastT = now;

    const me = players.get('host');
    if (me) me.input = readLocalInput();

    hostUpdate(dt);

    snapAcc += dt;
    if (snapAcc >= 0.05) {
      snapAcc = 0;
      const pkt = hostStatePacket();
      for (const c of conns.values()) {
        if (c.open) { try { c.send(pkt); } catch (e) {} }
      }
    }

    render(players, bullets, pickups, winner, false);
    updateHud(me);
    requestAnimationFrame(frame);
  }
  requestAnimationFrame(frame);
  setupInput();
}

/* ================== 게스트 ================== */
function onGuestData(d) {
  if (!d || d.t !== 'state') return;
  winner = d.win;

  const seen = new Set();
  for (const sp of d.players) {
    seen.add(sp.id);
    let v = view.get(sp.id);
    if (!v) {
      v = { x: sp.x, y: sp.y, a: sp.a, tx: sp.x, ty: sp.y, ta: sp.a,
            hp: sp.hp, mhp: sp.mhp, alive: sp.alive, kills: sp.kills,
            rs: sp.rs, color: sp.color, idx: sp.idx };
      view.set(sp.id, v);
    }
    v.tx = sp.x; v.ty = sp.y; v.ta = sp.a;
    v.hp = sp.hp; v.mhp = sp.mhp; v.alive = sp.alive;
    v.kills = sp.kills; v.rs = sp.rs; v.color = sp.color; v.idx = sp.idx;
  }
  for (const id of [...view.keys()]) if (!seen.has(id)) view.delete(id);

  viewBullets = d.bullets || [];
  viewPickups = d.pickups || [];

  handleGuestPick(d.pick);
}

function handleGuestPick(pick) {
  if (!pick) {
    if (guestPickId) {
      guestPickId = null;
      hidePickOverlay();
    }
    return;
  }
  if (guestPickId === pick.id) return;
  guestPickId = pick.id;
  if (pick.playerId === myId) showPickOptions(pick.options);
  else showPickingWait(pick.playerId);
}

function startGuestLoop() {
  lastT = performance.now();
  let acc = 0;

  function frame(now) {
    const dt = Math.min((now - lastT) / 1000, 0.05);
    lastT = now;

    acc += dt;
    if (acc >= 1 / 30) {
      acc = 0;
      const inp = readLocalInput();
      if (conn && conn.open) {
        try { conn.send({ t: 'input', mx: inp.mx, my: inp.my, fire: inp.fire }); } catch (e) {}
      }
    }

    const k = Math.min(1, dt * 16);
    for (const v of view.values()) {
      v.x += (v.tx - v.x) * k;
      v.y += (v.ty - v.y) * k;
      let da = v.ta - v.a;
      while (da > Math.PI) da -= Math.PI * 2;
      while (da < -Math.PI) da += Math.PI * 2;
      v.a += da * k;
    }

    render(view, viewBullets, viewPickups, winner, true);
    updateHud(view.get(myId));
    requestAnimationFrame(frame);
  }
  requestAnimationFrame(frame);
  setupInput();
}

/* ================== HUD ================== */
function updateHud(p) {
  if (!p) return;
  const hp = Math.max(0, Math.round(p.hp));
  const kills = p.kills || 0;
  const rs = (p.rs !== undefined ? p.rs : (p.respawn || 0));
  let extra = '';
  if (!p.alive && rs > 0) extra = ' · 리스폰 ' + rs.toFixed(1) + 's';
  $('hudStats').textContent = 'HP ' + hp + ' · 킬 ' + kills + extra;
}

/* ================== 렌더 ================== */
function render(playerMap, bulletArr, pickupArr, winId, isGuest) {
  ctx.setTransform(1, 0, 0, 1, 0, 0);
  ctx.fillStyle = '#0b0f17';
  ctx.fillRect(0, 0, canvas.width, canvas.height);

  ctx.setTransform(scale, 0, 0, scale, offX, offY);

  ctx.fillStyle = '#101a2b';
  ctx.fillRect(0, 0, WORLD.w, WORLD.h);

  ctx.strokeStyle = 'rgba(90,140,220,.10)';
  ctx.lineWidth = 2;
  const grid = 60;
  ctx.beginPath();
  for (let x = 0; x <= WORLD.w; x += grid) { ctx.moveTo(x, 0); ctx.lineTo(x, WORLD.h); }
  for (let y = 0; y <= WORLD.h; y += grid) { ctx.moveTo(0, y); ctx.lineTo(WORLD.w, y); }
  ctx.stroke();

  ctx.strokeStyle = '#2b6cf6';
  ctx.lineWidth = 6;
  ctx.strokeRect(3, 3, WORLD.w - 6, WORLD.h - 6);

  /* 회복 아이템 */
  const t = performance.now();
  for (const pk of pickupArr) {
    const pulse = 0.5 + 0.5 * Math.sin(t / 200 + pk.x * 0.01);
    ctx.fillStyle = 'rgba(42,255,138,' + (0.25 + pulse * 0.2) + ')';
    ctx.beginPath();
    ctx.arc(pk.x, pk.y, PICKUP_R + 8 + pulse * 4, 0, Math.PI * 2);
    ctx.fill();

    ctx.fillStyle = '#2aff8a';
    ctx.shadowBlur = 14;
    ctx.shadowColor = '#2aff8a';
    ctx.beginPath();
    ctx.arc(pk.x, pk.y, PICKUP_R, 0, Math.PI * 2);
    ctx.fill();
    ctx.shadowBlur = 0;

    ctx.fillStyle = '#ffffff';
    ctx.font = 'bold 22px sans-serif';
    ctx.textAlign = 'center';
    ctx.textBaseline = 'middle';
    ctx.fillText('+', pk.x, pk.y + 1);
    ctx.textBaseline = 'alphabetic';
  }

  /* 총알 */
  for (const b of bulletArr) {
    ctx.fillStyle = '#ffd166';
    ctx.shadowBlur = 12; ctx.shadowColor = '#ffd166';
    ctx.beginPath();
    ctx.arc(b.x, b.y, B_RAD, 0, Math.PI * 2);
    ctx.fill();
    ctx.shadowBlur = 0;
  }

  /* 플레이어 */
  for (const p of playerMap.values()) {
    if (!p.alive) {
      const rs = (p.rs !== undefined ? p.rs : p.respawn) || 0;
      if (rs > 0) {
        ctx.fillStyle = 'rgba(200,220,255,.35)';
        ctx.font = 'bold 18px sans-serif';
        ctx.textAlign = 'center';
        ctx.fillText('리스폰 ' + rs.toFixed(1) + 's', p.x, p.y - 30);
      }
      continue;
    }

    const color = p.color || '#5aa8ff';
    const isMe = p.id === myId;
    const a = (p.angle !== undefined ? p.angle : p.a) || 0;

    ctx.fillStyle = 'rgba(0,0,0,.35)';
    ctx.beginPath();
    ctx.ellipse(p.x, p.y + R * 0.7, R * 1.1, R * 0.5, 0, 0, Math.PI * 2);
    ctx.fill();

    ctx.fillStyle = color;
    ctx.beginPath();
    ctx.arc(p.x, p.y, R, 0, Math.PI * 2);
    ctx.fill();

    if (isMe) {
      ctx.strokeStyle = '#ffffff';
      ctx.lineWidth = 3;
      ctx.stroke();
    }

    ctx.strokeStyle = '#ffffff';
    ctx.lineWidth = 5;
    ctx.lineCap = 'round';
    ctx.beginPath();
    ctx.moveTo(p.x + Math.cos(a) * (R * 0.5), p.y + Math.sin(a) * (R * 0.5));
    ctx.lineTo(p.x + Math.cos(a) * (R + 12), p.y + Math.sin(a) * (R + 12));
    ctx.stroke();

    /* 이름표 */
    ctx.fillStyle = 'rgba(255,255,255,.75)';
    ctx.font = 'bold 11px sans-serif';
    ctx.textAlign = 'center';
    ctx.fillText('P' + ((p.idx !== undefined ? p.idx : 0) + 1), p.x, p.y + R + 16);

    /* HP 바 */
    const bw = 54, bh = 7;
    const bx = p.x - bw / 2, by = p.y - R - 18;
    ctx.fillStyle = 'rgba(0,0,0,.55)';
    ctx.fillRect(bx - 1, by - 1, bw + 2, bh + 2);
    const mhp = p.maxHp || p.mhp || MAX_HP;
    const hpPct = clamp(p.hp / mhp, 0, 1);
    ctx.fillStyle = hpPct > 0.5 ? '#5aff9a' : hpPct > 0.25 ? '#ffd166' : '#ff5a5a';
    ctx.fillRect(bx, by, bw * hpPct, bh);

    /* 킬 수 */
    ctx.fillStyle = '#ffffff';
    ctx.font = 'bold 14px sans-serif';
    ctx.textAlign = 'center';
    ctx.fillText(String(p.kills || 0), p.x, by - 6);
  }

  if (winId) {
    ctx.setTransform(1, 0, 0, 1, 0, 0);
    ctx.fillStyle = 'rgba(0,0,0,.6)';
    ctx.fillRect(0, 0, canvas.width, canvas.height);
    ctx.fillStyle = '#ffd166';
    ctx.font = 'bold 42px sans-serif';
    ctx.textAlign = 'center';
    ctx.fillText('승리!', canvas.width / 2, canvas.height / 2 - 20);
    ctx.fillStyle = '#e8eefc';
    ctx.font = '18px sans-serif';
    ctx.fillText(winId === myId ? '당신이 이겼습니다 🏆' : '호스트가 새 방을 만들면 다시 시작됩니다',
      canvas.width / 2, canvas.height / 2 + 24);
  }
}

/* ================== 초기화 ================== */
ctx.setTransform(1, 0, 0, 1, 0, 0);
ctx.fillStyle = '#0b0f17';
ctx.fillRect(0, 0, canvas.width, canvas.height);

$('btnCreate').addEventListener('click', createRoom);
$('btnJoin').addEventListener('click', joinRoom);
$('codeInput').addEventListener('keydown', e => { if (e.key === 'Enter') joinRoom(); });

})();
</script>
</body>
</html>
