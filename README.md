# ICARUS 客戶端管理器 V2

Windows x64 · 繁體中文 · 遊戲 3.1.3.161830（Steam 27496592）

## 管理器 2.1.16 與模組包 2.0.25

**[下載一鍵離線安裝檔](https://github.com/coyotewolf/icarus-clientpack-updates-v2/releases/download/content-2026121822/ICARUS-Manager-Offline-Setup.exe)** · [只更新管理器](https://github.com/coyotewolf/icarus-clientpack-updates-v2/releases/download/manager-v2.1.16/ICARUS-Manager-Setup.exe)

需要客戶端管理器 2.1.16 或更新版本。繁殖及寵物功能適用完整模式，小地圖沿用原有選裝設定。

- 優化完整模式的繁殖建議，改用獨立背景執行緒運算排名，無需啟動 AdvisorHost.exe。
- 修正背景排名完成後重新開啟面板仍看不到結果的問題。
- 更新繁殖工具的繁中屬性和血統用詞。
- 新增小地圖「不限範圍」選項，關閉後恢復原有圈外距離。
- 調整寵物頁的個體資訊、按鈕間距與版面。

本次已進行離線整合與回退驗證，遊戲內操作及逐幀效能仍待實測。

## 歷史版本 2.0.24

**[下載一鍵離線安裝檔](https://github.com/coyotewolf/icarus-clientpack-updates-v2/releases/download/content-2026121821/ICARUS-Manager-Offline-Setup.exe)**

修正完整模式下繁殖建議在背景完成排名後，重新開啟面板仍顯示計算中的問題。保留現有結果，重新開啟時刷新顯示。

管理器維持 2.1.15，精簡模式維持原功能。已通過離線升級及回退測試，遊戲內及逐幀效能尚未驗證。

## 歷史版本 2.0.23

**[下載一鍵離線安裝檔](https://github.com/coyotewolf/icarus-clientpack-updates-v2/releases/download/content-2026121820/ICARUS-Manager-Offline-Setup.exe)**

新增管理器在開啟更新紀錄時自動取得已驗簽的版本紀錄，離線時沿用上次成功讀取的內容。
補上模組包 2.0.17 至 2.0.22 的更新紀錄。

修正完整模式下的自行覓食指令。混選長牙象、長毛象及其他動物時，逐隻核對資格與所有權。
請先更新管理器至 2.1.15。精簡模式維持原功能。此版已做離線驗證，尚未完成遊戲內與逐幀驗收。

## 歷史版本 2.0.22（繁殖顧問）

**[下載一鍵離線安裝檔 2.1.14（含模組包 2.0.22）](https://github.com/coyotewolf/icarus-clientpack-updates-v2/releases/download/content-2026121819/ICARUS-Manager-Offline-Setup.exe)**

完整模式的繁殖顧問改用分段計算，關閉面板後仍可繼續排名。返回面板可查看結果，配對選擇按角色與世界核對。動物資料首次載入後優先更新變動項目，資料缺段時請手動重整。

建議專服搭配繁殖模組 1.2.9。精簡模式維持原功能，不會啟用繁殖工具。管理器維持 2.1.14。本次已核對離線計算與封裝，遊戲內幀時間及多人同步尚待驗證。

## 歷史版本 2.0.21（Week 265）

**[下載一鍵離線安裝檔 2.1.14（含模組包 2.0.21）](https://github.com/coyotewolf/icarus-clientpack-updates-v2/releases/download/content-2026121818/ICARUS-Manager-Offline-Setup.exe)**

支援 ICARUS Week 265（3.1.3.161830）。完整及精簡模式都保留本週新增的兩款背包與製作資料。請先更新遊戲，使用管理器 2.1.14，維持與伺服器相符的模式。

兩種模式均已在隔離環境驗證更新、故障還原和重試。精簡模式在過長的安裝路徑可能更新失敗。尚未實測遊戲內製作、穿戴及幀時間。

## 歷史版本 2.0.20（3.1.2.161811）

**[下載一鍵離線安裝檔 2.1.14（含模組包 2.0.20）](https://github.com/coyotewolf/icarus-clientpack-updates-v2/releases/download/content-2026121817/ICARUS-Manager-Offline-Setup.exe)**

管理器 2.1.14 會備份並移出已知的重複繁中檔，保護未知的自訂翻譯。請先更新管理器，再套用模組包 2.0.20。

完整和精簡模式均更新繁中內容，包括幼年潛行獸的譯名。完整模式修正長牙象解鎖放牧後的選單狀態，送出指令前重新核對每隻坐騎的資格及所有權。

離線更新交易已驗證。Steam 自動安裝、遊戲內放牧及幀時間尚未完成實測。

## 管理器 2.1.13 與模組包 2.0.19

**[下載一鍵離線安裝檔 2.1.13（含模組包 2.0.19）](https://github.com/coyotewolf/icarus-clientpack-updates-v2/releases/download/content-2026121816/ICARUS-Manager-Offline-Setup.exe)**

### 核心設定與小地圖更新

管理器新增 CPU 核心選擇，可沿用目前程序、自訂或還原 Windows 預設。系統資料完整時會依額定效能推薦四顆效能核心，優先避開另一端已儲存的核心。未儲存設定時維持原有排程。

小地圖減少重複繪製，改善首次開圖、距離切換後的圖示更新和重複礦點顯示。

[管理器 2.1.13](https://github.com/coyotewolf/icarus-clientpack-updates-v2/releases/tag/manager-v2.1.13)

### BreedingTool 繁殖牆板與掃描器

- 牆板與掃描器會重用動物頭像，減少切頁、重新開啟及重複同步時的取圖。換配對或重新發布時會更新頭像。
- 關閉面板後仍會取樣妊娠進度。重新開啟時依有效進度估算剩餘時間，暫停時等待新資料。
- 請搭配專用伺服器 BreedingTool 1.2.8，讓同組配對重新發布時也能刷新。專用伺服器會略過不需要的頭像生成。

### MiniMapa 深層礦點與大地圖

- 修正大地圖漏標。四張地圖共收錄 2,755 個可能生成的深層礦點，實際礦種依世界而定。
- 開啟大地圖時先顯示快取並核對一次版本，移除開圖期間每秒重查圖示和每 8 秒重新列舉元件的工作。
- 伺服器可選裝 MiniMapa Sync 1.0.0。登入時取得伺服器已知的礦種，Deep Cycler 完成後更新影響範圍內的變動。啟用後可能顯示玩家尚未探索區域的已知礦種。
- 無配套或資訊不足時沿用本機辨識。保留既有設定。需要使用時請切換至完整模式，在「設定」勾選 MiniMapa。精簡模式不載入 Lua 模組。

### 既有功能與更新方式

完整版已整合 Stack More，無須另行安裝。可堆疊指定疫苗、補給與滿耐久箱櫃。繁殖建議支援最多 2,500 組配對，分批運算並顯示進度。精簡版維持原有設定。

- 釣魚台整理會消耗原魚並移除個體數值，請分開存放收藏魚。
- 加入啟用 Stack More 的主機請使用完整版，先確認主機與玩家皆已更新。停用或改用精簡版前請備份，將新增堆疊拆回單件並用完整理魚。
- 已連結 Steam 並開啟自動更新的玩家，下次從 Steam 啟動時會檢查新版。也可關閉遊戲後在管理器按「檢查更新」。只更新模組包需管理器 2.1.10 或更新版本。

[模組包 2.0.18](https://github.com/coyotewolf/icarus-clientpack-updates-v2/releases/tag/content-2026121815) · [附件 SHA-256](https://github.com/coyotewolf/icarus-clientpack-updates-v2/blob/main/SHA256SUMS-v2.txt)

## 歷史版本

- [管理器 2.1.12](https://github.com/coyotewolf/icarus-clientpack-updates-v2/releases/tag/manager-v2.1.12) 修正視窗還原。[模組包 2.0.16](https://github.com/coyotewolf/icarus-clientpack-updates-v2/releases/tag/content-2026121813) 新增繁殖管理與寵物召喚支援偵測。

- [管理器 2.1.11 與模組包 2.0.15](https://github.com/coyotewolf/icarus-clientpack-updates-v2/releases/tag/manager-v2.1.11) 加入 Stack More 和分批計算的繁殖建議。

- [管理器 2.1.10 與模組包 2.0.12](https://github.com/coyotewolf/icarus-clientpack-updates-v2/releases/tag/manager-v2.1.10) 修正精簡模式下更新後解除安裝可能留下建材 PAK 的問題。

## 管理器 2.1.9 與模組包 2.0.12

**[下載一鍵離線安裝檔 2.1.9（內含模組包 2.0.12）](https://github.com/coyotewolf/icarus-clientpack-updates-v2/releases/download/content-2026121809/ICARUS-Manager-Offline-Setup.exe)**

本次只更新模組包。適用 ICARUS 3.1.2.161811（Steam Build 27490282），管理器維持 2.1.9。

- 「隱藏建材鋼筋」更新為 CleanConcrete 2.0.1。精簡 28 個建材陰影模型，保留鋼筋隱藏效果、補滿的樓梯側邊及原有遠近模型。無須更新伺服器。
- 保留勾選狀態。精簡模式暫停效果，切回完整模式後依原設定恢復。其他 170 個模組檔案不變。
- 本機隔離測試確認陰影繪製負擔降低，未測得整體 FPS 明顯提升。

已連結 Steam 並開啟模組包自動更新的玩家，下次從 Steam 啟動時會檢查更新。也可先關閉遊戲，在管理器按「檢查更新」。首次安裝請使用上方離線安裝檔。管理器 2.1.8 以上可讀取此包。

**僅適用管理器 2.1.9，2.1.10 已修正**　若在精簡模式從 2.0.11 更新，管理器 2.1.9 可能在移除模組包時保留新版 PAK。請先切回完整模式，在「設定」取消勾選「隱藏建材鋼筋」，再移除模組包。正常遊玩無須變更設定。

[模組包 2.0.12](https://github.com/coyotewolf/icarus-clientpack-updates-v2/releases/tag/content-2026121809) · [附件 SHA-256](https://github.com/coyotewolf/icarus-clientpack-updates-v2/blob/main/SHA256SUMS-v2.txt)

## 管理器 2.1.9 與模組包 2.0.11

**[下載一鍵離線安裝檔 2.1.9（含模組包 2.0.11）](https://github.com/coyotewolf/icarus-clientpack-updates-v2/releases/download/manager-v2.1.9/ICARUS-Manager-Offline-Setup.exe)**

修正遊戲啟動時更新了模組包，管理器卻仍顯示「請先更新模組包」、無法勾選「隱藏建材鋼筋」的問題。

- 管理器開著時，會在模組包更新後重新驗證清單，並同步模組總覽與設定頁。切回管理器或按「檢查更新」時也會核對。
- 既有勾選全部保留。請先關閉遊戲，再於完整模式的「設定 → 選用模組」切換鋼筋效果。精簡模式會暫停此效果。
- 模組包維持 2.0.11，已安裝此版的玩家無須重新安裝模組或更新伺服器。

已安裝 V2 的玩家可在管理器按「檢查更新」。已連結 Steam 且開啟管理器自動更新的玩家，下次從 Steam 啟動遊戲時就會檢查新版。首次安裝請使用上方完整離線安裝檔。

適用於 Windows x64 和 ICARUS 3.1.2.161811（Steam Build 27490282）。

[模組包 2.0.11](https://github.com/coyotewolf/icarus-clientpack-updates-v2/releases/tag/content-2026121808) · [附件 SHA-256](https://github.com/coyotewolf/icarus-clientpack-updates-v2/blob/main/SHA256SUMS-v2.txt)

## 管理器 2.1.8 與模組包 2.0.11

**[一鍵離線安裝 2.1.8（內含模組包 2.0.11）](https://github.com/coyotewolf/icarus-clientpack-updates-v2/releases/download/manager-v2.1.8/ICARUS-Manager-Offline-Setup.exe)**

適用於 Windows x64 和 ICARUS 3.1.2.161811（Steam Build 27490282）。

- 「設定 → 選用模組 → 隱藏建材鋼筋」改用獨立 PAK，移除混凝土與石灰岩建材的外露鋼筋，補齊並排樓梯的側邊，調整遠近模型與陰影。保留獨立樑柱，無須更新伺服器。
- 更新時保留原本的勾選狀態，不再強制勾選。新安裝預設勾選。精簡模式暫停效果，切回完整模式時恢復原本的選擇。
- 管理器會備份並移除先前由管理器安裝且未修改的 CleanConcrete Lua 和啟用檔。若曾手動修改，請先備份並移出衝突檔案後重試。
- 從管理器啟動遊戲時可選 DX11 或 DX12，並記住上次選擇。直接從 Steam 啟動仍沿用 Steam 的設定。

已安裝 V2 的玩家請先關閉遊戲。在管理器按「檢查更新」，或在已連結 Steam 且已開啟兩項自動更新的情況下從 Steam 啟動。模組包 2.0.11 需要管理器 2.1.8 以上。若只有管理器完成更新，請等模組包更新完成再切換選項。

首次安裝請選檔名含 Offline 的完整安裝檔。ICARUS-Manager-Setup.exe 供管理器線上更新使用。

[模組包 2.0.11](https://github.com/coyotewolf/icarus-clientpack-updates-v2/releases/tag/content-2026121808) · [附件 SHA-256](https://github.com/coyotewolf/icarus-clientpack-updates-v2/blob/main/SHA256SUMS-v2.txt)

## 管理器 2.1.6 與模組包 2.0.10

**[一鍵離線安裝 2.1.6（內含模組包 2.0.10）](https://github.com/coyotewolf/icarus-clientpack-updates-v2/releases/download/manager-v2.1.6/ICARUS-Manager-Offline-Setup.exe)**

適用於 Windows x64 及 ICARUS 3.1.2.161811（Steam Build 27490282）。

- 修正 2.1.5 更新後沒有勾選「隱藏建材鋼筋」的問題。已經裝好模組包的玩家，包含曾手動取消的玩家，第一次套用 2.1.6 時也會自動勾選一次。
- 完整模式下，混凝土與石灰岩建材的外露鋼筋會隱藏，板面暗紋也會淡化。精簡模式會保留勾選並顯示「已暫停」，切回完整模式才生效。
- 需要取消時，請先關閉遊戲，在完整模式的「設定 → 選用模組」取消勾選。之後重新啟動或修復會保留你的選擇。
- 本次只更新管理器，模組包仍為 2.0.10。若遊戲資料夾已有手動安裝的 CleanConcrete 檔案，管理器會保留原檔。
- 若伺服器已啟用「反轉建材積雪」，玩家不必另外安裝積雪模組，也不必開啟「隱藏建材鋼筋」。

已安裝 V2 的玩家可在退出遊戲後按「檢查更新」。若已連結 Steam 並開啟兩項自動更新，下次從 Steam 啟動遊戲時會依設定更新。只安裝管理器的玩家不會自動加裝模組。

線上更新使用 ICARUS-Manager-Setup.exe。首次安裝或需要完整離線檔時，請選擇檔名含 Offline 的版本。

[附件 SHA-256](https://github.com/coyotewolf/icarus-clientpack-updates-v2/blob/fff98a3f3f2768872d6e77d0100cc5f4a77a01a3/SHA256SUMS-v2.txt)

[獨立模組包 2.0.10](https://github.com/coyotewolf/icarus-clientpack-updates-v2/releases/tag/content-2026121807) · [先前的 2.1.0 更新檔案](https://github.com/coyotewolf/icarus-clientpack-updates-v2/tree/ec1139a54945c39b27ad3034f4eb4a61c4814dde)

## 管理器 2.1.0 與模組包 2.0.8

**[一鍵離線安裝 2.1.0（內含模組包 2.0.8）](https://github.com/coyotewolf/icarus-clientpack-updates-v2/releases/download/manager-v2.1.0/ICARUS-Manager-Offline-Setup.exe)**

適用於 Windows x64 及 ICARUS 3.1.2.161811（Steam Build 27490282）。

- 已啟用管理器自動更新並連結 Steam 的 V2 玩家，從 Steam 啟動遊戲即可取得新版。也可以退出遊戲後按「檢查更新」。若只安裝了管理器，不會自動加裝模組。
- 管理器與模組包分開驗簽、下載和更新，兩項自動更新可分別設定。保留原本的管理器更新偏好、模組模式和個人設定。
- 首次升級會下載已簽章的完整內容，後續只套用需要變更的檔案。請預留下載時間。連線或驗證失敗時保留原安裝。遇到未辨識的修改請先備份，勿強行覆蓋。
- 舊版擴充袋或鞍袋使用者請先清空一般、重型貨格及背包擴充格並存檔。仍有 Deyvid 時，請確認伺服器也已移除，再依提示備份並移除。可選「稍後處理」。
- 本版不改變 V1 更新來源。ICARUS-Manager-Setup.exe 供線上更新使用，離線安裝請選檔名含 Offline 的版本。

[附件 SHA-256](https://github.com/coyotewolf/icarus-clientpack-updates-v2/blob/ec1139a54945c39b27ad3034f4eb4a61c4814dde/SHA256SUMS-v2.txt)

[獨立模組包 2.0.8](https://github.com/coyotewolf/icarus-clientpack-updates-v2/releases/tag/content-2026121805) · [先前的 2.0.x 更新檔案](https://github.com/coyotewolf/icarus-clientpack-updates-v2/tree/f50890209373dfad38b1923c390249fe5818ab0f)

## 管理器 2.0.14 與模組包 2.0.7

2.0.14 改為先確認再移除 Deyvid。容量可能縮小，請先清空一般貨格、重型貨格和背包擴充格，存檔並退出遊戲。

- 更新管理器後若偵測到管理器匯入的 Deyvid 原檔，請選「備份並移除」。精簡和完整模式都適用。備份保留在遊戲目錄下的 IcarusModBackupsV2/ClientUpdater。
- 選「稍後處理」或關閉提示會保留原檔。準備好後，再按「檢查更新」。自行放入或修改過的 PAK 請自行備份並移出。
- 若 2.0.13 已移除 Deyvid，原備份會保留，無需重裝。2.0.13 使用者如仍有未清空的貨格，請先關閉管理器，直接下載本版安裝器。

適用 ICARUS 3.1.2.161811，完整模組包仍為 2.0.7。請確認伺服器也已移除 Deyvid。換鞍前仍需清空貨格。

## 管理器 2.0.13 與模組包 2.0.7

更新前請先清空坐騎的普通、重型貨格和背包擴充格，存檔後退出遊戲。請與服主確認兩端都已移除 Deyvid，再放回物品。

- 移除 Deyvid 鞍具與背包的下載及匯入入口。管理器更新後，精簡和完整模式都會先備份再移除由管理器匯入且內容未變的原檔。備份保留在遊戲目錄下的 IcarusModBackupsV2/ClientUpdater。
- 自行放入或修改過的 PAK 會保留。請退出遊戲，備份並移出 mods 資料夾，避免兩端的格數不一致。
- 適用 ICARUS 3.1.2.161811。完整模組包維持 2.0.7。只下載完整模組 ZIP 的玩家請另行更新管理器。

本次未加入換鞍保護。換鞍前仍請清空貨格。

## 管理器 2.0.12 與模組包 2.0.7

適用 ICARUS 3.1.2.161811（Steam 27490282）。本次更新管理器內建的精簡模式，完整模組包維持 2.0.7。

- 修正精簡模式連到使用 ColorPouches v161784 原始合併包的伺服器時，硫化皮革背包顯示成碳釣竿、彩色袋和製作配方錯位的問題。
- 精簡模式直接使用該版本的物品、容器及配方順序，不需另行勾選。連入使用新版資料表的完整模組伺服器前，請先退出遊戲並切回完整模式。
- 已使用 2.0.10 或 2.0.11 精簡模式的玩家請先退出遊戲，按「檢查更新」或使用已啟用自動更新的 Steam 啟動。新版會核對並更換舊精簡資料表，保留完整模式備份與個人設定。無須另裝完整 ZIP。

Deyvid 仍為選配，不會自動安裝或移除。若兩端使用不同的鞍具與背包模組，格數可能不同。請先確認容量，再移動物品。

## 管理器 2.0.11 與模組包 2.0.7

適用 ICARUS 3.1.2.161811（Steam 27490282）。本次升級管理器，模組包維持 2.0.7。

- 首次安裝預設使用精簡模式，啟用 ColorPouches 和繁體中文，暫停 UE4SS。要使用 Lua 模組，可在安裝時取消勾選「使用精簡模組」，或在遊戲關閉時從總覽切回完整。
- 精簡模式不再需要 Deyvid。安裝或切換時不會下載、匯入或移除這個檔案。需要鞍具與背包調整時，仍可在完整模式的設定中手動匯入。
- 固定精簡版資料的打包順序，建置時驗證雜湊，避免切換時出現「內建 ColorPouches 驗證失敗」。

已安裝的玩家更新後保留目前模式與個人設定。請先退出遊戲，按「檢查更新」或透過已啟用自動更新的 Steam 啟動。若模組包仍早於 2.0.7，請先清空舊版擴充袋與鞍袋，備份後再升級模組包。

## 管理器 2.0.10 與模組包 2.0.7

適用 ICARUS 3.1.2.161811（Steam 27490282）。本次更新管理器，模組包維持 2.0.7。

- 修正已登記 2.0.4 時出現「更新順序不符」。管理器驗證遊戲版本、已登記版本與簽章，使用內建完整包升級，保留備份及回復功能。
- 完整／精簡開關在舊版模組包上可先檢查更新。更新完成後再點擊即可選擇模式。精簡模式仍需匯入 Deyvid 原檔。

從舊版切換收納模組前，建議先清空擴充袋及鞍袋，備份設定並退出遊戲。按「檢查更新」升級管理器，重新開啟後再按一次「檢查更新」並選「立即更新」，確認總覽顯示「已登記版本 2.0.7」。

## 管理器 2.0.9 與模組包 2.0.7

適用於 ICARUS 3.1.2.161811（Steam 27490282）。一般玩家請下載管理器的 ICARUS-Manager-Setup.exe，內含模組包 2.0.7。

**更新前請先清空舊版擴充袋和鞍袋，備份個人設定並關閉遊戲。** 已啟用自動更新的 V2 玩家可透過已連結的 Steam 啟動遊戲。管理器和模組包分別檢查，請在模組總覽核對已登記版本。

- 「啟動遊戲」下方新增完整與精簡模組開關。請在關閉遊戲後切換。切回完整模式會還原之前的選用設定。
- 精簡模式保留 ColorPouches、繁中和 Deyvid，暫停 UE4SS。Deyvid 需自行從[原作者頁面](https://www.nexusmods.com/icarus/mods/258)下載，依提示匯入原始 PAK 或 ZIP。管理器會驗證檔案，未內附該模組。
- ColorPouches 取代舊版重量、堆疊及收納袋模組。更新繁中翻譯，新增寵物與繁殖面板的繁中物種名稱。
- MiniMapa 預設不安裝，可在設定選用。舊版隨附的小地圖會移入備份，請留意開啟後的效能影響。
- 繁殖工具改用遊戲內 Lua 分段運算，移除原本的外部計算程式與 Node.js。保留玩家資料。
- 改善 Steam 與遊戲分置不同磁碟時的路徑偵測及手動選擇。

安裝程式已內含完整模組包，一般玩家只需下載 EXE。請先關閉遊戲並備份個人模組設定。若勾選 Steam 整合，安裝時會重新啟動 Steam。

- 已有 1.5.5 或更早的 V1 管理器時，手動執行 V2 安裝程式，選「安裝新版」移除舊版並接續安裝。
- 已移除舊版或首次使用時，選「一鍵安裝」。
- V1 不會自動升至 V2。V2 使用獨立更新來源和 RSA 公鑰，保留 Steam 啟動檢查、手動更新與失敗復原。

## 管理器 2.0.6 與模組包 2.0.5

QuickJoin 0.4.0 在專用伺服器歷史紀錄提供 Abaaba Server 0.1.0 和 Cook Server。兩台依序搜尋，可分別重試，並保留其他歷史紀錄。

## 管理器 2.0.5 與模組包 2.0.4

適用於 ICARUS Week 263（3.1.1.161784）。一般玩家下載 ICARUS-Manager-Setup.exe 即可，安裝程式已內含完整模組包。

- 透過管理器或已連結的 Steam 啟動時，檢查官方 data.pak。資料有變動才重建整合包與萊卡修正的 15 張資料表。保留官方新物品，套用減重 95%、堆疊 10 倍、背包、電梯、繁殖和地圖圖示設定。
- 加入深岩護甲五件裝備資料，更新 25 筆繁中內容。沿用正式版 2.0.2 的小地圖與快速加入。
- 重建時先解包比對再套用，備份位於遊戲目錄 IcarusModBackupsV2\ClientUpdater。遇到同名物品、資料結構衝突或本機 PAK 修改，請保留備份並檢查提示。
- 移除時把新安裝的檔案移入備份。早期本機 2.0.1 安裝紀錄增加移除相容檢查。

請先關閉遊戲。V2 玩家可在管理器檢查更新，管理器升級後再檢查一次模組包。若暫停自動更新，可手動執行新版安裝程式。多人伺服器也需要相容資料。動態重建僅涵蓋資料表，後續新版的翻譯、藍圖與 Lua 相容性仍需另行確認。

內含 repak，授權文件以 repakMIT、repakApache 資源內嵌。

## 2.0.2 更新紀錄

- 管理器與模組包皆為 2.0.2。公開版 2.0.0 可直接升級，無須安裝測試版 2.0.1。
- QuickJoin 0.3.4 在私人伺服器歷史頁自動查詢 Abaaba。找到時顯示原版伺服器列，查詢失敗可手動重試。模組不寫入 Steam 歷史與探勘存檔。
- 更新伺服器位址。介面遮蔽無法隱藏網路連線與遊戲日誌中的 IP。
- 安裝器手動選取含舊版模組紀錄的目錄時，會辨識舊版並顯示「安裝新版」。
- 管理器已是最新版時，按「檢查更新」也可確認立即更新模組包。

請先關閉遊戲。已連結 Steam 且啟用自動更新的 2.0.0 玩家可直接從 Steam 啟動。也可在管理器按「檢查更新」，完成管理器升級後再檢查一次模組包。若曾安裝同版號的本機測試版，請手動使用正式安裝程式。V1 不會自動升級到 V2。

## 2.0.0 更新紀錄

- 安裝器和管理器改用深色介面，新增更新紀錄。模組維護選單集中安裝、修復與移除操作。
- 加入 QuickJoin 0.3.2，沿用遊戲的歷史紀錄、加入與密碼流程。介面遮蔽不涵蓋網路連線或日誌。
- 調整大小地圖與方向條的標記距離、信標權限及相鄰信標判定。移除傳送點與營火標記，將圈外標記設定獨立成列。
- 若使用伺服器密碼記憶功能，密碼會以明文存於本機，請勿分享個人設定檔。

這是社群模組。多人遊戲請先確認伺服器相容性。更新清單使用 RSA 簽章，附件摘要見 [SHA256SUMS-v2.txt](SHA256SUMS-v2.txt)。
