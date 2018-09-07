
任何下列形式的檔案名稱：Y_X_out，皆表示excel檔案中以Y為列索引(row index)對以X為行索引(column index)之輸出結果。

又，任何列跟行的索引值都是由同一資料夾下的同名文字檔控制索引內容。

以law_level_out為例，law法條是row index, level職級是column index，固可搜尋law_row.txt以及level_col.txt來修改索引內容。

在法條law中，0、-1、-2、-3是對於法條的判讀註記，其中

- 0 表示在檢查「其他」欄填入的法條中，該法條判讀為「其他法」
- -1 表示任何形式的錯誤
- -2 表示該項為國家機密
- -3 是保留項暫時不使用 (可以在law_row.txt中移除)。