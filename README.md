# OBS Overlay Kit — 鍵盤 / 滑鼠 / 飛行搖桿 HUD

在 OBS 直播或錄影畫面上，即時顯示 **鍵盤（WASD + Shift + Ctrl）**、**滑鼠** 和 **飛行搖桿** 的操作。
綠色 HUD 風格，原本是為直升機遊戲 **WARDOGS** + **WINWING URSA MINOR FIGHTER** 搖桿做的，但可以改成任何搖桿／按鍵。

| 元件 | 做法 | 需要安裝 |
|---|---|---|
| 鍵盤（W A S D / Shift / Ctrl） | input-overlay 外掛 + 自製 HUD 圖 | [input-overlay](https://github.com/univrsal/input-overlay/releases) |
| 滑鼠（按鍵 + 移動圓點） | input-overlay 外掛 + 自製 HUD 圖 | [input-overlay](https://github.com/univrsal/input-overlay/releases) |
| 飛行搖桿 2D 版 | OBS「瀏覽器」來源（單一 HTML 檔） | 不用 |
| 飛行搖桿 3D 版 | OBS「瀏覽器」來源（three.js 3D 模型） | 不用（需要網路載入 3D 引擎） |

---

## 📁 檔案結構

```
OBS-Overlay-Kit/
├─ flightstick/
│  ├─ flightstick-overlay.html      ← 飛行搖桿 2D 版
│  └─ flightstick-overlay-3d.html   ← 飛行搖桿 3D 版（載入失敗時自動改用 2D 圖）
└─ input-overlay/
   ├─ keyboard/
   │  ├─ wasd-custom-6key.json      ← 鍵盤版面設定（W A S D Shift Ctrl）
   │  └─ wasd-hud.png               ← 鍵盤 HUD 圖
   └─ mouse/
      ├─ mouse-dot.json             ← 滑鼠版面設定
      └─ mouse-hud.png              ← 滑鼠 HUD 圖
```

---

## ⬇️ 下載

點右上角綠色 **Code → Download ZIP**，解壓縮到一個**之後不會移動**的資料夾，例如：

```
C:\OBS-Overlay-Kit\
```

> OBS 記的是檔案的完整路徑，資料夾搬家之後要重新指定。

---

## ⌨️ 鍵盤 & 🖱️ 滑鼠（input-overlay）

### 1. 安裝外掛

到 [input-overlay Releases](https://github.com/univrsal/input-overlay/releases) 下載符合你 OBS 版本的安裝檔並安裝，裝好後重開 OBS。

### 2. 加入鍵盤

1. 來源 **＋** → **Input Overlay**，取名「鍵盤」
2. 設定：
   - **Overlay image file（圖片）**：`input-overlay/keyboard/wasd-hud.png`
   - **Layout config file（版面設定）**：`input-overlay/keyboard/wasd-custom-6key.json`
   - **Input source（輸入來源）**：本機 / 此電腦（Local）
3. 按確定，拖到想要的位置。原尺寸比較大，建議縮放到約 **30%**。

### 3. 加入滑鼠

1. 來源 **＋** → **Input Overlay**，取名「滑鼠」
2. 設定：
   - **Overlay image file**：`input-overlay/mouse/mouse-hud.png`
   - **Layout config file**：`input-overlay/mouse/mouse-dot.json`
   - **Input source**：本機 / 此電腦（Local）
   - **Mouse sensitivity（滑鼠靈敏度）**：`175`（圓點移動幅度，自己調）
   - **Use center of monitor（以螢幕中心為基準）**：不勾
   - **Dead zone**：`0`
3. 建議縮放到約 **33%**，放在鍵盤旁邊。

> 💡 HUD 圖裡還多畫了 Q / E / R / F / Tab / Z / X / C / V / T / G / B / 1–5 / Alt / F1–F5 / 空白鍵，
> 想多顯示幾顆鍵，可以用 input-overlay 附的 [Preset 編輯器](https://github.com/univrsal/input-overlay) 開 `wasd-custom-6key.json` 加進去。

---

## 🕹️ 飛行搖桿（瀏覽器來源）

### 1. 加入到 OBS

1. 來源 **＋** → **瀏覽器**，取名「搖桿」
2. 勾選 **本機檔案**，選擇：
   - 2D 版：`flightstick/flightstick-overlay.html`
   - 3D 版：`flightstick/flightstick-overlay-3d.html`
3. 寬度 / 高度：
   - 2D 版：`800 × 400`
   - 3D 版：`800 × 460`
4. 按確定，**在搖桿上按任意一顆鍵**，畫面就會出現（瀏覽器要先偵測到按鍵才讀得到搖桿）。

### 2. 會顯示什麼

- **X/Y 方框**：搖桿推的方向（圓點 + 拖尾），軸線上的 W/A/S/D 鍵帽推過頭會亮
- **偏航條**（上方橫條）：扭轉握把；扭轉時左 / 右半邊會變亮
- **桿距條**（右側直條）：油門 / 集體桿
- **搖桿圖**：按鈕按下時對應的標籤會亮；3D 版的握把會跟著傾斜、扭轉
- **vJoy 警示燈**（3D 版）：找不到 vJoy 或 Joystick Gremlin 沒啟用時閃紅燈

### 3. 改成你自己的搖桿 / 按鍵

用記事本（或 VS Code）打開 HTML 檔，最上面 `const CONFIG = { ... }` 區塊就是設定，每一行都有中文註解。
改完存檔 → OBS 來源右鍵 → **屬性** → **重新整理快取**。

常改的項目：

| 設定 | 說明 |
|---|---|
| `axisBar` | 右側直條用哪個軸（`axis` 從 0 開始），`invert: true` 上下顛倒 |
| `yawBar` | 上方偏航條用哪個軸 |
| `joystick.buttons` | 搖桿圖上的按鈕：`btn` = 實體按鈕編號、`label` = 顯示文字、`x/y` = 位置（%） |
| `joystick.buttons[].vjoy` | 改讀 vJoy 的第幾顆按鈕（見下方「32 顆按鈕限制」） |
| `stickName` | X/Y 方框下方的搖桿名稱，`""` 可拿掉 |
| `accent` | HUD 顏色，例如白色 `"#f2f5f7"`、青藍 `"#38e8ff"` |
| `panelOpacity` | 背景板不透明度（0 = 全透明） |
| `scale` | 整體縮放 |
| `match` | 用名稱自動挑選搖桿的關鍵字（正規表示式） |
| `model3d`（3D 版） | 鏡頭角度、傾斜幅度、模型顏色；`enabled: false` 強制使用 2D 圖 |

### 4. 找按鈕 / 軸的編號

在檔案路徑後面加上 `?debug=1`，畫面下方會列出目前偵測到的所有控制器、正在按的按鈕編號、每個軸的數值。

OBS 的「本機檔案」不能加參數，可以改成**取消勾選本機檔案**，在 URL 填：

```
file:///C:/OBS-Overlay-Kit/flightstick/flightstick-overlay.html?debug=1
```

### 5. 網址參數（不改檔案也能調）

| 參數 | 範例 | 說明 |
|---|---|---|
| `debug` | `?debug=1` | 顯示除錯資訊 |
| `accent` | `?accent=%2338e8ff` | HUD 顏色（`#` 要寫成 `%23`） |
| `scale` | `?scale=0.8` | 整體縮放 |
| `opacity` | `?opacity=0.3` | 背景板不透明度 |
| `match` | `?match=thrustmaster` | 用名稱挑選搖桿 |
| `pad` | `?pad=1` | 直接指定第幾個控制器（從 0 開始） |

多個參數用 `&` 串接，例如 `?scale=0.8&accent=%23ffffff`。

### 6. 32 顆按鈕限制（vJoy / Joystick Gremlin）

瀏覽器（包含 OBS）只讀得到每支搖桿的**前 32 顆按鈕**。
如果你的按鈕編號超過 32，可以用 [Joystick Gremlin](https://whitemagic.github.io/JoystickGremlin/) 把那顆鍵轉到 [vJoy](https://github.com/jshafer817/vJoy/releases) 的按鈕上，
然後在 `CONFIG` 裡用 `vjoy: N` 取代 `btn: N`。使用時 Gremlin 要開著並啟用（Activate）。

> 預設設定裡，扳機 / 投遞 / 地圖 / 熱焰彈 / 喇叭 就是透過 vJoy 讀取的（WARDOGS 的按鍵配置）。
> 沒有用 vJoy 的話，把這些改成 `btn:` 或 `key:`，或設成 `btn: null` 先不亮。

---

## ❓ 常見問題

**搖桿畫面一直顯示「請在搖桿上按任意一顆鍵」**
→ 按一下搖桿上的任意按鈕。還是不行的話，用 `?debug=1` 看有沒有偵測到控制器，必要時用 `pad=` 指定。

**選到錯的控制器（例如選到 vJoy 或手把）**
→ 把 `CONFIG.match` 改成你搖桿名稱裡的字，或用 `?pad=N` 指定。

**3D 版只出現平面圖**
→ 3D 引擎（three.js）和數字字體是從網路載入的，請確認電腦有連網；OBS 設定 → 進階 → 「瀏覽器來源硬體加速」要開著。

**方向 / 上下反了**
→ 對應項目設定 `invert: true`（WASD 鍵帽是 `wasd.invertY`）。

**改了 HTML 沒變化**
→ OBS 來源右鍵 → 屬性 → 最下面「重新整理目前頁面的快取」。

**input-overlay 沒反應**
→ 確認 input-overlay 版本對應你的 OBS 版本；遊戲以系統管理員身分執行時，OBS 也要用系統管理員身分執行才收得到按鍵。

---

## 🙏 致謝 / 授權

- 鍵盤、滑鼠顯示使用 [univrsal/input-overlay](https://github.com/univrsal/input-overlay)（GPL-2.0）。
  `mouse-dot.json` 取自官方 presets；`wasd-hud.png`、`mouse-hud.png` 是以官方 `wasd.png`、`mouse.png` 為基礎重新上色的版本，依原授權以 GPL-2.0 釋出。
- 3D 版使用 [three.js](https://threejs.org/)（MIT）與 Google Fonts「Share Tech Mono」（OFL）。
- 飛行搖桿 overlay（`flightstick/`）為本專案原創。
