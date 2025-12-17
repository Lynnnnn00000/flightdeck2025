# **🛸 Lynn's Flight Deck (Lynn 的飛行甲板)**

這是一個基於科幻介面風格設計的個人戰術儀表板，結合了 **MG (生產者) 人格** 與 **學者型** 的運作邏輯，協助使用者管理生活能量與職涯里程。

此專案設計為 **Single File Application (單一檔案應用)**，無需複雜的建置過程，直接打開瀏覽器即可運作。

## **🌟 核心功能 (Core Systems)**

### **1\. 戰術顯示 (Tactical Display)**

* **HUD 任務清單**：將待辦事項視為任務指令，支援一般任務與「探索任務 (Quest)」。  
* **動態儀表**：即時監控專注負載 (Focus Load)。

### **2\. 空間感知雷達 (Spatial Awareness)**

* **飛行節奏導航**：根據當前時間自動切換飛行模式（高空巡航、空中加油、低空應變、停機歸位）。  
* **視覺化指引**：提供不同時段的行動建議 (DOs & DON'Ts)。

### **3\. 黑盒子分析儀 (Black Box Analyzer)**

* **模式識別**：記錄重複出現的情緒或卡點。  
* **AI 戰術分析**：(需設定 API Key) 整合 Gemini AI，自動分析核心衝突並生成戰略協議。  
* **SOP 轉化**：將累積三次以上的雜訊轉化為標準作業程序 (SOP)。

### **4\. 航行日誌 (Waypoints)**

* **旅遊雷達**：記錄地點與當下的放鬆感受。  
* **戀愛信標**：捕捉關鍵的情感共鳴時刻。

### **5\. 機體規格與診斷 (Specs & Diagnostics)**

* 內建針對使用者人格特質 (MG/Scholar/Navigator) 的自我診斷與行為修正建議。

## **🛠️ 技術架構 (Tech Stack)**

* **Frontend**: React 18 (via ESM/Babel Standalone)  
* **Styling**: Tailwind CSS (via CDN)  
* **Icons**: Lucide React  
* **Backend**: Google Firebase (Firestore / Auth)  
* **Deployment**: 靜態 HTML (GitHub Pages / Tinny.host)

## **🚀 如何部署 (Deployment)**

### **方式 A: GitHub Pages (推薦)**

1. 將此儲存庫 Clone 到本地。  
2. 確保 index.html 位於根目錄。  
3. 在 GitHub 儲存庫設定中，前往 **Settings \> Pages**。  
4. 在 **Source** 選擇 main branch，並儲存。  
5. 幾分鐘後，您的飛行甲板就會上線。

### **方式 B: 本地運行**

1. 下載 index.html。  
2. 直接用 Chrome / Edge / Safari 開啟檔案即可。

## **⚙️ 設定說明 (Configuration)**

為了啟用資料持久化與 AI 功能，請編輯 index.html 中的以下區塊：

1. Firebase 設定:  
   搜尋 const myFirebaseConfig 並填入您的 Firebase 專案資訊。  
   const myFirebaseConfig \= {  
       apiKey: "YOUR\_API\_KEY",  
       authDomain: "YOUR\_PROJECT.firebaseapp.com",  
       // ... 其他設定  
   };

2. Gemini AI 設定 (選填):  
   搜尋 const callGemini 函式，並填入您的 Google AI Studio API Key。  
   const apiKey \= "YOUR\_GEMINI\_API\_KEY";

## **⚠️ 注意事項**

* 本系統預設包含「離線演示模式」，若未設定 Firebase，資料將暫存於記憶體中，重新整理後會重置。  
* 請勿將包含真實 API Key 的程式碼上傳至 **公開 (Public)** 的 GitHub 儲存庫，建議使用環境變數或將儲存庫設為 **私有 (Private)**。

*System Status: Online. Ready for takeoff.* ✈️