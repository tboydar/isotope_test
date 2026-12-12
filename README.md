# Isotope 元素卡片排版

這份 2012 年的練習以化學元素卡片示範 Isotope 排版。可以從兩張原始截圖比較版面，再回到 HTML 和 CSS 對照。

[第一張截圖](stage%20web1.png) · [第二張截圖](stage%20web2.png)

## 閱讀順序

- [basic.html](demos/basic.html) 定義卡片，選取 `#container`，再指定 `.element` 為每個排版項目。
- [style.css](css/style.css) 定義卡片外觀、篩選和過場動畫。
- [js](js/) 包含 jQuery 1.7.1 和其他範例腳本。

## 不載入外掛也能核對的三張卡片

[範例 HTML](demos/basic.html) 的 `#container` 裡有 20 個 `.element`。在文字編輯器搜尋 `data-category="noble-gas"`，應能找到 He、Ne、Ar 三張卡片。它們都同時具有 `element` 和 `noble-gas` 兩個類別。

試著分辨 `.element.noble-gas` 與 `.element .noble-gas`。前者要求同一個元素符合兩個類別，後者尋找卡片內的後代元素。本範例的[卡片樣式](css/style.css)用的是前者。對照 [Isotope 的 itemSelector 說明](https://isotope.metafizzy.co/options.html#itemselector)，便能區分哪些節點參與排版、哪些規則決定顏色。

**重現限制**　HTML 引用的 `../jquery.isotope.min.js` 未收錄在原始專案中。直接開啟頁面無法完整重現動態排版。若需重建，請先確認相容版本與授權條件。

原始範例頁尾將 Isotope 歸功於 David DeSandro 與 Metafizzy。
