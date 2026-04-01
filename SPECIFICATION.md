## 1. 資料結構
在 `main.js` 中定義了維持遊戲運作的核心全域變數：
- `GRID_SIZE`: 常數，定義網格的橫縱各有幾個格子（設定為 30）。
- `snake`: 陣列，儲存貪吃蛇佔據的每個座標。陣列的第一個元素 `snake[0]` 代表頭部。例如：`[{ x: 2, y: 0 }, { x: 1, y: 0 }]`。
- `direction` / `nextDirection`: 物件 `{ x, y }`，代表蛇目前的行進向量與下一個畫面的行進向量。
- `food`: 物件 `{ x, y }`，紀錄目前畫面上食物的位置。
- `score`: 數字，目前的遊戲得分。
- `speed`: 數字，控制遊戲更新的毫秒數區間（數值越小跑得越快）。
- `gameInterval`: 儲存 `setInterval` 的計時器 ID，用來控制迴圈的暫停與重啟。
- `isRunning`: 布林值，標記當前遊戲是否在進行中。

## 2. 地圖繪製
不採用 `<canvas>`，而是使用 DOM 與 CSS Grid 建構：
- **容器**：`index.html` 中的 `#gameBoard` 容器。
- **排版**：`style.css` 設定 `#gameBoard` 為 `display: grid` 搭配 `repeat(30, 1fr)` 畫出 30x30 的網格。
- **初始化 (`initBoard`)**：透過迴圈建立 900 個帶有 `.cell` 類別的 `<div>` 元件，並標上 `data-x` 與 `data-y` 屬性。
- **畫面更新 (`draw`)**：
  1. `clearBoard` 清空畫面上所有的 `.snake` 與 `.food` 樣式。
  2. `drawFood` 找出對應 `food` 座標的格子，加上 `.food` 樣式（紅色）。
  3. `drawSnake` 遍歷對應 `snake` 陣列的每個格子，加上 `.snake` 樣式（白色）。

## 3. 讓貪食蛇可以用方向鍵在地圖上移動
- **鍵盤監聽 (`handleKey`)**：接收 `ArrowUp`, `ArrowDown`, `ArrowLeft`, `ArrowRight` 指令，將其轉為對應的向量 (例如向右為 `{ x: 1, y: 0 }`)。
- **防呆過濾**：當玩家輸入方向剛好與目前的前進方向完全相反時（如向右時按向左，這會導致兩向量相加剛好為 0），系統會忽略該次按鍵。通過檢核的新方向會記錄到 `nextDirection` 中。
- **更新座標 (`moveSnake`)**：在每一幀更新時將蛇的目前頭部座標加上移動向量，即可得到新蛇頭座標。若發生超出邊界的情況，透過 `wrapPosition` 函數讓座標從另外一端重新進入（邊界穿透機制）。

## 4. 產生貪食蛇的食物
- 由 `randomFood` 負責生成。
- 利用 `Math.random() * GRID_SIZE` 搭配無條件捨去取得隨機的 `0~29` 作為新的 x 與 y 座標。這個方法會在遊戲開始時，以及每次蛇吃到食物時呼叫，以覆蓋原本的 `food` 變化。

## 5. 貪食蛇吃到食物會變長
於每幀的 `update()` 函式執行：
- 蛇的機制為**拿掉尾巴、長出新頭**：第一步必定是將新頭座標放進陣列最前方 `snake.unshift(newHead)`。
- **檢測吃食 (`handleFood`)**：比較新頭部與當前 `food` 的座標是否一致。
- **結果**：
  - **吃到**：`score` 加 1 並更新 UI，重新產生新食物位置 `food = randomFood()`。難度會動態加劇，`speed` 變小（提速操作），重新啟動 `gameInterval`。這時因為不需要移除蛇尾巴，所以保留了頭部新加入的陣列狀態，蛇就「變長了一格」。
  - **沒吃到**：呼叫 `snake.pop()` 移除陣列的最後一項，也就是拋棄尾巴，這會產生往前走一格的視覺效果。

## 6. 貪食蛇吃到自己會死
於 `update()` 每次取得新頭部位置時，都會優先呼叫 `isCollision(newHead)` 檢查。
- **觸發條件 (`isCollision`)**：此函式會遍歷當前 `snake` 陣列內所有的身體座標（利用 `some`），並檢查「新頭部」是否與存在的其餘身體節點相重疊。
- **結束處置**：觸碰自己會回傳 `true`，此時將立刻清除計時迴圈 `clearInterval(gameInterval)` 停止所有動作，標記 `isRunning = false`，最後出現 `Game Over` 警告訊息。

## 7. 重新開始按鈕
- UI 綁定在 `.startBtn`。
- **處理流程 (`startGame`)**：
  1. 重置所有的變數回歸初始狀態 `[{x:2, y:0}, ...]`、`score = 0`、預設速度 `speed = 200`等。
  2. 調用 `initBoard()` 洗掉原本畫板重新生成 30x30 格。
  3. 先清除可能還苟留的 `gameInterval` 定時器，隨後重新啟動 `setInterval` 運行全新的 `gameLoop`。

## 8. 暫停遊戲
- UI 綁定在 `.pauseBtn`。
- **處理流程 (`togglePause`)**：
  - 此函式檢查目前的計時器識別符號 `gameInterval`。
  - **暫停**：如果是遊戲進行中，將目前的 `gameInterval` 取消(`clearInterval`)並將變數設為 `null` 來使 `update` 和 `draw` 停頓。
  - **恢復**：如果已經是暫停狀態（`gameInterval` 不存在），則重新依照當前的 `speed` 值再呼叫一次 `setInterval(gameLoop, speed)` 來延續剛剛的位置與狀態。

```