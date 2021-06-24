# 期末作業講解＋應用展示
* ## 期末作業講解
要附上參考來源或標記自己原創  
美化會加分，難易度也會影響分數  
還要寫一份報告  
## 應用展示
到至頂公告的課程資源gitlab中找範例並clone到vs code，從dom-calculator開始  
# calculator2
```js
<!DOCTYPE html>
<html>
  <head>
    <meta charset="UTF-8">
    <style>
input { width:300px }      
    </style>
  </head>
  <body>
<script>
  function calculate() {
    var exp = document.getElementById('exp')
    var result = document.getElementById('result')
    result.innerText = eval(exp.value)
  }
</script>    
    <input id="exp" type="text" value="3*5+8"/>
     = <label id="result"></label><br/><br/>
    <button onclick="calculate()">計算</button>
  </body>
</html>
```