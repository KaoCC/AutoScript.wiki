EXCEL解析程式使用方法懶人一句話：先安裝python，下載本程式，點click_me_first，放入target，再點main。


<<<<<<<安裝指南>>>>>>>

壹、前提環境準備：Python安裝(MAC預設已有)
* 進入Python官網下載：https://www.python.org/
* 找頁籤【Downloads】/【Windows】
* 選latest python "3" 以後的版本（3.6.5、3.7.0等等皆可)
* 選【Windows "X86-64" executable installer】下載
* （註：若下載完無法安裝，可能本身電腦版本為32位元，請選【Download Windows x86 executable installer】)。
* 下載後，執行時把「Add python to environment variable」打勾

貳、前提環境準備：下載EXCEL解析程式
* 進入GitHub官網，設計者KaoCC的AutoScript頁面，找頁籤【release】的Latest release（最新版本) （註v4.3以後皆可)：https://github.com/KaoCC/AutoScript/releases
* 點【Assets】/下載【Source code(zip) 】
* 解壓縮

參、前提環境準備：執行click_me_first
* 點選《程式》資料夾中之【click_me_first.py】
* 執行，會自動下載其他尚未具備之套件

-----------------------------------以上皆完成，即可程式操作-------------------------------------------


<<<<<<<用法>>>>>>>

壹、整理需要分析的EXCEL表（target）
* 整理需要分析的EXCEL檔，並刪除不必要的表格：標題列與註釋列
* 檔名取為target（xlsx或xls皆可判讀），複製於《程式》資料夾中

* 註：excel格式檔案要求：
1、不能有密碼。
2、檔名為target。
3、不能有標頭與註釋列


貳、執行main
* 點選【main.py】
* 畫面出現cmd黑畫面，欲判讀出現訊息的意義，詳情請見頁籤【Wiki】《EXCEL腳本輸出訊息意義》：https://github.com/KaoCC/AutoScript/wiki/Excel%E8%85%B3%E6%9C%AC%E8%BC%B8%E5%87%BA%E8%A8%8A%E6%81%AF%E6%84%8F%E7%BE%A9
* 依cmd建議內容修正target，並重複點選【main.py】執行到畫面無警示訊息

----------------------------------------------END--------------------------------------------------
