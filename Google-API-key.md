# 專案設定

由於有使用到 Google Map，需要加入 API Key 才能使用。

1. 請在專案資料夾底下 `app\src\debug\res\values` 新增 `google_maps_api.xml`  
   加入下列內容：

   ```xml
       <resources>  
           <string name="google_maps_key" translatable="false" templateMergeStrategy="preserve">  
               google_key_here  
           </string>  
       </resources>  
   ```   
   請將`google_key_here`取代成你拿到key，它應該是AIza開頭的字串

2. 設定完後，應該就能使用。  
   聽說要實體機才能測試，試試看！！