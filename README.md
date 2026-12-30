# 基隆地區野生動物路殺熱點分析與地形環境關聯之研究


## About Me（關於我）
大家好！我是一名對生物多樣性、環境保育與數據分析充滿興趣的大一學生。因為平時生活在基隆，對這裡獨特「靠山面海」的地理環境印象深刻，也好奇人類的道路開發如何影響周邊野生動物的生存。希望透過這次的期末專題，學習用 Python 挖掘公開數據背後的故事，為在地生態保育盡一份心力。

## My Question（我的研究問題）
基隆地區的野生動物路殺事件是否集中於特定熱點？且海拔高度、鄰近水域等地形環境特徵，如何影響不同物種的路殺風險？

## My Dataset（我的資料集）
本專題的資料集取自 **全球生物多樣性資訊機構 (GBIF)** 所收錄的 **台灣動物路死觀察網 (TaiRON / 路殺社)** 開放資料。
- **檔案位置**：[data/keelung_roadkill.csv](data/keelung_roadkill.csv)
- **資料內容**：從原始資料中篩選出位於基隆市地理範圍（北緯 `25.06°–25.18°`，東經 `121.65°–121.82°`）內且具備完整經緯度座標的路殺紀錄。欄位包含物種名稱、經緯度（`decimalLatitude`、`decimalLongitude`）、發現月份（`month`），以及海拔高度與鄰近水域距離等地形環境特徵。

## Python Tools（使用的 Python 工具）
本專案在 **Google Colab** 環境中使用 Python 3 進行開發，主要運用了以下套件：
- **pandas & numpy**：用於讀取 CSV 表格資料、篩選基隆市的經緯度範圍，以及處理遺失值。
- **scikit-learn**：使用 **DBSCAN** 演算法進行空間熱點分群，並建立 **Random Forest（隨機森林）** 模型評估環境特徵的重要性。
- **matplotlib, seaborn, scipy & folium**：用於繪製地形等高線俯看圖、海拔剖面圖、統計長條圖，以及製作可縮放的基隆互動式地圖。

## Results（分析結果與圖表）

### Figure 1：基隆路殺事件 DBSCAN 熱點分群圖
![路殺熱點分群圖](人工智慧期末作業/images/hotspot_clusters.png)

**結果解讀**：
透過 DBSCAN 密度空間聚類演算法，程式成功將零星分布的路殺點位（標記為 `-1`）與高密度聚集的熱點區域（標記為 `0`、`1` 等群集）區分開來。結果顯示，基隆的路殺事件並非隨機平均分布，而是高度集中在山林與市區道路交界的特定路段。

### Figure 2：基隆俯看地形與水平海拔分布剖面圖
![基隆俯看與水平海拔圖](人工智慧期末作業/images/keelung_elevation_views.png)

**結果解讀**：
透過左邊的「俯看地形圖（Top-Down View）」與右邊的「水平海拔剖面圖（Horizontal Side View）」，我們可以清楚觀察到基隆由西向東的山海地形起伏。路殺事件大多集中落在平地與山坡交界的低海拔山區道路帶，而非最高山頂或純市中心平地。

### Figure 3：影響路殺風險的環境特徵重要性排行
![環境特徵重要性圖](人工智慧期末作業/images/feature_importance.png)

**結果解讀**：
根據隨機森林模型的分析，鄰近水域距離（`dist_to_water`）、空間經緯度與海拔高度，在區分哺乳類（如白鼻心、鼬獾）與兩棲爬蟲類的路殺風險上佔有重要比例。同時，動物的季節性活動（月份）也是影響路殺頻率的關鍵因素。

## Code I Can Explain（我能解釋的三段核心程式碼）

以下是我從專案筆記本中挑選出來的三段關鍵程式碼與白話說明：

1. **讀取並篩選基隆範圍的資料**
```python
df = pd.read_csv('keelung_roadkill.csv')
df = df[(df['decimalLatitude'] >= 25.06) & (df['decimalLatitude'] <= 25.18)]
```
*白話解釋*：這段程式利用 `pandas` 讀取路殺 CSV 檔案並存入名為 `df` 的資料表中，接著透過條件篩選，只保留緯度落在基隆市範圍（北緯 25.06 到 25.18 度之間）的資料列。

2. **使用 DBSCAN 找出路殺熱點群集**
```python
db = DBSCAN(eps=0.008, min_samples=15).fit(df[['decimalLatitude', 'decimalLongitude']])
df['hotspot_cluster'] = db.labels_
```
*白話解釋*：這段程式把所有路殺事件的經緯度丟進 `DBSCAN` 演算法中，讓 AI 自動把距離相近、數量夠多的點位歸類為同一個「熱點群集（0, 1...）」，而周圍沒有其他事件的孤立點則會被標記為 `-1`。

3. **繪製環境特徵重要性長條圖**
```python
importances = pd.Series(rf_model.feature_importances_, index=X.columns).sort_values()
importances.plot(kind='barh', color='teal')
```
*白話解釋*：這段程式從訓練好的隨機森林模型（`rf_model`）中，提取出每個環境特徵對預測結果的貢獻度分數，由小到大排序後，畫成一張橫向長條圖，讓我們一眼看出哪個地形條件影響最大。

## How I Used GenAI（我如何運用生成式 AI）
在這次製作專題的過程中，我將生成式 AI（Gemini）作為寫程式與排除錯誤（Debug）的學習助手。當我一開始用 `Folium` 畫出基隆路殺地圖並在電腦本機打開時，地圖背景出現了 `403 Access blocked` 的錯誤畫面。我把螢幕截圖傳給 AI 後，它向我解釋這是因為預設的 OpenStreetMap 底圖阻擋了本機檔案（`file:///`）的直接請求，並教我在程式碼中加入 `tiles='CartoDB positron'` 來更換地圖底圖。透過這次互動，我不僅解決了地圖顯示異常的問題，也學會了如何調整 Python 視覺化套件的參數。

## What I Learned（我的學習心得）
透過這次的期末專案，我學會了如何將政府與公民科學家的開放生物資料，轉化為有意義的數據故事。我實際練習了用 `pandas` 清理真實世界的雜亂數據、在 Google Colab 中運行基礎機器學習模型，並學會使用 Markdown 語法在 GitHub 上整理出結構完整的專案頁面。最重要的是，我體會到程式設計不只是寫出冷冰冰的邏輯，更能用來關注並守護家鄉的生態環境。

## Notebook（完整程式碼筆記本）
- 點此檢視我的完整 Colab / Jupyter 分析程式碼：[My Colab/Jupyter Notebook](人工智慧期末作業/notebook/0153B014期末作業.ipynb)

## Project Demo Video（專案展示影片）
- 點此觀看我的螢幕錄影與程式碼講解影片：[Project Demonstration Video]([video/project_demo.mp4](https://github.com/zhih8659-commits/0153B004.final.assignment/blob/main/%E4%BA%BA%E5%B7%A5%E6%99%BA%E6%85%A7%E6%9C%9F%E6%9C%AB%E4%BD%9C%E6%A5%AD/video/%E9%9F%B3%E6%AA%94.mp4))
