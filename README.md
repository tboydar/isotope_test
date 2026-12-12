# Isotope 元素卡片排版

這份 2012 年的練習以化學元素卡片示範 Isotope 排版。可以從兩張原始截圖比較版面，再回到 HTML 和 CSS 對照。

[第一張截圖](stage%20web1.png) · [第二張截圖](stage%20web2.png)

## 閱讀順序

- [basic.html](demos/basic.html) 定義卡片，選取 `#container`，再指定 `.element` 為每個排版項目。
- [style.css](css/style.css) 定義卡片外觀、篩選和過場動畫。
- [js](js/) 包含 jQuery 1.7.1 和其他範例腳本。

**重現限制**　HTML 引用的 `../jquery.isotope.min.js` 未收錄在原始專案中。直接開啟頁面無法完整重現動態排版。若需重建，請先確認相容版本與授權條件。

原始範例頁尾將 Isotope 歸功於 David DeSandro 與 Metafizzy。
