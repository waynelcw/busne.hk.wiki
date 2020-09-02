## 目標
建立一個快捷追蹤巴士時間的web app，最低讀取時間及最簡潔方便的UI<br />
A bus-tracking web app with highest performance and minimal design

### 暫時的目標使用者  Current Target User
- 每天乘搭巴士的上班族及Wayne
  - 問題：官方App的廣告很廢時及會隨機顯示(特別網絡緩慢時)，很可能誤點廣告令單單獲取巴士到站時間這件事，可能要花上20秒，浪費很多人生的時間！
  - 解決：使用一個較快初始化的framework，並省去廣告，每天省下15秒時間，一年可能省下1.5小時
- 老花長者 或 放大字型的Samsung/iPhone使用者
  - 問題：利用電話原生OS的放大字型功能後，加插的廣告會不相容，令原來關閉按鈕消失於螢幕中，根本不能繼續使用官方的APP
  - 解決：省去廣告，及考慮提供字型控制的選項
- 舊電話用家
  - 問題：官方APP介面生成錯誤，按鈕都沒有出現在螢幕中，無法繼續使用
  - 解決：Progressive Web App的方法向後容性Backward Compatibility相對很強，兼容對舊智能手機

## Planned Tech Stack
- Language: ReactJS
- Libraries: Material UI, Material Design
- Continuous Deployment:  Netlify(TBC)

---

## 需要的幫忙 Things that need help 
_(Listed in order of priority)_

#### 1. [Design] 創造一個更整潔、實用的UI / Refine the current Wireframe ([Link to the current wireframe](https://github.com/waynelcw/BusNe.hk/wiki/%E4%BB%8B%E9%9D%A2%E6%A1%86%E7%A8%BF-WireFrames))
##### 挑戰Challenge: 
* 相比起要外觀，按鈕及顯示資訊的位置更為重要，如何一眼看便明白，按鈕位置變得人性化，如跟應用一些日常用品的設計哲學。
* Rather than making it beautiful, the positioning of the buttons and display are more critical. The buttons should be intuitive and the presentation should to be easy to read with just one glance.

#### 2.  [Tech] Confirm the current tech stack work with the current UI and check the box
##### Outstanding items: 
- [ ] Is drag & drop do-able on a web app with Material UI?
- [ ] Can text labels (customised tags) be auto scaled?
- [ ] Any potential issues when applying keyword tree, **trie**(Ref: [T9 input](https://courses.cs.washington.edu/courses/cse303/09wi/homework/T9files/T9_Tries.pdf)), for searching bus routes with Material-UI?

#### 3.  [Muggle] 一部測試用iPhone / An iPhone for testing
##### 挑戰Challenge: Better to get one that's not being used any more in case I want to do some experiments

***

所有的開發工作都歡迎大家參與，歡迎查看[Project看板](https://github.com/waynelcw/BusNe.hk/projects/1)
<br />Other development tasks are also open for contributions! Please check the [project kanban](https://github.com/waynelcw/BusNe.hk/projects/1).

