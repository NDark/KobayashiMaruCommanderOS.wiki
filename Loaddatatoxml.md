[[Script]]
XML

h1. 讀取資料的切換器 : LoadDataToXML

h2. 在讀取資料時，為了顧及各種不同的讀取方式，

# 使用外部資料時切換 m_UseExternalData 為 true
## 此時讀取就會用全檔路徑(包含副檔名)
## 其中路徑為 執行檔下的Data/
# 不使用外部資料時，讀檔時就會去掉副檔名，讀取資源路徑內的資料。
# LoadToXML() 讀到XML節點
# LoadToString() 讀出字串內容