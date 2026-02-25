# 陳家蓁 | 個人網頁

參考 [0225DRL_DIC1](https://huanchen1107.github.io/0225DRL_DIC1/) 所製作的個人展示網頁。

## Live Demo
https://luphobia.github.io/DRL_DIC1/

## 內容說明

- **姓名顯示**：頁面中央以大型漸層字體顯示「陳家蓁」
- **即時時鐘**：顯示當前時間（HH:MM:SS），每秒自動更新
- **日期顯示**：以中文顯示當天日期與星期
- **Online 狀態**：綠色脈動點搭配 Online 標籤

## 設計風格

採用 **Glassmorphism（玻璃擬態）** 設計，特色包含：

- 深色背景（`#0a0a0c`）搭配紫、藍、粉三色模糊光暈
- 半透明毛玻璃卡片（`backdrop-filter: blur`）
- 頁面載入時的淡入滑上動畫
- Google Fonts：Outfit（標題/時鐘）、Inter（內文）

## 檔案結構

```
DIC/
└── index.html   # 主要網頁（單一檔案，含 CSS 與 JavaScript）
```

## 使用方式

直接用瀏覽器開啟 `index.html` 即可。
