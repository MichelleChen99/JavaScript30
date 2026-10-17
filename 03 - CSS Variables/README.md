### Goal
利用CSS properties與JavaScript動態調整CSS的值，以改變圖片樣式。

### Flow
1. 定義CSS custom properties(CSS variables)的預設值
2. 將圖片的CSS properties設為引用上述custom properties
3. 選取所有控制圖片樣式的<input>
4. 在每個input上註冊監聽器，監聽input value的變化
5. 將新值寫入<html>的inline custom property，更新畫面

### Decision
1. CSS variable是什麼？
```css
:root {
    --spacing: 10px;
}
img {
    padding: var(--spacing);
}
p {
    margin: var(--spacing);
}
```
簡單來說，上面的程式碼把`10px`儲存在`--spacing`裡面，這樣一來，需要`10px`的地方都可以寫`var(--spacing)`引用該值。
請注意要在宣告的scope底下才能引用，否則讀不到。這邊宣告在`:root`，所以全域都能引用。
- 引用語法：`var()`是一個CSS函式，當需要時才會在使用端帶入值做計算。

倘若需要修改spacing，只要改`:root`裡面的`--spacing`，依賴這個值的<img>內距 / <p>外距都會跟著改，不會漏，方便集中管理。

CSS custom properties會保留到瀏覽器執行階段(Runtime)，因此可以用JavaScript來調整它。
常見的CSS預處理器Sass，它的變數(語法寫成`$spacing`)只存在於編譯階段，因此只能在編譯階段讀取值，統一修改有用到該變數的地方；
而到瀏覽器執行階段，值就固定了，沒辦法動態調整，不能達到本題所需的效果。

從應用方式來看，`--spacing`可稱為CSS variables，表示它是可被存取的、可變動的。
從本質來看，`--spacing`稱為CSS custom properties會更精確。

Reference:
[MDN](https://developer.mozilla.org/en-US/docs/Web/CSS/Guides/Cascading_variables/Using_custom_properties)

2. 這裡的`this`拿到什麼，從哪裡來的？
```javascript
const inputs = document.querySelectorAll(".controls input");

function handleUpdate() {
    const suffix = this.dataset.sizing || "";
    document.documentElement.style.setProperty(`--${this.name}`, this.value + suffix);
}

inputs.forEach(input => input.addEventListener("input", handleUpdate));
```

為了理解`this`，先把兩個容易搞混的函式拆開來看。

(1) 傳給`forEach()`作為參數的箭頭函式
```javascript
const inputs = document.querySelectorAll(".controls input");

// NodeList(3) [input#spacing, input#blur, input#base]
```
先選取`.controls`元素底下的所有input，包括space、blur滑桿，及color選擇器，並回傳一個NodeList。

```javascript
inputs.forEach(input => input.addEventListener("input", handleUpdate));
```
接著，forEach()逐一取出input，透過callback參數`input`取出本輪迭代處理的HTMLInputElement，並註冊相同的`handleUpdate` event listener，直到三個input都註冊完成。

這個箭頭函式沒有使用`this`。此處的`input`是forEach()傳入callback的參數，與`this`無關。

(2) 作為event listener的一般函式
```javascript
function handleUpdate() {
    const suffix = this.dataset.sizing || "";
    document.documentElement.style.setProperty(`--${this.name}`, this.value + suffix);
}
```
`handleUpdate`是一個一般函式，當瀏覽器透過EventTarget機制呼叫這個listener的時候，函式內的`this`會指向目前正在執行listener的元素。

在這裡，`this`等同於event.currentTarget。
隨著使用者調整space、blur或color，`this`就會相應地指向註冊該listener的input。

因此，透過`this`拿到的值也會動態更新。
例如，使用者將space調整為91px的時候，`this`拿到的值會是：
```javascript
this.name // spacing
this.value // 91
this.dataset.sizing //px
```

最後補充：如果把`handleUpdate`改成箭頭函式，由於箭頭函式沒有自己的`this`，listener失去可供其綁定的`this`，此時應該將`this`改成event.currentTarget以取得input。
