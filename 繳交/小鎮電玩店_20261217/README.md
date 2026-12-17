---
title: 程式設計與實習（一）：小鎮電玩店（三小時實作）　作業筆記

---


# 程式設計與實習（一）：小鎮電玩店（三小時實作）　作業筆記

:::info
🌐 **作品網站（可直接執行）**：https://fish0968897312-glitch.github.io/arcade-town/
📦 **程式碼壓縮檔下載**：https://fish0968897312-glitch.github.io/arcade-town/%E7%B9%B3%E4%BA%A4/%E5%B0%8F%E9%8E%AE%E9%9B%BB%E7%8E%A9%E5%BA%97_20261217/%E5%B0%8F%E9%8E%AE%E9%9B%BB%E7%8E%A9%E5%BA%97_20261217_%E7%A8%8B%E5%BC%8F%E7%A2%BC.zip
💻 **GitHub 原始碼**：https://github.com/fish0968897312-glitch/arcade-town
📝 **HackMD 筆記**：https://hackmd.io/@dqpodiowfwf/Skx7kf-bXl
:::

## 詢問AI_1

> 需求卡｜結果：成功｜2026/12/17 14:54:09

:::success
```tex!
幫我加人和公共廁所

【本專案需求書】
1. 用 three.js 做一塊 3D 小鎮街區：有道路、至少 3 棟房子和一些樹，其中一棟是「電玩店」，招牌要看得出是電玩店。
2. 主角可以在小鎮裡走動，走路時手腳會擺動，相機跟在主角後面；主角不能穿過房子，也不能走出小鎮。
3. 主角靠近電玩店門口時，畫面提示可以開門；開門時門要真的轉開，主角再走進去。
4. 進到店裡後，畫面換成 game 資料夾的 p5.js 電動玩具遊戲（角色闖關測驗）。
5. 在遊戲裡答完三位關主的題目、走到遊戲最右邊的「出口」，就回到 three.js 小鎮。
6. 回到小鎮時，主角從電玩店的門跑出來，畫面上顯示闖關完成和得分。
7. 手機上也能玩：要有方向按鈕和開門按鈕。
8. 每段程式都有中文註解，最後放上 GitHub Pages。

【回覆方式】
請提供修改後「完整」的檔案內容（不要只給片段），並註明檔名；最後用繁體中文三行以內說明你改了什麼。
```
:::

## 詢問後_程式碼_1
::::spoiler 按下顯示_程式碼_1
:::info
```javascript=
import * as THREE from "three";

// ==========================================
// 1. 取得 DOM 元素與全域狀態設定
// ==========================================
const container = document.getElementById("scene-container");
const fadeOverlay = document.getElementById("fade-overlay");
const clearBanner = document.getElementById("clear-banner");
const promptText = document.getElementById("prompt-text");
const gameModal = document.getElementById("game-modal");
const gameFrame = document.getElementById("game-frame");
const actionEBtn = document.getElementById("action-e-btn");

// 場景常數
const TOWN_SIZE = 40;         // 40 x 40 草地
const BOUND_LIMIT = 18.8;     // 主角活動邊界，避免走出小鎮

// 流程狀態機：
// "exploring" -> 自由走動
// "opening_door" -> 門正在轉開
// "entering_shop" -> 主角自動走進店內並黑幕過場
// "in_game" -> 正在玩 game/index.html
// "exiting_shop" -> 過關後從店裡跑出來、跳躍舉手與關門動畫
let gameState = "exploring";

// 門的開合目標角度（0 為關，-Math.PI / 2 為向外轉開 90 度）
let doorTargetAngle = 0;
let doorCurrentAngle = 0;

// 慶祝跳躍計時器
let celebrateTimer = 0;
let bannerTimeoutId = null;
let transitionLock = false;

// 鍵盤與觸控按鍵狀態
const inputState = {
  up: false,
  down: false,
  left: false,
  right: false,
};

// ==========================================
// 2. 初始化 Three.js 場景、相機與渲染器
// ==========================================
const scene = new THREE.Scene();
scene.background = new THREE.Color(0x87ceeb); // 清朗天空藍
scene.fog = new THREE.Fog(0x87ceeb, 38, 85);

const camera = new THREE.PerspectiveCamera(
  60,
  window.innerWidth / window.innerHeight,
  0.1,
  150
);

const renderer = new THREE.WebGLRenderer({ antialias: true });
renderer.setSize(window.innerWidth, window.innerHeight);
renderer.setPixelRatio(Math.min(window.devicePixelRatio, 2));
renderer.shadowMap.enabled = true;
renderer.shadowMap.type = THREE.PCFSoftShadowMap;
container.appendChild(renderer.domElement);

// ==========================================
// 3. 設定燈光（環境光 + 平行光陰影）
// ==========================================
const hemiLight = new THREE.HemisphereLight(0xffffff, 0x557744, 0.85);
hemiLight.position.set(0, 30, 0);
scene.add(hemiLight);

const dirLight = new THREE.DirectionalLight(0xfff5e0, 1.25);
dirLight.position.set(18, 28, 16);
dirLight.castShadow = true;
dirLight.shadow.mapSize.width = 2048;
dirLight.shadow.mapSize.height = 2048;
dirLight.shadow.camera.near = 2;
dirLight.shadow.camera.far = 80;
const d = 24;
dirLight.shadow.camera.left = -d;
dirLight.shadow.camera.right = d;
dirLight.shadow.camera.top = d;
dirLight.shadow.camera.bottom = -d;
scene.add(dirLight);

// ==========================================
// 4. 建立 40x40 草地與十字道路
// ==========================================
const groundGeo = new THREE.PlaneGeometry(TOWN_SIZE, TOWN_SIZE);
const groundMat = new THREE.MeshStandardMaterial({
  color: 0x5ca84b,
  roughness: 0.9,
});
const ground = new THREE.Mesh(groundGeo, groundMat);
ground.rotation.x = -Math.PI / 2;
ground.receiveShadow = true;
scene.add(ground);

// 十字道路材質（深灰柏油路）
const roadMat = new THREE.MeshStandardMaterial({
  color: 0x3b3f4a,
  roughness: 0.85,
});

// 東西向道路（沿 X 軸）
const roadEW = new THREE.Mesh(new THREE.BoxGeometry(TOWN_SIZE, 0.06, 5.2), roadMat);
roadEW.position.set(0, 0.03, 0);
roadEW.receiveShadow = true;
scene.add(roadEW);

// 南北向道路（沿 Z 軸）
const roadNS = new THREE.Mesh(new THREE.BoxGeometry(5.2, 0.06, TOWN_SIZE), roadMat);
roadNS.position.set(0, 0.03, 0);
roadNS.receiveShadow = true;
scene.add(roadNS);

// 十字路口中心標線裝飾（內建幾何方塊）
const lineMat = new THREE.MeshStandardMaterial({ color: 0xf4e89c, roughness: 0.7 });
for (let i = -15; i <= 15; i += 5) {
  if (Math.abs(i) < 3) continue;
  const hLine = new THREE.Mesh(new THREE.BoxGeometry(1.8, 0.07, 0.25), lineMat);
  hLine.position.set(i, 0.035, 0);
  hLine.receiveShadow = true;
  scene.add(hLine);

  const vLine = new THREE.Mesh(new THREE.BoxGeometry(0.25, 0.07, 1.8), lineMat);
  vLine.position.set(0, 0.035, i);
  vLine.receiveShadow = true;
  scene.add(vLine);
}

// ==========================================
// 5. 建立 4 棟建築 + 公共廁所（含電玩店與圖書館）
// ==========================================
// 存放每棟建築、公共廁所與樹木的碰撞箱資訊：{ minX, maxX, minZ, maxZ }
const buildingColliders = [];

// 建立霓虹粉紅字電玩店招牌的 CanvasTexture
function createArcadeSignTexture() {
  const canvas = document.createElement("canvas");
  canvas.width = 512;
  canvas.height = 140;
  const ctx = canvas.getContext("2d");

  ctx.fillStyle = "#170926";
  ctx.fillRect(0, 0, canvas.width, canvas.height);

  ctx.strokeStyle = "#ff4fd8";
  ctx.lineWidth = 8;
  ctx.strokeRect(8, 8, canvas.width - 16, canvas.height - 16);

  ctx.font = "bold 54px 'Microsoft JhengHei', 'Noto Sans TC', sans-serif";
  ctx.textAlign = "center";
  ctx.textBaseline = "middle";
  ctx.shadowColor = "#ff4fd8";
  ctx.shadowBlur = 22;
  ctx.fillStyle = "#ff77e9";
  ctx.fillText("GAME 電玩店", canvas.width / 2, canvas.height / 2 + 2);

  const texture = new THREE.CanvasTexture(canvas);
  texture.colorSpace = THREE.SRGBColorSpace;
  return texture;
}

// 建立溫馨木質圖書館招牌的 CanvasTexture
function createLibrarySignTexture() {
  const canvas = document.createElement("canvas");
  canvas.width = 512;
  canvas.height = 130;
  const ctx = canvas.getContext("2d");

  ctx.fillStyle = "#4a2e1b";
  ctx.fillRect(0, 0, canvas.width, canvas.height);

  ctx.strokeStyle = "#e6c280";
  ctx.lineWidth = 8;
  ctx.strokeRect(8, 8, canvas.width - 16, canvas.height - 16);

  ctx.font = "bold 50px 'Microsoft JhengHei', 'Noto Sans TC', sans-serif";
  ctx.textAlign = "center";
  ctx.textBaseline = "middle";
  ctx.fillStyle = "#fff3d6";
  ctx.fillText("LIBRARY 圖書館", canvas.width / 2, canvas.height / 2 + 2);

  const texture = new THREE.CanvasTexture(canvas);
  texture.colorSpace = THREE.SRGBColorSpace;
  return texture;
}

// 建立公共廁所招牌的 CanvasTexture
function createRestroomSignTexture() {
  const canvas = document.createElement("canvas");
  canvas.width = 512;
  canvas.height = 128;
  const ctx = canvas.getContext("2d");

  ctx.fillStyle = "#1565c0";
  ctx.fillRect(0, 0, canvas.width, canvas.height);

  ctx.strokeStyle = "#ffffff";
  ctx.lineWidth = 8;
  ctx.strokeRect(8, 8, canvas.width - 16, canvas.height - 16);

  ctx.font = "bold 48px 'Microsoft JhengHei', 'Noto Sans TC', sans-serif";
  ctx.textAlign = "center";
  ctx.textBaseline = "middle";
  ctx.fillStyle = "#ffffff";
  ctx.fillText("WC 公共廁所", canvas.width / 2, canvas.height / 2 + 2);

  const texture = new THREE.CanvasTexture(canvas);
  texture.colorSpace = THREE.SRGBColorSpace;
  return texture;
}

/**
 * 建立一般房子（方塊主體 + 四角錐屋頂）
 */
function createHouse({ x, z, width, depth, height, wallColor, roofColor, roofHeight }) {
  const group = new THREE.Group();
  group.position.set(x, 0, z);

  const bodyMesh = new THREE.Mesh(
    new THREE.BoxGeometry(width, height, depth),
    new THREE.MeshStandardMaterial({ color: wallColor, roughness: 0.75 })
  );
  bodyMesh.position.y = height / 2;
  bodyMesh.castShadow = true;
  bodyMesh.receiveShadow = true;
  group.add(bodyMesh);

  const radius = Math.hypot(width, depth) * 0.54;
  const roofMesh = new THREE.Mesh(
    new THREE.ConeGeometry(radius, roofHeight, 4),
    new THREE.MeshStandardMaterial({ color: roofColor, roughness: 0.7 })
  );
  roofMesh.position.y = height + roofHeight / 2;
  roofMesh.rotation.y = Math.PI / 4;
  roofMesh.castShadow = true;
  group.add(roofMesh);

  const winMat = new THREE.MeshStandardMaterial({
    color: 0xfff3b0,
    emissive: 0x332800,
    roughness: 0.3,
  });
  const win1 = new THREE.Mesh(new THREE.BoxGeometry(1.1, 1.1, 0.16), winMat);
  win1.position.set(-width * 0.24, height * 0.52, depth / 2 + 0.05);
  group.add(win1);

  const win2 = new THREE.Mesh(new THREE.BoxGeometry(1.1, 1.1, 0.16), winMat);
  win2.position.set(width * 0.24, height * 0.52, depth / 2 + 0.05);
  group.add(win2);

  scene.add(group);

  buildingColliders.push({
    minX: x - width / 2,
    maxX: x + width / 2,
    minZ: z - depth / 2,
    maxZ: z + depth / 2,
  });
}

/**
 * 建立 3D 圖書館（木質牆面、雙柱門廊、大窗戶、LIBRARY 圖書館招牌）
 */
function createLibrary(x, z) {
  const width = 7.4;
  const depth = 6.4;
  const height = 4.2;

  const group = new THREE.Group();
  group.position.set(x, 0, z);

  const body = new THREE.Mesh(
    new THREE.BoxGeometry(width, height, depth),
    new THREE.MeshStandardMaterial({ color: 0xe6d2b5, roughness: 0.8 })
  );
  body.position.y = height / 2;
  body.castShadow = true;
  body.receiveShadow = true;
  group.add(body);

  const roof = new THREE.Mesh(
    new THREE.ConeGeometry(Math.hypot(width, depth) * 0.54, 2.4, 4),
    new THREE.MeshStandardMaterial({ color: 0x6b3e26, roughness: 0.75 })
  );
  roof.position.y = height + 1.2;
  roof.rotation.y = Math.PI / 4;
  roof.castShadow = true;
  group.add(roof);

  const step = new THREE.Mesh(
    new THREE.BoxGeometry(3.2, 0.22, 1.0),
    new THREE.MeshStandardMaterial({ color: 0xc2b2a3, roughness: 0.9 })
  );
  step.position.set(0, 0.11, depth / 2 + 0.45);
  step.receiveShadow = true;
  group.add(step);

  const pillarMat = new THREE.MeshStandardMaterial({ color: 0xf7efe1, roughness: 0.6 });
  const leftPillar = new THREE.Mesh(new THREE.CylinderGeometry(0.18, 0.2, 2.8, 12), pillarMat);
  leftPillar.position.set(-1.25, 1.4, depth / 2 + 0.6);
  leftPillar.castShadow = true;
  group.add(leftPillar);

  const rightPillar = new THREE.Mesh(new THREE.CylinderGeometry(0.18, 0.2, 2.8, 12), pillarMat);
  rightPillar.position.set(1.25, 1.4, depth / 2 + 0.6);
  rightPillar.castShadow = true;
  group.add(rightPillar);

  const libDoor = new THREE.Mesh(
    new THREE.BoxGeometry(1.5, 2.3, 0.15),
    new THREE.MeshStandardMaterial({ color: 0x5c3a21, roughness: 0.7 })
  );
  libDoor.position.set(0, 1.15, depth / 2 + 0.04);
  group.add(libDoor);

  const winMat = new THREE.MeshStandardMaterial({
    color: 0xfff0b3,
    emissive: 0x443311,
    roughness: 0.3,
  });
  const leftWin = new THREE.Mesh(new THREE.BoxGeometry(1.4, 1.8, 0.14), winMat);
  leftWin.position.set(-2.45, 2.1, depth / 2 + 0.04);
  group.add(leftWin);

  const rightWin = new THREE.Mesh(new THREE.BoxGeometry(1.4, 1.8, 0.14), winMat);
  rightWin.position.set(2.45, 2.1, depth / 2 + 0.04);
  group.add(rightWin);

  const libSignTex = createLibrarySignTexture();
  const libSign = new THREE.Mesh(
    new THREE.BoxGeometry(4.8, 1.2, 0.24),
    new THREE.MeshStandardMaterial({
      map: libSignTex,
      roughness: 0.4,
    })
  );
  libSign.position.set(0, height + 0.35, depth / 2 + 0.2);
  libSign.castShadow = true;
  group.add(libSign);

  scene.add(group);

  buildingColliders.push({
    minX: x - width / 2,
    maxX: x + width / 2,
    minZ: z - depth / 2,
    maxZ: z + depth / 2 + 0.6,
  });
}

/**
 * 建立公共廁所（淺灰磁磚牆、平頂屋簷、WC 公共廁所招牌與兩扇門）
 */
function createRestroom(x, z, rotY = 0) {
  const width = 4.4;
  const depth = 3.2;
  const height = 2.8;

  const group = new THREE.Group();
  group.position.set(x, 0, z);
  group.rotation.y = rotY;

  // 廁所主體
  const body = new THREE.Mesh(
    new THREE.BoxGeometry(width, height, depth),
    new THREE.MeshStandardMaterial({ color: 0xeef3f8, roughness: 0.7 })
  );
  body.position.y = height / 2;
  body.castShadow = true;
  body.receiveShadow = true;
  group.add(body);

  // 屋頂挑簷
  const roof = new THREE.Mesh(
    new THREE.BoxGeometry(width + 0.5, 0.28, depth + 0.5),
    new THREE.MeshStandardMaterial({ color: 0x2b6cb0, roughness: 0.6 })
  );
  roof.position.y = height + 0.14;
  roof.castShadow = true;
  group.add(roof);

  // 兩扇門（左藍、右粉）
  const door1 = new THREE.Mesh(
    new THREE.BoxGeometry(0.95, 2.0, 0.12),
    new THREE.MeshStandardMaterial({ color: 0x3182ce, roughness: 0.5 })
  );
  door1.position.set(-0.95, 1.0, depth / 2 + 0.04);
  group.add(door1);

  const door2 = new THREE.Mesh(
    new THREE.BoxGeometry(0.95, 2.0, 0.12),
    new THREE.MeshStandardMaterial({ color: 0xd53f8c, roughness: 0.5 })
  );
  door2.position.set(0.95, 1.0, depth / 2 + 0.04);
  group.add(door2);

  // WC 公共廁所招牌
  const signTex = createRestroomSignTexture();
  const sign = new THREE.Mesh(
    new THREE.BoxGeometry(3.4, 0.85, 0.2),
    new THREE.MeshStandardMaterial({ map: signTex, roughness: 0.4 })
  );
  sign.position.set(0, height + 0.72, depth / 2 + 0.1);
  sign.castShadow = true;
  group.add(sign);

  scene.add(group);

  // 加入碰撞箱（依旋轉角度計算軸對齊包圍盒）
  const cos = Math.abs(Math.cos(rotY));
  const sin = Math.abs(Math.sin(rotY));
  const boxW = width * cos + depth * sin;
  const boxD = width * sin + depth * cos;

  buildingColliders.push({
    minX: x - boxW / 2,
    maxX: x + boxW / 2,
    minZ: z - boxD / 2,
    maxZ: z + boxD / 2,
  });
}

// 兩棟不同顏色的普通房子
createHouse({
  x: -11,
  z: -11,
  width: 6.4,
  depth: 6.4,
  height: 3.8,
  wallColor: 0xf2c166, // 暖黃牆面
  roofColor: 0xc94a38, // 磚紅屋頂
  roofHeight: 2.8,
});

createHouse({
  x: 11,
  z: -11,
  width: 6.2,
  depth: 6.2,
  height: 3.6,
  wallColor: 0x7ec8e3, // 天藍牆面
  roofColor: 0x3d5a80, // 深藍屋頂
  roofHeight: 2.6,
});

// 左下方 3D 圖書館
createLibrary(-11, 11);

// 道路旁公共廁所（位於北側十字路口西側草地旁）
createRestroom(-6.5, -4.6, 0);

// 第四棟：深紫色大電玩店（位於右下方草地區）
const arcadeShopPos = { x: 11, z: 10.5 };
const shopWidth = 8.2;
const shopDepth = 7.4;
const shopHeight = 4.6;
const shopRoofHeight = 3.2;

const shopGroup = new THREE.Group();
shopGroup.position.set(arcadeShopPos.x, 0, arcadeShopPos.z);

const purpleWallMat = new THREE.MeshStandardMaterial({
  color: 0x3b1566,
  roughness: 0.6,
});
const doorWidth = 1.6;
const doorHeight = 2.5;
const sideWallWidth = (shopWidth - doorWidth) / 2;

const leftWall = new THREE.Mesh(
  new THREE.BoxGeometry(sideWallWidth, shopHeight, shopDepth),
  purpleWallMat
);
leftWall.position.set(-doorWidth / 2 - sideWallWidth / 2, shopHeight / 2, 0);
leftWall.castShadow = true;
leftWall.receiveShadow = true;
shopGroup.add(leftWall);

const rightWall = new THREE.Mesh(
  new THREE.BoxGeometry(sideWallWidth, shopHeight, shopDepth),
  purpleWallMat
);
rightWall.position.set(doorWidth / 2 + sideWallWidth / 2, shopHeight / 2, 0);
rightWall.castShadow = true;
rightWall.receiveShadow = true;
shopGroup.add(rightWall);

const topWallHeight = shopHeight - doorHeight;
const topWall = new THREE.Mesh(
  new THREE.BoxGeometry(doorWidth, topWallHeight, shopDepth),
  purpleWallMat
);
topWall.position.set(0, doorHeight + topWallHeight / 2, 0);
topWall.castShadow = true;
topWall.receiveShadow = true;
shopGroup.add(topWall);

const shopFloor = new THREE.Mesh(
  new THREE.BoxGeometry(doorWidth + 0.4, 0.08, shopDepth * 0.6),
  new THREE.MeshStandardMaterial({ color: 0x24103a, roughness: 0.5 })
);
shopFloor.position.set(0, 0.04, shopDepth * 0.18);
shopFloor.receiveShadow = true;
shopGroup.add(shopFloor);

const shopRoof = new THREE.Mesh(
  new THREE.ConeGeometry(Math.hypot(shopWidth, shopDepth) * 0.55, shopRoofHeight, 4),
  new THREE.MeshStandardMaterial({ color: 0x240c42, roughness: 0.65 })
);
shopRoof.position.y = shopHeight + shopRoofHeight / 2;
shopRoof.rotation.y = Math.PI / 4;
shopRoof.castShadow = true;
shopGroup.add(shopRoof);

const signTexture = createArcadeSignTexture();
const signBoard = new THREE.Mesh(
  new THREE.BoxGeometry(5.6, 1.55, 0.28),
  new THREE.MeshStandardMaterial({
    map: signTexture,
    emissiveMap: signTexture,
    emissive: new THREE.Color(0xffffff),
    emissiveIntensity: 0.65,
    roughness: 0.3,
  })
);
signBoard.position.set(0, shopHeight + 0.95, shopDepth / 2 - 0.5);
signBoard.castShadow = true;
shopGroup.add(signBoard);

const doorPivot = new THREE.Group();
doorPivot.position.set(-doorWidth / 2, 0, shopDepth / 2);

const doorMesh = new THREE.Mesh(
  new THREE.BoxGeometry(doorWidth, doorHeight, 0.16),
  new THREE.MeshStandardMaterial({
    color: 0xff4fd8,
    emissive: 0x440a38,
    roughness: 0.4,
  })
);
doorMesh.position.set(doorWidth / 2, doorHeight / 2, 0);
doorMesh.castShadow = true;
doorPivot.add(doorMesh);
shopGroup.add(doorPivot);

scene.add(shopGroup);

buildingColliders.push({
  minX: arcadeShopPos.x - shopWidth / 2,
  maxX: arcadeShopPos.x - doorWidth / 2,
  minZ: arcadeShopPos.z - shopDepth / 2,
  maxZ: arcadeShopPos.z + shopDepth / 2,
});
buildingColliders.push({
  minX: arcadeShopPos.x + doorWidth / 2,
  maxX: arcadeShopPos.x + shopWidth / 2,
  minZ: arcadeShopPos.z - shopDepth / 2,
  maxZ: arcadeShopPos.z + shopDepth / 2,
});
buildingColliders.push({
  minX: arcadeShopPos.x - doorWidth / 2,
  maxX: arcadeShopPos.x + doorWidth / 2,
  minZ: arcadeShopPos.z - shopDepth / 2,
  maxZ: arcadeShopPos.z - shopDepth / 2 + 0.6,
});

const doorWorldPos = new THREE.Vector3(
  arcadeShopPos.x,
  0,
  arcadeShopPos.z + shopDepth / 2 + 0.4
);

// ==========================================
// 6. 建立 8 棵樹
// ==========================================
const trunkMat = new THREE.MeshStandardMaterial({ color: 0x7c4d2b, roughness: 0.9 });
const foliageMat1 = new THREE.MeshStandardMaterial({ color: 0x2e8b57, roughness: 0.8 });
const foliageMat2 = new THREE.MeshStandardMaterial({ color: 0x3ca35b, roughness: 0.8 });

const treePositions = [
  [-16, -4],
  [-4, -16],
  [4, -16],
  [16, -4],
  [-16, 4],
  [-4, 16],
  [5.5, 15.5],
  [16.5, 4],
];

treePositions.forEach(([tx, tz], idx) => {
  const tree = new THREE.Group();
  tree.position.set(tx, 0, tz);

  const trunk = new THREE.Mesh(new THREE.CylinderGeometry(0.28, 0.38, 1.8, 10), trunkMat);
  trunk.position.y = 0.9;
  trunk.castShadow = true;
  tree.add(trunk);

  const crown = new THREE.Mesh(
    new THREE.ConeGeometry(1.55, 3.1, 10),
    idx % 2 === 0 ? foliageMat1 : foliageMat2
  );
  crown.position.y = 3.1;
  crown.castShadow = true;
  tree.add(crown);

  scene.add(tree);

  buildingColliders.push({
    minX: tx - 0.45,
    maxX: tx + 0.45,
    minZ: tz - 0.45,
    maxZ: tz + 0.45,
  });
});

// ==========================================
// 7. 建立 3 隻可愛 3D 小動物（小熊、小兔、小貓）
// ==========================================
const animals = [];
const eyeMat = new THREE.MeshStandardMaterial({ color: 0x1a1a1a, roughness: 0.2 });

function createBear(x, z, rotY = 0) {
  const group = new THREE.Group();
  group.position.set(x, 0, z);
  group.rotation.y = rotY;

  const furMat = new THREE.MeshStandardMaterial({ color: 0x9c6239, roughness: 0.85 });
  const snoutMat = new THREE.MeshStandardMaterial({ color: 0xd9b38c, roughness: 0.8 });

  const body = new THREE.Mesh(new THREE.SphereGeometry(0.55, 16, 14), furMat);
  body.scale.set(1, 1.1, 0.9);
  body.position.y = 0.58;
  body.castShadow = true;
  group.add(body);

  const head = new THREE.Mesh(new THREE.SphereGeometry(0.42, 16, 14), furMat);
  head.position.y = 1.32;
  head.castShadow = true;
  group.add(head);

  const earGeo = new THREE.SphereGeometry(0.15, 12, 12);
  const leftEar = new THREE.Mesh(earGeo, furMat);
  leftEar.position.set(-0.32, 1.66, 0);
  group.add(leftEar);
  const rightEar = new THREE.Mesh(earGeo, furMat);
  rightEar.position.set(0.32, 1.66, 0);
  group.add(rightEar);

  const snout = new THREE.Mesh(new THREE.SphereGeometry(0.16, 12, 10), snoutMat);
  snout.scale.set(1.1, 0.85, 0.7);
  snout.position.set(0, 1.24, 0.36);
  group.add(snout);

  const nose = new THREE.Mesh(new THREE.SphereGeometry(0.06, 10, 10), eyeMat);
  nose.position.set(0, 1.28, 0.46);
  group.add(nose);

  const eyeGeo = new THREE.SphereGeometry(0.05, 10, 10);
  const leftEye = new THREE.Mesh(eyeGeo, eyeMat);
  leftEye.position.set(-0.14, 1.4, 0.37);
  group.add(leftEye);
  const rightEye = new THREE.Mesh(eyeGeo, eyeMat);
  rightEye.position.set(0.14, 1.4, 0.37);
  group.add(rightEye);

  scene.add(group);
  animals.push({ group, baseY: 0, phase: 0, bobAmp: 0.06, speed: 2.2 });
}

function createBunny(x, z, rotY = 0) {
  const group = new THREE.Group();
  group.position.set(x, 0, z);
  group.rotation.y = rotY;

  const furMat = new THREE.MeshStandardMaterial({ color: 0xf7f7f7, roughness: 0.8 });
  const pinkMat = new THREE.MeshStandardMaterial({ color: 0xffb3c6, roughness: 0.7 });

  const body = new THREE.Mesh(new THREE.SphereGeometry(0.38, 16, 14), furMat);
  body.scale.set(1, 1.15, 0.95);
  body.position.y = 0.4;
  body.castShadow = true;
  group.add(body);

  const head = new THREE.Mesh(new THREE.SphereGeometry(0.3, 16, 14), furMat);
  head.position.y = 0.92;
  head.castShadow = true;
  group.add(head);

  const earGeo = new THREE.CylinderGeometry(0.06, 0.08, 0.55, 10);
  const leftEar = new THREE.Mesh(earGeo, furMat);
  leftEar.position.set(-0.12, 1.38, 0);
  leftEar.rotation.z = 0.14;
  group.add(leftEar);

  const rightEar = new THREE.Mesh(earGeo, furMat);
  rightEar.position.set(0.12, 1.38, 0);
  rightEar.rotation.z = -0.14;
  group.add(rightEar);

  const tail = new THREE.Mesh(new THREE.SphereGeometry(0.12, 10, 10), furMat);
  tail.position.set(0, 0.34, -0.36);
  group.add(tail);

  const eyeGeo = new THREE.SphereGeometry(0.04, 10, 10);
  const leftEye = new THREE.Mesh(eyeGeo, eyeMat);
  leftEye.position.set(-0.1, 0.98, 0.26);
  group.add(leftEye);
  const rightEye = new THREE.Mesh(eyeGeo, eyeMat);
  rightEye.position.set(0.1, 0.98, 0.26);
  group.add(rightEye);

  const nose = new THREE.Mesh(new THREE.SphereGeometry(0.04, 8, 8), pinkMat);
  nose.position.set(0, 0.9, 0.29);
  group.add(nose);

  scene.add(group);
  animals.push({ group, baseY: 0, phase: 1.5, bobAmp: 0.22, speed: 3.8 });
}

function createCat(x, z, rotY = 0) {
  const group = new THREE.Group();
  group.position.set(x, 0, z);
  group.rotation.y = rotY;

  const furMat = new THREE.MeshStandardMaterial({ color: 0xf4a261, roughness: 0.8 });

  const body = new THREE.Mesh(new THREE.BoxGeometry(0.45, 0.4, 0.72), furMat);
  body.position.y = 0.28;
  body.castShadow = true;
  group.add(body);

  const head = new THREE.Mesh(new THREE.SphereGeometry(0.28, 16, 14), furMat);
  head.position.set(0, 0.62, 0.32);
  head.castShadow = true;
  group.add(head);

  const earGeo = new THREE.ConeGeometry(0.1, 0.22, 4);
  const leftEar = new THREE.Mesh(earGeo, furMat);
  leftEar.position.set(-0.16, 0.9, 0.3);
  group.add(leftEar);
  const rightEar = new THREE.Mesh(earGeo, furMat);
  rightEar.position.set(0.16, 0.9, 0.3);
  group.add(rightEar);

  const tail = new THREE.Mesh(new THREE.CylinderGeometry(0.04, 0.05, 0.55, 8), furMat);
  tail.position.set(0, 0.5, -0.4);
  tail.rotation.x = -0.45;
  group.add(tail);

  const eyeGeo = new THREE.SphereGeometry(0.038, 10, 10);
  const leftEye = new THREE.Mesh(eyeGeo, eyeMat);
  leftEye.position.set(-0.1, 0.66, 0.56);
  group.add(leftEye);
  const rightEye = new THREE.Mesh(eyeGeo, eyeMat);
  rightEye.position.set(0.1, 0.66, 0.56);
  group.add(rightEye);

  scene.add(group);
  animals.push({ group, baseY: 0, phase: 2.8, bobAmp: 0.04, speed: 2.8 });
}

createBear(-7.8, 15.6, Math.PI * 0.2);
createBunny(-14.6, 15.2, Math.PI * 0.35);
createCat(-4.6, 5.2, Math.PI * 0.4);

// ==========================================
// 8. 建立小鎮居民（3 位 3D 路人，會微微點頭與擺手致意）
// ==========================================
const npcs = [];
const npcSkinMat = new THREE.MeshStandardMaterial({ color: 0xffcfa3, roughness: 0.65 });
const npcPantsMat = new THREE.MeshStandardMaterial({ color: 0x374151, roughness: 0.75 });

function createNpc({ x, z, rotY = 0, shirtColor, hairColor, phase = 0 }) {
  const group = new THREE.Group();
  group.position.set(x, 0, z);
  group.rotation.y = rotY;

  const shirt = new THREE.Mesh(
    new THREE.BoxGeometry(0.8, 1.0, 0.48),
    new THREE.MeshStandardMaterial({ color: shirtColor, roughness: 0.65 })
  );
  shirt.position.y = 1.3;
  shirt.castShadow = true;
  group.add(shirt);

  const headGroup = new THREE.Group();
  headGroup.position.y = 2.22;

  const head = new THREE.Mesh(new THREE.SphereGeometry(0.38, 16, 14), npcSkinMat);
  head.castShadow = true;
  headGroup.add(head);

  const hair = new THREE.Mesh(
    new THREE.SphereGeometry(0.4, 16, 12, 0, Math.PI * 2, 0, Math.PI * 0.55),
    new THREE.MeshStandardMaterial({ color: hairColor, roughness: 0.7 })
  );
  hair.position.y = 0.04;
  headGroup.add(hair);

  const leftEye = new THREE.Mesh(new THREE.SphereGeometry(0.045, 8, 8), eyeMat);
  leftEye.position.set(-0.13, 0.04, 0.35);
  headGroup.add(leftEye);

  const rightEye = new THREE.Mesh(new THREE.SphereGeometry(0.045, 8, 8), eyeMat);
  rightEye.position.set(0.13, 0.04, 0.35);
  headGroup.add(rightEye);

  group.add(headGroup);

  const leftLeg = new THREE.Mesh(new THREE.CylinderGeometry(0.14, 0.13, 0.8, 10), npcPantsMat);
  leftLeg.position.set(-0.2, 0.4, 0);
  leftLeg.castShadow = true;
  group.add(leftLeg);

  const rightLeg = new THREE.Mesh(new THREE.CylinderGeometry(0.14, 0.13, 0.8, 10), npcPantsMat);
  rightLeg.position.set(0.2, 0.4, 0);
  rightLeg.castShadow = true;
  group.add(rightLeg);

  const waveArmPivot = new THREE.Group();
  waveArmPivot.position.set(0.54, 1.72, 0);
  const armMesh = new THREE.Mesh(new THREE.CylinderGeometry(0.12, 0.11, 0.78, 10), npcSkinMat);
  armMesh.position.y = -0.34;
  armMesh.castShadow = true;
  waveArmPivot.add(armMesh);
  group.add(waveArmPivot);

  scene.add(group);
  npcs.push({ headGroup, waveArmPivot, phase });

  buildingColliders.push({
    minX: x - 0.45,
    maxX: x + 0.45,
    minZ: z - 0.45,
    maxZ: z + 0.45,
  });
}

// 放置 3 位居民在小鎮不同角落
createNpc({ x: 4.5, z: 6.2, rotY: Math.PI * 0.75, shirtColor: 0x10b981, hairColor: 0x1f2937, phase: 0 });
createNpc({ x: -5.2, z: -8.5, rotY: Math.PI * 0.25, shirtColor: 0xf59e0b, hairColor: 0x4b2c20, phase: 1.7 });
createNpc({ x: 6.8, z: -5.5, rotY: -Math.PI * 0.4, shirtColor: 0x8b5cf6, hairColor: 0x111827, phase: 3.1 });

// ==========================================
// 9. 建立主角（方塊身體、球形頭、圓柱手腳、紅色帽子）
// ==========================================
const playerRoot = new THREE.Group();
playerRoot.position.set(0, 0, 6.5);
scene.add(playerRoot);

const playerBodyGroup = new THREE.Group();
playerRoot.add(playerBodyGroup);

const shirtMat = new THREE.MeshStandardMaterial({ color: 0x2b7de9, roughness: 0.6 });
const skinMat = new THREE.MeshStandardMaterial({ color: 0xffcfa3, roughness: 0.65 });
const pantsMat = new THREE.MeshStandardMaterial({ color: 0x2d3748, roughness: 0.75 });
const hatMat = new THREE.MeshStandardMaterial({ color: 0xe62e2d, roughness: 0.5 });

const torso = new THREE.Mesh(new THREE.BoxGeometry(0.85, 1.05, 0.5), shirtMat);
torso.position.y = 1.35;
torso.castShadow = true;
playerBodyGroup.add(torso);

const head = new THREE.Mesh(new THREE.SphereGeometry(0.42, 20, 16), skinMat);
head.position.y = 2.3;
head.castShadow = true;
playerBodyGroup.add(head);

const capTop = new THREE.Mesh(
  new THREE.SphereGeometry(0.44, 20, 12, 0, Math.PI * 2, 0, Math.PI / 2),
  hatMat
);
capTop.position.set(0, 2.34, 0);
capTop.castShadow = true;
playerBodyGroup.add(capTop);

const capBrim = new THREE.Mesh(new THREE.BoxGeometry(0.56, 0.08, 0.36), hatMat);
capBrim.position.set(0, 2.35, 0.32);
capBrim.castShadow = true;
playerBodyGroup.add(capBrim);

const leftArmPivot = new THREE.Group();
leftArmPivot.position.set(-0.58, 1.78, 0);
const leftArm = new THREE.Mesh(new THREE.CylinderGeometry(0.13, 0.12, 0.85, 12), skinMat);
leftArm.position.y = -0.36;
leftArm.castShadow = true;
leftArmPivot.add(leftArm);
playerBodyGroup.add(leftArmPivot);

const rightArmPivot = new THREE.Group();
rightArmPivot.position.set(0.58, 1.78, 0);
const rightArm = new THREE.Mesh(new THREE.CylinderGeometry(0.13, 0.12, 0.85, 12), skinMat);
rightArm.position.y = -0.36;
rightArm.castShadow = true;
rightArmPivot.add(rightArm);
playerBodyGroup.add(rightArmPivot);

const leftLegPivot = new THREE.Group();
leftLegPivot.position.set(-0.22, 0.82, 0);
const leftLeg = new THREE.Mesh(new THREE.CylinderGeometry(0.15, 0.14, 0.82, 12), pantsMat);
leftLeg.position.y = -0.41;
leftLeg.castShadow = true;
leftLegPivot.add(leftLeg);
playerBodyGroup.add(leftLegPivot);

const rightLegPivot = new THREE.Group();
rightLegPivot.position.set(0.22, 0.82, 0);
const rightLeg = new THREE.Mesh(new THREE.CylinderGeometry(0.15, 0.14, 0.82, 12), pantsMat);
rightLeg.position.y = -0.41;
rightLeg.castShadow = true;
rightLegPivot.add(rightLeg);
playerBodyGroup.add(rightLegPivot);

let walkCycle = 0;

// ==========================================
// 10. 碰撞偵測與提示 / 橫幅輔助函式
// ==========================================
function isColliding(nextX, nextZ, radius = 0.48) {
  if (
    nextX < -BOUND_LIMIT ||
    nextX > BOUND_LIMIT ||
    nextZ < -BOUND_LIMIT ||
    nextZ > BOUND_LIMIT
  ) {
    return true;
  }

  for (const box of buildingColliders) {
    if (
      nextX + radius > box.minX &&
      nextX - radius < box.maxX &&
      nextZ + radius > box.minZ &&
      nextZ - radius < box.maxZ
    ) {
      return true;
    }
  }

  return false;
}

function setPrompt(msg) {
  if (!msg) {
    promptText.textContent = "";
    promptText.classList.remove("show");
  } else {
    promptText.textContent = msg;
    promptText.classList.add("show");
  }
}

function showClearBanner(score) {
  clearBanner.textContent = `闖關完成！得分 ${score} / 3`;
  clearBanner.classList.add("show");
  if (bannerTimeoutId) clearTimeout(bannerTimeoutId);
  bannerTimeoutId = setTimeout(() => {
    clearBanner.classList.remove("show");
  }, 4500);
}

// ==========================================
// 11. 開門、進店、啟動 p5.js 遊戲與回小鎮流程
// ==========================================
function triggerInteractE() {
  if (gameState !== "exploring" || transitionLock) return;

  const distToDoor = Math.hypot(
    playerRoot.position.x - doorWorldPos.x,
    playerRoot.position.z - doorWorldPos.z
  );

  if (distToDoor <= 2.0) {
    transitionLock = true;
    gameState = "opening_door";
    doorTargetAngle = -Math.PI / 2;
    setPrompt("");
  }
}

function enterArcadeGame() {
  gameState = "in_game";
  fadeOverlay.classList.add("active");

  setTimeout(() => {
    gameModal.classList.add("open");
    gameFrame.onload = () => {
      try {
        gameFrame.contentWindow.focus();
      } catch (_) {}
    };
    gameFrame.src = "./game/index.html?v=" + Date.now();
    fadeOverlay.classList.remove("active");
    transitionLock = false;
  }, 360);
}

function handleGameCleared(score) {
  if (gameState !== "in_game") return;

  fadeOverlay.classList.add("active");

  setTimeout(() => {
    gameModal.classList.remove("open");
    gameFrame.src = "about:blank";

    playerRoot.position.set(
      arcadeShopPos.x,
      0,
      arcadeShopPos.z + shopDepth / 2 - 0.35
    );
    playerRoot.rotation.y = 0;

    gameState = "exiting_shop";
    celebrateTimer = 1.35;
    showClearBanner(score);

    fadeOverlay.classList.remove("active");
  }, 320);
}

window.addEventListener("message", (event) => {
  const data = event.data;
  if (data && data.type === "game-cleared") {
    const score = typeof data.score === "number" ? data.score : 0;
    handleGameCleared(score);
  }
});

// ==========================================
// 12. 鍵盤與手機觸控按鈕事件綁定
// ==========================================
window.addEventListener("keydown", (e) => {
  if (gameState === "in_game") return;

  switch (e.code) {
    case "ArrowUp":
    case "KeyW":
      inputState.up = true;
      break;
    case "ArrowDown":
    case "KeyS":
      inputState.down = true;
      break;
    case "ArrowLeft":
    case "KeyA":
      inputState.left = true;
      break;
    case "ArrowRight":
    case "KeyD":
      inputState.right = true;
      break;
    case "KeyE":
      triggerInteractE();
      break;
  }
});

window.addEventListener("keyup", (e) => {
  switch (e.code) {
    case "ArrowUp":
    case "KeyW":
      inputState.up = false;
      break;
    case "ArrowDown":
    case "KeyS":
      inputState.down = false;
      break;
    case "ArrowLeft":
    case "KeyA":
      inputState.left = false;
      break;
    case "ArrowRight":
    case "KeyD":
      inputState.right = false;
      break;
  }
});

document.querySelectorAll(".dir-btn").forEach((btn) => {
  const dir = btn.dataset.dir;

  const press = (ev) => {
    ev.preventDefault();
    inputState[dir] = true;
    btn.classList.add("pressed");
  };

  const release = (ev) => {
    ev.preventDefault();
    inputState[dir] = false;
    btn.classList.remove("pressed");
  };

  btn.addEventListener("pointerdown", press);
  btn.addEventListener("pointerup", release);
  btn.addEventListener("pointerleave", release);
  btn.addEventListener("pointercancel", release);
});

actionEBtn.addEventListener("pointerdown", (ev) => {
  ev.preventDefault();
  actionEBtn.classList.add("pressed");
  triggerInteractE();
});

const releaseE = (ev) => {
  ev.preventDefault();
  actionEBtn.classList.remove("pressed");
};

actionEBtn.addEventListener("pointerup", releaseE);
actionEBtn.addEventListener("pointerleave", releaseE);
actionEBtn.addEventListener("pointercancel", releaseE);

window.addEventListener("resize", () => {
  camera.aspect = window.innerWidth / window.innerHeight;
  camera.updateProjectionMatrix();
  renderer.setSize(window.innerWidth, window.innerHeight);
});

// ==========================================
// 13. 主迴圈：更新居民與動物動作、角色移動與相機跟隨
// ==========================================
const clock = new THREE.Clock();

function animate() {
  requestAnimationFrame(animate);
  const dt = Math.min(clock.getDelta(), 0.05);
  const elapsed = clock.elapsedTime;

  // 讓 3D 小動物輕微上下跳動 / 呼吸
  for (const a of animals) {
    a.group.position.y = a.baseY + Math.abs(Math.sin(elapsed * a.speed + a.phase)) * a.bobAmp;
  }

  // 讓小鎮居民微微點頭與揮手打招呼
  for (const npc of npcs) {
    npc.headGroup.rotation.x = Math.sin(elapsed * 2.4 + npc.phase) * 0.08;
    npc.waveArmPivot.rotation.z = -2.2 + Math.sin(elapsed * 4.5 + npc.phase) * 0.25;
  }

  doorCurrentAngle = THREE.MathUtils.lerp(doorCurrentAngle, doorTargetAngle, dt * 8);
  doorPivot.rotation.y = doorCurrentAngle;

  if (gameState === "opening_door") {
    leftArmPivot.rotation.x = THREE.MathUtils.lerp(leftArmPivot.rotation.x, 0, dt * 10);
    rightArmPivot.rotation.x = THREE.MathUtils.lerp(rightArmPivot.rotation.x, 0, dt * 10);
    leftLegPivot.rotation.x = THREE.MathUtils.lerp(leftLegPivot.rotation.x, 0, dt * 10);
    rightLegPivot.rotation.x = THREE.MathUtils.lerp(rightLegPivot.rotation.x, 0, dt * 10);

    if (Math.abs(doorCurrentAngle - doorTargetAngle) < 0.15) {
      gameState = "entering_shop";
    }
  } else if (gameState === "entering_shop") {
    const insideZ = arcadeShopPos.z + shopDepth / 2 - 1.1;
    playerRoot.rotation.y = Math.PI;
    playerRoot.position.z = Math.max(insideZ, playerRoot.position.z - 4.2 * dt);

    walkCycle += dt * 14;
    const swing = Math.sin(walkCycle) * 0.65;
    leftLegPivot.rotation.x = swing;
    rightLegPivot.rotation.x = -swing;
    leftArmPivot.rotation.x = -swing * 0.8;
    rightArmPivot.rotation.x = swing * 0.8;

    if (playerRoot.position.z <= insideZ + 0.05) {
      enterArcadeGame();
    }
  } else if (gameState === "exiting_shop") {
    celebrateTimer -= dt;
    const outsideZ = arcadeShopPos.z + shopDepth / 2 + 1.8;

    if (playerRoot.position.z < outsideZ) {
      playerRoot.rotation.y = 0;
      playerRoot.position.z = Math.min(outsideZ, playerRoot.position.z + 5.2 * dt);
      walkCycle += dt * 16;
      const swing = Math.sin(walkCycle) * 0.75;
      leftLegPivot.rotation.x = swing;
      rightLegPivot.rotation.x = -swing;
      leftArmPivot.rotation.x = -swing * 0.85;
      rightArmPivot.rotation.x = swing * 0.85;
    } else {
      const jumpProgress = Math.max(0, Math.min(1, 1 - celebrateTimer / 1.35));
      playerBodyGroup.position.y = Math.sin(jumpProgress * Math.PI) * 1.15;

      leftArmPivot.rotation.x = THREE.MathUtils.lerp(leftArmPivot.rotation.x, -2.7, dt * 12);
      rightArmPivot.rotation.x = THREE.MathUtils.lerp(rightArmPivot.rotation.x, -2.7, dt * 12);
      leftLegPivot.rotation.x = THREE.MathUtils.lerp(leftLegPivot.rotation.x, 0, dt * 12);
      rightLegPivot.rotation.x = THREE.MathUtils.lerp(rightLegPivot.rotation.x, 0, dt * 12);
    }

    if (celebrateTimer <= 0) {
      playerBodyGroup.position.y = 0;
      doorTargetAngle = 0;
      gameState = "exploring";
    }
  } else if (gameState === "exploring") {
    playerBodyGroup.position.y = 0;

    let moveX = 0;
    let moveZ = 0;
    if (inputState.up) moveZ -= 1;
    if (inputState.down) moveZ += 1;
    if (inputState.left) moveX -= 1;
    if (inputState.right) moveX += 1;

    const isMoving = moveX !== 0 || moveZ !== 0;

    if (isMoving) {
      const len = Math.hypot(moveX, moveZ);
      moveX /= len;
      moveZ /= len;

      const speed = 6.2;
      const stepX = moveX * speed * dt;
      const stepZ = moveZ * speed * dt;

      if (!isColliding(playerRoot.position.x + stepX, playerRoot.position.z)) {
        playerRoot.position.x += stepX;
      }
      if (!isColliding(playerRoot.position.x, playerRoot.position.z + stepZ)) {
        playerRoot.position.z += stepZ;
      }

      const targetYaw = Math.atan2(moveX, moveZ);
      let diff = targetYaw - playerRoot.rotation.y;
      while (diff > Math.PI) diff -= Math.PI * 2;
      while (diff < -Math.PI) diff += Math.PI * 2;
      playerRoot.rotation.y += diff * Math.min(1, dt * 14);

      walkCycle += dt * 12;
      const swing = Math.sin(walkCycle) * 0.65;
      leftLegPivot.rotation.x = swing;
      rightLegPivot.rotation.x = -swing;
      leftArmPivot.rotation.x = -swing * 0.8;
      rightArmPivot.rotation.x = swing * 0.8;
    } else {
      leftLegPivot.rotation.x = THREE.MathUtils.lerp(leftLegPivot.rotation.x, 0, dt * 12);
      rightLegPivot.rotation.x = THREE.MathUtils.lerp(rightLegPivot.rotation.x, 0, dt * 12);
      leftArmPivot.rotation.x = THREE.MathUtils.lerp(leftArmPivot.rotation.x, 0, dt * 12);
      rightArmPivot.rotation.x = THREE.MathUtils.lerp(rightArmPivot.rotation.x, 0, dt * 12);
    }

    const distToDoor = Math.hypot(
      playerRoot.position.x - doorWorldPos.x,
      playerRoot.position.z - doorWorldPos.z
    );
    if (distToDoor <= 2.0) {
      setPrompt("按 E 開門");
    } else {
      setPrompt("");
    }
  }

  const desiredCamPos = new THREE.Vector3(
    playerRoot.position.x,
    playerRoot.position.y + 6.2,
    playerRoot.position.z + 8.5
  );
  camera.position.lerp(desiredCamPos, Math.min(1, dt * 6));
  camera.lookAt(
    playerRoot.position.x,
    playerRoot.position.y + 1.5,
    playerRoot.position.z - 1.2
  );

  renderer.render(scene, camera);
}

animate();
```
:::
::::

![貼圖_1]()

---


## 作業檢核清單

> 完成 1 / 8 項（打包時間：2026/12/17 15:28:23）

- [x] 有詢問 AI 的筆記紀錄（1 段）
- [ ] 驗收條件全部通過（0 / 5）
- [ ] 筆記有網頁截圖（0 張）
- [ ] 反思三題都寫了（0 / 3）
- [ ] GitHub Pages 網址打得開，電腦和手機都能玩　*自行勾選*
- [ ] 程式每一段都有中文註解　*自行勾選*
- [ ] 筆記裡有每一次詢問 AI 的提示和截圖　*自行勾選*
- [ ] 繳交資料夾已上傳到學校作業區　*自行勾選*
