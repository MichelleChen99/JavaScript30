![Screenshot](./assets/screenshot.png)

## Goal

打造一組爵士鼓鼓鍵，當使用者觸發鼓鍵會播放特定鼓聲，且鼓鍵出現短暫的視覺回饋。

## Mechanism

### Structure

```html
<!-- Drum key (user interface)-->
<div data-key="A" class="key">
  <kbd>A</kbd>
  <span class="sound">clap</span>
</div>

<!-- Drum sound -->
<audio data-key="A" src="sounds/clap.wav"></audio>
```

1. [data-\*](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Global_attributes/data-*)

- 使用者所按的按鍵資訊儲存於此HTML介面屬性（HTMLElement interface, global attribute）。
- 所有的`<div>`（鼓鍵）與`<audio>`（音檔）都分別綁定與配對`data-key`，將畫面到聲音的整條鍊串起來。

```js
// ======== UPDATED =======
const audio = document.querySelector(`audio[data-key=${e.key.toUpperCase()}]`);
const key = document.querySelector(`.key[data-key=${e.key.toUpperCase()}]`);

// ======== ORIGINAL =======
const audio = document.querySelector(`audio[data-key="${e.keyCode}"]`);
const key = document.querySelector(`div[data-key="${e.keyCode}"]`);
// Note that e.KeyCode needs to be transferred from number to string
```

2. [keyboardEvent.key](https://developer.mozilla.org/en-US/docs/Web/API/KeyboardEvent/key)

- 原範例使用的KeyCode已棄用，因此改用key。
- 注意回傳值有分大小寫，需進行規範化處理。我的作法是`data-key`統一用大寫的值，配合keydown處理函式中，`querySelector()`裡面寫`e.key.toUpperCase()`。

### Flow

1. 找到與按鍵對應的`.key`與`audio`
2. 若不存在則退出程式
3. 重設播放時間為0秒後，再播放audio
4. 加入`.playing` class
5. 畫面的過渡效果（CSS transition）結束
6. 移除`.playing` class

## Implementation Notes

```js
const keys = document.querySelectorAll(".key"); // NodeList

keys.forEach((key) => key.addEventListener("transitionend", removeTransition));
```

- `keys`是一個NodeList（它不是Array，而是array-like）
- `querySelectorAll()`回傳DOM之中符合當下選擇器的所有節點
- 用`forEach()`跑迴圈，逐一將事件監聽器加進去NodeList裡面的每個節點

---

![Console](./assets/node-list-1.png)
![DOM](./assets/node-list-2.png)

- classList 原本只有`key`，按下按鍵後加入`.playing`
- CSS效果完成後需清除`.playing`，否則就會像畫面這樣持續存在

## Decisions

### 1. 每次播放音檔都把`audio`的時間重設為0秒

```js
const audio = document.querySelector(
  `audio[data-key="${e.key.toUpperCase()}"]`,
);
audio.currentTime = 0; // Reset the audio before play
audio.play();
```

由於同一個鼓鍵只有一個播放實例（instance），若沒有重設audio時間，當連續按下一個按鍵的時候，要等前面那次的audio播完，這次的才能開始播。體感上會變成使用者第二次按鍵按下去了，當下卻沒聲音，延遲幾秒後才聽見。

### 2. 不要用`setTimeout()`來清除CSS過渡效果（transition）

```css
.key {
  transition: all 0.07s ease;
}
```

若用`setTimeout()`指定倒數幾秒後移除CSS過渡效果，這個秒數必須對應過渡的整個過程時長，例如像這樣：

```javascript
setTimeout(() => {
  key.remove("playing");
}, 70);
// Don't use this method
```

想像一下，倘若幾週後需修改CSS效果的持續時間，你根本不記得原先的設計細節，很可能修了CSS就收工，忘記同步修改JS這邊`setTimeout()`的秒數，很多bug就是從這種不必要的依賴中產生的！

還有個次要原因：過渡效果完成的時機，跟設定好的時間可能會不同步。就算兩邊都寫70毫秒，仍有機會出現微小落差。因為setTimeout()會被排入callback queue，只保證至少等待70毫秒後執行；假如70毫秒一到，主執行緒還在忙碌中，就會再往後延。
