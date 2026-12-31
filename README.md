<!DOCTYPE html>
<html lang="ko">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1,maximum-scale=1,user-scalable=no,viewport-fit=cover">
<meta name="apple-mobile-web-app-capable" content="yes">
<title>탱크 배틀 아레나</title>
<style>
  *{box-sizing:border-box;margin:0;padding:0;-webkit-tap-highlight-color:transparent}
  html,body{width:100%;height:100%;overflow:hidden;background:#0b0f17;font-family:-apple-system,BlinkMacSystemFont,'Segoe UI',Roboto,sans-serif;color:#e8eefc;touch-action:none;user-select:none;-webkit-user-select:none;overscroll-behavior:none;-webkit-touch-callout:none}
  #c{position:fixed;inset:0;display:block;touch-action:none;-webkit-touch-callout:none}
  .screen{position:fixed;inset:0;display:flex;flex-direction:column;align-items:center;justify-content:center;gap:12px;padding:20px;background:radial-gradient(circle at 50% 30%,#16233a,#0b0f17 70%);z-index:10;text-align:center;overflow-y:auto;touch-action:auto}
  .screen h1{font-size:22px;letter-spacing:1px}
  .screen h2{font-size:20px}
  button{font:inherit;border:0;border-radius:12px;padding:12px 20px;background:#2b6cf6;color:#fff;font-weight:700;font-size:15px;cursor:pointer;min-width:170px;touch-action:manipulation}
  button:active{transform:scale(.97)}
  button.ghost{background:#1c2740;color:#9fb3d9}
  button:disabled{opacity:.45}
  input{font:inherit;font-size:18px;text-align:center;letter-spacing:5px;text-transform:uppercase;border-radius:12px;border:1px solid #2a3a5c;background:#0f1726;color:#e8eefc;padding:10px;width:180px;outline:none}
  .hidden{display:none!important}
  #status{font-size:12px;color:#8ba3cc;min-height:16px}
  #menuInfo{background:rgba(30,50,90,.4);padding:10px 18px;border-radius:10px;font-size:13px;line-height:1.6}
  #menuInfo b{color:#ffd166}
  #hud{position:fixed;inset:0;z-index:5;pointer-events:none;touch-action:none}
  #topbar{position:absolute;top:calc(env(safe-area-inset-top,0px) + 8px);left:0;right:0;display:flex;justify-content:space-between;padding:0 12px;font-size:12px;color:#9fb3d9;text-shadow:0 1px 3px #000;flex-wrap:wrap;gap:4px}
  #topbar b{color:#ffd166;letter-spacing:1px}
  #joyBase{position:absolute;width:110px;height:110px;border-radius:50%;border:2px solid rgba(120,170,255,.35);background:rgba(40,70,120,.15);left:24px;bottom:calc(env(safe-area-inset-bottom,0px) + 24px);display:none;pointer-events:none}
  #joyKnob{position:absolute;width:46px;height:46px;border-radius:50%;background:rgba(120,170,255,.65);left:32px;top:32px;box-shadow:0 0 12px rgba(90,150,255,.6)}
  #btnFire{position:absolute;right:24px;bottom:calc(env(safe-area-inset-bottom,0px) + 24px);width:90px;height:90px;border-radius:50%;background:rgba(255,90,90,.28);border:2px solid rgba(255,120,120,.6);color:#fff;font-weight:800;font-size:14px;display:none;min-width:0;padding:0;pointer-events:none}
  #hint{position:absolute;bottom:calc(env(safe-area-inset-bottom,0px) + 8px);left:0;right:0;text-align:center;font-size:11px;color:#5d7397}
  .exit-btn{position:fixed;top:calc(env(safe-area-inset-top,0px) + 8px);right:8px;padding:6px 12px;font-size:12px;background:rgba(200,60,60,.7);border-radius:8px;color:#fff;min-width:0;z-index:20;font-weight:600;touch-action:manipulation}
  #pickOverlay,#pickerOverlay{position:fixed;inset:0;background:rgba(5,10,20,.9);z-index:30;display:flex;align-items:center;justify-content:center;padding:20px;touch-action:auto}
  #pickBox,#pickerBox{background:#101a2b;border:2px solid #2b6cf6;border-radius:16px;padding:20px;max-width:420px;width:100%;text-align:center;max-height:85vh;overflow-y:auto}
  #pickTitle,#pickerTitle{font-size:17px;margin-bottom:14px;color:#ffd166;font-weight:700}
  #pickBtns,#pickerList{display:flex;flex-direction:column;gap:8px}
  .pick-btn{display:block;width:100%;margin:0;padding:12px;background:#1c2740;border:1px solid #2a3a5c;border-radius:12px;text-align:left;color:#e8eefc;cursor:pointer;min-width:0;touch-action:manipulation}
  .pick-btn b{display:block;font-size:14px;margin-bottom:3px;color:#fff}
  .pick-btn span{font-size:11px;color:#9fb3d9}
  .pick-btn:active{background:#2b6cf6}
  .slot-btn{display:flex;flex-direction:column;align-items:center;gap:4px;padding:10px;background:#1c2740;border:2px solid #2a3a5c;border-radius:12px;color:#e8eefc;cursor:pointer;min-width:0;flex:1;touch-action:manipulation}
  .slot-btn small{font-size:10px;color:#9fb3d9}
  .slot-btn b{font-size:12px}
  .slot-btn:active{background:#2b6cf6}
  #garageSlots{display:grid;grid-template-columns:1fr 1fr;gap:8px;width:100%;max-width:360px}
  #garageCanvas{background:#0a1322;border-radius:12px;border:1px solid #1a2a44}
  #garageStats{font-size:12px;color:#9fb3d9;line-height:1.7;background:rgba(30,50,90,.35);padding:10px 16px;border-radius:10px}
  #garageStats b{color:#ffd166}
  #toast{position:fixed;top:18%;left:50%;transform:translateX(-50%);background:rgba(0,0,0,.88);color:#ffd166;padding:10px 18px;border-radius:10px;font-size:13px;font-weight:600;z-index:100;opacity:0;transition:opacity .25s;pointer-events:none;white-space:nowrap;max-width:90vw;overflow:hidden;text-overflow:ellipsis}
  #toast.show{opacity:1}
</style>
</head>
<body>
<canvas id="c"></canvas>

<div id="menu" class="screen">
  <h1>⚔️ 탱크 배틀 아레나</h1>
  <div id="menuInfo">
    <div>Lv. <b id="menuLevel">1</b> · XP <span id="menuXp">0/100</span></div>
    <div>장착: <span id="menuTank">기본형</span></div>
  </div>
  <button id="btnGarage">🔧 탱크 정비</button>
  <button id="btnOffline">🎯 오프라인 훈련</button>
  <button id="btnOnline">🌐 온라인 배틀 (최대 20명)</button>
</div>

<div id="garage" class="screen hidden">
  <h2>🔧 탱크 정비</h2>
  <canvas id="garageCanvas" width="180" height="180"></canvas>
  <div id="garageSlots"></div>
  <div id="garageStats"></div>
  <button id="btnGarageBack" class="ghost">← 뒤로</button>
</div>

<div id="lobby" class="screen hidden">
  <h1>🌐 온라인 배틀</h1>
  <button id="btnCreate">방 만들기</button>
  <input id="codeInput" placeholder="코드" maxlength="5" inputmode="text" autocomplete="off" autocapitalize="characters">
  <button id="btnJoin" class="ghost">코드로 참가</button>
  <div id="status">최대 20명 · 장착 탱크로 출전</div>
  <button id="btnLobbyBack" class="ghost">← 뒤로</button>
</div>

<div id="hud" class="hidden">
  <div id="topbar">
    <span>방 코드 <b id="hudCode">-----</b></span>
    <span id="hudStats">HP 100 · 킬 0</span>
  </div>
  <div id="joyBase"><div id="joyKnob"></div></div>
  <div id="btnFire">발사</div>
  <div id="hint">왼쪽 드래그 = 이동 · 오른쪽 터치 = 발사</div>
</div>

<button id="btnExit" class="exit-btn hidden">나가기</button>

<div id="pickOverlay" class="hidden">
  <div id="pickBox">
    <div id="pickTitle"></div>
    <div id="pickBtns"></div>
  </div>
</div>

<div id="pickerOverlay" class="hidden">
  <div id="pickerBox">
    <div id="pickerTitle"></div>
    <div id="pickerList"></div>
    <button id="btnPickerClose" class="ghost" style="margin-top:12px">닫기</button>
  </div>
</div>

<div id="toast"></div>

<script src="https://unpkg.com/peerjs@1.5.4/dist/peerjs.min.js"></script>
<script>
(() => {
'use strict';

/* ================== 상수 ================== */
const WORLD = { w: 2000, h: 2000 };
const MAX_PLAYERS = 20;
const R = 20;
const SPEED = 250;
const MAX_HP = 100;
const DMG = 14;
const FIRE_CD = 0.32;
const BSPEED = 620;
const B_RAD = 6;
const RESPAWN_T = 2.5;
const WIN_KILLS = 20;
const PICKUP_R = 16;
const HEAL_AMOUNT = 30;
const MAX_PICKUPS = 6;
const PICKUP_INTERVAL = 5;
const COLORS = Array.from({length: 20}, (_, i) => 'hsl(' + ((i * 18) % 360) + ',70%,60%)');

/* ================== 부품 DB ================== */
const PARTS = {
  basic_cannon:    { name: '기본 포',     type: 'weapon',  rarity: 'common',    stats: {}, desc: '표준 주포' },
  machinegun:      { name: '머신건',      type: 'weapon',  rarity: 'common',    stats: { dmgMult: 0.65, fireCdMult: 0.45 }, desc: '빠른 연사' },
  heavy_cannon:    { name: '중화포',      type: 'weapon',  rarity: 'rare',      stats: { dmgMult: 1.7, fireCdMult: 1.6 }, desc: '강력한 한 방' },
  shotgun:         { name: '샷건',        type: 'weapon',  rarity: 'rare',      stats: { dmgMult: 0.7, fireCdMult: 1.2, multishot: 3 }, desc: '3발 산탄' },
  sniper:          { name: '스나이퍼',    type: 'weapon',  rarity: 'epic',      stats: { dmgMult: 2.5, fireCdMult: 2.0, bspeedMult: 1.6 }, desc: '초장거리 저격' },
  plasma:          { name: '플라즈마',    type: 'weapon',  rarity: 'epic',      stats: { dmgMult: 1.4, fireCdMult: 0.8, bspeedMult: 1.2 }, desc: '고위력 연사' },
  railgun:         { name: '레일건',      type: 'weapon',  rarity: 'legendary', stats: { dmgMult: 3.0, fireCdMult: 2.5, bspeedMult: 2.0, pierce: true }, desc: '관통 저격' },
  light_armor:     { name: '경장갑',      type: 'armor',   rarity: 'common',    stats: { maxHpAdd: 20 }, desc: '+20 HP' },
  medium_armor:    { name: '중장갑',      type: 'armor',   rarity: 'common',    stats: { maxHpAdd: 50, speedMult: 0.9 }, desc: '+50 HP, 속도 -10%' },
  heavy_armor:     { name: '중화갑',      type: 'armor',   rarity: 'rare',      stats: { maxHpAdd: 100, speedMult: 0.8, defMult: 0.85 }, desc: '+100 HP, 방어 +15%' },
  shield:          { name: '에너지 실드', type: 'armor',   rarity: 'epic',      stats: { maxHpAdd: 60, defMult: 0.75 }, desc: '+60 HP, 방어 +25%' },
  titan:           { name: '타이탄 장갑', type: 'armor',   rarity: 'legendary', stats: { maxHpAdd: 180, speedMult: 0.7, defMult: 0.7 }, desc: '+180 HP, 방어 +30%' },
  basic_engine:    { name: '기본 엔진',   type: 'engine',  rarity: 'common',    stats: {}, desc: '표준' },
  fast_engine:     { name: '고속 엔진',   type: 'engine',  rarity: 'common',    stats: { speedMult: 1.2 }, desc: '속도 +20%' },
  turbo_engine:    { name: '터보 엔진',   type: 'engine',  rarity: 'rare',      stats: { speedMult: 1.5, maxHpAdd: -10 }, desc: '속도 +50%, HP -10' },
  offroad:         { name: '오프로드',    type: 'engine',  rarity: 'rare',      stats: { speedMult: 1.25, maxHpAdd: 20 }, desc: '속도 +25%, HP +20' },
  quantum:         { name: '양자 엔진',   type: 'engine',  rarity: 'legendary', stats: { speedMult: 1.8, fireCdMult: 0.85 }, desc: '속도 +80%, 연사 +15%' },
  standard_chassis:{ name: '표준 섀시',   type: 'chassis', rarity: 'common',    stats: {}, desc: '기본' },
  light_chassis:   { name: '경량 섀시',   type: 'chassis', rarity: 'common',    stats: { speedMult: 1.15, radiusMult: 0.85, maxHpAdd: -10 }, desc: '작은 피격 판정' },
  heavy_chassis:   { name: '중장 섀시',   type: 'chassis', rarity: 'common',    stats: { maxHpAdd: 30, speedMult: 0.9, radiusMult: 1.2 }, desc: '큰 피격 판정, HP +30' },
  spider_chassis:  { name: '스파이더',    type: 'chassis', rarity: 'rare',      stats: { speedMult: 1.1, fireCdMult: 0.9 }, desc: '연사 +10%, 속도 +10%' },
  hover_chassis:   { name: '호버 섀시',   type: 'chassis', rarity: 'epic',      stats: { speedMult: 1.25, defMult: 0.9, radiusMult: 0.95 }, desc: '속도 +25%, 방어 +10%' },
};

const SKILLS = [
  { id: 'dmg',   name: '공격력 증가',   desc: '데미지 +40%',    apply: p => { p.dmgMult = (p.dmgMult || 1) * 1.4; } },
  { id: 'rate',  name: '연사 속도',     desc: '발사 간격 -30%', apply: p => { p.fireCdMult = (p.fireCdMult || 1) * 0.7; } },
  { id: 'speed', name: '이동속도 증가', desc: '이동속도 +25%',  apply: p => { p.speed = (p.speed || SPEED) * 1.25; } },
  { id: 'hp',    name: '최대 체력',     desc: '최대 HP +50',    apply: p => { p.maxHp = (p.maxHp || 100) + 50; p.hp = Math.min(p.maxHp, p.hp + 50); } },
  { id: 'bspeed',name: '총알 속도',     desc: '총알 속도 +35%', apply: p => { p.bspeedMult = (p.bspeedMult || 1) * 1.35; } },
  { id: 'multi', name: '멀티샷',        desc: '한 번에 2발',    apply: p => { p.multishot = (p.multishot || 1) + 1; } },
  { id: 'heal',  name: '전체 회복',     desc: '즉시 풀 회복',   apply: p => { p.hp = p.maxHp || MAX_HP; } },
  { id: 'def',   name: '방어력 증가',   desc: '받는 데미지 -25%', apply: p => { p.defMult = (p.defMult || 1) * 0.75; } },
];

const RARITY_COLOR = { common: '#9fb3d9', rare: '#5aa8ff', epic: '#c85aff', legendary: '#ffd166' };
const RARITY_NAME = { common: '일반', rare: '희귀', epic: '영웅', legendary: '전설' };

/* ================== 세이브 ================== */
const SAVE_KEY = 'tankbattle_save_v1';
let save = null;

function defaultSave() {
  return {
    level: 1, xp: 0,
    parts: ['basic_cannon', 'light_armor', 'basic_engine', 'standard_chassis'],
    equipped: { weapon: 'basic_cannon', armor: 'light_armor', engine: 'basic_engine', chassis: 'standard_chassis' }
  };
}
function loadSave() {
  try {
    const raw = localStorage.getItem(SAVE_KEY);
    if (raw) { const s = JSON.parse(raw); if (s && s.equipped) return s; }
  } catch (e) {}
  return defaultSave();
}
function saveGame() {
  try { localStorage.setItem(SAVE_KEY, JSON.stringify(save)); } catch (e) {}
}
function xpForLevel(lv) { return 100 + (lv - 1) * 50; }

function computeTankStats(equipped, level) {
  const stats = {
    maxHp: MAX_HP, speed: SPEED,
    dmgMult: 1, fireCdMult: 1, bspeedMult: 1, defMult: 1,
    multishot: 1, radius: R, pierce: false
  };
  if (level) stats.maxHp += (level - 1) * 10;
  for (const slot of ['weapon', 'armor', 'engine', 'chassis']) {
    const part = PARTS[equipped[slot]];
    if (!part) continue;
    const s = part.stats;
    if (s.dmgMult) stats.dmgMult *= s.dmgMult;
    if (s.fireCdMult) stats.fireCdMult *= s.fireCdMult;
    if (s.bspeedMult) stats.bspeedMult *= s.bspeedMult;
    if (s.speedMult) stats.speed *= s.speedMult;
    if (s.defMult) stats.defMult *= s.defMult;
    if (s.maxHpAdd) stats.maxHp += s.maxHpAdd;
    if (s.multishot) stats.multishot = Math.max(stats.multishot, s.multishot);
    if (s.pierce) stats.pierce = true;
    if (s.radiusMult) stats.radius *= s.radiusMult;
  }
  stats.maxHp = Math.max(30, stats.maxHp);
  return stats;
}

/* ================== 상태 ================== */
let role = null;
let peer = null, conn = null;
const conns = new Map();
const players = new Map();
let myId = null, myIdx = null;
let roomCode = null;
let bullets = [], pickups = [], nextPickupSpawn = 2;
let winner = null;
let pickingState = null;
let guestPickId = null, pickSent = false;
const view = new Map();
let viewBullets = [], viewPickups = [];

const joy = { active: false, id: null, ox: 0, oy: 0, dx: 0, dy: 0 };
let firePressed = false, fireTouchId = null;
const keys = {};

/* ================== 유틸 ================== */
const $ = id => document.getElementById(id);
const clamp = (v, a, b) => v < a ? a : v > b ? b : v;
const dist2 = (a, b) => { const dx = a.x - b.x, dy = a.y - b.y; return dx * dx + dy * dy; };
const log = (...a) => console.log('[game]', ...a);

function makeCode() {
  const chars = 'ABCDEFGHJKLMNPQRSTUVWXYZ23456789';
  let s = ''; for (let i = 0; i < 5; i++) s += chars[Math.floor(Math.random() * chars.length)];
  return s;
}
function playerColor(idx) { return COLORS[idx % COLORS.length]; }
function findFreeIdx() {
  const used = new Set([...players.values()].map(p => p.idx));
  for (let i = 0; i < MAX_PLAYERS; i++) if (!used.has(i)) return i;
  return players.size;
}
function spawnPos(allPlayers) {
  for (let a = 0; a < 40; a++) {
    const x = 100 + Math.random() * (WORLD.w - 200);
    const y = 100 + Math.random() * (WORLD.h - 200);
    let ok = true;
    if (allPlayers) for (const p of allPlayers.values()) {
      if (!p.alive) continue;
      if (dist2({x, y}, p) < 140 * 140) { ok = false; break; }
    }
    if (ok) return { x, y };
  }
  return { x: WORLD.w / 2, y: WORLD.h / 2 };
}
function newPlayer(id, idx) {
  const sp = spawnPos(players);
  return {
    id, idx, x: sp.x, y: sp.y, angle: 0,
    hp: MAX_HP, maxHp: MAX_HP, speed: SPEED,
    dmgMult: 1, fireCdMult: 1, bspeedMult: 1, defMult: 1,
    multishot: 1, radius: R, pierce: false,
    alive: true, kills: 0, respawn: 0, cd: 0,
    color: playerColor(idx),
    input: { mx: 0, my: 0, fire: false }
  };
}
function applyEquipped(p, eq) {
  const s = computeTankStats(eq || save.equipped, save.level);
  p.maxHp = s.maxHp; p.hp = s.maxHp;
  p.speed = s.speed;
  p.dmgMult = s.dmgMult; p.fireCdMult = s.fireCdMult;
  p.bspeedMult = s.bspeedMult; p.defMult = s.defMult;
  p.multishot = s.multishot; p.radius = s.radius; p.pierce = s.pierce;
}

/* ================== 토스트 / 화면 ================== */
let toastTimer = null;
function showToast(msg) {
  const t = $('toast');
  t.textContent = msg;
  t.classList.add('show');
  clearTimeout(toastTimer);
  toastTimer = setTimeout(() => t.classList.remove('show'), 2000);
}
function showScreen(name) {
  ['menu', 'garage', 'lobby'].forEach(s => $(s).classList.toggle('hidden', s !== name));
  $('hud').classList.toggle('hidden', name !== 'playing');
  $('btnExit').classList.toggle('hidden', name !== 'playing');
  if (name === 'menu') updateMenuInfo();
  if (name === 'garage') renderGarage();
}

function updateMenuInfo() {
  $('menuLevel').textContent = save.level;
  $('menuXp').textContent = save.xp + '/' + xpForLevel(save.level);
  const eq = save.equipped;
  $('menuTank').textContent =
    (PARTS[eq.weapon]?.name || '-') + ' / ' +
    (PARTS[eq.armor]?.name || '-') + ' / ' +
    (PARTS[eq.engine]?.name || '-') + ' / ' +
    (PARTS[eq.chassis]?.name || '-');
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

/* ================== 입력 (document 레벨, 타겟 체크) ================== */
let inputSetup = false;

function resetInputState() {
  joy.active = false;
  joy.id = null;
  joy.dx = 0; joy.dy = 0;
  firePressed = false;
  fireTouchId = null;
  const jb = $('joyBase'); if (jb) jb.style.display = 'none';
  const bf = $('btnFire'); if (bf) bf.style.background = 'rgba(255,90,90,.28)';
  for (const k in keys) delete keys[k];
}

function isGameTouch(e) {
  if (!role) return false;
  const t = e.target;
  if (!t || !t.tagName) return false;
  if (t.tagName === 'BUTTON' || t.tagName === 'INPUT' || t.tagName === 'TEXTAREA') return false;
  if (t.closest && t.closest('.screen')) return false;
  return true;
}

function setupInput() {
  if (inputSetup) return;
  inputSetup = true;

  document.addEventListener('touchstart', e => {
    if (!isGameTouch(e)) return;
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
          base.style.left = (t.clientX - 55) + 'px';
          base.style.top = (t.clientY - 55) + 'px';
          base.style.bottom = 'auto';
          $('joyKnob').style.left = '32px'; $('joyKnob').style.top = '32px';
        }
      } else if (fireTouchId === null) {
        fireTouchId = t.identifier;
        firePressed = true;
        $('btnFire').style.background = 'rgba(255,90,90,.55)';
      }
    }
  }, { passive: false });

  document.addEventListener('touchmove', e => {
    if (!role) return;
    for (const t of e.changedTouches) {
      if (t.identifier === joy.id) {
        let dx = t.clientX - joy.ox, dy = t.clientY - joy.oy;
        const len = Math.hypot(dx, dy), max = 46;
        if (len > max) { dx = dx / len * max; dy = dy / len * max; }
        joy.dx = dx / max; joy.dy = dy / max;
        $('joyKnob').style.left = (32 + dx) + 'px';
        $('joyKnob').style.top = (32 + dy) + 'px';
      }
    }
    if (e.cancelable) e.preventDefault();
  }, { passive: false });

  const endTouch = e => {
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
    if (e.cancelable) e.preventDefault();
  };
  document.addEventListener('touchend', endTouch, { passive: false });
  document.addEventListener('touchcancel', endTouch, { passive: false });

  /* 마우스 (데스크톱 테스트용) */
  document.addEventListener('mousedown', e => {
    if (!isGameTouch(e)) return;
    if (e.button !== 0) return;
    if (e.clientX < innerWidth * 0.5) {
      if (joy.id === null) {
        joy.id = 'mouse';
        joy.active = true;
        joy.ox = e.clientX; joy.oy = e.clientY;
        joy.dx = 0; joy.dy = 0;
        const base = $('joyBase');
        base.style.display = 'block';
        base.style.left = (e.clientX - 55) + 'px';
        base.style.top = (e.clientY - 55) + 'px';
        base.style.bottom = 'auto';
        $('joyKnob').style.left = '32px'; $('joyKnob').style.top = '32px';
      }
    } else if (fireTouchId === null) {
      fireTouchId = 'mouse';
      firePressed = true;
      $('btnFire').style.background = 'rgba(255,90,90,.55)';
    }
  });

  document.addEventListener('mousemove', e => {
    if (!role) return;
    if (joy.id === 'mouse') {
      let dx = e.clientX - joy.ox, dy = e.clientY - joy.oy;
      const len = Math.hypot(dx, dy), max = 46;
      if (len > max) { dx = dx / len * max; dy = dy / len * max; }
      joy.dx = dx / max; joy.dy = dy / max;
      $('joyKnob').style.left = (32 + dx) + 'px';
      $('joyKnob').style.top = (32 + dy) + 'px';
    }
  });

  document.addEventListener('mouseup', () => {
    if (joy.id === 'mouse') {
      joy.id = null; joy.active = false; joy.dx = 0; joy.dy = 0;
      $('joyBase').style.display = 'none';
    }
    if (fireTouchId === 'mouse') {
      fireTouchId = null; firePressed = false;
      $('btnFire').style.background = 'rgba(255,90,90,.28)';
    }
  });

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
  return { mx, my, fire: firePressed || !!keys[' '] };
}

/* ================== 스킬 픽 UI ================== */
function showPickOptions(options) {
  pickSent = false;
  $('pickTitle').textContent = '스킬을 선택하세요!';
  const btns = $('pickBtns'); btns.innerHTML = '';
  options.forEach(sid => {
    const s = SKILLS.find(x => x.id === sid);
    if (!s) return;
    const b = document.createElement('button');
    b.className = 'pick-btn';
    b.innerHTML = '<b>' + s.name + '</b><span>' + s.desc + '</span>';
    b.onclick = () => onPickClick(sid);
    btns.appendChild(b);
  });
  $('pickOverlay').classList.remove('hidden');
}
function showPickingWaitByIdx(idx) {
  pickSent = false;
  $('pickTitle').textContent = 'P' + (idx + 1) + ' 스킬 뽑기 중...';
  $('pickBtns').innerHTML = '<div style="padding:14px;color:#9fb3d9;font-size:13px">다른 플레이어가 고르는 동안 움직일 수 없습니다</div>';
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
    if (pickingState && pickingState.playerId === 'host') applySkillAndContinue('host', skillId);
  } else {
    if (conn && conn.open) conn.send({ t: 'pick', skill: skillId });
    $('pickBtns').innerHTML = '<div style="padding:14px;color:#9fb3d9">선택 완료!</div>';
  }
}

/* ================== 탱크 정비소 ================== */
function renderGarage() {
  const eq = save.equipped;
  drawTankPreview($('garageCanvas'), eq);

  const slots = $('garageSlots');
  slots.innerHTML = '';
  const slotInfo = [
    { key: 'weapon', label: '무기' },
    { key: 'armor', label: '장갑' },
    { key: 'engine', label: '엔진' },
    { key: 'chassis', label: '섀시' }
  ];
  slotInfo.forEach(({ key, label }) => {
    const part = PARTS[eq[key]];
    const b = document.createElement('button');
    b.className = 'slot-btn';
    const col = part ? RARITY_COLOR[part.rarity] : '#9fb3d9';
    b.innerHTML = '<small>' + label + '</small><b style="color:' + col + '">' + (part ? part.name : '없음') + '</b>';
    b.onclick = () => openPicker(key);
    slots.appendChild(b);
  });

  const st = computeTankStats(eq, save.level);
  $('garageStats').innerHTML =
    'HP <b>' + Math.round(st.maxHp) + '</b> · ' +
    '이동 <b>' + Math.round(st.speed) + '</b> · ' +
    '데미지 <b>' + Math.round(DMG * st.dmgMult) + '</b> · ' +
    '발사 간격 <b>' + (FIRE_CD * st.fireCdMult).toFixed(2) + 's</b><br>' +
    '총알 수 <b>' + st.multishot + '</b> · ' +
    '방어 <b>' + Math.round((1 - st.defMult) * 100) + '%</b> · ' +
    '반지름 <b>' + Math.round(st.radius) + '</b>';
}

function drawTankPreview(cv, eq) {
  const c = cv.getContext('2d');
  const w = cv.width, h = cv.height;
  c.clearRect(0, 0, w, h);

  const st = computeTankStats(eq, save.level);
  const r = Math.min(w, h) * 0.22 * (st.radius / R);
  const cx = w / 2, cy = h / 2;

  const chassisColor = RARITY_COLOR[PARTS[eq.chassis]?.rarity || 'common'];
  c.fillStyle = chassisColor;
  c.beginPath(); c.arc(cx, cy, r, 0, Math.PI * 2); c.fill();

  const armorColor = RARITY_COLOR[PARTS[eq.armor]?.rarity || 'common'];
  c.strokeStyle = armorColor; c.lineWidth = 5;
  c.beginPath(); c.arc(cx, cy, r + 5, 0, Math.PI * 2); c.stroke();

  const weaponColor = RARITY_COLOR[PARTS[eq.weapon]?.rarity || 'common'];
  c.strokeStyle = weaponColor; c.lineWidth = 8; c.lineCap = 'round';
  c.beginPath();
  c.moveTo(cx + Math.cos(-0.3) * r * 0.5, cy + Math.sin(-0.3) * r * 0.5);
  c.lineTo(cx + Math.cos(-0.3) * (r + 28), cy + Math.sin(-0.3) * (r + 28));
  c.stroke();

  const engColor = RARITY_COLOR[PARTS[eq.engine]?.rarity || 'common'];
  c.fillStyle = engColor; c.globalAlpha = 0.4;
  c.beginPath(); c.arc(cx - r * 0.85, cy + r * 0.3, 8, 0, Math.PI * 2); c.fill();
  c.globalAlpha = 1;

  c.fillStyle = '#ffd166';
  c.font = 'bold 16px sans-serif';
  c.textAlign = 'center';
  c.fillText('Lv.' + save.level, cx, h - 10);
}

function openPicker(slot) {
  const labels = { weapon: '무기', armor: '장갑', engine: '엔진', chassis: '섀시' };
  $('pickerTitle').textContent = labels[slot] + ' 선택';
  const list = $('pickerList'); list.innerHTML = '';
  const owned = save.parts.filter(id => PARTS[id] && PARTS[id].type === slot);
  if (!owned.length) {
    list.innerHTML = '<div style="padding:14px;color:#9fb3d9">보유한 부품이 없습니다.<br>오프라인 훈련으로 획득하세요</div>';
  } else {
    owned.sort((a, b) => {
      const order = { legendary: 0, epic: 1, rare: 2, common: 3 };
      return order[PARTS[a].rarity] - order[PARTS[b].rarity];
    });
    owned.forEach(id => {
      const p = PARTS[id];
      const b = document.createElement('button');
      b.className = 'pick-btn';
      const col = RARITY_COLOR[p.rarity];
      const equippedMark = save.equipped[slot] === id ? ' ✓' : '';
      b.innerHTML = '<b style="color:' + col + '">' + p.name + equippedMark +
        ' <span style="color:#5d7397;font-size:11px">[' + RARITY_NAME[p.rarity] + ']</span></b>' +
        '<span>' + p.desc + '</span>';
      b.onclick = () => {
        save.equipped[slot] = id;
        saveGame();
        $('pickerOverlay').classList.add('hidden');
        renderGarage();
      };
      list.appendChild(b);
    });
  }
  $('pickerOverlay').classList.remove('hidden');
}

/* ================== XP / 드롭 ================== */
function addXp(amount) {
  save.xp += amount;
  let leveled = 0;
  while (save.xp >= xpForLevel(save.level)) {
    save.xp -= xpForLevel(save.level);
    save.level++;
    leveled++;
  }
  if (leveled) showToast('🎉 레벨 업! Lv.' + save.level);
  saveGame();
}

function rollRarity(level) {
  const r = Math.random();
  if (level >= 7) {
    if (r < 0.08) return 'legendary';
    if (r < 0.30) return 'epic';
    if (r < 0.70) return 'rare';
    return 'common';
  } else if (level >= 5) {
    if (r < 0.03) return 'legendary';
    if (r < 0.20) return 'epic';
    if (r < 0.60) return 'rare';
    return 'common';
  } else if (level >= 3) {
    if (r < 0.01) return 'legendary';
    if (r < 0.10) return 'epic';
    if (r < 0.45) return 'rare';
    return 'common';
  }
  if (r < 0.02) return 'epic';
  if (r < 0.30) return 'rare';
  return 'common';
}

function onBotKill(victim, killer) {
  if (killer.id !== 'local') return;
  const xp = 30;
  addXp(xp);
  showToast('+' + xp + ' XP');
  if (Math.random() < 0.4) {
    const rarity = rollRarity(save.level);
    const cands = Object.entries(PARTS).filter(([id, p]) => p.rarity === rarity);
    if (cands.length) {
      const [id, part] = cands[Math.floor(Math.random() * cands.length)];
      if (save.parts.includes(id)) {
        addXp(20);
        showToast('중복 부품! +20 XP');
      } else {
        save.parts.push(id);
        saveGame();
        showToast('🔧 새 부품: ' + part.name + ' [' + RARITY_NAME[rarity] + ']');
      }
    }
  }
}

/* ================== 시뮬레이션 ================== */
function hostUpdate(dt) {
  if (pickingState) return;

  nextPickupSpawn -= dt;
  if (nextPickupSpawn <= 0 && pickups.length < MAX_PICKUPS) {
    nextPickupSpawn = PICKUP_INTERVAL;
    pickups.push({
      id: 'k' + Math.random().toString(36).slice(2, 8),
      x: 80 + Math.random() * (WORLD.w - 160),
      y: 80 + Math.random() * (WORLD.h - 160),
      type: 'heal'
    });
  }

  for (const p of players.values()) {
    if (!p.alive) {
      p.respawn -= dt;
      if (p.respawn <= 0) {
        p.alive = true; p.hp = p.maxHp;
        const sp = spawnPos(players);
        p.x = sp.x; p.y = sp.y;
      }
      continue;
    }
    const inp = p.input;
    const len = Math.hypot(inp.mx, inp.my);
    if (len > 0.15) {
      const nx = inp.mx / len, ny = inp.my / len;
      p.angle = Math.atan2(ny, nx);
      p.x += nx * p.speed * dt;
      p.y += ny * p.speed * dt;
    }
    p.x = clamp(p.x, p.radius, WORLD.w - p.radius);
    p.y = clamp(p.y, p.radius, WORLD.h - p.radius);

    p.cd -= dt;
    if (inp.fire && p.cd <= 0 && !winner) {
      p.cd = FIRE_CD * p.fireCdMult;
      const a = p.angle;
      const bs = BSPEED * p.bspeedMult;
      const shots = p.multishot || 1;
      const dmg = DMG * p.dmgMult;
      for (let i = 0; i < shots; i++) {
        const spread = shots > 1 ? (i - (shots - 1) / 2) * 0.16 : 0;
        const ang = a + spread;
        bullets.push({
          x: p.x + Math.cos(ang) * (p.radius + 6),
          y: p.y + Math.sin(ang) * (p.radius + 6),
          vx: Math.cos(ang) * bs, vy: Math.sin(ang) * bs,
          owner: p.id, life: 2.2, dmg, pierce: p.pierce, hitIds: null
        });
      }
    }
  }

  for (let i = pickups.length - 1; i >= 0; i--) {
    const pk = pickups[i];
    for (const p of players.values()) {
      if (!p.alive) continue;
      const rr = (p.radius + PICKUP_R) * (p.radius + PICKUP_R);
      if (dist2(pk, p) < rr) {
        p.hp = Math.min(p.maxHp, p.hp + HEAL_AMOUNT);
        pickups.splice(i, 1);
        break;
      }
    }
  }

  for (let i = bullets.length - 1; i >= 0; i--) {
    const b = bullets[i];
    b.x += b.vx * dt; b.y += b.vy * dt; b.life -= dt;
    if (b.life <= 0 || b.x < 0 || b.x > WORLD.w || b.y < 0 || b.y > WORLD.h) {
      bullets.splice(i, 1); continue;
    }
    let hit = false;
    for (const p of players.values()) {
      if (!p.alive || p.id === b.owner) continue;
      if (b.hitIds && b.hitIds.has(p.id)) continue;
      const rr = (p.radius + B_RAD) * (p.radius + B_RAD);
      if (dist2(b, p) < rr) {
        p.hp -= b.dmg * p.defMult;
        hit = true;
        if (p.hp <= 0) {
          p.hp = 0; p.alive = false; p.respawn = RESPAWN_T;
          const killer = players.get(b.owner);
          if (killer) {
            killer.kills++;
            if (role === 'host') {
              if (killer.kills >= WIN_KILLS && !winner) winner = killer.id;
              else if (!pickingState && !winner) triggerSkillPick(killer.id);
            } else if (role === 'offline' && p.bot) {
              onBotKill(p, killer);
            }
          }
        }
        if (b.pierce) {
          if (!b.hitIds) b.hitIds = new Set();
          b.hitIds.add(p.id);
        } else {
          break;
        }
      }
    }
    if (hit && !b.pierce) bullets.splice(i, 1);
  }
}

function triggerSkillPick(playerId) {
  const p = players.get(playerId);
  if (!p) return;
  const pool = [...SKILLS], options = [];
  while (options.length < 3 && pool.length) {
    const i = Math.floor(Math.random() * pool.length);
    options.push(pool[i].id);
    pool.splice(i, 1);
  }
  pickingState = { playerId, idx: p.idx, options, id: 'p' + Math.random().toString(36).slice(2, 10) };
  log('trigger pick', { playerId, idx: p.idx });
  if (playerId === 'host') showPickOptions(options);
  else showPickingWaitByIdx(p.idx);
}
function applySkillAndContinue(playerId, skillId) {
  const p = players.get(playerId);
  const s = SKILLS.find(x => x.id === skillId);
  if (p && s) s.apply(p);
  pickingState = null;
  hidePickOverlay();
}

/* ================== 봇 AI ================== */
function botAI(bot, dt) {
  if (!bot.alive) { bot.input.mx = 0; bot.input.my = 0; bot.input.fire = false; return; }
  let target = null, minD = Infinity;
  for (const p of players.values()) {
    if (p.id === bot.id || !p.alive) continue;
    const d = dist2(bot, p);
    if (d < minD) { minD = d; target = p; }
  }
  if (target) {
    const dx = target.x - bot.x, dy = target.y - bot.y;
    const ang = Math.atan2(dy, dx);
    bot.input.mx = Math.cos(ang);
    bot.input.my = Math.sin(ang);
    bot.input.fire = minD < 550 * 550;
  } else {
    bot.input.mx = 0; bot.input.my = 0; bot.input.fire = false;
  }
}

/* ================== 오프라인 ================== */
function addBot() {
  const idx = findFreeIdx();
  const bot = newPlayer('bot_' + Math.random().toString(36).slice(2, 8), idx);
  bot.bot = true;
  bot.color = '#ff9a5a';
  bot.maxHp = 70 + save.level * 12;
  bot.hp = bot.maxHp;
  bot.speed = SPEED * 0.85;
  bot.fireCdMult = 1.3;
  bot.dmgMult = 0.85;
  players.set(bot.id, bot);
  return bot;
}

let offlineRAF = 0;
let lastT = performance.now();

function startOffline() {
  resetInputState();
  role = 'offline';
  players.clear(); bullets.length = 0; pickups.length = 0;
  winner = null; pickingState = null;
  nextPickupSpawn = 2;

  const me = newPlayer('local', 0);
  applyEquipped(me, save.equipped);
  me.hp = me.maxHp;
  players.set('local', me);

  for (let i = 0; i < 5; i++) addBot();

  showScreen('playing');
  $('hudCode').textContent = 'OFFLINE';
  setupInput();
  lastT = performance.now();
  cancelAnimationFrame(offlineRAF);
  offlineRAF = requestAnimationFrame(offlineFrame);
}

function offlineFrame(now) {
  if (role !== 'offline') return;
  const dt = Math.min((now - lastT) / 1000, 0.05);
  lastT = now;

  const me = players.get('local');
  if (me) me.input = readLocalInput();
  for (const p of players.values()) if (p.bot) botAI(p, dt);

  hostUpdate(dt);

  render(players, bullets, pickups, null);
  updateHud(me);
  offlineRAF = requestAnimationFrame(offlineFrame);
}

/* ================== 온라인: 호스트 ================== */
function createRoom() {
  resetInputState();
  setStatus('방 생성 중...');
  $('btnCreate').disabled = true;
  const code = makeCode();
  peer = new Peer('ba-' + code, { debug: 0 });
  peer.on('open', () => {
    role = 'host';
    roomCode = code;
    myId = 'host'; myIdx = 0;
    players.clear(); conns.clear();
    bullets.length = 0; pickups.length = 0;
    winner = null; pickingState = null;
    nextPickupSpawn = 2;

    const me = newPlayer('host', 0);
    applyEquipped(me, save.equipped);
    me.hp = me.maxHp;
    players.set('host', me);

    showScreen('playing');
    $('hudCode').textContent = code;
    setupInput();
    startHostLoop();
  });
  peer.on('connection', c => {
    if (players.size >= MAX_PLAYERS) { try { c.close(); } catch (e) {} return; }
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
      } else if (d.t === 'join') {
        applyEquipped(p, d.eq);
      } else if (d.t === 'pick') {
        if (pickingState && pickingState.playerId === c.peer) applySkillAndContinue(c.peer, d.skill);
      }
    });
    c.on('close', () => {
      players.delete(c.peer); conns.delete(c.peer);
      if (pickingState && pickingState.playerId === c.peer) { pickingState = null; hidePickOverlay(); }
    });
    c.on('error', () => { players.delete(c.peer); conns.delete(c.peer); });
  });
  peer.on('error', err => {
    if (err.type === 'unavailable-id') { try { peer.destroy(); } catch (e) {} $('btnCreate').disabled = false; createRoom(); }
    else { setStatus('오류: ' + err.type); $('btnCreate').disabled = false; }
  });
}

function hostStatePacket() {
  const ps = [];
  for (const p of players.values()) {
    ps.push({
      id: p.id, idx: p.idx,
      x: Math.round(p.x), y: Math.round(p.y),
      a: Math.round(p.angle * 100) / 100,
      hp: Math.round(p.hp), mhp: Math.round(p.maxHp),
      alive: p.alive, kills: p.kills,
      rs: Math.max(0, Math.round(p.respawn * 10) / 10),
      color: p.color, r: Math.round(p.radius)
    });
  }
  return {
    t: 'state', players: ps,
    bullets: bullets.map(b => ({ x: Math.round(b.x), y: Math.round(b.y) })),
    pickups: pickups.map(pk => ({ x: Math.round(pk.x), y: Math.round(pk.y) })),
    pick: pickingState ? { idx: pickingState.idx, options: pickingState.options, id: pickingState.id } : null,
    win: winner
  };
}

function startHostLoop() {
  lastT = performance.now();
  let snapAcc = 0;
  function frame(now) {
    if (role !== 'host') return;
    const dt = Math.min((now - lastT) / 1000, 0.05);
    lastT = now;

    const me = players.get('host');
    if (me) me.input = readLocalInput();
    hostUpdate(dt);

    snapAcc += dt;
    if (snapAcc >= 0.05) {
      snapAcc = 0;
      const pkt = hostStatePacket();
      for (const c of conns.values()) if (c.open) { try { c.send(pkt); } catch (e) {} }
    }
    render(players, bullets, pickups, winner);
    updateHud(me);
    requestAnimationFrame(frame);
  }
  requestAnimationFrame(frame);
}

/* ================== 온라인: 게스트 ================== */
function joinRoom() {
  resetInputState();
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
      myId = peer.id; myIdx = null;
      view.clear(); viewBullets = []; viewPickups = [];
      winner = null; guestPickId = null;

      conn.send({ t: 'join', eq: save.equipped });

      showScreen('playing');
      $('hudCode').textContent = code;
      setupInput();
      lastT = performance.now();
      requestAnimationFrame(guestFrame);
      startGuestInputLoop();
    });
    conn.on('data', onGuestData);
    conn.on('close', () => { setStatus('호스트가 방을 나갔습니다'); exitGame(); });
    conn.on('error', () => setStatus('연결 오류'));
  });
  peer.on('error', err => {
    setStatus('접속 실패: ' + (err.type === 'peer-unavailable' ? '방을 찾을 수 없음' : err.type));
    $('btnJoin').disabled = false;
  });
}

function startGuestInputLoop() {
  setInterval(() => {
    if (role !== 'guest' || !conn || !conn.open) return;
    const inp = readLocalInput();
    try { conn.send({ t: 'input', mx: inp.mx, my: inp.my, fire: inp.fire }); } catch (e) {}
  }, 1000 / 30);
}

function onGuestData(d) {
  if (!d || d.t !== 'state') return;
  winner = d.win;
  const seen = new Set();
  for (const sp of d.players) {
    seen.add(sp.id);
    if (sp.id === myId) myIdx = sp.idx;
    let v = view.get(sp.id);
    if (!v) {
      v = { x: sp.x, y: sp.y, a: sp.a, tx: sp.x, ty: sp.y, ta: sp.a,
            hp: sp.hp, mhp: sp.mhp, alive: sp.alive, kills: sp.kills,
            rs: sp.rs, color: sp.color, idx: sp.idx, r: sp.r };
      view.set(sp.id, v);
    }
    v.tx = sp.x; v.ty = sp.y; v.ta = sp.a;
    v.hp = sp.hp; v.mhp = sp.mhp; v.alive = sp.alive;
    v.kills = sp.kills; v.rs = sp.rs; v.color = sp.color; v.idx = sp.idx; v.r = sp.r;
  }
  for (const id of [...view.keys()]) if (!seen.has(id)) view.delete(id);
  viewBullets = d.bullets || [];
  viewPickups = d.pickups || [];
  handleGuestPick(d.pick);
}

function handleGuestPick(pick) {
  if (!pick) {
    if (guestPickId) { guestPickId = null; hidePickOverlay(); }
    return;
  }
  if (guestPickId === pick.id) return;
  guestPickId = pick.id;
  if (pick.idx === myIdx) showPickOptions(pick.options);
  else showPickingWaitByIdx(pick.idx);
}

function guestFrame(now) {
  if (role !== 'guest') return;
  const dt = Math.min((now - lastT) / 1000, 0.05);
  lastT = now;
  const k = Math.min(1, dt * 16);
  for (const v of view.values()) {
    v.x += (v.tx - v.x) * k;
    v.y += (v.ty - v.y) * k;
    let da = v.ta - v.a;
    while (da > Math.PI) da -= Math.PI * 2;
    while (da < -Math.PI) da += Math.PI * 2;
    v.a += da * k;
  }
  render(view, viewBullets, viewPickups, winner);
  updateHud(view.get(myId));
  requestAnimationFrame(guestFrame);
}

/* ================== 나가기 ================== */
function exitGame() {
  if (role === 'offline') {
    saveGame();
  } else if (role === 'host') {
    for (const c of conns.values()) try { c.close(); } catch (e) {}
    conns.clear();
    try { peer.destroy(); } catch (e) {}
    saveGame();
  } else if (role === 'guest') {
    try { conn.close(); } catch (e) {}
    try { peer.destroy(); } catch (e) {}
  }
  cancelAnimationFrame(offlineRAF);
  role = null;
  players.clear(); bullets.length = 0; pickups.length = 0;
  view.clear(); viewBullets = []; viewPickups = [];
  winner = null; pickingState = null;
  hidePickOverlay();
  resetInputState();
  $('btnCreate').disabled = false;
  $('btnJoin').disabled = false;
  showScreen('menu');
}

/* ================== HUD ================== */
function updateHud(p) {
  if (!p) return;
  const hp = Math.max(0, Math.round(p.hp));
  const kills = p.kills || 0;
  const rs = (p.rs !== undefined ? p.rs : (p.respawn || 0));
  let extra = '';
  if (!p.alive && rs > 0) extra = ' · 리스폰 ' + rs.toFixed(1) + 's';
  let lvl = '';
  if (role === 'offline') lvl = ' · Lv.' + save.level;
  const inp = readLocalInput();
  const dbg = ' | I:' + inp.mx.toFixed(1) + ',' + inp.my.toFixed(1) + ' F:' + (inp.fire ? 1 : 0);
  $('hudStats').textContent = 'HP ' + hp + ' · 킬 ' + kills + lvl + extra + dbg;
}

/* ================== 렌더 ================== */
function render(playerMap, bulletArr, pickupArr, winId) {
  ctx.setTransform(1, 0, 0, 1, 0, 0);
  ctx.fillStyle = '#0b0f17';
  ctx.fillRect(0, 0, canvas.width, canvas.height);
  ctx.setTransform(scale, 0, 0, scale, offX, offY);

  ctx.fillStyle = '#101a2b';
  ctx.fillRect(0, 0, WORLD.w, WORLD.h);

  ctx.strokeStyle = 'rgba(90,140,220,.08)';
  ctx.lineWidth = 2;
  const grid = 100;
  ctx.beginPath();
  for (let x = 0; x <= WORLD.w; x += grid) { ctx.moveTo(x, 0); ctx.lineTo(x, WORLD.h); }
  for (let y = 0; y <= WORLD.h; y += grid) { ctx.moveTo(0, y); ctx.lineTo(WORLD.w, y); }
  ctx.stroke();

  ctx.strokeStyle = '#2b6cf6';
  ctx.lineWidth = 8;
  ctx.strokeRect(4, 4, WORLD.w - 8, WORLD.h - 8);

  const t = performance.now();
  for (const pk of pickupArr) {
    const pulse = 0.5 + 0.5 * Math.sin(t / 200 + pk.x * 0.01);
    ctx.fillStyle = 'rgba(42,255,138,' + (0.25 + pulse * 0.2) + ')';
    ctx.beginPath(); ctx.arc(pk.x, pk.y, PICKUP_R + 8 + pulse * 4, 0, Math.PI * 2); ctx.fill();
    ctx.fillStyle = '#2aff8a';
    ctx.shadowBlur = 14; ctx.shadowColor = '#2aff8a';
    ctx.beginPath(); ctx.arc(pk.x, pk.y, PICKUP_R, 0, Math.PI * 2); ctx.fill();
    ctx.shadowBlur = 0;
    ctx.fillStyle = '#fff';
    ctx.font = 'bold 22px sans-serif';
    ctx.textAlign = 'center'; ctx.textBaseline = 'middle';
    ctx.fillText('+', pk.x, pk.y + 1);
    ctx.textBaseline = 'alphabetic';
  }

  for (const b of bulletArr) {
    ctx.fillStyle = '#ffd166';
    ctx.shadowBlur = 12; ctx.shadowColor = '#ffd166';
    ctx.beginPath(); ctx.arc(b.x, b.y, B_RAD, 0, Math.PI * 2); ctx.fill();
    ctx.shadowBlur = 0;
  }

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
    const rad = p.radius || p.r || R;
    const color = p.color || '#5aa8ff';
    const isMe = p.id === myId || p.id === 'local';
    const a = (p.angle !== undefined ? p.angle : p.a) || 0;

    ctx.fillStyle = 'rgba(0,0,0,.35)';
    ctx.beginPath(); ctx.ellipse(p.x, p.y + rad * 0.7, rad * 1.1, rad * 0.5, 0, 0, Math.PI * 2); ctx.fill();

    ctx.fillStyle = color;
    ctx.beginPath(); ctx.arc(p.x, p.y, rad, 0, Math.PI * 2); ctx.fill();

    if (isMe) { ctx.strokeStyle = '#fff'; ctx.lineWidth = 3; ctx.stroke(); }

    ctx.strokeStyle = '#fff'; ctx.lineWidth = 5; ctx.lineCap = 'round';
    ctx.beginPath();
    ctx.moveTo(p.x + Math.cos(a) * (rad * 0.5), p.y + Math.sin(a) * (rad * 0.5));
    ctx.lineTo(p.x + Math.cos(a) * (rad + 12), p.y + Math.sin(a) * (rad + 12));
    ctx.stroke();

    ctx.fillStyle = 'rgba(255,255,255,.75)';
    ctx.font = 'bold 11px sans-serif';
    ctx.textAlign = 'center';
    ctx.fillText('P' + ((p.idx !== undefined ? p.idx : 0) + 1), p.x, p.y + rad + 16);

    const bw = 54, bh = 7;
    const bx = p.x - bw / 2, by = p.y - rad - 18;
    ctx.fillStyle = 'rgba(0,0,0,.55)';
    ctx.fillRect(bx - 1, by - 1, bw + 2, bh + 2);
    const mhp = p.maxHp || p.mhp || MAX_HP;
    const hpPct = clamp(p.hp / mhp, 0, 1);
    ctx.fillStyle = hpPct > 0.5 ? '#5aff9a' : hpPct > 0.25 ? '#ffd166' : '#ff5a5a';
    ctx.fillRect(bx, by, bw * hpPct, bh);

    ctx.fillStyle = '#fff';
    ctx.font = 'bold 14px sans-serif';
    ctx.textAlign = 'center';
    ctx.fillText(String(p.kills || 0), p.x, by - 6);
  }

  if (winId) {
    ctx.setTransform(1, 0, 0, 1, 0, 0);
    ctx.fillStyle = 'rgba(0,0,0,.65)';
    ctx.fillRect(0, 0, canvas.width, canvas.height);
    ctx.fillStyle = '#ffd166';
    ctx.font = 'bold 42px sans-serif';
    ctx.textAlign = 'center';
    ctx.fillText('승리!', canvas.width / 2, canvas.height / 2 - 20);
    ctx.fillStyle = '#e8eefc';
    ctx.font = '18px sans-serif';
    ctx.fillText(winId === myId ? '당신이 이겼습니다 🏆' : '호스트가 새 방을 만들면 다시 시작',
      canvas.width / 2, canvas.height / 2 + 24);
  }
}

function setStatus(m) { $('status').textContent = m; }

/* ================== 초기화 ================== */
save = loadSave();
saveGame();

$('btnGarage').onclick = () => showScreen('garage');
$('btnOffline').onclick = () => startOffline();
$('btnOnline').onclick = () => { showScreen('lobby'); setStatus('최대 20명 · 장착 탱크로 출전'); };
$('btnGarageBack').onclick = () => showScreen('menu');
$('btnLobbyBack').onclick = () => showScreen('menu');
$('btnCreate').onclick = createRoom;
$('btnJoin').onclick = joinRoom;
$('codeInput').addEventListener('keydown', e => { if (e.key === 'Enter') joinRoom(); });
$('btnPickerClose').onclick = () => $('pickerOverlay').classList.add('hidden');
$('btnExit').onclick = exitGame;

ctx.setTransform(1, 0, 0, 1, 0, 0);
ctx.fillStyle = '#0b0f17';
ctx.fillRect(0, 0, canvas.width, canvas.height);

showScreen('menu');

})();
</script>
</body>
</html>
