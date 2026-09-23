---
name: interactive-step-math
description: 💻互動式步驟數學 (選項點擊填入 / 鍵盤輸入解題工具)。當使用者提供數學題目或圖片，並要求「互動式步驟數學」、「互動式數學」、「點擊版數學」、「輸入版數學」、「選項點擊填入」、「做成互動數學網頁」或要求製作互動功能時觸發。Agent 會在未指定模式或題數時主動使用 ask_question 詢問「點擊填入版 vs 鍵盤輸入版」與「生成題數」，並產出具備隨機選項洗牌、兩階段檢核按鈕、逐步解鎖、KaTeX 永不折行渲染、Tailwind 響應式佈局、Web Audio 音效與個人成績（原生 LocalStorage 離線存檔 + 平台 progress.js 雙軌支援）的單一 HTML 教學網頁。
---

# 💻 數學步驟式互動網頁生成大師 (interactive-step-math)

## 目標

將使用者提供的數學題目（一題、多題或圖片），生成完整可直接在瀏覽器運作的「選項點擊填入式」或「鍵盤輸入式」步驟解題 HTML 教學網頁。
嚴格對齊最新標準：**前置詢問機制、滿分 100 分計分制、選項隨機洗牌 (Fisher-Yates Shuffle)、兩階段選取與獨立檢核按鈕、KaTeX 永不折行縮放 (fitProblemMath)、左右 6:6 黃金排版、雙軌成績儲存（本機原生 LocalStorage 離線持久化 ＋ 平台 progress.js 雲端同步）**。

---

## ❓ 前置詢問機制（必執行守則）

當使用者要求製作「互動式數學」或「互動功能」且尚未在對話中完整指定**作答模式**或**題數**時，**必須優先使用 `ask_question` 詢問使用者**：

1. **問題一：作答模式**
   - **問題**：`請問您希望製作哪一種作答互動模式？`
   - **選項**：
     1. `(Recommended) 💻 選項點擊填入版（提供選項按鈕點選自動填入 Slot，特教友善、適合觸控點擊作答）`
     2. `⌨️ 鍵盤自行輸入版（提供 Input 輸入框供學生自行透過鍵盤輸入數值作答）`

2. **問題二：生成題數**
   - **問題**：`請問您希望生成幾道題目？`
   - **選項**：
     1. `(Recommended) 1 題（僅製作目前題目）`
     2. `3 題（含 2 題同觀念與結構之練習題，含頂部多題導覽切換）`
     3. `5 題（含 4 題同觀念與結構之練習題，含頂部多題導覽切換）`
     4. `10 題（綜合小考評量測驗模式，滿分 100 分）`

---

## 執行流程與守門清單

### Step 1：題型判定
先用**一句話**標記題目類型（例如：正負數乘除與四則運算、比例、一元一次方程式、指數律、乘法結合律/分配律、分數加減等）。

### Step 2：題目守門（必查清單）
- [ ] 只使用題目中出現的數字、單位、符號與概念，**不自行新增**
- [ ] 若有圖形需求，用 `<svg>` 原生繪製，**嚴禁使用外部圖片或截圖**
- [ ] 步驟拆解以「一行一個等號」為核心，維持解題骨幹清晰
- [ ] 涉及正負號判斷時，**步驟一直接合併正負號選擇**（例如 `= [ ? ] (25 × 4) × 17`，選項直接給 `+`、`-`），不拆冗長純文字步驟
- [ ] **選項順序必須隨機打亂 (Shuffle)**，嚴禁答案固定在第一個選項
- [ ] **兩階段作答檢核**：學生點選選項先高亮選取，必須點擊獨立的「檢核答案」或「檢核步驟」按鈕後才進行判定
- [ ] **小考測驗無提示化**：若為小考/評量模式，移除「觀念小提示」，步驟旁不放劇透性算法提示，僅保留純淨「步驟 1」、「步驟 2」標籤

### Step 3：產出完整 HTML 網頁
- 引入專屬 icon：`<link rel="icon" href="../favicon.ico?v=20260809" type="image/x-icon">`
- 引入 Tailwind CSS CDN、KaTeX CDN 與 Canvas Confetti
- 包含雙軌成績儲存函式（本機 LocalStorage + progress.js）

### Step 4：整合至單元首頁與全站搜尋（若在教學專案環境中）
1. 存入 `math/` 資料夾（如 `G7S1-1-3-01.html`、`G7S1-1-3-quiz.html`）。
2. 在年級首頁（如 `7.html`）新增按鈕。
3. 在 `search-data.js` 登錄全站搜尋關鍵字。
4. 在 `progress.js` 登錄標準單元與概念名稱。

---

## 互動與計分核心規格

### 🔀 1. 選項隨機洗牌機制 (Fisher-Yates Shuffle)
所有選項在載入時打亂並建立緩存，避免切換題目時順序跳動：
```javascript
function shuffleArray(arr) {
  const newArr = [...arr];
  for (let i = newArr.length - 1; i > 0; i--) {
    const j = Math.floor(Math.random() * (i + 1));
    [newArr[i], newArr[j]] = [newArr[j], newArr[i]];
  }
  return newArr;
}
```

### 🔘 2. 兩階段選取與獨立檢核按鈕 (Two-Stage Verification)
- **點選僅高亮**：點擊選項時變換為藍色選取框（`bg-blue-50 border-blue-500 ring-4 ring-blue-100`）。
- **獨立按鈕**：提供「檢核答案」或「檢核步驟」按鈕，點擊後才判定、播放音效與解鎖下一步。

### 💯 3. 滿分 100 分計分系統
- **單選題型**：每題固定分數（如 10 題每題 10 分）。
- **步驟解題型（練習模式）**：答錯步驟記為失誤（`stepMistakes[stepIndex] = true`），該步驟 0 分，僅負責解鎖下一步。
- **步驟解題型（小考模式）**：步驟題只要最終依步驟完整解完即給予滿分。

---

## 排版與導覽列規格

### 🧭 頂部固定極簡單行導覽列 (Single-Row Clean Nav)
- **左側**：單元概念名稱（例：`1-3 綜合小考 (1~5概念)`）。
- **中間**：橫向滾動的題號膠囊（`Q1`, `Q2` ...），答對顯示 `✓`，答錯顯示 `✕`。
- **右側**：即時分數（`得分: 0 / 100`）與倒數計時器（`⏱️ 10:00`）。

### 📐 左右雙欄黃金排版 (Desktop 6:6 Grid)
- **桌機/平板 (`md:grid-cols-12`)**：
  - **左側欄 (6 欄)**：`sticky top-16` 固定題目、概念標籤與 KaTeX 算式。
  - **右側欄 (6 欄)**：選項卡片 / 步驟式引導解題區域。
- **手機 (直式單欄)**：題目置頂，下方緊接著選項與步驟解鎖。

---

## 📐 數學式與 KaTeX 規範 (Single-Line Auto-Scale)

1. **KaTeX 渲染標準**：題目與固定算式全面使用 KaTeX。行內 `$ ... $` 透過 `formatMathText()` 動態解析。
2. **永不折行與等比縮放機制**：
```css
#problemDisplay {
  white-space: nowrap !important;
  width: 100%;
  overflow: hidden;
  display: flex;
  align-items: center;
  justify-content: center;
}
#problemDisplay .katex {
  white-space: nowrap !important;
  display: inline-block !important;
  transition: transform 0.15s ease-out;
}
```

---

## 📊 雙軌成績儲存規範 (Dual-Track Storage Architecture)

為確保網頁**既能 100% 獨立離線運行（零外部依賴，即使其他人 clone 專案或在沒有 Firebase 的環境也能自動儲存成績至瀏覽器 LocalStorage）**，又能在完整平台環境中**無縫橋接 Firebase 雲端與金幣/能量系統**，所有產出的 HTML 必須採用以下雙軌儲存實作：

```html
<!-- 若在教學專案環境中，引入進度庫（若無此檔案亦不影響執行） -->
<script src="../progress.js"></script>
```

```javascript
function saveQuizResult(score, total, quizTitle) {
  // 軌道 1：平台進度庫與 Firebase 雲端同步（若環境存在 progress.js 則自動啟用）
  if (window.spedProgress && typeof window.spedProgress.recordExercise === 'function') {
    window.spedProgress.recordExercise(score, total, quizTitle, {
      unitName: '數學互動解題',
      conceptName: quizTitle,
      subject: 'math'
    });
  }

  // 軌道 2：本機原生 LocalStorage 獨立儲存（零依賴，任何人離線/獨立開啟皆能自動保存成績）
  try {
    const STORAGE_KEY = 'interactive_math_records';
    const records = JSON.parse(localStorage.getItem(STORAGE_KEY) || '[]');
    records.unshift({
      title: quizTitle || document.title,
      score: score,
      total: total,
      percent: total > 0 ? Math.round((score / total) * 100) : 0,
      time: new Date().toISOString()
    });
    if (records.length > 100) records.length = 100;
    localStorage.setItem(STORAGE_KEY, JSON.stringify(records));
  } catch (e) {
    console.warn('LocalStorage save failed:', e);
  }
}
```
