---
title: 程式設計與實習（一）：期末專案　教育電玩　作業筆記

---


# 程式設計與實習（一）：期末專案　教育電玩　作業筆記

## 詢問AI_1

> 需求卡｜結果：部分成功｜2026/12/21 18:49:54

:::success
```tex!
做一款和教學有關的電動玩具網頁：用 three.js 做 3D，或用 p5.js 圖片精靈做 2D，二選一。
說清楚給幾歲（哪個年級）的學生、學什麼內容；遊戲裡要有問答或測驗等學習活動，題目至少 10 題，放在 data/questions.csv。
至少 3 個遊戲場景（例如開場、關卡、結局），場景之間要有轉換。
要有劇本：開場故事、角色、過程中的台詞或提示文字，以及成功和失敗兩種結局。
要有計分或獎懲回饋：答對、答錯要有不同的畫面和音效。
電腦和手機都能玩，放上 GitHub Pages。
參考內容①：設計一個動畫，角色有玩家、提問者 1、提問者 2、提問者 3。
參考內容②：每個提問者有兩個題目；玩家接近提問者時，從題庫抽題顯示並詢問玩家。
參考內容③：設計一個提示角色，玩家不知道答案時可以請它出來，提出提示說明，幫助玩家解決問題。

```
:::

## 詢問後_程式碼_1
::::spoiler 按下顯示_程式碼_1
:::info
（這次沒有修改程式檔）
:::
::::

![貼圖_1]()

---

## 詢問AI_2

> 需求卡｜結果：成功｜2026/12/21 18:50:18

:::success
```tex!
幫我製作成遊戲畫面要3d的 夏威夷主題的 然後進入裡面的房子或小島在進行問題回答 一樣要有三位提問者問問題 空間盡量大一點可以走動 每位提問者都長得很不一樣 服裝髮型也不一樣 問題可以選擇題 也可以使用連連看 答對有獎勵 可以式一樣禮物 然後放煙花 答錯也有處罰 請扣一格血 答錯三次即任務失敗 請重新挑戰

```
:::

## 詢問後_程式碼_2
::::spoiler 按下顯示_程式碼_2
:::info
（這次沒有修改程式檔）
:::
::::

![貼圖_2]()

---

## 詢問AI_3

> 需求卡｜結果：成功｜2026/12/21 18:50:32

:::success
```tex!
房子裡面有三位提問者

```
:::

## 詢問後_程式碼_3
::::spoiler 按下顯示_程式碼_3
:::info
（這次沒有修改程式檔）
:::
::::

![貼圖_3]()

---

## 詢問AI_4

> 需求卡｜結果：部分成功｜2026/12/21 19:47:46

:::success
```tex!
製作成連連看
然後房子要可以走進去 裡面要有三位提問者 答完題目才可以出去

```
:::

## 詢問後_程式碼_4
::::spoiler 按下顯示_程式碼_4
:::info
```javascript=
import * as THREE from "./lib/three.module.js";

const host = document.querySelector("#scene-host");
const worldShell = document.querySelector("#world-shell");
const scene = new THREE.Scene();
scene.background = new THREE.Color("#85dff0");
scene.fog = new THREE.Fog("#85dff0", 105, 235);

const camera = new THREE.PerspectiveCamera(60, 1, 0.1, 500);
const renderer = new THREE.WebGLRenderer({ antialias: true, alpha: false });
renderer.setPixelRatio(Math.min(window.devicePixelRatio || 1, 1.7));
renderer.shadowMap.enabled = true;
renderer.shadowMap.type = THREE.PCFSoftShadowMap;
host.appendChild(renderer.domElement);

const islandDefs = [
  { name: "珊瑚灣", x: -35, z: 0, color: "#7bd38e", house: "#e5a56c" },
  { name: "火山島", x: 0, z: -35, color: "#7ecb85", house: "#dd8665" },
  { name: "棕櫚林島", x: 35, z: 0, color: "#88d58b", house: "#d7a665" }
];

const guides = [
  {
    name: "Kai・海洋生態研究員",
    group: "Kai",
    role: "研究珊瑚礁與海龜",
    emoji: "🐢",
    shirt: "#1aa9b1",
    pants: "#173d62",
    skin: "#bd8060",
    hair: "#24242a",
    hairstyle: "curls",
    accessory: "goggles",
    islandIndex: 0,
    roomX: -9,
    roomZ: 1,
    tint: "#80f1df"
  },
  {
    name: "Leilani・火山地質研究員",
    group: "Leilani",
    role: "觀察火山地形與安全",
    emoji: "🌋",
    shirt: "#e98645",
    pants: "#ebd8a6",
    skin: "#a96853",
    hair: "#211719",
    hairstyle: "braid",
    accessory: "sunhat",
    islandIndex: 1,
    roomX: 0,
    roomZ: -2,
    tint: "#ffbf78"
  },
  {
    name: "Makoa・島嶼植物研究員",
    group: "Makoa",
    role: "認識島嶼植物與保育",
    emoji: "🌿",
    shirt: "#268764",
    pants: "#d8c696",
    skin: "#925a43",
    hair: "#171a22",
    hairstyle: "bun",
    accessory: "lei",
    islandIndex: 2,
    roomX: 9,
    roomZ: 1,
    tint: "#a3f0aa"
  }
];

const materials = {};
const walkKeys = new Set();
const fireworks = [];
const completedGuides = new Set();
let guideMeshes = [];
const backDoors = [];
let houseRoof;
let questionBank = [];
let runQuestions = [];
let gameState = "title";
let player;
let playerRoot;
let activeGuideIndex = -1;
let exitHouseIndex = -1;
let activeQuestionIndex = 0;
let activeQuestion = null;
let selectedLeft = null;
let matchedLeft = new Set();
let matchedRight = new Set();
let wrongChoices = new Set();
let answerLocked = false;
let hintUsed = false;
let lives = 3;
let score = 0;
let gifts = 0;
let interactionTarget = -1;
let questionTimer = 0;
let toastTimer = 0;
let rewardTimer = 0;
let lastFrameTime = 0;
let cameraTarget = new THREE.Vector3();
let cameraOffset = new THREE.Vector3(10, 18, 29);
let correctAudio;
let wrongAudio;

const elements = {
  hud: document.querySelector("#hud"),
  intro: document.querySelector("#intro-overlay"),
  quiz: document.querySelector("#quiz-overlay"),
  ending: document.querySelector("#ending-overlay"),
  endingCard: document.querySelector("#ending-card"),
  health: document.querySelector("#health-label"),
  gifts: document.querySelector("#gift-label"),
  score: document.querySelector("#score-label"),
  progress: document.querySelector("#guide-progress"),
  island: document.querySelector("#island-label"),
  interaction: document.querySelector("#interaction-prompt"),
  interactButton: document.querySelector("#interact-button"),
  touchControls: document.querySelector("#touch-controls"),
  guideName: document.querySelector("#guide-name"),
  questionCount: document.querySelector("#question-count"),
  question: document.querySelector("#question-text"),
  choices: document.querySelector("#choice-list"),
  matchInstructions: document.querySelector("#match-instructions"),
  matchBoard: document.querySelector("#match-board"),
  matchLeft: document.querySelector("#match-left"),
  matchRight: document.querySelector("#match-right"),
  feedback: document.querySelector("#feedback"),
  hintButton: document.querySelector("#hint-button"),
  hintText: document.querySelector("#hint-text"),
  toast: document.querySelector("#toast"),
  rewardPop: document.querySelector("#reward-pop"),
  help: document.querySelector("#help-copy"),
  loadError: document.querySelector("#load-error"),
  endingEyebrow: document.querySelector("#ending-eyebrow"),
  endingTitle: document.querySelector("#ending-title"),
  endingCopy: document.querySelector("#ending-copy")
};

function material(name, color, roughness = 0.82) {
  if (!materials[name]) {
    materials[name] = new THREE.MeshStandardMaterial({ color, roughness });
  }
  return materials[name];
}

function addMesh(parent, geometry, meshMaterial, position, scale) {
  const mesh = new THREE.Mesh(geometry, meshMaterial);
  if (position) mesh.position.set(position[0], position[1], position[2]);
  if (scale) mesh.scale.set(scale[0], scale[1], scale[2]);
  mesh.castShadow = true;
  mesh.receiveShadow = true;
  parent.add(mesh);
  return mesh;
}

function addBox(parent, size, color, position, roughness = 0.82) {
  return addMesh(parent, new THREE.BoxGeometry(size[0], size[1], size[2]), material(`box-${color}`, color, roughness), position);
}

function createTextSprite(text, background, foreground = "#fff8db") {
  const canvas = document.createElement("canvas");
  canvas.width = 512;
  canvas.height = 112;
  const context = canvas.getContext("2d");
  context.fillStyle = background;
  context.beginPath();
  context.roundRect(8, 8, 496, 96, 27);
  context.fill();
  context.strokeStyle = "rgba(255,255,255,.55)";
  context.lineWidth = 5;
  context.stroke();
  context.fillStyle = foreground;
  context.font = "bold 37px Microsoft JhengHei, sans-serif";
  context.textAlign = "center";
  context.textBaseline = "middle";
  context.fillText(text, 256, 57, 455);
  const texture = new THREE.CanvasTexture(canvas);
  const sprite = new THREE.Sprite(new THREE.SpriteMaterial({ map: texture, transparent: true }));
  sprite.scale.set(10, 2.2, 1);
  return sprite;
}

function createPalm(parent, x, z, height = 8, leafColor = "#238c63") {
  const palm = new THREE.Group();
  palm.position.set(x, 0.35, z);
  parent.add(palm);

  const trunk = addMesh(
    palm,
    new THREE.CylinderGeometry(0.38, 0.66, height, 8),
    material(`palm-trunk-${leafColor}`, "#926443"),
    [0, height / 2, 0]
  );
  trunk.rotation.z = -0.07;

  const crownY = height - 0.05;
  const leafMat = material(`palm-leaves-${leafColor}`, leafColor);
  for (let index = 0; index < 7; index += 1) {
    const angle = (Math.PI * 2 * index) / 7;
    const leaf = addMesh(
      palm,
      new THREE.ConeGeometry(0.72, 6.1, 7),
      leafMat,
      [Math.cos(angle) * 1.55, crownY - 0.45, Math.sin(angle) * 1.55]
    );
    leaf.rotation.z = -Math.cos(angle) * 1.15;
    leaf.rotation.x = Math.sin(angle) * 1.15;
    leaf.rotation.y = -angle;
  }
  const coconuts = material("coconut", "#7d5c3c");
  for (let index = 0; index < 3; index += 1) {
    const angle = index * (Math.PI * 2 / 3);
    addMesh(
      palm,
      new THREE.SphereGeometry(0.35, 10, 8),
      coconuts,
      [Math.cos(angle) * 0.45, crownY - 0.75, Math.sin(angle) * 0.45]
    );
  }
}

function createCloud(x, y, z, scale = 1) {
  const cloud = new THREE.Group();
  cloud.position.set(x, y, z);
  const cloudMaterial = material("cloud", "#efffff", 1);
  const puffs = [
    [-1.4, 0, 0, 1.5],
    [0, 0.35, 0, 1.9],
    [1.5, 0, 0, 1.4],
    [0.75, -0.2, 0.5, 1.25]
  ];
  for (const [px, py, pz, size] of puffs) {
    addMesh(cloud, new THREE.SphereGeometry(size, 14, 10), cloudMaterial, [px, py, pz]);
  }
  cloud.scale.setScalar(scale);
  scene.add(cloud);
  return cloud;
}

function addIsland(definition, index) {
  const island = new THREE.Group();
  island.position.set(definition.x, 0, definition.z);
  scene.add(island);

  addMesh(
    island,
    new THREE.CylinderGeometry(29, 30, 1.3, 48),
    material(`sand-${index}`, "#edcd8c"),
    [0, -0.42, 0]
  );
  addMesh(
    island,
    new THREE.CylinderGeometry(25.5, 26, 0.8, 48),
    material(`grass-${index}`, definition.color),
    [0, 0.25, 0]
  );

  const rockMat = material("lava-rock", "#7a7063");
  const rockPositions = [
    [-20, -8, 1.1], [19, 9, 1.25], [-16, 16, 0.8], [20, -15, 0.9],
    [-7, -22, 0.75], [13, 20, 0.95], [-22, 8, 0.65]
  ];
  for (let rockIndex = 0; rockIndex < rockPositions.length; rockIndex += 1) {
    const [x, z, size] = rockPositions[rockIndex];
    if (Math.hypot(x, z) < 11) continue;
    const rock = addMesh(
      island,
      new THREE.DodecahedronGeometry(size, 0),
      rockMat,
      [x, 0.75, z],
      [1.2, 0.8, 1]
    );
    rock.rotation.set(rockIndex * 0.31, rockIndex * 0.7, rockIndex * 0.23);
  }

  createPalm(island, -16, -12, 8.5, "#25845d");
  createPalm(island, 17, -12, 7, "#2a9364");
  createPalm(island, -17, 15, 7.5, "#248c63");

  const label = createTextSprite(definition.name, "rgba(5,57,65,.82)");
  label.position.set(0, 11, -18);
  island.add(label);
}

function createBridge(start, end) {
  const dx = end.x - start.x;
  const dz = end.z - start.z;
  const distance = Math.hypot(dx, dz);
  const length = Math.max(8, distance - 38);
  const bridge = addMesh(
    scene,
    new THREE.BoxGeometry(length, 0.42, 6),
    material("bridge-wood", "#a76e48"),
    [(start.x + end.x) / 2, 0.45, (start.z + end.z) / 2]
  );
  bridge.rotation.y = Math.atan2(-dz, dx);

  const plankMat = material("bridge-planks", "#c48a59");
  for (let index = -3; index <= 3; index += 1) {
    const offset = (index / 4) * length * 0.5;
    const plank = addMesh(
      scene,
      new THREE.BoxGeometry(1.05, 0.12, 6.18),
      plankMat,
      [
        (start.x + end.x) / 2 + Math.cos(Math.atan2(-dz, dx)) * offset,
        0.68,
        (start.z + end.z) / 2 - Math.sin(Math.atan2(-dz, dx)) * offset
      ]
    );
    plank.rotation.y = bridge.rotation.y;
  }
}

function addFlower(parent, x, z, color) {
  const stem = addMesh(
    parent,
    new THREE.CylinderGeometry(0.06, 0.08, 0.85, 6),
    material("flower-stem", "#358558"),
    [x, 0.8, z]
  );
  stem.rotation.z = 0.12;
  addMesh(
    parent,
    new THREE.SphereGeometry(0.26, 10, 8),
    material(`flower-${color}`, color),
    [x, 1.28, z]
  );
}

function createHouse(definition, guide, index) {
  const styles = [
    { wall: "#f0dfb8", floor: "#b78b61", roof: "#278f9c", trim: "#ff9d85", glass: "#83e3e3" },
    { wall: "#786c62", floor: "#76604c", roof: "#a84d3e", trim: "#f18a5d", glass: "#e58d62" },
    { wall: "#bcdfbd", floor: "#987354", roof: "#559c70", trim: "#f4d18c", glass: "#91e2c4" }
  ];
  const style = styles[index];
  const house = new THREE.Group();
  house.position.set(definition.x, 0.17, definition.z);
  scene.add(house);

  const floorGeometry = index === 0
    ? new THREE.CylinderGeometry(7.3, 7.8, 0.45, 24)
    : index === 2
      ? new THREE.CylinderGeometry(7.7, 7.7, 0.45, 6)
      : new THREE.BoxGeometry(13, 0.45, 14);
  addMesh(house, floorGeometry, material(`house-floor-${index}`, style.floor), [0, 0.26, 0]);

  const wallColor = new THREE.MeshStandardMaterial({
    color: style.wall,
    roughness: 0.8,
    transparent: index === 2,
    opacity: index === 2 ? 0.62 : 1,
    side: THREE.DoubleSide
  });
  const postColor = material(`house-post-${index}`, index === 1 ? "#48443f" : "#80563c");
  addMesh(house, new THREE.BoxGeometry(4, 5.3, 0.55), wallColor, [-4, 3.0, -6.1]);
  addMesh(house, new THREE.BoxGeometry(4, 5.3, 0.55), wallColor, [4, 3.0, -6.1]);
  addMesh(house, new THREE.BoxGeometry(4, 1.15, 0.55), wallColor, [0, 5.08, -6.1]);
  addMesh(house, new THREE.BoxGeometry(0.55, 5.3, 12.5), wallColor, [-6.0, 3.0, -0.3]);
  addMesh(house, new THREE.BoxGeometry(0.55, 5.3, 12.5), wallColor, [6.0, 3.0, -0.3]);
  addMesh(house, new THREE.BoxGeometry(3.0, 2.0, 0.55), wallColor, [-4.6, 1.2, 6.1]);
  addMesh(house, new THREE.BoxGeometry(3.0, 2.0, 0.55), wallColor, [4.6, 1.2, 6.1]);

  for (const x of [-5.8, 5.8]) {
    addMesh(house, new THREE.CylinderGeometry(0.24, 0.3, 6.8, 9), postColor, [x, 3.6, 6.0]);
  }

  if (index === 2) {
    const domeMaterial = new THREE.MeshStandardMaterial({
      color: style.glass,
      roughness: 0.28,
      metalness: 0.08,
      transparent: true,
      opacity: 0.43,
      side: THREE.DoubleSide
    });
    addMesh(
      house,
      new THREE.SphereGeometry(7.6, 20, 12, 0, Math.PI * 2, 0, Math.PI / 2),
      domeMaterial,
      [0, 5.25, 0],
      [1, 0.76, 1.05]
    );
    for (let x = -6; x <= 6; x += 3) {
      addMesh(house, new THREE.BoxGeometry(0.12, 5.2, 0.12), material("greenhouse-frame", "#639966"), [x, 2.85, -5.85]);
    }
  } else {
    const roof = addMesh(
      house,
      new THREE.ConeGeometry(index === 0 ? 9.0 : 9.7, index === 0 ? 4.2 : 5.1, index === 0 ? 8 : 4),
      material(`house-roof-${index}`, style.roof),
      [0, index === 0 ? 6.9 : 7.25, 0]
    );
    roof.rotation.y = index === 0 ? Math.PI / 8 : Math.PI / 4;
  }

  addMesh(house, new THREE.BoxGeometry(12.9, 0.28, 0.35), material(`roof-trim-${index}`, style.trim), [0, 4.85, 6.3]);
  addMesh(house, new THREE.BoxGeometry(11.9, 0.18, 0.24), material(`window-${index}`, style.glass), [0, 3.7, -5.79]);
  addMesh(house, new THREE.BoxGeometry(4.5, 0.3, 0.4), material(`front-sign-${index}`, style.trim), [0, 4.9, 6.15]);

  if (index === 0) {
    const frameMaterial = material("reef-porthole-frame", "#f4d898");
    const glassMaterial = material("reef-porthole-glass", "#55c8d2");
    for (const x of [-3.7, 3.7]) {
      const frame = addMesh(house, new THREE.TorusGeometry(0.95, 0.18, 10, 22), frameMaterial, [x, 3.4, -5.72]);
      frame.rotation.y = Math.PI;
      addMesh(house, new THREE.CircleGeometry(0.78, 20), glassMaterial, [x, 3.4, -5.78]);
    }
    addMesh(house, new THREE.BoxGeometry(2.2, 1.25, 1.6), material("aquarium", "#6ccbd3", 0.35), [-3.8, 1.55, 1.6]);
    for (let fish = 0; fish < 3; fish += 1) {
      addMesh(house, new THREE.SphereGeometry(0.18, 9, 7), material(`reef-fish-${fish}`, ["#ff9379", "#ffe185", "#b39cff"][fish]), [-4.5 + fish * 0.62, 1.5 + (fish % 2) * 0.34, 2.46]);
    }
  } else if (index === 1) {
    addMesh(house, new THREE.BoxGeometry(3.5, 0.42, 2.2), material("volcano-workbench", "#443f3c"), [-3.5, 1.15, 1.4]);
    addMesh(house, new THREE.CylinderGeometry(0.8, 1.1, 4.6, 8), material("volcano-chimney", "#524b45"), [4.4, 6.0, -2.4]);
    addMesh(house, new THREE.CylinderGeometry(0.86, 0.86, 0.42, 8), material("volcano-chimney-glow", "#f07a50"), [4.4, 7.1, -2.4]);
    addMesh(house, new THREE.DodecahedronGeometry(0.68, 0), material("volcano-sample", "#b95543"), [-3.1, 1.75, 1.15]);
    addMesh(house, new THREE.DodecahedronGeometry(0.52, 0), material("volcano-sample-dark", "#63574e"), [-4.1, 1.7, 1.7]);
  } else {
    const planter = material("greenhouse-planter", "#9d704d");
    for (const x of [-4.1, 4.1]) {
      addMesh(house, new THREE.BoxGeometry(2.5, 0.75, 2.2), planter, [x, 0.85, 2.0]);
      for (let leaf = 0; leaf < 4; leaf += 1) {
        const frond = addMesh(
          house,
          new THREE.ConeGeometry(0.28, 2.2, 7),
          material(`greenhouse-leaf-${leaf}`, ["#438d60", "#59a96d", "#8bc96f", "#347e61"][leaf]),
          [x - 0.65 + leaf * 0.42, 2.0 + (leaf % 2) * 0.25, 1.9]
        );
        frond.rotation.z = (leaf - 1.5) * 0.22;
      }
    }
  }

  const backDoorPivot = new THREE.Group();
  backDoorPivot.position.set(1.86, 0, -6.33);
  house.add(backDoorPivot);
  const backDoorPanel = addMesh(
    backDoorPivot,
    new THREE.BoxGeometry(3.7, 4.05, 0.28),
    material(`back-door-${index}`, index === 1 ? "#a75842" : "#8a6040"),
    [-1.86, 2.13, 0]
  );
  addMesh(backDoorPanel, new THREE.SphereGeometry(0.16, 10, 8), material("door-knob", "#f3d37e"), [1.4, 0, 0.2]);
  const lockedSign = createTextSprite("後門鎖住", "rgba(108,53,43,.9)");
  lockedSign.scale.set(6.6, 1.5, 1);
  lockedSign.position.set(0, 6.0, -6.8);
  house.add(lockedSign);
  const openSign = createTextSprite("後門已開啟", "rgba(27,113,80,.92)");
  openSign.scale.set(6.6, 1.5, 1);
  openSign.position.copy(lockedSign.position);
  openSign.visible = false;
  house.add(openSign);
  backDoors.push({
    houseIndex: index,
    pivot: backDoorPivot,
    lockedSign,
    openSign,
    exitX: definition.x,
    exitZ: definition.z - 8.8
  });

  const guideCharacter = createCharacter(guide);
  guideCharacter.position.set(definition.x, 0.91, definition.z - 1.5);
  guideCharacter.rotation.y = 0;
  scene.add(guideCharacter);
  guideMeshes.push({ root: guideCharacter, baseY: 0.91, phase: index * 1.8 });

  const nameplate = createTextSprite(guide.name.split("・")[0] || guide.name.split(" ")[0], "rgba(5,48,62,.88)");
  nameplate.scale.set(8, 1.8, 1);
  nameplate.position.set(definition.x, 6.5, definition.z - 1.5);
  scene.add(nameplate);

  const promptMarker = addMesh(
    scene,
    new THREE.TorusGeometry(2.4, 0.14, 8, 36),
    material(`marker-${index}`, guide.tint),
    [definition.x, 0.65, definition.z + 9.0]
  );
  promptMarker.rotation.x = -Math.PI / 2;
  promptMarker.userData.guideIndex = index;
}

function createResearchHouse(definition) {
  const house = new THREE.Group();
  house.position.set(definition.x, 0.17, definition.z);
  scene.add(house);

  const wall = new THREE.MeshStandardMaterial({ color: "#e7d6b7", roughness: 0.84, side: THREE.DoubleSide });
  addMesh(house, new THREE.BoxGeometry(34, 0.5, 26), material("research-house-floor", "#aa825d"), [0, 0.26, 0]);

  const zoneColors = ["#4cabb0", "#cf8060", "#7caa71"];
  const zoneLabels = ["珊瑚礁觀測區", "火山地質區", "島嶼植物區"];
  for (let index = 0; index < guides.length; index += 1) {
    const guide = guides[index];
    addMesh(
      house,
      new THREE.BoxGeometry(9.4, 0.09, 19.5),
      material(`research-zone-${index}`, zoneColors[index]),
      [guide.roomX, 0.55, 0]
    );
    addMesh(
      house,
      new THREE.BoxGeometry(8.5, 0.24, 0.3),
      material(`research-station-${index}`, ["#f1d8a4", "#554b43", "#8a6040"][index]),
      [guide.roomX, 1.25, -6.2]
    );
    const zoneSign = createTextSprite(zoneLabels[index], "rgba(5,48,62,.9)");
    zoneSign.scale.set(7.6, 1.6, 1);
    zoneSign.position.set(definition.x + guide.roomX, 5.9, definition.z - 7.2);
    scene.add(zoneSign);
  }

  addMesh(house, new THREE.BoxGeometry(0.7, 6.8, 25), wall, [-16.5, 3.7, 0]);
  addMesh(house, new THREE.BoxGeometry(0.7, 6.8, 25), wall, [16.5, 3.7, 0]);
  addMesh(house, new THREE.BoxGeometry(12, 6.8, 0.7), wall, [-10, 3.7, -12.8]);
  addMesh(house, new THREE.BoxGeometry(12, 6.8, 0.7), wall, [10, 3.7, -12.8]);
  addMesh(house, new THREE.BoxGeometry(8, 1.0, 0.7), wall, [0, 6.6, -12.8]);
  addMesh(house, new THREE.BoxGeometry(10.5, 6.8, 0.7), wall, [-11.75, 3.7, 12.8]);
  addMesh(house, new THREE.BoxGeometry(10.5, 6.8, 0.7), wall, [11.75, 3.7, 12.8]);
  addMesh(house, new THREE.BoxGeometry(13, 1.0, 0.7), wall, [0, 6.6, 12.8]);

  for (const x of [-5.5, 5.5]) {
    addMesh(house, new THREE.CylinderGeometry(0.3, 0.4, 7.1, 10), material("research-house-post", "#80563c"), [x, 3.7, 12.5]);
  }
  houseRoof = addMesh(house, new THREE.BoxGeometry(35.5, 0.8, 28), material("research-house-roof", "#247f88"), [0, 7.35, 0]);
  addMesh(house, new THREE.BoxGeometry(36, 0.35, 1.2), material("research-house-ridge", "#f1bb6e"), [0, 7.85, -1.5]);
  addMesh(house, new THREE.BoxGeometry(13.5, 0.35, 0.8), material("research-house-canopy", "#f1bb6e"), [0, 6.75, 13.2]);

  addMesh(house, new THREE.BoxGeometry(2.7, 1.6, 1.8), material("aquarium", "#6ccbd3", 0.35), [-9, 1.45, -5.8]);
  for (let fish = 0; fish < 3; fish += 1) {
    addMesh(house, new THREE.SphereGeometry(0.2, 9, 7), material(`reef-fish-${fish}`, ["#ff9379", "#ffe185", "#b39cff"][fish]), [-9.7 + fish * 0.65, 1.55 + (fish % 2) * 0.34, -4.85]);
  }
  addMesh(house, new THREE.BoxGeometry(3.3, 0.38, 2.0), material("volcano-workbench", "#443f3c"), [0, 1.0, -5.8]);
  addMesh(house, new THREE.DodecahedronGeometry(0.72, 0), material("volcano-sample", "#b95543"), [-0.7, 1.65, -5.8]);
  addMesh(house, new THREE.DodecahedronGeometry(0.56, 0), material("volcano-sample-dark", "#63574e"), [0.8, 1.55, -5.9]);
  for (const x of [7.6, 10.2]) {
    addMesh(house, new THREE.BoxGeometry(2.0, 0.8, 2.0), material("greenhouse-planter", "#9d704d"), [x, 0.9, -5.5]);
    for (let leaf = 0; leaf < 4; leaf += 1) {
      const frond = addMesh(
        house,
        new THREE.ConeGeometry(0.28, 2.3, 7),
        material(`greenhouse-leaf-${leaf}`, ["#438d60", "#59a96d", "#8bc96f", "#347e61"][leaf]),
        [x - 0.55 + leaf * 0.36, 2.1 + (leaf % 2) * 0.2, -5.5]
      );
      frond.rotation.z = (leaf - 1.5) * 0.22;
    }
  }

  const backDoorPivot = new THREE.Group();
  backDoorPivot.position.set(0, 0, -12.8);
  house.add(backDoorPivot);
  const backDoorPanel = addMesh(
    backDoorPivot,
    new THREE.BoxGeometry(4.2, 4.8, 0.28),
    material("research-back-door", "#8a6040"),
    [-2.1, 2.45, 0]
  );
  addMesh(backDoorPanel, new THREE.SphereGeometry(0.16, 10, 8), material("door-knob", "#f3d37e"), [1.65, 0, 0.2]);
  const lockedSign = createTextSprite("後門鎖住", "rgba(108,53,43,.9)");
  lockedSign.scale.set(7, 1.6, 1);
  lockedSign.position.set(0, 6.2, -13.1);
  house.add(lockedSign);
  const openSign = createTextSprite("後門已開啟", "rgba(27,113,80,.92)");
  openSign.scale.copy(lockedSign.scale);
  openSign.position.copy(lockedSign.position);
  openSign.visible = false;
  house.add(openSign);
  backDoors.push({
    houseIndex: 0,
    pivot: backDoorPivot,
    lockedSign,
    openSign,
    exitX: definition.x,
    exitZ: definition.z - 14.8
  });

  for (let index = 0; index < guides.length; index += 1) {
    const guide = guides[index];
    const worldX = definition.x + guide.roomX;
    const worldZ = definition.z + guide.roomZ;
    const character = createCharacter(guide);
    character.position.set(worldX, 0.91, worldZ);
    scene.add(character);
    guideMeshes.push({ root: character, baseY: 0.91, phase: index * 1.8 });

    const nameplate = createTextSprite(guide.name.split("・")[0], "rgba(5,48,62,.9)");
    nameplate.scale.set(8, 1.8, 1);
    nameplate.position.set(worldX, 6.2, worldZ - 0.5);
    scene.add(nameplate);
    const marker = addMesh(
      scene,
      new THREE.TorusGeometry(1.8, 0.12, 8, 32),
      material(`marker-${index}`, guide.tint),
      [worldX, 0.66, worldZ + 1.4]
    );
    marker.rotation.x = -Math.PI / 2;
  }
}

function createCharacter(options) {
  const root = new THREE.Group();
  const skin = material(`skin-${options.skin}`, options.skin);
  const hair = material(`hair-${options.hair}`, options.hair);
  const shirt = material(`shirt-${options.shirt}`, options.shirt);
  const pants = material(`pants-${options.pants}`, options.pants);
  const darkEye = material("character-eyes", "#20212b", 0.5);

  addMesh(root, new THREE.CylinderGeometry(0.46, 0.56, 1.28, 12), pants, [-0.38, 0.85, 0]);
  addMesh(root, new THREE.CylinderGeometry(0.46, 0.56, 1.28, 12), pants, [0.38, 0.85, 0]);
  addMesh(root, new THREE.SphereGeometry(0.48, 12, 10), pants, [-0.38, 0.27, 0]);
  addMesh(root, new THREE.SphereGeometry(0.48, 12, 10), pants, [0.38, 0.27, 0]);
  addMesh(root, new THREE.CylinderGeometry(0.73, 0.87, 1.72, 12), shirt, [0, 2.27, 0]);

  const armMaterial = skin;
  const leftArm = addMesh(root, new THREE.CylinderGeometry(0.23, 0.28, 1.6, 10), armMaterial, [-0.95, 2.28, 0]);
  leftArm.rotation.z = -0.17;
  const rightArm = addMesh(root, new THREE.CylinderGeometry(0.23, 0.28, 1.6, 10), armMaterial, [0.95, 2.28, 0]);
  rightArm.rotation.z = 0.17;
  addMesh(root, new THREE.SphereGeometry(0.87, 18, 14), skin, [0, 4.08, 0.05]);
  addMesh(root, new THREE.SphereGeometry(0.095, 10, 8), darkEye, [-0.28, 4.2, 0.82]);
  addMesh(root, new THREE.SphereGeometry(0.095, 10, 8), darkEye, [0.28, 4.2, 0.82]);
  addMesh(root, new THREE.SphereGeometry(0.14, 10, 8), skin, [0, 3.91, 0.84]);

  if (options.hairstyle === "curls") {
    addMesh(root, new THREE.SphereGeometry(0.78, 14, 10), hair, [0, 4.68, -0.03], [1.06, 0.53, 1]);
    for (let index = 0; index < 5; index += 1) {
      const x = -0.58 + index * 0.29;
      addMesh(root, new THREE.SphereGeometry(0.25, 9, 8), hair, [x, 4.82 + Math.sin(index) * 0.08, 0.12]);
    }
  } else if (options.hairstyle === "braid") {
    addMesh(root, new THREE.SphereGeometry(0.82, 14, 10), hair, [0, 4.7, -0.08], [1.1, 0.46, 1]);
    addMesh(root, new THREE.CylinderGeometry(0.17, 0.13, 2.35, 9), hair, [0.68, 3.05, -0.42]);
    for (let index = 0; index < 5; index += 1) {
      addMesh(root, new THREE.SphereGeometry(0.2, 8, 7), hair, [0.68 + (index % 2) * 0.12, 3.8 - index * 0.36, -0.42]);
    }
  } else if (options.hairstyle === "bun") {
    addMesh(root, new THREE.SphereGeometry(0.8, 14, 10), hair, [0, 4.66, -0.06], [1.05, 0.48, 1]);
    addMesh(root, new THREE.SphereGeometry(0.43, 12, 10), hair, [-0.75, 4.77, -0.18]);
    addMesh(root, new THREE.SphereGeometry(0.43, 12, 10), hair, [0.75, 4.77, -0.18]);
  } else {
    addMesh(root, new THREE.SphereGeometry(0.8, 14, 10), hair, [0, 4.67, -0.1], [1.1, 0.5, 1]);
    addMesh(root, new THREE.SphereGeometry(0.3, 10, 8), hair, [0.77, 4.22, -0.5]);
  }

  if (options.accessory === "goggles") {
    const lensMat = new THREE.MeshStandardMaterial({ color: "#a5f8ee", metalness: 0.42, roughness: 0.24 });
    for (const x of [-0.29, 0.29]) {
      const lens = addMesh(root, new THREE.TorusGeometry(0.23, 0.07, 8, 16), lensMat, [x, 4.48, 0.77]);
      lens.scale.set(1, 0.8, 1);
    }
  } else if (options.accessory === "sunhat") {
    addMesh(root, new THREE.CylinderGeometry(1.28, 1.18, 0.16, 24), material("sunhat-brim", "#e7c77f"), [0, 5.03, 0]);
    addMesh(root, new THREE.CylinderGeometry(0.75, 0.95, 0.62, 18), material("sunhat-crown", "#d9b866"), [0, 5.34, 0]);
    addMesh(root, new THREE.SphereGeometry(0.19, 10, 8), material("flower-coral", "#ff8b76"), [-0.9, 5.05, 0.12]);
  } else if (options.accessory === "lei") {
    const colors = ["#ff846e", "#ffe185", "#9ee9cf", "#de9cff"];
    for (let index = 0; index < 12; index += 1) {
      const angle = (Math.PI * 2 * index) / 12;
      addMesh(
        root,
        new THREE.SphereGeometry(0.16, 8, 7),
        material(`lei-${index}`, colors[index % colors.length]),
        [Math.cos(angle) * 0.62, 3.15 + Math.sin(angle) * 0.32, 0.22]
      );
    }
  } else {
    addMesh(root, new THREE.BoxGeometry(1.65, 0.22, 0.35), material("player-bandana", "#fa7259"), [0, 4.73, 0.68]);
  }

  if (options.player) {
    const backpack = addMesh(root, new THREE.BoxGeometry(0.85, 1.0, 0.38), material("backpack", "#eb985b"), [0, 2.35, -0.78]);
    backpack.rotation.x = -0.08;
  }

  root.userData.isPlayer = Boolean(options.player);
  return root;
}

function createWorld() {
  const hemisphere = new THREE.HemisphereLight("#e3ffff", "#927351", 2.15);
  scene.add(hemisphere);
  const sun = new THREE.DirectionalLight("#fff1c5", 3.1);
  sun.position.set(-35, 70, 45);
  sun.castShadow = true;
  sun.shadow.mapSize.set(2048, 2048);
  sun.shadow.camera.left = -100;
  sun.shadow.camera.right = 100;
  sun.shadow.camera.top = 100;
  sun.shadow.camera.bottom = -100;
  scene.add(sun);

  const sky = addMesh(
    scene,
    new THREE.SphereGeometry(350, 28, 18),
    new THREE.MeshBasicMaterial({ color: "#85dff0", side: THREE.BackSide }),
    [0, 10, 0]
  );
  sky.castShadow = false;

  const ocean = addMesh(
    scene,
    new THREE.PlaneGeometry(800, 800),
    new THREE.MeshPhongMaterial({ color: "#10aeca", specular: "#73e6eb", shininess: 85 }),
    [0, -1.16, 0]
  );
  ocean.rotation.x = -Math.PI / 2;
  ocean.receiveShadow = true;

  islandDefs.forEach(addIsland);
  createBridge(islandDefs[0], islandDefs[1]);
  createBridge(islandDefs[1], islandDefs[2]);

  const volcano = addMesh(
    scene,
    new THREE.ConeGeometry(21, 28, 9),
    material("volcano", "#655b50"),
    [1, 8, -76]
  );
  volcano.rotation.y = 0.2;
  addMesh(
    scene,
    new THREE.ConeGeometry(8, 3.4, 9),
    material("volcano-lava", "#e8754f"),
    [1, 21.3, -76]
  );

  for (let index = 0; index < 7; index += 1) {
    createCloud(-70 + index * 24, 37 + (index % 3) * 5, -81 - (index % 2) * 23, 1.3 + (index % 2) * 0.3);
  }

  for (let islandIndex = 0; islandIndex < islandDefs.length; islandIndex += 1) {
    const definition = islandDefs[islandIndex];
    const flowerColors = ["#ff8b7b", "#fff0a5", "#e5a2ff", "#ffca76"];
    for (let flower = 0; flower < 9; flower += 1) {
      const angle = flower * 2.399 + islandIndex;
      const radius = 13 + (flower % 3) * 2.0;
      const x = definition.x + Math.cos(angle) * radius;
      const z = definition.z + Math.sin(angle) * radius;
      addFlower(scene, x, z, flowerColors[flower % flowerColors.length]);
    }

  }
  createResearchHouse(islandDefs[0]);
  const houseSign = createTextSprite("海島學院研究屋", "rgba(6,54,67,.9)");
  houseSign.scale.set(12, 2.5, 1);
  houseSign.position.set(islandDefs[0].x, 10.5, islandDefs[0].z + 13.6);
  scene.add(houseSign);

  const playerOptions = {
    name: "島嶼學員",
    skin: "#d18f68",
    shirt: "#f06459",
    pants: "#214c70",
    hair: "#26212a",
    hairstyle: "ponytail",
    accessory: "bandana",
    player: true
  };
  playerRoot = createCharacter(playerOptions);
  player = new THREE.Group();
  player.add(playerRoot);
  player.position.set(-55, 0.86, 11);
  playerRoot.position.y = 0.0;
  scene.add(player);

  const startSign = createTextSprite("學院集合沙灘", "rgba(5,54,66,.85)");
  startSign.scale.set(10, 2.2, 1);
  startSign.position.set(-51, 7.8, 18);
  scene.add(startSign);
  camera.position.set(player.position.x + cameraOffset.x, 17, player.position.z + cameraOffset.z);
  camera.lookAt(player.position.x, 2.8, player.position.z);
  updateLayout();
}

function isWalkable(x, z) {
  for (const island of islandDefs) {
    const normalized = ((x - island.x) / 28.5) ** 2 + ((z - island.z) / 28.5) ** 2;
    if (normalized <= 1) return true;
  }
  for (let index = 0; index < islandDefs.length - 1; index += 1) {
    const start = islandDefs[index];
    const end = islandDefs[index + 1];
    const dx = end.x - start.x;
    const dz = end.z - start.z;
    const lengthSq = dx * dx + dz * dz;
    const amount = THREE.MathUtils.clamp(((x - start.x) * dx + (z - start.z) * dz) / lengthSq, 0, 1);
    const nearestX = start.x + amount * dx;
    const nearestZ = start.z + amount * dz;
    if (Math.hypot(x - nearestX, z - nearestZ) <= 10) return true;
  }
  return false;
}

function updateLayout() {
  const width = Math.max(320, host.clientWidth);
  const height = Math.max(360, host.clientHeight);
  renderer.setSize(width, height, false);
  camera.aspect = width / height;
  camera.updateProjectionMatrix();
  if (gameState === "playing" || gameState === "inside" || gameState === "quiz" || gameState === "exit") {
    elements.touchControls.classList.toggle("hidden", !(window.matchMedia("(pointer: coarse)").matches || width <= 650));
  }
}

function setupInput() {
  const controls = {
    "move-up": [0, -1],
    "move-down": [0, 1],
    "move-left": [-1, 0],
    "move-right": [1, 0]
  };
  for (const [id, direction] of Object.entries(controls)) {
    const button = document.getElementById(id);
    button.addEventListener("pointerdown", (event) => {
      event.preventDefault();
      walkKeys.add(direction.join(","));
    });
  }
  document.addEventListener("pointerup", clearWalkKeys);
  document.addEventListener("pointercancel", clearWalkKeys);

  document.addEventListener("keydown", (event) => {
    const key = event.key.toLowerCase();
    const directions = {
      w: [0, -1], arrowup: [0, -1],
      s: [0, 1], arrowdown: [0, 1],
      a: [-1, 0], arrowleft: [-1, 0],
      d: [1, 0], arrowright: [1, 0]
    };
    if (directions[key] && (gameState === "playing" || gameState === "inside" || gameState === "exit")) {
      event.preventDefault();
      walkKeys.add(directions[key].join(","));
    } else if ((key === "e" || key === "enter") && (gameState === "playing" || gameState === "inside")) {
      event.preventDefault();
      enterNearbyHouse();
    } else if ((key === "e" || key === "enter") && gameState === "exit") {
      event.preventDefault();
      exitThroughBackDoor();
    } else if (key === "h" && gameState === "quiz") {
      event.preventDefault();
      showHint();
    } else if (key >= "1" && key <= "4" && gameState === "quiz" && activeQuestion?.type === "選擇題") {
      answerChoice(String.fromCharCode(64 + Number(key)));
    }
  });
  document.addEventListener("keyup", (event) => {
    const key = event.key.toLowerCase();
    const directions = {
      w: [0, -1], arrowup: [0, -1],
      s: [0, 1], arrowdown: [0, 1],
      a: [-1, 0], arrowleft: [-1, 0],
      d: [1, 0], arrowright: [1, 0]
    };
    if (directions[key]) walkKeys.delete(directions[key].join(","));
  });
  window.addEventListener("blur", clearWalkKeys);
  window.addEventListener("resize", updateLayout);
  if ("ResizeObserver" in window) new ResizeObserver(updateLayout).observe(host);

  document.querySelector("#start-button").addEventListener("click", startGame);
  document.querySelector("#restart-button").addEventListener("click", restartGame);
  elements.interactButton.addEventListener("click", enterNearbyHouse);
  elements.hintButton.addEventListener("click", showHint);
  elements.choices.addEventListener("click", (event) => {
    const button = event.target.closest("button[data-choice]");
    if (button) answerChoice(button.dataset.choice);
  });
  elements.matchLeft.addEventListener("click", (event) => {
    const button = event.target.closest("button[data-pair]");
    if (button) chooseMatchLeft(button.dataset.pair);
  });
  elements.matchRight.addEventListener("click", (event) => {
    const button = event.target.closest("button[data-pair]");
    if (button) chooseMatchRight(button.dataset.pair);
  });
}

function clearWalkKeys() {
  walkKeys.clear();
}

function loadQuestionBank() {
  fetch(new URL("./data/questions.csv", import.meta.url))
    .then((response) => {
      if (!response.ok) throw new Error(`題庫載入失敗（HTTP ${response.status}）。`);
      return response.text();
    })
    .then((csv) => {
      questionBank = parseQuestionBank(csv);
      for (const guide of guides) {
        const groupQuestions = questionBank.filter((question) => question.group === guide.group);
        const choiceCount = groupQuestions.filter((question) => question.type === "選擇題").length;
        const matchCount = groupQuestions.filter((question) => question.type === "連連看").length;
        if (choiceCount < 1 || matchCount < 1) throw new Error(`${guide.name} 需要至少一題選擇題和一題連連看。`);
      }
      document.querySelector("#start-button").disabled = false;
    })
    .catch((error) => {
      elements.loadError.textContent = `${error.message} 請使用本機伺服器或 GitHub Pages 開啟遊戲。`;
      elements.loadError.classList.remove("hidden");
      document.querySelector("#start-button").disabled = true;
      console.error("題庫載入錯誤：", error);
    });
}

function parseQuestionBank(csv) {
  const rows = csv.trim().split(/\r?\n/);
  if (rows.length < 11) throw new Error("題庫至少要有 10 題。");
  const headers = rows[0].split(",").map((value) => value.trim());
  const required = ["提問者", "題型", "題目", "選項A", "選項B", "選項C", "選項D", "答案", "提示", "解說"];
  if (required.some((header) => !headers.includes(header))) throw new Error("題庫欄位不完整。");
  const questions = rows.slice(1).map((row, rowIndex) => {
    const cells = row.split(",");
    if (cells.length !== headers.length) throw new Error(`題庫第 ${rowIndex + 2} 行欄位數不正確。`);
    const entry = Object.fromEntries(headers.map((header, index) => [header, cells[index].trim()]));
    if (required.some((header) => !entry[header])) throw new Error(`題庫第 ${rowIndex + 2} 行有空白欄位。`);
    if (!["選擇題", "連連看"].includes(entry.題型)) throw new Error(`題庫第 ${rowIndex + 2} 行題型無效。`);
    if (entry.題型 === "選擇題" && !["A", "B", "C", "D"].includes(entry.答案)) {
      throw new Error(`題庫第 ${rowIndex + 2} 題答案須為 A、B、C 或 D。`);
    }
    let pairs = [];
    if (entry.題型 === "連連看") {
      pairs = entry.答案.split("|").map((pair) => pair.split("-"));
      if (pairs.length !== 2 || pairs.some((pair) => pair.length !== 2 || !["A", "B"].includes(pair[0]) || !["C", "D"].includes(pair[1]))) {
        throw new Error(`題庫第 ${rowIndex + 2} 題連連看答案格式錯誤。`);
      }
    }
    return {
      group: entry.提問者,
      type: entry.題型,
      prompt: entry.題目,
      choices: [entry.選項A, entry.選項B, entry.選項C, entry.選項D],
      answer: entry.答案,
      pairs,
      hint: entry.提示,
      explanation: entry.解說
    };
  });
  if (questions.length < 10) throw new Error("題庫至少要有 10 題。");
  return questions;
}

function shuffle(items) {
  const result = [...items];
  for (let index = result.length - 1; index > 0; index -= 1) {
    const swap = Math.floor(Math.random() * (index + 1));
    [result[index], result[swap]] = [result[swap], result[index]];
  }
  return result;
}

function startGame() {
  if (questionBank.length < 10) {
    elements.loadError.textContent = "題庫載入中，請稍後再開始。";
    elements.loadError.classList.remove("hidden");
    return;
  }
  if (questionTimer) window.clearTimeout(questionTimer);
  completedGuides.clear();
  exitHouseIndex = -1;
  for (const door of backDoors) {
    door.pivot.rotation.y = 0;
    door.lockedSign.visible = true;
    door.openSign.visible = false;
  }
  gifts = 0;
  lives = 3;
  score = 0;
  activeGuideIndex = -1;
  activeQuestionIndex = 0;
  activeQuestion = null;
  gameState = "playing";
  player.position.set(-55, 0.86, 11);
  cameraOffset.set(10, 18, 29);
  if (houseRoof) houseRoof.visible = true;
  camera.position.set(player.position.x + cameraOffset.x, 17, player.position.z + cameraOffset.z);
  elements.intro.classList.add("hidden");
  elements.quiz.classList.add("hidden");
  elements.ending.classList.add("hidden");
  elements.hud.classList.remove("hidden");
  elements.touchControls.classList.toggle("hidden", !(window.matchMedia("(pointer: coarse)").matches || window.innerWidth <= 650));
  elements.interactButton.classList.add("hidden");
  clearWalkKeys();
  updateHud();
  showToast("任務開始！走向大型研究屋，進屋後找到三位研究員。");
}

function restartGame() {
  elements.ending.classList.add("hidden");
  elements.intro.classList.add("hidden");
  startGame();
}

function enterNearbyHouse() {
  if (gameState === "exit") {
    exitThroughBackDoor();
    return;
  }
  if (gameState === "playing" && interactionTarget === -2) {
    enterResearchHouse();
    return;
  }
  if (gameState !== "inside" || interactionTarget < 0) return;
  beginGuideQuestions(interactionTarget);
}

function enterResearchHouse() {
  const house = islandDefs[0];
  player.position.set(house.x, 0.86, house.z + 9.2);
  gameState = "inside";
  cameraOffset.set(0, 14, 18);
  if (houseRoof) houseRoof.visible = false;
  clearWalkKeys();
  elements.interaction.classList.add("hidden");
  elements.interactButton.classList.add("hidden");
  elements.touchControls.classList.toggle("hidden", !(window.matchMedia("(pointer: coarse)").matches || window.innerWidth <= 650));
  showToast("歡迎進屋！走近三位研究員，按 E 或點按鈕開始考察。");
}

function beginGuideQuestions(guideIndex) {
  if (completedGuides.has(guideIndex)) return;
  const guide = guides[guideIndex];
  activeGuideIndex = guideIndex;
  activeQuestionIndex = 0;
  const group = questionBank.filter((question) => question.group === guide.group);
  const choice = shuffle(group.filter((question) => question.type === "選擇題"))[0];
  const matching = shuffle(group.filter((question) => question.type === "連連看"))[0];
  runQuestions = shuffle([choice, matching]);
  gameState = "quiz";
  clearWalkKeys();
  const house = islandDefs[0];
  camera.position.set(house.x, 15, house.z + 25);
  camera.lookAt(house.x, 2.5, house.z);
  elements.interaction.classList.add("hidden");
  elements.interactButton.classList.add("hidden");
  elements.touchControls.classList.add("hidden");
  renderQuestion();
}

function renderQuestion() {
  activeQuestion = runQuestions[activeQuestionIndex];
  selectedLeft = null;
  matchedLeft = new Set();
  matchedRight = new Set();
  wrongChoices = new Set();
  answerLocked = false;
  hintUsed = false;
  const guide = guides[activeGuideIndex];
  elements.guideName.textContent = `${guide.emoji} ${guide.name}｜${guide.role}`;
  elements.questionCount.textContent = `本屋任務 ${activeQuestionIndex + 1} / 2　・　愛心 ${"♥ ".repeat(lives).trim()}`;
  elements.question.textContent = activeQuestion.prompt;
  elements.feedback.className = "feedback hidden";
  elements.feedback.textContent = "";
  elements.hintText.textContent = "";
  elements.hintButton.disabled = false;
  elements.hintButton.classList.remove("hidden");
  elements.choices.replaceChildren();
  elements.matchLeft.replaceChildren();
  elements.matchRight.replaceChildren();

  const isMatching = activeQuestion.type === "連連看";
  elements.choices.classList.toggle("hidden", isMatching);
  elements.matchInstructions.classList.toggle("hidden", !isMatching);
  elements.matchBoard.classList.toggle("hidden", !isMatching);
  if (isMatching) renderMatchingQuestion();
  else renderChoiceQuestion();

  elements.quiz.classList.remove("hidden");
  updateHud();
}

function renderChoiceQuestion() {
  for (let index = 0; index < activeQuestion.choices.length; index += 1) {
    const letter = String.fromCharCode(65 + index);
    const button = document.createElement("button");
    button.type = "button";
    button.className = "choice-button";
    button.dataset.choice = letter;
    const badge = document.createElement("span");
    badge.className = "choice-letter";
    badge.textContent = letter;
    const text = document.createElement("span");
    text.textContent = activeQuestion.choices[index];
    button.append(badge, text);
    elements.choices.appendChild(button);
  }
}

function renderMatchingQuestion() {
  elements.matchInstructions.classList.remove("hidden");
  const leftItems = shuffle([
    { letter: "A", text: activeQuestion.choices[0] },
    { letter: "B", text: activeQuestion.choices[1] }
  ]);
  const rightItems = shuffle([
    { letter: "C", text: activeQuestion.choices[2] },
    { letter: "D", text: activeQuestion.choices[3] }
  ]);
  for (const item of leftItems) elements.matchLeft.appendChild(makeMatchButton(item, "left"));
  for (const item of rightItems) elements.matchRight.appendChild(makeMatchButton(item, "right"));
}

function makeMatchButton(item, side) {
  const button = document.createElement("button");
  button.type = "button";
  button.className = "match-button";
  button.dataset.pair = item.letter;
  button.dataset.side = side;
  button.textContent = `${item.letter}. ${item.text}`;
  return button;
}

function answerChoice(letter) {
  if (gameState !== "quiz" || answerLocked || activeQuestion.type !== "選擇題" || wrongChoices.has(letter)) return;
  if (letter === activeQuestion.answer) {
    completeQuestion();
    return;
  }
  const button = elements.choices.querySelector(`[data-choice="${letter}"]`);
  if (!button) return;
  wrongChoices.add(letter);
  button.classList.add("incorrect");
  loseHeart(`選錯了，扣一顆愛心！這個選項已標記，請改選其他選項。還有 ${Math.max(0, lives - 1)} 顆。`);
}

function chooseMatchLeft(letter) {
  if (gameState !== "quiz" || answerLocked || activeQuestion.type !== "連連看" || matchedLeft.has(letter)) return;
  selectedLeft = letter;
  elements.matchLeft.querySelectorAll(".match-button").forEach((button) => {
    button.classList.toggle("selected", button.dataset.pair === letter);
  });
}

function chooseMatchRight(rightLetter) {
  if (gameState !== "quiz" || answerLocked || !selectedLeft || matchedRight.has(rightLetter)) return;
  const isCorrect = activeQuestion.pairs.some((pair) => pair[0] === selectedLeft && pair[1] === rightLetter);
  const leftLetter = selectedLeft;
  selectedLeft = null;
  elements.matchLeft.querySelectorAll(".match-button").forEach((button) => button.classList.remove("selected"));

  if (!isCorrect) {
    loseHeart("配對不正確，扣一顆愛心！再想想兩者的關係。");
    return;
  }

  matchedLeft.add(leftLetter);
  matchedRight.add(rightLetter);
  const leftButton = elements.matchLeft.querySelector(`[data-pair="${leftLetter}"]`);
  const rightButton = elements.matchRight.querySelector(`[data-pair="${rightLetter}"]`);
  leftButton.classList.add("matched");
  rightButton.classList.add("matched");
  leftButton.disabled = true;
  rightButton.disabled = true;
  elements.feedback.className = "feedback correct";
  elements.feedback.textContent = `配對成功！已完成 ${matchedLeft.size} / 2 組。`;
  if (matchedLeft.size === 2) completeQuestion();
}

function loseHeart(message) {
  if (gameState !== "quiz" || lives === 0) return;
  lives = Math.max(0, lives - 1);
  elements.feedback.className = "feedback wrong";
  elements.feedback.textContent = message;
  updateHud();
  playSound(wrongAudio, "答錯音效");
  worldShell.classList.remove("damage-flash");
  void worldShell.offsetWidth;
  worldShell.classList.add("damage-flash");
  window.setTimeout(() => worldShell.classList.remove("damage-flash"), 460);
  if (lives === 0) {
    window.setTimeout(() => finishGame(false), 550);
  }
}

function completeQuestion() {
  if (answerLocked || gameState !== "quiz") return;
  answerLocked = true;
  score += 10;
  gifts += 1;
  updateHud();
  elements.hintButton.classList.add("hidden");
  elements.feedback.className = "feedback correct";
  elements.feedback.textContent = `答對！獲得一份海島禮物。${activeQuestion.explanation}`;
  playSound(correctAudio, "答對音效");
  showReward();
  makeFireworks(new THREE.Vector3(player.position.x, 5.8, player.position.z - 1));
  questionTimer = window.setTimeout(() => {
    if (gameState !== "quiz") return;
    activeQuestionIndex += 1;
    if (activeQuestionIndex < runQuestions.length) renderQuestion();
    else finishGuideVisit();
  }, 1450);
}

function showHint() {
  if (gameState !== "quiz" || hintUsed || answerLocked) return;
  hintUsed = true;
  elements.hintButton.disabled = true;
  elements.hintText.textContent = `🦎 小壁虎：「${activeQuestion.hint}」`;
}

function finishGuideVisit() {
  const finishedIndex = activeGuideIndex;
  const guide = guides[finishedIndex];
  completedGuides.add(finishedIndex);
  elements.quiz.classList.add("hidden");
  updateHud();
  if (completedGuides.size === guides.length) {
    exitHouseIndex = 0;
    activeGuideIndex = -1;
    activeQuestion = null;
    gameState = "exit";
    clearWalkKeys();
    openExitDoor();
    elements.touchControls.classList.toggle("hidden", !(window.matchMedia("(pointer: coarse)").matches || window.innerWidth <= 650));
    updateHud();
    showToast("三位研究員都完成了！走到屋內後方的已解鎖出口，按 E 離開。");
    return;
  }
  activeGuideIndex = -1;
  activeQuestion = null;
  gameState = "inside";
  elements.touchControls.classList.toggle("hidden", !(window.matchMedia("(pointer: coarse)").matches || window.innerWidth <= 650));
  showToast(`${guide.name.split("・")[0]}的考察完成！在研究屋裡找到下一位研究員。`);
}

function openExitDoor() {
  for (const door of backDoors) {
    const isExitDoor = door.houseIndex === exitHouseIndex;
    door.pivot.rotation.y = isExitDoor ? -Math.PI * 0.48 : 0;
    door.lockedSign.visible = !isExitDoor;
    door.openSign.visible = isExitDoor;
  }
}

function exitThroughBackDoor() {
  if (gameState !== "exit" || exitHouseIndex < 0) return;
  const door = backDoors[exitHouseIndex];
  if (!door) return;
  const distance = Math.hypot(player.position.x - door.exitX, player.position.z - door.exitZ);
  if (distance > 4.5) return;
  finishGame(true);
}

function finishGame(success) {
  if (questionTimer) window.clearTimeout(questionTimer);
  if (houseRoof) houseRoof.visible = true;
  elements.quiz.classList.add("hidden");
  elements.interaction.classList.add("hidden");
  elements.interactButton.classList.add("hidden");
  elements.hud.classList.add("hidden");
  elements.touchControls.classList.add("hidden");
  elements.ending.classList.remove("hidden");
  elements.endingCard.classList.toggle("success", success);
  elements.endingCard.classList.toggle("failed", !success);
  if (success) {
    gameState = "ending";
    elements.endingEyebrow.textContent = "ALOHA, ISLAND GUARDIAN!";
    elements.endingTitle.textContent = "三島守護任務完成！";
    elements.endingCopy.textContent = `三位研究員的考察都完成了！你答對 ${score / 10} / 6 題，收集 ${gifts} 份海島禮物，讓珊瑚海和島嶼生態更受守護。`;
    makeFireworks(new THREE.Vector3(player.position.x, 8, player.position.z));
  } else {
    gameState = "failed";
    elements.endingEyebrow.textContent = "THE ISLAND QUEST IS NOT OVER";
    elements.endingTitle.textContent = "愛心用完了！";
    elements.endingCopy.textContent = `這次答錯三次，暫時失去三顆愛心。你已收集 ${gifts} 份禮物；記得用小壁虎提示，再試一次守護夏威夷群島！`;
  }
}

function showReward() {
  elements.rewardPop.textContent = "🎆 煙火綻放！　🎁 +1 海島禮物";
  elements.rewardPop.classList.remove("hidden");
  elements.rewardPop.classList.remove("reward-pop-active");
  void elements.rewardPop.offsetWidth;
  elements.rewardPop.classList.add("reward-pop-active");
  if (rewardTimer) window.clearTimeout(rewardTimer);
  rewardTimer = window.setTimeout(() => {
    elements.rewardPop.classList.add("hidden");
    elements.rewardPop.classList.remove("reward-pop-active");
  }, 1350);
}

function showToast(message) {
  elements.toast.textContent = message;
  elements.toast.classList.remove("hidden");
  if (toastTimer) window.clearTimeout(toastTimer);
  toastTimer = window.setTimeout(() => elements.toast.classList.add("hidden"), 2400);
}

function updateHud() {
  elements.health.textContent = lives ? `${"♥ ".repeat(lives).trim()}${"♡ ".repeat(3 - lives)}` : "♡ ♡ ♡";
  elements.gifts.textContent = String(gifts);
  elements.score.textContent = String(score);
  elements.progress.textContent = `${completedGuides.size} / ${guides.length}`;
  elements.help.innerHTML = gameState === "exit"
    ? "WASD／方向鍵走到屋內後門　・　E 離開<br>後門已解鎖，找到出口完成任務"
    : "WASD／方向鍵移動　・　E 進入研究屋<br>答對送禮放煙火；答錯扣一顆心，三次失誤任務失敗";
}

function playSound(audio, label) {
  if (!audio) return;
  audio.currentTime = 0;
  const playback = audio.play();
  if (playback) playback.catch((error) => console.warn(`${label}無法播放：`, error));
}

function makeFireworks(origin) {
  const count = 72;
  const positions = new Float32Array(count * 3);
  const colors = new Float32Array(count * 3);
  const velocities = [];
  const palette = ["#fff2a1", "#ff8b76", "#72f1dc", "#ffd16e", "#e4a6ff"];

  for (let index = 0; index < count; index += 1) {
    positions[index * 3] = origin.x;
    positions[index * 3 + 1] = origin.y;
    positions[index * 3 + 2] = origin.z;
    const color = new THREE.Color(palette[index % palette.length]);
    colors[index * 3] = color.r;
    colors[index * 3 + 1] = color.g;
    colors[index * 3 + 2] = color.b;
    const direction = new THREE.Vector3(
      Math.random() * 2 - 1,
      Math.random() * 1.5,
      Math.random() * 2 - 1
    ).normalize().multiplyScalar(5 + Math.random() * 8);
    velocities.push(direction);
  }

  const geometry = new THREE.BufferGeometry();
  geometry.setAttribute("position", new THREE.BufferAttribute(positions, 3));
  geometry.setAttribute("color", new THREE.BufferAttribute(colors, 3));
  const sparkles = new THREE.Points(
    geometry,
    new THREE.PointsMaterial({ size: 0.68, vertexColors: true, transparent: true, opacity: 1, depthWrite: false })
  );
  scene.add(sparkles);
  fireworks.push({ sparkles, velocities, age: 0, lifetime: 1.65 });
}

function updateFireworks(delta) {
  for (let index = fireworks.length - 1; index >= 0; index -= 1) {
    const firework = fireworks[index];
    firework.age += delta;
    const positions = firework.sparkles.geometry.attributes.position.array;
    for (let particle = 0; particle < firework.velocities.length; particle += 1) {
      const velocity = firework.velocities[particle];
      velocity.y -= 9.5 * delta;
      positions[particle * 3] += velocity.x * delta;
      positions[particle * 3 + 1] += velocity.y * delta;
      positions[particle * 3 + 2] += velocity.z * delta;
    }
    firework.sparkles.geometry.attributes.position.needsUpdate = true;
    firework.sparkles.material.opacity = Math.max(0, 1 - firework.age / firework.lifetime);
    if (firework.age >= firework.lifetime) {
      scene.remove(firework.sparkles);
      firework.sparkles.geometry.dispose();
      firework.sparkles.material.dispose();
      fireworks.splice(index, 1);
    }
  }
}

function updatePlayer(delta, elapsed) {
  if ((gameState !== "playing" && gameState !== "inside" && gameState !== "exit") || walkKeys.size === 0) return;
  let dx = 0;
  let dz = 0;
  for (const key of walkKeys) {
    const direction = key.split(",").map(Number);
    dx += direction[0];
    dz += direction[1];
  }
  const length = Math.hypot(dx, dz);
  if (length === 0) return;
  dx /= length;
  dz /= length;
  const speed = 13.5;
  let nextX = player.position.x + dx * speed * delta;
  let nextZ = player.position.z + dz * speed * delta;
  if (gameState === "inside" || gameState === "exit") {
    const house = islandDefs[0];
    nextX = THREE.MathUtils.clamp(nextX, house.x - 15, house.x + 15);
    nextZ = THREE.MathUtils.clamp(nextZ, gameState === "exit" ? house.z - 15.6 : house.z - 10.8, house.z + 10.8);
    player.position.x = nextX;
    player.position.z = nextZ;
  } else if (isWalkable(nextX, nextZ)) {
    player.position.x = nextX;
    player.position.z = nextZ;
  } else {
    if (isWalkable(nextX, player.position.z)) player.position.x = nextX;
    if (isWalkable(player.position.x, nextZ)) player.position.z = nextZ;
  }
  playerRoot.rotation.y = Math.atan2(dx, dz);
  playerRoot.position.y = Math.sin(elapsed * 11) * 0.035;
}

function updateInteraction() {
  if (gameState === "exit" && exitHouseIndex >= 0) {
    const door = backDoors[exitHouseIndex];
    const distance = Math.hypot(player.position.x - door.exitX, player.position.z - door.exitZ);
    const nearDoor = distance < 4.5;
    interactionTarget = nearDoor ? -3 : -1;
    elements.interaction.classList.toggle("hidden", !nearDoor);
    elements.interactButton.classList.toggle("hidden", !nearDoor);
    elements.interactButton.textContent = "🚪 從後門離開";
    if (nearDoor) {
      elements.interaction.textContent = "🚪 後門已解鎖！按 E 離開研究屋";
    }
    updateIslandLabel();
    return;
  }
  if (gameState === "inside") {
    let nearest = -1;
    let nearestDistance = Infinity;
    for (let index = 0; index < guides.length; index += 1) {
      if (completedGuides.has(index)) continue;
      const guide = guides[index];
      const distance = Math.hypot(player.position.x - (islandDefs[0].x + guide.roomX), player.position.z - (islandDefs[0].z + guide.roomZ));
      if (distance < nearestDistance) {
        nearestDistance = distance;
        nearest = index;
      }
    }
    interactionTarget = nearestDistance < 4.6 ? nearest : -1;
    elements.interaction.classList.toggle("hidden", interactionTarget < 0);
    elements.interactButton.classList.toggle("hidden", interactionTarget < 0);
    if (interactionTarget >= 0) {
      const guide = guides[interactionTarget];
      elements.interaction.textContent = `🗣️ 靠近 ${guide.name.split("・")[0]}，按 E 開始考察`;
      elements.interactButton.textContent = `🗣️ 詢問 ${guide.name.split("・")[0]}`;
    }
    updateIslandLabel();
    return;
  }
  if (gameState !== "playing") {
    elements.interaction.classList.add("hidden");
    elements.interactButton.classList.add("hidden");
    return;
  }
  const house = islandDefs[0];
  const entranceDistance = Math.hypot(player.position.x - house.x, player.position.z - (house.z + 14.2));
  const nearEntrance = entranceDistance < 5.4;
  interactionTarget = nearEntrance ? -2 : -1;
  elements.interaction.classList.toggle("hidden", !nearEntrance);
  elements.interactButton.classList.toggle("hidden", !nearEntrance);
  elements.interactButton.textContent = "🚪 進入大型研究屋";
  if (nearEntrance) {
    elements.interaction.textContent = "🚪 走進大型研究屋，和三位提問者完成任務　・　按 E";
  }

  updateIslandLabel();
}

function updateIslandLabel() {
  let closestIsland = 0;
  let closestDistance = Infinity;
  for (let index = 0; index < islandDefs.length; index += 1) {
    const island = islandDefs[index];
    const distance = Math.hypot(player.position.x - island.x, player.position.z - island.z);
    if (distance < closestDistance) {
      closestDistance = distance;
      closestIsland = index;
    }
  }
  elements.island.textContent = islandDefs[closestIsland].name;
}

function animate(now = 0) {
  requestAnimationFrame(animate);
  const elapsed = now / 1000;
  const delta = Math.min(0.05, lastFrameTime === 0 ? 0.016 : (now - lastFrameTime) / 1000);
  lastFrameTime = now;
  updatePlayer(delta, elapsed);
  updateInteraction();
  updateFireworks(delta);

  const target = new THREE.Vector3(player.position.x, player.position.y + 2.8, player.position.z);
  const desiredCamera = new THREE.Vector3(
    player.position.x + cameraOffset.x,
    player.position.y + cameraOffset.y,
    player.position.z + cameraOffset.z
  );
  if (gameState === "quiz") {
    const house = islandDefs[0];
    desiredCamera.set(house.x, 15, house.z + 25);
    target.set(house.x, 2.5, house.z);
  }
  if (houseRoof) houseRoof.visible = gameState !== "inside" && gameState !== "quiz" && gameState !== "exit";
  camera.position.lerp(desiredCamera, 1 - Math.exp(-4.2 * delta));
  cameraTarget.lerp(target, 1 - Math.exp(-5.5 * delta));
  camera.lookAt(cameraTarget);

  for (const guide of guideMeshes) {
    guide.root.position.y = guide.baseY + Math.sin(elapsed * 2 + guide.phase) * 0.07;
  }
  renderer.render(scene, camera);
}

correctAudio = new Audio("assets/範例素材/sounds/correct.wav");
wrongAudio = new Audio("assets/範例素材/sounds/wrong.wav");

try {
  createWorld();
  setupInput();
  loadQuestionBank();
  animate();
} catch (error) {
  elements.loadError.textContent = `3D 場景無法啟動：${error.message}`;
  elements.loadError.classList.remove("hidden");
  document.querySelector("#start-button").disabled = true;
  console.error("3D 場景啟動失敗：", error);
}
```
:::
::::

![貼圖_4]()

---

## 詢問AI_5

> 需求卡｜結果：成功｜2026/12/21 20:36:44

:::success
```tex!
幫我製作其他島嶼的房子 一樣裡面要有提問者 且房子長得特別

```
:::

## 詢問後_程式碼_5
::::spoiler 按下顯示_程式碼_5
:::info
（這次沒有修改程式檔）
:::
::::

![貼圖_5]()

---

## 詢問AI_6

> 需求卡｜結果：成功｜2026/12/21 20:45:48

:::success
```tex!
全部房子答完請幫我變成晚上 幫我在天空上放煙火一直放 寫上恭喜完成所有題目 並設一個按鍵顯示在玩一 次 按下回到原點

```
:::

## 詢問後_程式碼_6
::::spoiler 按下顯示_程式碼_6
:::info
（這次沒有修改程式檔）
:::
::::

![貼圖_6]()

---

## 詢問AI_7

> 需求卡｜結果：成功｜2026/12/21 20:51:42

:::success
```tex!
把小島做大一點 要有路可以走 第一間房子太大了都沒有路走

【
```
:::

## 詢問後_程式碼_7
::::spoiler 按下顯示_程式碼_7
:::info
（這次沒有修改程式檔）
:::
::::

![貼圖_7]()

---


## 詢問後_程式碼_8｜最後修改版本（island.js）
::::spoiler 按下顯示_程式碼_8
:::info
以下為 `island.js` 最後修改後的完整程式碼，包含擴大的珊瑚灣、環屋步道、入口道路、縮小後的大型研究屋，以及相應的移動範圍調整。
:::

```javascript
import * as THREE from "./lib/three.module.js";

const host = document.querySelector("#scene-host");
const worldShell = document.querySelector("#world-shell");
const scene = new THREE.Scene();
const daySkyColor = "#85dff0";
const nightSkyColor = "#07152d";
scene.background = new THREE.Color(daySkyColor);
scene.fog = new THREE.Fog(daySkyColor, 105, 235);

const camera = new THREE.PerspectiveCamera(60, 1, 0.1, 500);
const renderer = new THREE.WebGLRenderer({ antialias: true, alpha: false });
renderer.setPixelRatio(Math.min(window.devicePixelRatio || 1, 1.7));
renderer.shadowMap.enabled = true;
renderer.shadowMap.type = THREE.PCFSoftShadowMap;
host.appendChild(renderer.domElement);

const islandDefs = [
  { name: "珊瑚灣", x: -42, z: 0, color: "#7bd38e", house: "#e5a56c" },
  { name: "火山島", x: 0, z: -42, color: "#7ecb85", house: "#dd8665" },
  { name: "棕櫚林島", x: 42, z: 0, color: "#88d58b", house: "#d7a665" }
];

const researchIslandWalkRadius = 37.5;
const researchHouseBounds = { halfWidth: 18.8, halfDepth: 14.5, exitDepth: 16.5 };

const guides = [
  {
    name: "Kai・海洋生態研究員",
    group: "Kai",
    role: "研究珊瑚礁與海龜",
    emoji: "🐢",
    shirt: "#1aa9b1",
    pants: "#173d62",
    skin: "#bd8060",
    hair: "#24242a",
    hairstyle: "curls",
    accessory: "goggles",
    islandIndex: 0,
    roomX: -12,
    roomZ: 6,
    tint: "#80f1df"
  },
  {
    name: "Leilani・火山地質研究員",
    group: "Leilani",
    role: "觀察火山地形與安全",
    emoji: "🌋",
    shirt: "#e98645",
    pants: "#ebd8a6",
    skin: "#a96853",
    hair: "#211719",
    hairstyle: "braid",
    accessory: "sunhat",
    islandIndex: 1,
    roomX: 0,
    roomZ: -8,
    tint: "#ffbf78"
  },
  {
    name: "Makoa・島嶼植物研究員",
    group: "Makoa",
    role: "認識島嶼植物與保育",
    emoji: "🌿",
    shirt: "#268764",
    pants: "#d8c696",
    skin: "#925a43",
    hair: "#171a22",
    hairstyle: "bun",
    accessory: "lei",
    islandIndex: 2,
    roomX: 12,
    roomZ: 6,
    tint: "#a3f0aa"
  }
];

const materials = {};
const walkKeys = new Set();
const fireworks = [];
const completedGuides = new Set();
const completedBonusHouses = new Set();
let guideMeshes = [];
const backDoors = [];
const houseViews = [];
let houseRoof;
let skyDomeMaterial;
let hemisphereLight;
let sunlight;
let questionBank = [];
let runQuestions = [];
let gameState = "title";
let player;
let playerRoot;
let activeGuideIndex = -1;
let exitHouseIndex = -1;
let activeHouseIndex = 0;
let nearbyHouseIndex = -1;
let activeVisitIsBonus = false;
let successEnding = false;
let victoryFireworkTimer = 0;
let activeQuestionIndex = 0;
let activeQuestion = null;
let selectedLeft = null;
let matchedLeft = new Set();
let matchedRight = new Set();
let answerLocked = false;
let hintUsed = false;
let lives = 3;
let score = 0;
let gifts = 0;
let interactionTarget = -1;
let questionTimer = 0;
let toastTimer = 0;
let rewardTimer = 0;
let lastFrameTime = 0;
let cameraTarget = new THREE.Vector3();
let cameraOffset = new THREE.Vector3(10, 18, 29);
let correctAudio;
let wrongAudio;

const elements = {
  hud: document.querySelector("#hud"),
  intro: document.querySelector("#intro-overlay"),
  quiz: document.querySelector("#quiz-overlay"),
  ending: document.querySelector("#ending-overlay"),
  endingCard: document.querySelector("#ending-card"),
  health: document.querySelector("#health-label"),
  gifts: document.querySelector("#gift-label"),
  score: document.querySelector("#score-label"),
  progress: document.querySelector("#guide-progress"),
  island: document.querySelector("#island-label"),
  interaction: document.querySelector("#interaction-prompt"),
  interactButton: document.querySelector("#interact-button"),
  touchControls: document.querySelector("#touch-controls"),
  guideName: document.querySelector("#guide-name"),
  questionCount: document.querySelector("#question-count"),
  question: document.querySelector("#question-text"),
  matchInstructions: document.querySelector("#match-instructions"),
  matchBoard: document.querySelector("#match-board"),
  matchLeft: document.querySelector("#match-left"),
  matchRight: document.querySelector("#match-right"),
  feedback: document.querySelector("#feedback"),
  hintButton: document.querySelector("#hint-button"),
  hintText: document.querySelector("#hint-text"),
  toast: document.querySelector("#toast"),
  rewardPop: document.querySelector("#reward-pop"),
  help: document.querySelector("#help-copy"),
  loadError: document.querySelector("#load-error"),
  endingEyebrow: document.querySelector("#ending-eyebrow"),
  endingTitle: document.querySelector("#ending-title"),
  endingCopy: document.querySelector("#ending-copy")
};

function material(name, color, roughness = 0.82) {
  if (!materials[name]) {
    materials[name] = new THREE.MeshStandardMaterial({ color, roughness });
  }
  return materials[name];
}

function addMesh(parent, geometry, meshMaterial, position, scale) {
  const mesh = new THREE.Mesh(geometry, meshMaterial);
  if (position) mesh.position.set(position[0], position[1], position[2]);
  if (scale) mesh.scale.set(scale[0], scale[1], scale[2]);
  mesh.castShadow = true;
  mesh.receiveShadow = true;
  parent.add(mesh);
  return mesh;
}

function addBox(parent, size, color, position, roughness = 0.82) {
  return addMesh(parent, new THREE.BoxGeometry(size[0], size[1], size[2]), material(`box-${color}`, color, roughness), position);
}

function createTextSprite(text, background, foreground = "#fff8db") {
  const canvas = document.createElement("canvas");
  canvas.width = 512;
  canvas.height = 112;
  const context = canvas.getContext("2d");
  context.fillStyle = background;
  context.beginPath();
  context.roundRect(8, 8, 496, 96, 27);
  context.fill();
  context.strokeStyle = "rgba(255,255,255,.55)";
  context.lineWidth = 5;
  context.stroke();
  context.fillStyle = foreground;
  context.font = "bold 37px Microsoft JhengHei, sans-serif";
  context.textAlign = "center";
  context.textBaseline = "middle";
  context.fillText(text, 256, 57, 455);
  const texture = new THREE.CanvasTexture(canvas);
  const sprite = new THREE.Sprite(new THREE.SpriteMaterial({ map: texture, transparent: true }));
  sprite.scale.set(10, 2.2, 1);
  return sprite;
}

function createPalm(parent, x, z, height = 8, leafColor = "#238c63") {
  const palm = new THREE.Group();
  palm.position.set(x, 0.35, z);
  parent.add(palm);

  const trunk = addMesh(
    palm,
    new THREE.CylinderGeometry(0.38, 0.66, height, 8),
    material(`palm-trunk-${leafColor}`, "#926443"),
    [0, height / 2, 0]
  );
  trunk.rotation.z = -0.07;

  const crownY = height - 0.05;
  const leafMat = material(`palm-leaves-${leafColor}`, leafColor);
  for (let index = 0; index < 7; index += 1) {
    const angle = (Math.PI * 2 * index) / 7;
    const leaf = addMesh(
      palm,
      new THREE.ConeGeometry(0.72, 6.1, 7),
      leafMat,
      [Math.cos(angle) * 1.55, crownY - 0.45, Math.sin(angle) * 1.55]
    );
    leaf.rotation.z = -Math.cos(angle) * 1.15;
    leaf.rotation.x = Math.sin(angle) * 1.15;
    leaf.rotation.y = -angle;
  }
  const coconuts = material("coconut", "#7d5c3c");
  for (let index = 0; index < 3; index += 1) {
    const angle = index * (Math.PI * 2 / 3);
    addMesh(
      palm,
      new THREE.SphereGeometry(0.35, 10, 8),
      coconuts,
      [Math.cos(angle) * 0.45, crownY - 0.75, Math.sin(angle) * 0.45]
    );
  }
}

function createCloud(x, y, z, scale = 1) {
  const cloud = new THREE.Group();
  cloud.position.set(x, y, z);
  const cloudMaterial = material("cloud", "#efffff", 1);
  const puffs = [
    [-1.4, 0, 0, 1.5],
    [0, 0.35, 0, 1.9],
    [1.5, 0, 0, 1.4],
    [0.75, -0.2, 0.5, 1.25]
  ];
  for (const [px, py, pz, size] of puffs) {
    addMesh(cloud, new THREE.SphereGeometry(size, 14, 10), cloudMaterial, [px, py, pz]);
  }
  cloud.scale.setScalar(scale);
  scene.add(cloud);
  return cloud;
}

function addIsland(definition, index) {
  const island = new THREE.Group();
  island.position.set(definition.x, 0, definition.z);
  scene.add(island);

  const isResearchIsland = index === 0;
  addMesh(
    island,
    new THREE.CylinderGeometry(isResearchIsland ? 42 : 29, isResearchIsland ? 43 : 30, 1.3, 48),
    material(`sand-${index}`, "#edcd8c"),
    [0, -0.42, 0]
  );
  addMesh(
    island,
    new THREE.CylinderGeometry(isResearchIsland ? 38 : 25.5, isResearchIsland ? 38.5 : 26, 0.8, 48),
    material(`grass-${index}`, definition.color),
    [0, 0.25, 0]
  );

  if (isResearchIsland) {
    const addPath = (x, z, width, length, rotation = 0) => {
      const path = addMesh(
        island,
        new THREE.BoxGeometry(width, 0.1, length),
        material("research-island-path", "#d8b77c"),
        [x, 0.72, z]
      );
      path.rotation.y = rotation;
    };
    addPath(-24, 0, 3.2, 40);
    addPath(24, 0, 3.2, 40);
    addPath(0, -18.5, 50, 3.2);
    addPath(0, 18.5, 50, 3.2);
    addPath(0, 22.8, 3.2, 8.6);
    addPath(-27, 15.75, 3.2, Math.hypot(6, 5.5), Math.atan2(6, 5.5));
  }

  const rockMat = material("lava-rock", "#7a7063");
  const rockPositions = [
    [-20, -8, 1.1], [19, 9, 1.25], [-16, 16, 0.8], [20, -15, 0.9],
    [-7, -22, 0.75], [13, 20, 0.95], [-22, 8, 0.65]
  ];
  for (let rockIndex = 0; rockIndex < rockPositions.length; rockIndex += 1) {
    const [x, z, size] = rockPositions[rockIndex];
    if (isResearchIsland && Math.abs(x) < 24 && Math.abs(z) < 19) continue;
    if (Math.hypot(x, z) < 11) continue;
    const rock = addMesh(
      island,
      new THREE.DodecahedronGeometry(size, 0),
      rockMat,
      [x, 0.75, z],
      [1.2, 0.8, 1]
    );
    rock.rotation.set(rockIndex * 0.31, rockIndex * 0.7, rockIndex * 0.23);
  }

  if (isResearchIsland) {
    createPalm(island, -32, -11, 8.5, "#25845d");
    createPalm(island, 32, -11, 7, "#2a9364");
    createPalm(island, -6, 33, 7.5, "#248c63");
  } else {
    createPalm(island, -16, -12, 8.5, "#25845d");
    createPalm(island, 17, -12, 7, "#2a9364");
    createPalm(island, -17, 15, 7.5, "#248c63");
  }

  const label = createTextSprite(definition.name, "rgba(5,57,65,.82)");
  label.position.set(0, 11, -18);
  island.add(label);
}

function createBridge(start, end) {
  const dx = end.x - start.x;
  const dz = end.z - start.z;
  const distance = Math.hypot(dx, dz);
  const length = Math.max(8, distance - 38);
  const bridge = addMesh(
    scene,
    new THREE.BoxGeometry(length, 0.42, 6),
    material("bridge-wood", "#a76e48"),
    [(start.x + end.x) / 2, 0.45, (start.z + end.z) / 2]
  );
  bridge.rotation.y = Math.atan2(-dz, dx);

  const plankMat = material("bridge-planks", "#c48a59");
  for (let index = -3; index <= 3; index += 1) {
    const offset = (index / 4) * length * 0.5;
    const plank = addMesh(
      scene,
      new THREE.BoxGeometry(1.05, 0.12, 6.18),
      plankMat,
      [
        (start.x + end.x) / 2 + Math.cos(Math.atan2(-dz, dx)) * offset,
        0.68,
        (start.z + end.z) / 2 - Math.sin(Math.atan2(-dz, dx)) * offset
      ]
    );
    plank.rotation.y = bridge.rotation.y;
  }
}

function addFlower(parent, x, z, color) {
  const stem = addMesh(
    parent,
    new THREE.CylinderGeometry(0.06, 0.08, 0.85, 6),
    material("flower-stem", "#358558"),
    [x, 0.8, z]
  );
  stem.rotation.z = 0.12;
  addMesh(
    parent,
    new THREE.SphereGeometry(0.26, 10, 8),
    material(`flower-${color}`, color),
    [x, 1.28, z]
  );
}

function createHouse(definition, guide, index) {
  const styles = [
    { wall: "#f0dfb8", floor: "#b78b61", roof: "#278f9c", trim: "#ff9d85", glass: "#83e3e3" },
    { wall: "#786c62", floor: "#76604c", roof: "#a84d3e", trim: "#f18a5d", glass: "#e58d62" },
    { wall: "#bcdfbd", floor: "#987354", roof: "#559c70", trim: "#f4d18c", glass: "#91e2c4" }
  ];
  const style = styles[index];
  const house = new THREE.Group();
  house.position.set(definition.x, 0.17, definition.z);
  scene.add(house);
  const roofMeshes = [];

  const floorGeometry = index === 0
    ? new THREE.CylinderGeometry(7.3, 7.8, 0.45, 24)
    : index === 2
      ? new THREE.CylinderGeometry(7.7, 7.7, 0.45, 6)
      : new THREE.BoxGeometry(13, 0.45, 14);
  addMesh(house, floorGeometry, material(`house-floor-${index}`, style.floor), [0, 0.26, 0]);

  const wallColor = new THREE.MeshStandardMaterial({
    color: style.wall,
    roughness: 0.8,
    transparent: index === 2,
    opacity: index === 2 ? 0.62 : 1,
    side: THREE.DoubleSide
  });
  const postColor = material(`house-post-${index}`, index === 1 ? "#48443f" : "#80563c");
  addMesh(house, new THREE.BoxGeometry(4, 5.3, 0.55), wallColor, [-4, 3.0, -6.1]);
  addMesh(house, new THREE.BoxGeometry(4, 5.3, 0.55), wallColor, [4, 3.0, -6.1]);
  addMesh(house, new THREE.BoxGeometry(4, 1.15, 0.55), wallColor, [0, 5.08, -6.1]);
  addMesh(house, new THREE.BoxGeometry(0.55, 5.3, 12.5), wallColor, [-6.0, 3.0, -0.3]);
  addMesh(house, new THREE.BoxGeometry(0.55, 5.3, 12.5), wallColor, [6.0, 3.0, -0.3]);
  addMesh(house, new THREE.BoxGeometry(3.0, 2.0, 0.55), wallColor, [-4.6, 1.2, 6.1]);
  addMesh(house, new THREE.BoxGeometry(3.0, 2.0, 0.55), wallColor, [4.6, 1.2, 6.1]);

  for (const x of [-5.8, 5.8]) {
    addMesh(house, new THREE.CylinderGeometry(0.24, 0.3, 6.8, 9), postColor, [x, 3.6, 6.0]);
  }

  if (index === 2) {
    const domeMaterial = new THREE.MeshStandardMaterial({
      color: style.glass,
      roughness: 0.28,
      metalness: 0.08,
      transparent: true,
      opacity: 0.43,
      side: THREE.DoubleSide
    });
    const dome = addMesh(
      house,
      new THREE.SphereGeometry(7.6, 20, 12, 0, Math.PI * 2, 0, Math.PI / 2),
      domeMaterial,
      [0, 5.25, 0],
      [1, 0.76, 1.05]
    );
    roofMeshes.push(dome);
    for (let x = -6; x <= 6; x += 3) {
      addMesh(house, new THREE.BoxGeometry(0.12, 5.2, 0.12), material("greenhouse-frame", "#639966"), [x, 2.85, -5.85]);
    }
  } else {
    const roof = addMesh(
      house,
      new THREE.ConeGeometry(index === 0 ? 9.0 : 9.7, index === 0 ? 4.2 : 5.1, index === 0 ? 8 : 4),
      material(`house-roof-${index}`, style.roof),
      [0, index === 0 ? 6.9 : 7.25, 0]
    );
    roof.rotation.y = index === 0 ? Math.PI / 8 : Math.PI / 4;
    roofMeshes.push(roof);
  }

  addMesh(house, new THREE.BoxGeometry(12.9, 0.28, 0.35), material(`roof-trim-${index}`, style.trim), [0, 4.85, 6.3]);
  addMesh(house, new THREE.BoxGeometry(11.9, 0.18, 0.24), material(`window-${index}`, style.glass), [0, 3.7, -5.79]);
  addMesh(house, new THREE.BoxGeometry(4.5, 0.3, 0.4), material(`front-sign-${index}`, style.trim), [0, 4.9, 6.15]);

  if (index === 0) {
    const frameMaterial = material("reef-porthole-frame", "#f4d898");
    const glassMaterial = material("reef-porthole-glass", "#55c8d2");
    for (const x of [-3.7, 3.7]) {
      const frame = addMesh(house, new THREE.TorusGeometry(0.95, 0.18, 10, 22), frameMaterial, [x, 3.4, -5.72]);
      frame.rotation.y = Math.PI;
      addMesh(house, new THREE.CircleGeometry(0.78, 20), glassMaterial, [x, 3.4, -5.78]);
    }
    addMesh(house, new THREE.BoxGeometry(2.2, 1.25, 1.6), material("aquarium", "#6ccbd3", 0.35), [-3.8, 1.55, 1.6]);
    for (let fish = 0; fish < 3; fish += 1) {
      addMesh(house, new THREE.SphereGeometry(0.18, 9, 7), material(`reef-fish-${fish}`, ["#ff9379", "#ffe185", "#b39cff"][fish]), [-4.5 + fish * 0.62, 1.5 + (fish % 2) * 0.34, 2.46]);
    }
  } else if (index === 1) {
    addMesh(house, new THREE.BoxGeometry(3.5, 0.42, 2.2), material("volcano-workbench", "#443f3c"), [-3.5, 1.15, 1.4]);
    addMesh(house, new THREE.CylinderGeometry(0.8, 1.1, 4.6, 8), material("volcano-chimney", "#524b45"), [4.4, 6.0, -2.4]);
    addMesh(house, new THREE.CylinderGeometry(0.86, 0.86, 0.42, 8), material("volcano-chimney-glow", "#f07a50"), [4.4, 7.1, -2.4]);
    addMesh(house, new THREE.DodecahedronGeometry(0.68, 0), material("volcano-sample", "#b95543"), [-3.1, 1.75, 1.15]);
    addMesh(house, new THREE.DodecahedronGeometry(0.52, 0), material("volcano-sample-dark", "#63574e"), [-4.1, 1.7, 1.7]);
  } else {
    const planter = material("greenhouse-planter", "#9d704d");
    for (const x of [-4.1, 4.1]) {
      addMesh(house, new THREE.BoxGeometry(2.5, 0.75, 2.2), planter, [x, 0.85, 2.0]);
      for (let leaf = 0; leaf < 4; leaf += 1) {
        const frond = addMesh(
          house,
          new THREE.ConeGeometry(0.28, 2.2, 7),
          material(`greenhouse-leaf-${leaf}`, ["#438d60", "#59a96d", "#8bc96f", "#347e61"][leaf]),
          [x - 0.65 + leaf * 0.42, 2.0 + (leaf % 2) * 0.25, 1.9]
        );
        frond.rotation.z = (leaf - 1.5) * 0.22;
      }
    }
  }

  const backDoorPivot = new THREE.Group();
  backDoorPivot.position.set(1.86, 0, -6.33);
  house.add(backDoorPivot);
  const backDoorPanel = addMesh(
    backDoorPivot,
    new THREE.BoxGeometry(3.7, 4.05, 0.28),
    material(`back-door-${index}`, index === 1 ? "#a75842" : "#8a6040"),
    [-1.86, 2.13, 0]
  );
  addMesh(backDoorPanel, new THREE.SphereGeometry(0.16, 10, 8), material("door-knob", "#f3d37e"), [1.4, 0, 0.2]);
  const lockedSign = createTextSprite("後門鎖住", "rgba(108,53,43,.9)");
  lockedSign.scale.set(6.6, 1.5, 1);
  lockedSign.position.set(0, 6.0, -6.8);
  house.add(lockedSign);
  const openSign = createTextSprite("後門已開啟", "rgba(27,113,80,.92)");
  openSign.scale.set(6.6, 1.5, 1);
  openSign.position.copy(lockedSign.position);
  openSign.visible = false;
  house.add(openSign);
  backDoors.push({
    houseIndex: index,
    pivot: backDoorPivot,
    lockedSign,
    openSign,
    exitX: definition.x,
    exitZ: definition.z - 8.8
  });

  const guideCharacter = createCharacter(guide);
  guideCharacter.position.set(definition.x, 0.91, definition.z - 1.5);
  guideCharacter.rotation.y = 0;
  scene.add(guideCharacter);
  guideMeshes.push({ root: guideCharacter, baseY: 0.91, phase: index * 1.8 });

  const nameplate = createTextSprite(guide.name.split("・")[0] || guide.name.split(" ")[0], "rgba(5,48,62,.88)");
  nameplate.scale.set(8, 1.8, 1);
  nameplate.position.set(definition.x, 6.5, definition.z - 1.5);
  scene.add(nameplate);

  const promptMarker = addMesh(
    scene,
    new THREE.TorusGeometry(2.4, 0.14, 8, 36),
    material(`marker-${index}`, guide.tint),
    [definition.x, 0.65, definition.z + 9.0]
  );
  promptMarker.rotation.x = -Math.PI / 2;
  promptMarker.userData.guideIndex = index;

  const houseSign = createTextSprite(index === 1 ? "火山地質研究站" : "島嶼植物溫室", "rgba(5,48,62,.9)");
  houseSign.scale.set(9, 1.8, 1);
  houseSign.position.set(definition.x, index === 1 ? 10.4 : 11.4, definition.z + 7.8);
  scene.add(houseSign);
  houseViews[index] = {
    index,
    guideIndex: index,
    x: definition.x,
    z: definition.z,
    entranceZ: definition.z + 8.6,
    entranceRadius: 3.5,
    spawnZ: definition.z + 2.8,
    frontDoorZ: definition.z + 6.1,
    bounds: { halfWidth: 5.2, halfDepth: 4.8, exitDepth: 0 },
    roofParts: roofMeshes.map((mesh) => ({
      material: mesh.material,
      transparent: mesh.material.transparent,
      opacity: mesh.material.opacity,
      depthWrite: mesh.material.depthWrite
    })),
    sign: houseSign,
    label: index === 1 ? "火山地質研究站" : "島嶼植物溫室",
    bonus: true
  };
}

function createResearchHouse(definition) {
  const house = new THREE.Group();
  house.position.set(definition.x, 0.17, definition.z);
  house.scale.set(1.15, 1, 1.15);
  scene.add(house);

  const wall = new THREE.MeshStandardMaterial({ color: "#e7d6b7", roughness: 0.84, side: THREE.DoubleSide });
  addMesh(house, new THREE.BoxGeometry(34, 0.5, 26), material("research-house-floor", "#aa825d"), [0, 0.26, 0]);

  const zoneColors = ["#4cabb0", "#cf8060", "#7caa71"];
  const zoneLabels = ["珊瑚礁觀測區", "火山地質區", "島嶼植物區"];
  for (let index = 0; index < guides.length; index += 1) {
    const guide = guides[index];
    addMesh(
      house,
      new THREE.BoxGeometry(9.4, 0.09, 19.5),
      material(`research-zone-${index}`, zoneColors[index]),
      [guide.roomX, 0.55, 0]
    );
    addMesh(
      house,
      new THREE.BoxGeometry(8.5, 0.24, 0.3),
      material(`research-station-${index}`, ["#f1d8a4", "#554b43", "#8a6040"][index]),
      [guide.roomX, 1.25, -6.2]
    );
    const zoneSign = createTextSprite(zoneLabels[index], "rgba(5,48,62,.9)");
    zoneSign.scale.set(7.6, 1.6, 1);
    zoneSign.position.set(definition.x + guide.roomX, 5.9, definition.z - 7.2);
    scene.add(zoneSign);
  }

  addMesh(house, new THREE.BoxGeometry(0.7, 6.8, 25), wall, [-16.5, 3.7, 0]);
  addMesh(house, new THREE.BoxGeometry(0.7, 6.8, 25), wall, [16.5, 3.7, 0]);
  addMesh(house, new THREE.BoxGeometry(12, 6.8, 0.7), wall, [-10, 3.7, -12.8]);
  addMesh(house, new THREE.BoxGeometry(12, 6.8, 0.7), wall, [10, 3.7, -12.8]);
  addMesh(house, new THREE.BoxGeometry(8, 1.0, 0.7), wall, [0, 6.6, -12.8]);
  addMesh(house, new THREE.BoxGeometry(10.5, 6.8, 0.7), wall, [-11.75, 3.7, 12.8]);
  addMesh(house, new THREE.BoxGeometry(10.5, 6.8, 0.7), wall, [11.75, 3.7, 12.8]);
  addMesh(house, new THREE.BoxGeometry(13, 1.0, 0.7), wall, [0, 6.6, 12.8]);

  for (const x of [-5.5, 5.5]) {
    addMesh(house, new THREE.CylinderGeometry(0.3, 0.4, 7.1, 10), material("research-house-post", "#80563c"), [x, 3.7, 12.5]);
  }
  houseRoof = new THREE.Group();
  house.add(houseRoof);
  addMesh(houseRoof, new THREE.BoxGeometry(35.5, 0.8, 28), material("research-house-roof", "#247f88"), [0, 7.35, 0]);
  addMesh(houseRoof, new THREE.BoxGeometry(36, 0.35, 1.2), material("research-house-ridge", "#f1bb6e"), [0, 7.85, -1.5]);
  addMesh(houseRoof, new THREE.BoxGeometry(13.5, 0.35, 0.8), material("research-house-canopy", "#f1bb6e"), [0, 6.75, 13.2]);

  addMesh(house, new THREE.BoxGeometry(2.7, 1.6, 1.8), material("aquarium", "#6ccbd3", 0.35), [-9, 1.45, -5.8]);
  for (let fish = 0; fish < 3; fish += 1) {
    addMesh(house, new THREE.SphereGeometry(0.2, 9, 7), material(`reef-fish-${fish}`, ["#ff9379", "#ffe185", "#b39cff"][fish]), [-9.7 + fish * 0.65, 1.55 + (fish % 2) * 0.34, -4.85]);
  }
  addMesh(house, new THREE.BoxGeometry(3.3, 0.38, 2.0), material("volcano-workbench", "#443f3c"), [0, 1.0, -5.8]);
  addMesh(house, new THREE.DodecahedronGeometry(0.72, 0), material("volcano-sample", "#b95543"), [-0.7, 1.65, -5.8]);
  addMesh(house, new THREE.DodecahedronGeometry(0.56, 0), material("volcano-sample-dark", "#63574e"), [0.8, 1.55, -5.9]);
  for (const x of [7.6, 10.2]) {
    addMesh(house, new THREE.BoxGeometry(2.0, 0.8, 2.0), material("greenhouse-planter", "#9d704d"), [x, 0.9, -5.5]);
    for (let leaf = 0; leaf < 4; leaf += 1) {
      const frond = addMesh(
        house,
        new THREE.ConeGeometry(0.28, 2.3, 7),
        material(`greenhouse-leaf-${leaf}`, ["#438d60", "#59a96d", "#8bc96f", "#347e61"][leaf]),
        [x - 0.55 + leaf * 0.36, 2.1 + (leaf % 2) * 0.2, -5.5]
      );
      frond.rotation.z = (leaf - 1.5) * 0.22;
    }
  }

  const backDoorPivot = new THREE.Group();
  backDoorPivot.position.set(0, 0, -12.8);
  house.add(backDoorPivot);
  const backDoorPanel = addMesh(
    backDoorPivot,
    new THREE.BoxGeometry(4.2, 4.8, 0.28),
    material("research-back-door", "#8a6040"),
    [-2.1, 2.45, 0]
  );
  addMesh(backDoorPanel, new THREE.SphereGeometry(0.16, 10, 8), material("door-knob", "#f3d37e"), [1.65, 0, 0.2]);
  const lockedSign = createTextSprite("後門鎖住", "rgba(108,53,43,.9)");
  lockedSign.scale.set(7, 1.6, 1);
  lockedSign.position.set(0, 6.2, -13.1);
  house.add(lockedSign);
  const openSign = createTextSprite("後門已開啟", "rgba(27,113,80,.92)");
  openSign.scale.copy(lockedSign.scale);
  openSign.position.copy(lockedSign.position);
  openSign.visible = false;
  house.add(openSign);
  backDoors.push({
    houseIndex: 0,
    pivot: backDoorPivot,
    lockedSign,
    openSign,
    exitX: definition.x,
    exitZ: definition.z - 16.5
  });

  for (let index = 0; index < guides.length; index += 1) {
    const guide = guides[index];
    const worldX = definition.x + guide.roomX;
    const worldZ = definition.z + guide.roomZ;
    const character = createCharacter(guide);
    character.position.set(worldX, 0.91, worldZ);
    scene.add(character);
    guideMeshes.push({ root: character, baseY: 0.91, phase: index * 1.8 });

    const nameplate = createTextSprite(guide.name.split("・")[0], "rgba(5,48,62,.9)");
    nameplate.scale.set(8, 1.8, 1);
    nameplate.position.set(worldX, 6.2, worldZ - 0.5);
    scene.add(nameplate);
    const marker = addMesh(
      scene,
      new THREE.TorusGeometry(1.8, 0.12, 8, 32),
      material(`marker-${index}`, guide.tint),
      [worldX, 0.66, worldZ + 1.4]
    );
    marker.rotation.x = -Math.PI / 2;
  }

  houseViews[0] = {
    index: 0,
    guideIndex: -1,
    x: definition.x,
    z: definition.z,
    entranceZ: definition.z + 16.8,
    entranceRadius: 5.4,
    spawnZ: definition.z + 12.5,
    frontDoorZ: definition.z + 15.7,
    bounds: researchHouseBounds,
    roofParts: houseRoof.children.map((mesh) => ({
      material: mesh.material,
      transparent: mesh.material.transparent,
      opacity: mesh.material.opacity,
      depthWrite: mesh.material.depthWrite
    })),
    sign: null,
    label: "海島學院大型研究屋",
    bonus: false
  };
}

function createCharacter(options) {
  const root = new THREE.Group();
  const skin = material(`skin-${options.skin}`, options.skin);
  const hair = material(`hair-${options.hair}`, options.hair);
  const shirt = material(`shirt-${options.shirt}`, options.shirt);
  const pants = material(`pants-${options.pants}`, options.pants);
  const darkEye = material("character-eyes", "#20212b", 0.5);

  addMesh(root, new THREE.CylinderGeometry(0.46, 0.56, 1.28, 12), pants, [-0.38, 0.85, 0]);
  addMesh(root, new THREE.CylinderGeometry(0.46, 0.56, 1.28, 12), pants, [0.38, 0.85, 0]);
  addMesh(root, new THREE.SphereGeometry(0.48, 12, 10), pants, [-0.38, 0.27, 0]);
  addMesh(root, new THREE.SphereGeometry(0.48, 12, 10), pants, [0.38, 0.27, 0]);
  addMesh(root, new THREE.CylinderGeometry(0.73, 0.87, 1.72, 12), shirt, [0, 2.27, 0]);

  const armMaterial = skin;
  const leftArm = addMesh(root, new THREE.CylinderGeometry(0.23, 0.28, 1.6, 10), armMaterial, [-0.95, 2.28, 0]);
  leftArm.rotation.z = -0.17;
  const rightArm = addMesh(root, new THREE.CylinderGeometry(0.23, 0.28, 1.6, 10), armMaterial, [0.95, 2.28, 0]);
  rightArm.rotation.z = 0.17;
  addMesh(root, new THREE.SphereGeometry(0.87, 18, 14), skin, [0, 4.08, 0.05]);
  addMesh(root, new THREE.SphereGeometry(0.095, 10, 8), darkEye, [-0.28, 4.2, 0.82]);
  addMesh(root, new THREE.SphereGeometry(0.095, 10, 8), darkEye, [0.28, 4.2, 0.82]);
  addMesh(root, new THREE.SphereGeometry(0.14, 10, 8), skin, [0, 3.91, 0.84]);

  if (options.hairstyle === "curls") {
    addMesh(root, new THREE.SphereGeometry(0.78, 14, 10), hair, [0, 4.68, -0.03], [1.06, 0.53, 1]);
    for (let index = 0; index < 5; index += 1) {
      const x = -0.58 + index * 0.29;
      addMesh(root, new THREE.SphereGeometry(0.25, 9, 8), hair, [x, 4.82 + Math.sin(index) * 0.08, 0.12]);
    }
  } else if (options.hairstyle === "braid") {
    addMesh(root, new THREE.SphereGeometry(0.82, 14, 10), hair, [0, 4.7, -0.08], [1.1, 0.46, 1]);
    addMesh(root, new THREE.CylinderGeometry(0.17, 0.13, 2.35, 9), hair, [0.68, 3.05, -0.42]);
    for (let index = 0; index < 5; index += 1) {
      addMesh(root, new THREE.SphereGeometry(0.2, 8, 7), hair, [0.68 + (index % 2) * 0.12, 3.8 - index * 0.36, -0.42]);
    }
  } else if (options.hairstyle === "bun") {
    addMesh(root, new THREE.SphereGeometry(0.8, 14, 10), hair, [0, 4.66, -0.06], [1.05, 0.48, 1]);
    addMesh(root, new THREE.SphereGeometry(0.43, 12, 10), hair, [-0.75, 4.77, -0.18]);
    addMesh(root, new THREE.SphereGeometry(0.43, 12, 10), hair, [0.75, 4.77, -0.18]);
  } else {
    addMesh(root, new THREE.SphereGeometry(0.8, 14, 10), hair, [0, 4.67, -0.1], [1.1, 0.5, 1]);
    addMesh(root, new THREE.SphereGeometry(0.3, 10, 8), hair, [0.77, 4.22, -0.5]);
  }

  if (options.accessory === "goggles") {
    const lensMat = new THREE.MeshStandardMaterial({ color: "#a5f8ee", metalness: 0.42, roughness: 0.24 });
    for (const x of [-0.29, 0.29]) {
      const lens = addMesh(root, new THREE.TorusGeometry(0.23, 0.07, 8, 16), lensMat, [x, 4.48, 0.77]);
      lens.scale.set(1, 0.8, 1);
    }
  } else if (options.accessory === "sunhat") {
    addMesh(root, new THREE.CylinderGeometry(1.28, 1.18, 0.16, 24), material("sunhat-brim", "#e7c77f"), [0, 5.03, 0]);
    addMesh(root, new THREE.CylinderGeometry(0.75, 0.95, 0.62, 18), material("sunhat-crown", "#d9b866"), [0, 5.34, 0]);
    addMesh(root, new THREE.SphereGeometry(0.19, 10, 8), material("flower-coral", "#ff8b76"), [-0.9, 5.05, 0.12]);
  } else if (options.accessory === "lei") {
    const colors = ["#ff846e", "#ffe185", "#9ee9cf", "#de9cff"];
    for (let index = 0; index < 12; index += 1) {
      const angle = (Math.PI * 2 * index) / 12;
      addMesh(
        root,
        new THREE.SphereGeometry(0.16, 8, 7),
        material(`lei-${index}`, colors[index % colors.length]),
        [Math.cos(angle) * 0.62, 3.15 + Math.sin(angle) * 0.32, 0.22]
      );
    }
  } else {
    addMesh(root, new THREE.BoxGeometry(1.65, 0.22, 0.35), material("player-bandana", "#fa7259"), [0, 4.73, 0.68]);
  }

  if (options.player) {
    const backpack = addMesh(root, new THREE.BoxGeometry(0.85, 1.0, 0.38), material("backpack", "#eb985b"), [0, 2.35, -0.78]);
    backpack.rotation.x = -0.08;
  }

  root.userData.isPlayer = Boolean(options.player);
  return root;
}

function createWorld() {
  hemisphereLight = new THREE.HemisphereLight("#e3ffff", "#927351", 2.15);
  scene.add(hemisphereLight);
  sunlight = new THREE.DirectionalLight("#fff1c5", 3.1);
  sunlight.position.set(-35, 70, 45);
  sunlight.castShadow = true;
  sunlight.shadow.mapSize.set(2048, 2048);
  sunlight.shadow.camera.left = -100;
  sunlight.shadow.camera.right = 100;
  sunlight.shadow.camera.top = 100;
  sunlight.shadow.camera.bottom = -100;
  scene.add(sunlight);

  skyDomeMaterial = new THREE.MeshBasicMaterial({ color: daySkyColor, side: THREE.BackSide });
  const sky = addMesh(
    scene,
    new THREE.SphereGeometry(350, 28, 18),
    skyDomeMaterial,
    [0, 10, 0]
  );
  sky.castShadow = false;

  const ocean = addMesh(
    scene,
    new THREE.PlaneGeometry(800, 800),
    new THREE.MeshPhongMaterial({ color: "#10aeca", specular: "#73e6eb", shininess: 85 }),
    [0, -1.16, 0]
  );
  ocean.rotation.x = -Math.PI / 2;
  ocean.receiveShadow = true;

  islandDefs.forEach(addIsland);
  createBridge(islandDefs[0], islandDefs[1]);
  createBridge(islandDefs[1], islandDefs[2]);

  const volcano = addMesh(
    scene,
    new THREE.ConeGeometry(21, 28, 9),
    material("volcano", "#655b50"),
    [islandDefs[1].x + 1, 8, islandDefs[1].z - 41]
  );
  volcano.rotation.y = 0.2;
  addMesh(
    scene,
    new THREE.ConeGeometry(8, 3.4, 9),
    material("volcano-lava", "#e8754f"),
    [islandDefs[1].x + 1, 21.3, islandDefs[1].z - 41]
  );

  for (let index = 0; index < 7; index += 1) {
    createCloud(-70 + index * 24, 37 + (index % 3) * 5, -88 - (index % 2) * 23, 1.3 + (index % 2) * 0.3);
  }

  for (let islandIndex = 0; islandIndex < islandDefs.length; islandIndex += 1) {
    const definition = islandDefs[islandIndex];
    const flowerColors = ["#ff8b7b", "#fff0a5", "#e5a2ff", "#ffca76"];
    for (let flower = 0; flower < 9; flower += 1) {
      const angle = flower * 2.399 + islandIndex;
      const radius = islandIndex === 0 ? 36.5 : 13 + (flower % 3) * 2.0;
      const x = definition.x + Math.cos(angle) * radius;
      const z = definition.z + Math.sin(angle) * radius;
      addFlower(scene, x, z, flowerColors[flower % flowerColors.length]);
    }

  }
  createResearchHouse(islandDefs[0]);
  const houseNameSign = createTextSprite("海島學院研究屋", "rgba(6,54,67,.9)");
  houseNameSign.scale.set(12, 2.5, 1);
  houseNameSign.position.set(islandDefs[0].x, 10.5, islandDefs[0].z + 18.5);
  scene.add(houseNameSign);
  houseViews[0].sign = houseNameSign;
  createHouse(islandDefs[1], guides[1], 1);
  createHouse(islandDefs[2], guides[2], 2);

  const playerOptions = {
    name: "島嶼學員",
    skin: "#d18f68",
    shirt: "#f06459",
    pants: "#214c70",
    hair: "#26212a",
    hairstyle: "ponytail",
    accessory: "bandana",
    player: true
  };
  playerRoot = createCharacter(playerOptions);
  player = new THREE.Group();
  player.add(playerRoot);
  player.position.set(islandDefs[0].x - 30, 0.86, islandDefs[0].z + 13);
  playerRoot.position.y = 0.0;
  scene.add(player);

  const startSign = createTextSprite("學院集合沙灘", "rgba(5,54,66,.85)");
  startSign.scale.set(10, 2.2, 1);
  startSign.position.set(islandDefs[0].x - 30, 7.8, islandDefs[0].z + 18);
  scene.add(startSign);
  camera.position.set(player.position.x + cameraOffset.x, 17, player.position.z + cameraOffset.z);
  camera.lookAt(player.position.x, 2.8, player.position.z);
  updateLayout();
}

function isWalkable(x, z) {
  for (let index = 0; index < islandDefs.length; index += 1) {
    const island = islandDefs[index];
    const radius = index === 0 ? researchIslandWalkRadius : 28.5;
    const normalized = ((x - island.x) / radius) ** 2 + ((z - island.z) / radius) ** 2;
    if (normalized <= 1) return true;
  }
  for (let index = 0; index < islandDefs.length - 1; index += 1) {
    const start = islandDefs[index];
    const end = islandDefs[index + 1];
    const dx = end.x - start.x;
    const dz = end.z - start.z;
    const lengthSq = dx * dx + dz * dz;
    const amount = THREE.MathUtils.clamp(((x - start.x) * dx + (z - start.z) * dz) / lengthSq, 0, 1);
    const nearestX = start.x + amount * dx;
    const nearestZ = start.z + amount * dz;
    if (Math.hypot(x - nearestX, z - nearestZ) <= 10) return true;
  }
  return false;
}

function updateLayout() {
  const width = Math.max(320, host.clientWidth);
  const height = Math.max(360, host.clientHeight);
  renderer.setSize(width, height, false);
  camera.aspect = width / height;
  const insideHouse = gameState === "inside" || gameState === "quiz" || gameState === "exit";
  camera.fov = insideHouse && width <= 650 ? 78 : 60;
  camera.updateProjectionMatrix();
  if (gameState === "playing" || gameState === "inside" || gameState === "exit") {
    elements.touchControls.classList.toggle("hidden", !(window.matchMedia("(pointer: coarse)").matches || width <= 650));
  }
}

function positionInteriorCamera() {
  const house = houseViews[activeHouseIndex];
  const compact = host.clientWidth <= 650;
  if (house.index === 0) {
    camera.position.set(house.x, 29, house.z + (compact ? 39 : 36));
    cameraTarget.set(house.x, 3.2, house.z);
  } else {
    camera.position.set(house.x, compact ? 17 : 15, house.z + (compact ? 21 : 18));
    cameraTarget.set(house.x, 2.8, house.z);
  }
  camera.lookAt(cameraTarget);
}

function setHouseInteriorView(inside) {
  for (const house of houseViews) {
    if (!house) continue;
    const active = inside && house.index === activeHouseIndex;
    for (const piece of house.roofParts) {
      const { material } = piece;
      const transparent = active || piece.transparent;
      const opacity = active ? Math.min(piece.opacity, 0.18) : piece.opacity;
      const depthWrite = active ? false : piece.depthWrite;
      if (material.transparent !== transparent || material.opacity !== opacity || material.depthWrite !== depthWrite) {
        material.transparent = transparent;
        material.opacity = opacity;
        material.depthWrite = depthWrite;
        material.needsUpdate = true;
      }
    }
    if (house.sign) house.sign.visible = !active;
  }
}

function setupInput() {
  const controls = {
    "move-up": [0, -1],
    "move-down": [0, 1],
    "move-left": [-1, 0],
    "move-right": [1, 0]
  };
  for (const [id, direction] of Object.entries(controls)) {
    const button = document.getElementById(id);
    button.addEventListener("pointerdown", (event) => {
      event.preventDefault();
      walkKeys.add(direction.join(","));
    });
  }
  document.addEventListener("pointerup", clearWalkKeys);
  document.addEventListener("pointercancel", clearWalkKeys);

  document.addEventListener("keydown", (event) => {
    const key = event.key.toLowerCase();
    const directions = {
      w: [0, -1], arrowup: [0, -1],
      s: [0, 1], arrowdown: [0, 1],
      a: [-1, 0], arrowleft: [-1, 0],
      d: [1, 0], arrowright: [1, 0]
    };
    if (directions[key] && (gameState === "playing" || gameState === "inside" || gameState === "exit")) {
      event.preventDefault();
      walkKeys.add(directions[key].join(","));
    } else if ((key === "e" || key === "enter") && (gameState === "playing" || gameState === "inside")) {
      event.preventDefault();
      enterNearbyHouse();
    } else if ((key === "e" || key === "enter") && gameState === "exit") {
      event.preventDefault();
      exitThroughBackDoor();
    } else if (key === "h" && gameState === "quiz") {
      event.preventDefault();
      showHint();
    }
  });
  document.addEventListener("keyup", (event) => {
    const key = event.key.toLowerCase();
    const directions = {
      w: [0, -1], arrowup: [0, -1],
      s: [0, 1], arrowdown: [0, 1],
      a: [-1, 0], arrowleft: [-1, 0],
      d: [1, 0], arrowright: [1, 0]
    };
    if (directions[key]) walkKeys.delete(directions[key].join(","));
  });
  window.addEventListener("blur", clearWalkKeys);
  window.addEventListener("resize", updateLayout);
  if ("ResizeObserver" in window) new ResizeObserver(updateLayout).observe(host);

  document.querySelector("#start-button").addEventListener("click", startGame);
  document.querySelector("#restart-button").addEventListener("click", restartGame);
  elements.interactButton.addEventListener("click", enterNearbyHouse);
  elements.hintButton.addEventListener("click", showHint);
  elements.matchLeft.addEventListener("click", (event) => {
    const button = event.target.closest("button[data-pair]");
    if (button) chooseMatchLeft(button.dataset.pair);
  });
  elements.matchRight.addEventListener("click", (event) => {
    const button = event.target.closest("button[data-pair]");
    if (button) chooseMatchRight(button.dataset.pair);
  });
}

function clearWalkKeys() {
  walkKeys.clear();
}

function loadQuestionBank() {
  fetch(new URL("./data/questions.csv", import.meta.url))
    .then((response) => {
      if (!response.ok) throw new Error(`題庫載入失敗（HTTP ${response.status}）。`);
      return response.text();
    })
    .then((csv) => {
      questionBank = parseQuestionBank(csv);
      for (const guide of guides) {
        const groupQuestions = questionBank.filter((question) => question.group === guide.group);
        const matchCount = groupQuestions.filter((question) => question.type === "連連看").length;
        if (matchCount < 2) throw new Error(`${guide.name} 至少需要兩題連連看。`);
      }
      document.querySelector("#start-button").disabled = false;
    })
    .catch((error) => {
      elements.loadError.textContent = `${error.message} 請使用本機伺服器或 GitHub Pages 開啟遊戲。`;
      elements.loadError.classList.remove("hidden");
      document.querySelector("#start-button").disabled = true;
      console.error("題庫載入錯誤：", error);
    });
}

function parseQuestionBank(csv) {
  const rows = csv.trim().split(/\r?\n/);
  if (rows.length < 11) throw new Error("題庫至少要有 10 題。");
  const headers = rows[0].split(",").map((value) => value.trim());
  const required = ["提問者", "題型", "題目", "選項A", "選項B", "選項C", "選項D", "答案", "提示", "解說"];
  if (required.some((header) => !headers.includes(header))) throw new Error("題庫欄位不完整。");
  const questions = rows.slice(1).map((row, rowIndex) => {
    const cells = row.split(",");
    if (cells.length !== headers.length) throw new Error(`題庫第 ${rowIndex + 2} 行欄位數不正確。`);
    const entry = Object.fromEntries(headers.map((header, index) => [header, cells[index].trim()]));
    if (required.some((header) => !entry[header])) throw new Error(`題庫第 ${rowIndex + 2} 行有空白欄位。`);
    if (entry.題型 !== "連連看") throw new Error(`題庫第 ${rowIndex + 2} 題必須使用連連看題型。`);
    let pairs = [];
    if (entry.題型 === "連連看") {
      pairs = entry.答案.split("|").map((pair) => pair.split("-"));
      if (pairs.length !== 2 || pairs.some((pair) => pair.length !== 2 || !["A", "B"].includes(pair[0]) || !["C", "D"].includes(pair[1]))) {
        throw new Error(`題庫第 ${rowIndex + 2} 題連連看答案格式錯誤。`);
      }
    }
    return {
      group: entry.提問者,
      type: entry.題型,
      prompt: entry.題目,
      choices: [entry.選項A, entry.選項B, entry.選項C, entry.選項D],
      answer: entry.答案,
      pairs,
      hint: entry.提示,
      explanation: entry.解說
    };
  });
  if (questions.length < 10) throw new Error("題庫至少要有 10 題。");
  return questions;
}

function setNightMode(night) {
  const color = night ? nightSkyColor : daySkyColor;
  scene.background.set(color);
  scene.fog.color.set(color);
  if (skyDomeMaterial) skyDomeMaterial.color.set(color);
  if (hemisphereLight) hemisphereLight.intensity = night ? 0.55 : 2.15;
  if (sunlight) {
    sunlight.intensity = night ? 0.35 : 3.1;
    sunlight.color.set(night ? "#91a9e8" : "#fff1c5");
  }
}

function clearFireworks() {
  for (const firework of fireworks) {
    scene.remove(firework.sparkles);
    firework.sparkles.geometry.dispose();
    firework.sparkles.material.dispose();
  }
  fireworks.length = 0;
}

function shuffle(items) {
  const result = [...items];
  for (let index = result.length - 1; index > 0; index -= 1) {
    const swap = Math.floor(Math.random() * (index + 1));
    [result[index], result[swap]] = [result[swap], result[index]];
  }
  return result;
}

function startGame() {
  if (questionBank.length < 10) {
    elements.loadError.textContent = "題庫載入中，請稍後再開始。";
    elements.loadError.classList.remove("hidden");
    return;
  }
  if (questionTimer) window.clearTimeout(questionTimer);
  clearFireworks();
  setNightMode(false);
  successEnding = false;
  victoryFireworkTimer = 0;
  completedGuides.clear();
  completedBonusHouses.clear();
  exitHouseIndex = -1;
  for (const door of backDoors) {
    door.pivot.rotation.y = 0;
    door.lockedSign.visible = true;
    door.openSign.visible = false;
  }
  gifts = 0;
  lives = 3;
  score = 0;
  activeGuideIndex = -1;
  activeHouseIndex = 0;
  nearbyHouseIndex = -1;
  activeVisitIsBonus = false;
  activeQuestionIndex = 0;
  activeQuestion = null;
  gameState = "playing";
  player.position.set(islandDefs[0].x - 30, 0.86, islandDefs[0].z + 13);
  cameraOffset.set(10, 18, 29);
  camera.fov = 60;
  camera.updateProjectionMatrix();
  setHouseInteriorView(false);
  camera.position.set(player.position.x + cameraOffset.x, 17, player.position.z + cameraOffset.z);
  elements.intro.classList.add("hidden");
  elements.quiz.classList.add("hidden");
  elements.ending.classList.add("hidden");
  elements.hud.classList.remove("hidden");
  elements.touchControls.classList.toggle("hidden", !(window.matchMedia("(pointer: coarse)").matches || window.innerWidth <= 650));
  elements.interactButton.classList.add("hidden");
  clearWalkKeys();
  updateHud();
  showToast("任務開始！走向大型研究屋，進屋後找到三位研究員。");
}

function restartGame() {
  elements.ending.classList.add("hidden");
  elements.intro.classList.add("hidden");
  startGame();
}

function enterNearbyHouse() {
  if (gameState === "exit") {
    exitThroughBackDoor();
    return;
  }
  if (gameState === "playing" && interactionTarget === -2 && nearbyHouseIndex >= 0) {
    enterHouse(nearbyHouseIndex);
    return;
  }
  if (gameState !== "inside") return;
  if (interactionTarget === -4 && activeHouseIndex !== 0) {
    leaveBonusHouse();
    return;
  }
  if (interactionTarget >= 0) beginGuideQuestions(interactionTarget, activeHouseIndex !== 0);
}

function enterHouse(houseIndex) {
  const house = houseViews[houseIndex];
  if (!house) return;
  activeHouseIndex = houseIndex;
  player.position.set(house.x, 0.86, house.spawnZ);
  gameState = "inside";
  updateLayout();
  positionInteriorCamera();
  setHouseInteriorView(true);
  clearWalkKeys();
  elements.interaction.classList.add("hidden");
  elements.interactButton.classList.add("hidden");
  elements.touchControls.classList.toggle("hidden", !(window.matchMedia("(pointer: coarse)").matches || window.innerWidth <= 650));
  showToast(house.bonus
    ? "歡迎來到加碼研究屋！走近研究員完成連連看，再從前門返回島上。"
    : "歡迎進入大型研究屋！走近三位研究員，按 E 或點按鈕開始考察。");
}

function leaveBonusHouse() {
  const house = houseViews[activeHouseIndex];
  if (!house || !house.bonus) return;
  player.position.set(house.x, 0.86, house.entranceZ + 1.5);
  gameState = "playing";
  activeHouseIndex = 0;
  interactionTarget = -1;
  nearbyHouseIndex = -1;
  clearWalkKeys();
  setHouseInteriorView(false);
  updateLayout();
  showToast("已回到島上！額外考察不影響大型研究屋主線。");
}

function beginGuideQuestions(guideIndex, isBonus = false) {
  if (isBonus ? completedBonusHouses.has(activeHouseIndex) : completedGuides.has(guideIndex)) return;
  const guide = guides[guideIndex];
  activeGuideIndex = guideIndex;
  activeVisitIsBonus = isBonus;
  activeQuestionIndex = 0;
  const group = shuffle(questionBank.filter((question) => question.group === guide.group && question.type === "連連看"));
  runQuestions = group.slice(0, 2);
  gameState = "quiz";
  clearWalkKeys();
  updateLayout();
  positionInteriorCamera();
  setHouseInteriorView(true);
  elements.interaction.classList.add("hidden");
  elements.interactButton.classList.add("hidden");
  elements.touchControls.classList.add("hidden");
  renderQuestion();
}

function renderQuestion() {
  activeQuestion = runQuestions[activeQuestionIndex];
  selectedLeft = null;
  matchedLeft = new Set();
  matchedRight = new Set();
  answerLocked = false;
  hintUsed = false;
  const guide = guides[activeGuideIndex];
  elements.guideName.textContent = `${guide.emoji} ${guide.name}｜${guide.role}`;
  const visitLabel = activeVisitIsBonus ? "加碼考察" : "主線考察";
  elements.questionCount.textContent = `${visitLabel} ${activeQuestionIndex + 1} / 2　・　愛心 ${"♥ ".repeat(lives).trim()}`;
  elements.question.textContent = activeQuestion.prompt;
  elements.feedback.className = "feedback hidden";
  elements.feedback.textContent = "";
  elements.hintText.textContent = "";
  elements.hintButton.disabled = false;
  elements.hintButton.classList.remove("hidden");
  elements.matchLeft.replaceChildren();
  elements.matchRight.replaceChildren();

  elements.matchInstructions.classList.remove("hidden");
  elements.matchBoard.classList.remove("hidden");
  renderMatchingQuestion();

  elements.quiz.classList.remove("hidden");
  elements.interaction.classList.add("hidden");
  elements.interactButton.classList.add("hidden");
  elements.touchControls.classList.add("hidden");
  updateHud();
}

function renderMatchingQuestion() {
  elements.matchInstructions.classList.remove("hidden");
  const leftItems = shuffle([
    { letter: "A", text: activeQuestion.choices[0] },
    { letter: "B", text: activeQuestion.choices[1] }
  ]);
  const rightItems = shuffle([
    { letter: "C", text: activeQuestion.choices[2] },
    { letter: "D", text: activeQuestion.choices[3] }
  ]);
  for (const item of leftItems) elements.matchLeft.appendChild(makeMatchButton(item, "left"));
  for (const item of rightItems) elements.matchRight.appendChild(makeMatchButton(item, "right"));
}

function makeMatchButton(item, side) {
  const button = document.createElement("button");
  button.type = "button";
  button.className = "match-button";
  button.dataset.pair = item.letter;
  button.dataset.side = side;
  button.setAttribute("aria-pressed", "false");
  button.textContent = `${item.letter}. ${item.text}`;
  return button;
}

function chooseMatchLeft(letter) {
  if (gameState !== "quiz" || answerLocked || activeQuestion.type !== "連連看" || matchedLeft.has(letter)) return;
  selectedLeft = letter;
  elements.matchLeft.querySelectorAll(".match-button").forEach((button) => {
    const selected = button.dataset.pair === letter;
    button.classList.toggle("selected", selected);
    button.setAttribute("aria-pressed", String(selected));
  });
}

function chooseMatchRight(rightLetter) {
  if (gameState !== "quiz" || answerLocked || activeQuestion?.type !== "連連看" || !selectedLeft || matchedRight.has(rightLetter)) return;
  const isCorrect = activeQuestion.pairs.some((pair) => pair[0] === selectedLeft && pair[1] === rightLetter);
  const leftLetter = selectedLeft;
  selectedLeft = null;
  elements.matchLeft.querySelectorAll(".match-button").forEach((button) => {
    button.classList.remove("selected");
    button.setAttribute("aria-pressed", "false");
  });

  if (!isCorrect) {
    loseHeart("配對不正確，扣一顆愛心！再想想兩者的關係。");
    return;
  }

  matchedLeft.add(leftLetter);
  matchedRight.add(rightLetter);
  const leftButton = elements.matchLeft.querySelector(`[data-pair="${leftLetter}"]`);
  const rightButton = elements.matchRight.querySelector(`[data-pair="${rightLetter}"]`);
  leftButton.classList.add("matched");
  rightButton.classList.add("matched");
  leftButton.disabled = true;
  rightButton.disabled = true;
  elements.feedback.className = "feedback correct";
  elements.feedback.textContent = `配對成功！已完成 ${matchedLeft.size} / 2 組。`;
  if (matchedLeft.size === 2) completeQuestion();
}

function loseHeart(message) {
  if (gameState !== "quiz" || lives === 0) return;
  lives = Math.max(0, lives - 1);
  elements.feedback.className = "feedback wrong";
  elements.feedback.textContent = message;
  updateHud();
  playSound(wrongAudio, "答錯音效");
  worldShell.classList.remove("damage-flash");
  void worldShell.offsetWidth;
  worldShell.classList.add("damage-flash");
  window.setTimeout(() => worldShell.classList.remove("damage-flash"), 460);
  if (lives === 0) {
    window.setTimeout(() => finishGame(false), 550);
  }
}

function completeQuestion() {
  if (answerLocked || gameState !== "quiz") return;
  answerLocked = true;
  score += 10;
  gifts += 1;
  updateHud();
  elements.hintButton.classList.add("hidden");
  elements.feedback.className = "feedback correct";
  elements.feedback.textContent = `答對！獲得一份海島禮物。${activeQuestion.explanation}`;
  playSound(correctAudio, "答對音效");
  showReward();
  makeFireworks(new THREE.Vector3(player.position.x, 5.8, player.position.z - 1));
  questionTimer = window.setTimeout(() => {
    if (gameState !== "quiz") return;
    activeQuestionIndex += 1;
    if (activeQuestionIndex < runQuestions.length) renderQuestion();
    else finishGuideVisit();
  }, 1450);
}

function showHint() {
  if (gameState !== "quiz" || hintUsed || answerLocked) return;
  hintUsed = true;
  elements.hintButton.disabled = true;
  elements.hintText.textContent = `🦎 小壁虎：「${activeQuestion.hint}」`;
}

function finishGuideVisit() {
  const finishedIndex = activeGuideIndex;
  const guide = guides[finishedIndex];
  if (activeVisitIsBonus) {
    completedBonusHouses.add(activeHouseIndex);
    activeGuideIndex = -1;
    activeQuestion = null;
    activeVisitIsBonus = false;
    elements.quiz.classList.add("hidden");
    updateHud();
    if (allHousesCompleted()) {
      finishGame(true);
      return;
    }
    gameState = "inside";
    elements.touchControls.classList.toggle("hidden", !(window.matchMedia("(pointer: coarse)").matches || window.innerWidth <= 650));
    updateHud();
    showToast(`${guide.name.split("・")[0]}的加碼考察完成！主線進度不變，可以從前門返回島上。`);
    return;
  }
  completedGuides.add(finishedIndex);
  elements.quiz.classList.add("hidden");
  updateHud();
  activeGuideIndex = -1;
  activeQuestion = null;
  if (allHousesCompleted()) {
    finishGame(true);
    return;
  }
  if (completedGuides.size === guides.length) {
    exitHouseIndex = 0;
    gameState = "exit";
    clearWalkKeys();
    openExitDoor();
    elements.touchControls.classList.toggle("hidden", !(window.matchMedia("(pointer: coarse)").matches || window.innerWidth <= 650));
    updateHud();
    showToast("三位研究員都完成了！走到屋內後方的已解鎖出口，按 E 離開。");
    return;
  }
  activeGuideIndex = -1;
  activeQuestion = null;
  gameState = "inside";
  elements.touchControls.classList.toggle("hidden", !(window.matchMedia("(pointer: coarse)").matches || window.innerWidth <= 650));
  showToast(`${guide.name.split("・")[0]}的考察完成！在研究屋裡找到下一位研究員。`);
}

function allHousesCompleted() {
  const bonusHouseCount = houseViews.filter((house) => house?.bonus).length;
  return completedGuides.size === guides.length && completedBonusHouses.size === bonusHouseCount;
}

function openExitDoor() {
  for (const door of backDoors) {
    const isExitDoor = door.houseIndex === exitHouseIndex;
    door.pivot.rotation.y = isExitDoor ? -Math.PI * 0.48 : 0;
    door.lockedSign.visible = !isExitDoor;
    door.openSign.visible = isExitDoor;
  }
}

function exitThroughBackDoor() {
  if (gameState !== "exit" || exitHouseIndex < 0) return;
  const door = backDoors[exitHouseIndex];
  if (!door) return;
  const distance = Math.hypot(player.position.x - door.exitX, player.position.z - door.exitZ);
  if (distance > 4.5) return;
  if (allHousesCompleted()) {
    finishGame(true);
    return;
  }
  player.position.set(door.exitX, 0.86, door.exitZ);
  gameState = "playing";
  activeHouseIndex = 0;
  interactionTarget = -1;
  nearbyHouseIndex = -1;
  clearWalkKeys();
  setHouseInteriorView(false);
  updateLayout();
  showToast("主線完成！再到火山研究站與植物溫室完成加碼題目，才能解鎖最終慶祝。");
}

function finishGame(success) {
  if (questionTimer) window.clearTimeout(questionTimer);
  successEnding = success;
  setHouseInteriorView(success);
  elements.quiz.classList.add("hidden");
  elements.interaction.classList.add("hidden");
  elements.interactButton.classList.add("hidden");
  elements.hud.classList.add("hidden");
  elements.touchControls.classList.add("hidden");
  elements.ending.classList.remove("hidden");
  elements.endingCard.classList.toggle("success", success);
  elements.endingCard.classList.toggle("failed", !success);
  if (success) {
    gameState = "ending";
    setNightMode(true);
    victoryFireworkTimer = 0;
    elements.endingEyebrow.textContent = "ALL ISLAND HOMES CLEARED!";
    elements.endingTitle.textContent = "恭喜完成所有題目！";
    elements.endingCopy.textContent = `大型研究屋與兩座特色研究屋的題目全部完成！共答對 ${score / 10} / 10 題，收集 ${gifts} 份海島禮物。`;
    makeFireworks(new THREE.Vector3(player.position.x, 16, player.position.z));
  } else {
    gameState = "failed";
    setNightMode(false);
    elements.endingEyebrow.textContent = "THE ISLAND QUEST IS NOT OVER";
    elements.endingTitle.textContent = "愛心用完了！";
    elements.endingCopy.textContent = `這次答錯三次，暫時失去三顆愛心。你已收集 ${gifts} 份禮物；記得用小壁虎提示，再試一次守護夏威夷群島！`;
  }
}

function showReward() {
  elements.rewardPop.textContent = "🎆 煙火綻放！　🎁 +1 海島禮物";
  elements.rewardPop.classList.remove("hidden");
  elements.rewardPop.classList.remove("reward-pop-active");
  void elements.rewardPop.offsetWidth;
  elements.rewardPop.classList.add("reward-pop-active");
  if (rewardTimer) window.clearTimeout(rewardTimer);
  rewardTimer = window.setTimeout(() => {
    elements.rewardPop.classList.add("hidden");
    elements.rewardPop.classList.remove("reward-pop-active");
  }, 1350);
}

function showToast(message) {
  elements.toast.textContent = message;
  elements.toast.classList.remove("hidden");
  if (toastTimer) window.clearTimeout(toastTimer);
  toastTimer = window.setTimeout(() => elements.toast.classList.add("hidden"), 2400);
}

function updateHud() {
  elements.health.textContent = lives ? `${"♥ ".repeat(lives).trim()}${"♡ ".repeat(3 - lives)}` : "♡ ♡ ♡";
  elements.gifts.textContent = String(gifts);
  elements.score.textContent = String(score);
  elements.progress.textContent = `主線 ${completedGuides.size}/${guides.length}・加碼 ${completedBonusHouses.size}/2`;
  elements.help.innerHTML = gameState === "exit"
    ? "WASD／方向鍵走到屋內後門　・　E 離開<br>三位研究員已完成，後門已解鎖"
    : gameState === "inside"
      ? activeHouseIndex === 0
        ? "WASD／方向鍵在大型研究屋移動　・　靠近研究員按 E<br>三位主線完成後由後門離開，再完成兩間加碼屋"
        : "WASD／方向鍵在加碼研究屋移動　・　靠近研究員按 E<br>完成後從前門返回島上；兩間加碼屋都要完成"
      : "WASD／方向鍵移動　・　靠近房屋按 E 進入<br>三間房屋共 10 題全完成後夜空煙火慶典開始";
}

function playSound(audio, label) {
  if (!audio) return;
  audio.currentTime = 0;
  const playback = audio.play();
  if (playback) playback.catch((error) => console.warn(`${label}無法播放：`, error));
}

function makeFireworks(origin) {
  const count = 72;
  const positions = new Float32Array(count * 3);
  const colors = new Float32Array(count * 3);
  const velocities = [];
  const palette = ["#fff2a1", "#ff8b76", "#72f1dc", "#ffd16e", "#e4a6ff"];

  for (let index = 0; index < count; index += 1) {
    positions[index * 3] = origin.x;
    positions[index * 3 + 1] = origin.y;
    positions[index * 3 + 2] = origin.z;
    const color = new THREE.Color(palette[index % palette.length]);
    colors[index * 3] = color.r;
    colors[index * 3 + 1] = color.g;
    colors[index * 3 + 2] = color.b;
    const direction = new THREE.Vector3(
      Math.random() * 2 - 1,
      Math.random() * 1.5,
      Math.random() * 2 - 1
    ).normalize().multiplyScalar(5 + Math.random() * 8);
    velocities.push(direction);
  }

  const geometry = new THREE.BufferGeometry();
  geometry.setAttribute("position", new THREE.BufferAttribute(positions, 3));
  geometry.setAttribute("color", new THREE.BufferAttribute(colors, 3));
  const sparkles = new THREE.Points(
    geometry,
    new THREE.PointsMaterial({ size: 0.68, vertexColors: true, transparent: true, opacity: 1, depthWrite: false })
  );
  scene.add(sparkles);
  fireworks.push({ sparkles, velocities, age: 0, lifetime: 1.65 });
}

function updateFireworks(delta) {
  if (gameState === "ending" && successEnding) {
    victoryFireworkTimer += delta;
    if (victoryFireworkTimer >= 0.55) {
      victoryFireworkTimer = 0;
      const house = houseViews[activeHouseIndex] || houseViews[0];
      const spread = house.index === 0 ? 21 : 12;
      makeFireworks(new THREE.Vector3(
        house.x + (Math.random() * 2 - 1) * spread,
        15 + Math.random() * 10,
        house.z + (Math.random() * 2 - 1) * spread
      ));
    }
  }

  for (let index = fireworks.length - 1; index >= 0; index -= 1) {
    const firework = fireworks[index];
    firework.age += delta;
    const positions = firework.sparkles.geometry.attributes.position.array;
    for (let particle = 0; particle < firework.velocities.length; particle += 1) {
      const velocity = firework.velocities[particle];
      velocity.y -= 9.5 * delta;
      positions[particle * 3] += velocity.x * delta;
      positions[particle * 3 + 1] += velocity.y * delta;
      positions[particle * 3 + 2] += velocity.z * delta;
    }
    firework.sparkles.geometry.attributes.position.needsUpdate = true;
    firework.sparkles.material.opacity = Math.max(0, 1 - firework.age / firework.lifetime);
    if (firework.age >= firework.lifetime) {
      scene.remove(firework.sparkles);
      firework.sparkles.geometry.dispose();
      firework.sparkles.material.dispose();
      fireworks.splice(index, 1);
    }
  }
}

function updatePlayer(delta, elapsed) {
  if ((gameState !== "playing" && gameState !== "inside" && gameState !== "exit") || walkKeys.size === 0) return;
  let dx = 0;
  let dz = 0;
  for (const key of walkKeys) {
    const direction = key.split(",").map(Number);
    dx += direction[0];
    dz += direction[1];
  }
  const length = Math.hypot(dx, dz);
  if (length === 0) return;
  dx /= length;
  dz /= length;
  const speed = 13.5;
  let nextX = player.position.x + dx * speed * delta;
  let nextZ = player.position.z + dz * speed * delta;
  if (gameState === "inside" || gameState === "exit") {
    const house = houseViews[activeHouseIndex];
    nextX = THREE.MathUtils.clamp(nextX, house.x - house.bounds.halfWidth, house.x + house.bounds.halfWidth);
    nextZ = THREE.MathUtils.clamp(
      nextZ,
      gameState === "exit" ? house.z - house.bounds.exitDepth : house.z - house.bounds.halfDepth,
      house.z + house.bounds.halfDepth
    );
    player.position.x = nextX;
    player.position.z = nextZ;
  } else if (isWalkable(nextX, nextZ)) {
    player.position.x = nextX;
    player.position.z = nextZ;
  } else {
    if (isWalkable(nextX, player.position.z)) player.position.x = nextX;
    if (isWalkable(player.position.x, nextZ)) player.position.z = nextZ;
  }
  playerRoot.rotation.y = Math.atan2(dx, dz);
  playerRoot.position.y = Math.sin(elapsed * 11) * 0.035;
}

function updateInteraction() {
  if (gameState === "exit" && exitHouseIndex >= 0) {
    const door = backDoors[exitHouseIndex];
    const distance = Math.hypot(player.position.x - door.exitX, player.position.z - door.exitZ);
    const nearDoor = distance < 4.5;
    interactionTarget = nearDoor ? -3 : -1;
    elements.interaction.classList.remove("hidden");
    elements.interactButton.classList.toggle("hidden", !nearDoor);
    elements.interactButton.textContent = "🚪 從後門離開";
    elements.interaction.textContent = nearDoor
      ? "🚪 後門已解鎖！按 E 離開研究屋"
      : `🚪 任務完成！走到屋內後方的後門（相距 ${distance.toFixed(1)}）`;
    updateIslandLabel();
    return;
  }
  if (gameState === "inside") {
    if (activeHouseIndex !== 0) {
      const house = houseViews[activeHouseIndex];
      const guide = guides[house.guideIndex];
      const guideDistance = Math.hypot(player.position.x - house.x, player.position.z - (house.z - 1.5));
      const doorDistance = Math.hypot(player.position.x - house.x, player.position.z - house.frontDoorZ);
      if (!completedBonusHouses.has(activeHouseIndex) && guideDistance < 4.6) {
        interactionTarget = house.guideIndex;
        elements.interaction.textContent = `🗣️ 靠近 ${guide.name.split("・")[0]}，開始額外連連看`;
        elements.interactButton.textContent = `🗣️ 詢問 ${guide.name.split("・")[0]}`;
      } else if (doorDistance < 2.8) {
        interactionTarget = -4;
        elements.interaction.textContent = "🚪 按 E 從前門返回島上";
        elements.interactButton.textContent = "🚪 返回島上";
      } else {
        interactionTarget = -1;
      }
      elements.interaction.classList.toggle("hidden", interactionTarget === -1);
      elements.interactButton.classList.toggle("hidden", interactionTarget === -1);
      updateIslandLabel();
      return;
    }

    let nearest = -1;
    let nearestDistance = Infinity;
    for (let index = 0; index < guides.length; index += 1) {
      if (completedGuides.has(index)) continue;
      const guide = guides[index];
      const distance = Math.hypot(player.position.x - (islandDefs[0].x + guide.roomX), player.position.z - (islandDefs[0].z + guide.roomZ));
      if (distance < nearestDistance) {
        nearestDistance = distance;
        nearest = index;
      }
    }
    interactionTarget = nearestDistance < 4.6 ? nearest : -1;
    elements.interaction.classList.toggle("hidden", interactionTarget < 0);
    elements.interactButton.classList.toggle("hidden", interactionTarget < 0);
    if (interactionTarget >= 0) {
      const guide = guides[interactionTarget];
      elements.interaction.textContent = `🗣️ 靠近 ${guide.name.split("・")[0]}，按 E 開始考察`;
      elements.interactButton.textContent = `🗣️ 詢問 ${guide.name.split("・")[0]}`;
    }
    updateIslandLabel();
    return;
  }
  if (gameState !== "playing") {
    elements.interaction.classList.add("hidden");
    elements.interactButton.classList.add("hidden");
    return;
  }
  let nearestHouse = -1;
  let nearestDistance = Infinity;
  for (const house of houseViews) {
    if (house.index === 0 && completedGuides.size === guides.length) continue;
    const distance = Math.hypot(player.position.x - house.x, player.position.z - house.entranceZ);
    if (distance < house.entranceRadius && distance < nearestDistance) {
      nearestDistance = distance;
      nearestHouse = house.index;
    }
  }
  nearbyHouseIndex = nearestHouse;
  interactionTarget = nearestHouse >= 0 ? -2 : -1;
  elements.interaction.classList.toggle("hidden", nearestHouse < 0);
  elements.interactButton.classList.toggle("hidden", nearestHouse < 0);
  if (nearestHouse >= 0) {
    const house = houseViews[nearestHouse];
    elements.interaction.textContent = `🏠 走進${house.label}，拜訪研究員　・　按 E`;
    elements.interactButton.textContent = `🏠 進入${house.label}`;
  }

  updateIslandLabel();
}

function updateIslandLabel() {
  let closestIsland = 0;
  let closestDistance = Infinity;
  for (let index = 0; index < islandDefs.length; index += 1) {
    const island = islandDefs[index];
    const distance = Math.hypot(player.position.x - island.x, player.position.z - island.z);
    if (distance < closestDistance) {
      closestDistance = distance;
      closestIsland = index;
    }
  }
  elements.island.textContent = islandDefs[closestIsland].name;
}

function animate(now = 0) {
  requestAnimationFrame(animate);
  const elapsed = now / 1000;
  const delta = Math.min(0.05, lastFrameTime === 0 ? 0.016 : (now - lastFrameTime) / 1000);
  lastFrameTime = now;
  updatePlayer(delta, elapsed);
  updateInteraction();
  updateFireworks(delta);

  const target = new THREE.Vector3(player.position.x, player.position.y + 2.8, player.position.z);
  const desiredCamera = new THREE.Vector3(
    player.position.x + cameraOffset.x,
    player.position.y + cameraOffset.y,
    player.position.z + cameraOffset.z
  );
  const insideHouse = gameState === "inside" || gameState === "quiz" || gameState === "exit";
  const celebrating = gameState === "ending" && successEnding;
  if (insideHouse) {
    const house = houseViews[activeHouseIndex];
    const compact = host.clientWidth <= 650;
    if (house.index === 0) {
      desiredCamera.set(house.x, 29, house.z + (compact ? 39 : 36));
      target.set(house.x, 3.2, house.z);
    } else {
      desiredCamera.set(house.x, compact ? 17 : 15, house.z + (compact ? 21 : 18));
      target.set(house.x, 2.8, house.z);
    }
  } else if (celebrating) {
    const house = houseViews[activeHouseIndex] || houseViews[0];
    const compact = host.clientWidth <= 650;
    if (house.index === 0) {
      desiredCamera.set(house.x, compact ? 38 : 36, house.z + (compact ? 47 : 44));
      target.set(house.x, 4, house.z);
    } else {
      desiredCamera.set(house.x, compact ? 23 : 21, house.z + (compact ? 33 : 30));
      target.set(house.x, 3, house.z);
    }
  }
  setHouseInteriorView(insideHouse || celebrating);
  camera.position.lerp(desiredCamera, 1 - Math.exp(-4.2 * delta));
  cameraTarget.lerp(target, 1 - Math.exp(-5.5 * delta));
  camera.lookAt(cameraTarget);

  for (const guide of guideMeshes) {
    guide.root.position.y = guide.baseY + Math.sin(elapsed * 2 + guide.phase) * 0.07;
  }
  renderer.render(scene, camera);
}

correctAudio = new Audio("assets/範例素材/sounds/correct.wav");
wrongAudio = new Audio("assets/範例素材/sounds/wrong.wav");

try {
  createWorld();
  setupInput();
  loadQuestionBank();
  animate();
} catch (error) {
  elements.loadError.textContent = `3D 場景無法啟動：${error.message}`;
  elements.loadError.classList.remove("hidden");
  document.querySelector("#start-button").disabled = true;
  console.error("3D 場景啟動失敗：", error);
}
```
:::
::::

## 作業檢核清單

> 完成 13 / 15 項（打包時間：2026/12/21 22:35:23）

- [x] 有詢問 AI 的筆記紀錄（7 段）
- [ ] 驗收條件全部通過（0 / 0）
- [ ] 筆記有網頁截圖（0 張）
- [x] 反思三題都寫了（3 / 3）
- [x] GitHub 網址　*自行勾選*
- [x] 完整的程式碼壓縮檔　*自行勾選*
- [x] HackMD 網址（遊戲功能介紹、操作過程、問 AI 過程）　*自行勾選*
- [x] md 壓縮檔　*自行勾選*
- [x] 專案報告書.md 每一節都寫完（含劇本和至少 3 個場景）　*自行勾選*
- [x] 題庫至少 10 題　*自行勾選*
- [x] 答對、答錯有不同畫面和音效　*自行勾選*
- [x] 有成功和失敗兩種結局　*自行勾選*
- [x] GitHub Pages 網址打得開，電腦和手機都能玩　*自行勾選*
- [x] 素材來源都寫進報告書　*自行勾選*
- [x] 至少 2 位試玩者的回饋寫進報告書　*自行勾選*
