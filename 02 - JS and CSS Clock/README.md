![Screenshot](./assets/screenshot.png)

## Goal

打造一個依當下時間運轉，具備時、分、秒針的機械鐘。

## Mechanism

### Structure

#### 規劃時鐘結構的藍圖 --HTML

```html
<div class="clock">
  <div class="clock-face">
    <div class="hand hour-hand"></div>
    <div class="hand min-hand"></div>
    <div class="hand second-hand"></div>
  </div>
</div>
```

- `clock`：負責時鐘呈現的外觀。（容器大小：380\*380 px）
- `clock-face`：作為內部元素絕對定位的參考容器。（容器大小：300\*300 px）
- `hand`：定義三根指針共用的定位，旋轉時的支點，及過渡效果。
- `hour-hand`、`min-hand`、`second-hand`：將時、分、秒針設計成不同樣式。

#### 畫出一個具體的時鐘 --CSS

```css
/** 時鐘外觀 **/
.clock {
  width: 30rem;
  height: 30rem;
  border: 20px solid white;
  border-radius: 50%;
  margin: 50px auto;
  position: relative;
  padding: 2rem;
  box-shadow:
    0 0 0 4px rgba(0, 0, 0, 0.1),
    inset 0 0 0 3px #efefef,
    inset 0 0 10px black,
    0 0 10px rgba(0, 0, 0, 0.2);
}

/** 定位容器（鐘面） **/
.clock-face {
  position: relative;
  width: 100%;
  height: 100%;
}

/** 指針設定 **/
.hand {
  width: 50%;
  height: 6px;
  /* 👆 寬度佔鐘面的50%，而高度只有6px，呈現為橫向線條 */
  background: black;
  position: absolute;
  /* 👆 本例以設定了 position: relative 的 .clock-face 作為定位參考 */
  top: 50%;
  /* 將指針上緣定位至鐘面的水平中線 */
  right: 50%;
  /* 將指針右端定位至鐘面的垂直中線 */
  translate: 0 -50%;
  /* 向上移動自身高度的一半，使指針垂直置中 */
  transform-origin: right center;
  /* 將指針右端中心設為旋轉支點 */
  transform: rotate(90deg);
  /* 將初始方向由9點鐘轉至12點鐘 */
  transition: transform 0.5s cubic-bezier(0.1, 2.7, 0.58, 1);
  /* 模擬機械鐘的特性，創造出「指針輕微回彈」的效果 */
}
```

#### 讓時鐘真正動起來 --JavaScript

```js
const secondHand = document.querySelector(".second-hand");
const minuteHand = document.querySelector(".min-hand");
const hourHand = document.querySelector(".hour-hand");

// Manipulate inline CSS style
secondHand.style.transform = `rotate(${secondDegrees}deg)`;
minuteHand.style.transform = `rotate(${minuteDegrees}deg)`;
hourHand.style.transform = `rotate(${hourDegrees}deg)`;

setInterval(setClock, 1000);
```

- 透過`querySelector()`選取時、分、秒針的DOM節點，以供後續操作。
- 透過`${xxxDegrees}`變數，由JS動態算出旋轉角度，覆蓋掉CSS原本`transform`的設定。
- [setInterval(func, delay)](https://developer.mozilla.org/en-US/docs/Web/API/Window/setInterval)：每秒呼叫一次`setClock()`更新指針旋轉角度，看起來就像指針持續轉動。

### Flow

1. 取得當前的hour、minute、second
2. 當指針指向12點鐘位置時，移除`transition`動畫
3. 計算當前的時、分、秒針相應的旋轉角度
4. 依step 2計算結果，轉動時、分、秒針
5. 每隔1秒重複執行上述步驟

## Implementation Notes

### 1. 將時間換算成旋轉角度

```js
// setClock函式拆解 - Part 1
const now = new Date();
const seconds = now.getSeconds();
const minutes = now.getMinutes();
const hours = now.getHours();

const CLOCK_HAND_OFFSET = 90; // 90 is a hand rotating offset
const secondDegrees = (seconds / 60) * 360 + CLOCK_HAND_OFFSET;
const minuteDegrees =
  (minutes / 60) * 360 + (seconds / 60) * 6 + CLOCK_HAND_OFFSET;
const hourDegrees =
  ((hours % 12) / 12) * 360 + (minutes / 60) * 30 + CLOCK_HAND_OFFSET; // Use remainder operator to turn the outcome of getHours() from 24 into 12 hour format
```

- [Date()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date/Date)：配合`getSeconds()`、`getMinutes()`、`getHours()`，取得當下的時、分、秒數。
- 統一使用`CLOCK_HAND_OFFSET`校正指針的起始角度：
  - 依照CSS的版面設計，指針是橫的指向9點鐘方向，再旋轉90度到12點鐘方向。
  - 如前所述，JS算出來的角度會覆蓋掉CSS的設定。如此一來，CSS原設定旋轉90度的效果（由9點鐘轉至12點鐘），也會被覆蓋掉，所以要補加回去。
- 計算時、分針角度的時候，一併將較小的時間單位加進去，算出來的角度會更精確。

### 2. 指針回到12點鐘方向時暫時停用`transition`

```js
function setTransition(hand, shouldReset) {
  hand.style.transition = shouldReset ? "none" : "";
}

// setClock函式拆解 - Part 2
const isSecondReset = seconds === 0;
const isMinuteReset = minutes === 0 && seconds === 0;
const isHourReset = hours % 12 === 0 && minutes === 0;

setTransition(secondHand, isSecondReset);
setTransition(minuteHand, isMinuteReset);
setTransition(hourHand, isHourReset);
```

- 當指針即將走到12點鐘的時候，不是我們以為的59秒自然往前到60秒，背後其實是旋轉角度的數值變化：444度轉到90度（以秒針為例）。由於設定`transition`的關係，過渡效果期間會閃現「指針逆轉」。
- 因此，將transition設為`none`，移除過渡效果。

### 3. 總結`setClock`函式的完整流程：取得當下時間、確認是否停用`transition`，及更新指針旋轉角度

```js
function setClock() {
  const now = new Date();
  const seconds = now.getSeconds();
  const minutes = now.getMinutes();
  const hours = now.getHours();

  const isSecondReset = seconds === 0;
  const isMinuteReset = minutes === 0 && seconds === 0;
  const isHourReset = hours % 12 === 0 && minutes === 0;

  setTransition(secondHand, isSecondReset);
  setTransition(minuteHand, isMinuteReset);
  setTransition(hourHand, isHourReset);

  const CLOCK_HAND_OFFSET = 90; // 90 is a hand rotating offset
  const secondDegrees = (seconds / 60) * 360 + CLOCK_HAND_OFFSET;
  const minuteDegrees =
    (minutes / 60) * 360 + (seconds / 60) * 6 + CLOCK_HAND_OFFSET;
  const hourDegrees =
    ((hours % 12) / 12) * 360 + (minutes / 60) * 30 + CLOCK_HAND_OFFSET; // Use remainder operator to turn the outcome of getHours() from 24 into 12 hour format

  secondHand.style.transform = `rotate(${secondDegrees}deg)`; // Manipulate inline CSS style
  minuteHand.style.transform = `rotate(${minuteDegrees}deg)`;
  hourHand.style.transform = `rotate(${hourDegrees}deg)`;
}
```
