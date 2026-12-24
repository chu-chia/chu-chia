<p align="center">
  <img src="assets/banner.svg" alt="朱嘉瑋 Allen Chu — Developer · Maker · Rider" width="100%">
</p>

<p align="center">
  <a href="https://chu-chia.github.io"><img src="https://img.shields.io/badge/Portfolio-chu--chia.github.io-3ee08f?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Portfolio"></a>
  <a href="https://gitlab.com/jerry.20070419"><img src="https://img.shields.io/badge/GitLab-jerry.20070419-FC6D26?style=for-the-badge&logo=gitlab&logoColor=white" alt="GitLab"></a>
  <a href="https://www.instagram.com/chu_wei.0419/"><img src="https://img.shields.io/badge/Instagram-chu__wei.0419-E4405F?style=for-the-badge&logo=instagram&logoColor=white" alt="Instagram"></a>
</p>

### 我做即時系統與互動地圖，把生活中的問題做成能用的產品

北商資管系學生，在研究中心參與團隊後端開發。平常騎重機，所以很多題目都從路上來。

正在做：Free Ride 騎車遊戲、騎跡的 iPhone App。

<p>
  <img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white" alt="TypeScript">
  <img src="https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white" alt="Java">
  <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB" alt="React">
  <img src="https://img.shields.io/badge/Spring_Boot-6DB33F?style=flat-square&logo=springboot&logoColor=white" alt="Spring Boot">
  <img src="https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white" alt="FastAPI">
  <img src="https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white" alt="Redis">
  <img src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white" alt="Docker">
</p>

### 主打作品

<table>
  <tr>
    <td colspan="2" valign="top">
      <a href="https://github.com/chu-chia/ride-trace"><img src="assets/ride-replay.jpg" alt="騎跡 RideTrace：四位騎士的整隊回放，3D 地形與時間軸" width="100%"></a>
      <h4>騎跡 RideTrace：機車車隊即時定位</h4>
      <ul>
        <li><b>問題</b>：騎山路有人落隊沒人發現，在岔路走散，回家只剩各自零散的紀錄。</li>
        <li><b>我做的</b>：獨立完成前後端、Redis 資料庫設計與部署。</li>
        <li><b>最難的地方</b>：多個背景 Worker 同時判斷警示，同一件事只能通知一次。用 Lua Script 把檢查和標記合成一步，Worker 當掉時由 Redis Streams 交給別人接手。</li>
        <li><b>成果</b>：CI 每次跑 206 個後端測試；15.6 萬筆地名可中文搜尋；全年足跡用一位使用者的 16.5 萬個 GPS 點實測。</li>
      </ul>
      <p><code>Redis 8</code> <code>FastAPI</code> <code>WebSocket</code> <code>MapLibre GL</code></p>
      <a href="https://github.com/chu-chia/ride-trace">程式碼</a> · <a href="https://chu-chia.github.io/ride-trace/">互動說明網頁</a>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <img src="assets/campus-activity.svg" alt="校園活動報名系統：權限集中在一處判斷，CI 跑四種檢查" width="100%">
      <h4>校園活動報名系統（團隊後端）</h4>
      <ul>
        <li><b>問題</b>：學校活動的發布與報名，要分清楚誰能看、誰能改。</li>
        <li><b>我做的</b>：後端的權限、安全性與 CI。</li>
        <li><b>最難的地方</b>：權限判斷散在各處，改一處就漏一處。收斂到單一判斷點，呼叫端不再重寫。</li>
        <li><b>成果</b>：已合併 126 個 MR；CI 加入祕密掃描、動態測試與映像掃描。</li>
      </ul>
      <p><code>Spring Boot</code> <code>MySQL</code> <code>GitLab CI</code></p>
      團隊專案，程式碼不公開
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/chu-chia/jarvis-assistant"><img src="assets/jarvis-ar-u3-answer.jpg" alt="Jarvis 智慧助理的資料球介面" width="100%"></a>
      <h4>Jarvis 智慧助理</h4>
      <ul>
        <li><b>問題</b>：Siri 聽得懂，但不會幫我記帳、查路況、處理要跑很久的工作。</li>
        <li><b>我做的</b>：獨立完成後端、網頁介面與 iPhone 捷徑串接。</li>
        <li><b>最難的地方</b>：語言模型會用完額度，也可能太慢。做了多層備援自動切換，太久的工作轉到背景，做完推播到手機。</li>
        <li><b>成果</b>：563 個後端測試、155 個前端測試。2026 年 12 月停止開發，保留可執行的版本。</li>
      </ul>
      <p><code>Spring Boot 4</code> <code>Java 21</code> <code>React 19</code> <code>LLM</code></p>
      <a href="https://github.com/chu-chia/jarvis-assistant">程式碼</a>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <img src="assets/free-ride.jpg" alt="Free Ride：在九份街道騎車的遊戲畫面" width="100%">
      <h4>Free Ride 騎車遊戲（開發中）</h4>
      <ul>
        <li><b>問題</b>：想在電腦上騎真實的北台灣山路，不要固定路線。</li>
        <li><b>我做的</b>：獨立開發，把開放地圖資料轉成 UE 場景，並實作騎乘物理、街景與天氣。</li>
        <li><b>最難的地方</b>：47 × 47.6 km 不能一次載入，街區改成邊騎邊載入，遠山用簡化樹冠代替。</li>
        <li><b>成果</b>：道路約 6,258 km、建物約 14.2 萬棟（部分為推估）。車輛模型還在重做。</li>
      </ul>
      <p><code>Unreal Engine 5.9</code> <code>C++</code> <code>OpenStreetMap</code></p>
      部分素材不可散布，程式碼暫不公開
    </td>
    <td width="50%" valign="top">
      <a href="https://chu-chia.github.io/school-food-map/"><img src="assets/food-map.jpg" alt="北商周邊美食地圖" width="100%"></a>
      <h4>北商周邊美食地圖</h4>
      <ul>
        <li><b>問題</b>：中午不知道吃什麼，也不知道哪間還開著。</li>
        <li><b>我做的</b>：課程小組專案，我負責網站與資料處理。</li>
        <li><b>最難的地方</b>：營業時間有跨日、午休、每月第幾個星期幾公休。抽成獨立函式，並在不同時區各測一次。</li>
        <li><b>成果</b>：926 間店家與步行路線，打開就能用。店家資料仍在實地確認。</li>
      </ul>
      <p><code>React 19</code> <code>TypeScript</code> <code>MapLibre GL</code></p>
      <a href="https://chu-chia.github.io/school-food-map/">線上試用</a> · <a href="https://github.com/chu-chia/school-food-map">程式碼</a>
    </td>
  </tr>
</table>

### 其他作品

<table>
  <tr>
    <td width="33%" valign="top">
      <a href="https://github.com/chu-chia/block-blast-bot"><img src="assets/blockblast.jpg" alt="Block Blast 自動遊玩" width="100%"></a>
      <p><b><a href="https://github.com/chu-chia/block-blast-bot">Block Blast Bot</a></b><br>截圖辨識盤面，用搜尋演算法自動遊玩，最高 9 億分。</p>
    </td>
    <td width="33%" valign="top">
      <a href="https://chu-chia.github.io/spacex-orbit/"><img src="assets/spacex-crowd.jpg" alt="SpaceX 如何佔領地球軌道" width="100%"></a>
      <p><b><a href="https://chu-chia.github.io/spacex-orbit/">SpaceX 如何佔領地球軌道</a></b><br>MongoDB 期末專題，分析火箭回收與太空擁擠。擔任組長。</p>
    </td>
    <td width="33%" valign="top">
      <a href="https://chu-chia.github.io/wealth-report/"><img src="assets/wealth-cover.jpg" alt="富國不一定人人富" width="100%"></a>
      <p><b><a href="https://chu-chia.github.io/wealth-report/">富國不一定人人富</a></b><br>MariaDB 期中專題，用 22 國資料分析財富集中。擔任組長。</p>
    </td>
  </tr>
</table>

### 實驗作品

- **AR 空間工作台**：把超寬虛擬螢幕放進 AR 眼鏡，用手勢搬視窗
- **Phone Agent**：AI 看畫面，ESP32 當藍牙鍵鼠操作 iPhone。改作自 [boboabw/phone-agent](https://github.com/boboabw/phone-agent)，我負責繁中化、加速與實機校準
- **[芒果手勢遙控車](https://github.com/chu-chia/mango-gesture-car)**：鏡頭辨識手勢，透過藍牙遙控小車

[看完整作品集](https://chu-chia.github.io)
