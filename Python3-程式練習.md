<h1>計算機運算</h1>
<h2>算數平均值</h2>
<table border="0" cellpadding="0" cellspacing="0"><tbody><tr><td class="gutter">
<div class="line number1 index0 alt2">1</div>
<div class="line number2 index1 alt1">2</div>
<div class="line number3 index2 alt2">3</div>
<div class="line number4 index3 alt1">4</div>
<div class="line number5 index4 alt2">5</div>
<div class="line number6 index5 alt1">6</div>
<div class="line number7 index6 alt2">7</div>
<div class="line number8 index7 alt1">8</div>
<div class="line number9 index8 alt2">9</div></td>
<td class="code"><div class="container">
<div class="line number1 index0 alt2">total = 0.0</div>
<div class="line number2 index1 alt1">number1=float(input("Enter the first number: "))</div>
<div class="line number3 index2 alt2">total = total + number1</div>
<div class="line number4 index3 alt1">number2=float(input("Enter the second number: "))</div>
<div class="line number5 index4 alt2">total = total + number2</div>
<div class="line number6 index5 alt1">number3=float(input("Enter the third number: "))</div>
<div class="line number7 index6 alt2">total = total + number3</div>
<div class="line number8 index7 alt1">average = total / 3</div>
<div class="line number9 index8 alt2">print ("The average is " + str(average))</div>
</td></tbody></table>
<h2>總成績運算</h2>
<table border="0" cellpadding="0" cellspacing="0"><tbody><tr><td class="gutter">
<div class="line number1 index0 alt2">1</div>
<div class="line number2 index1 alt1">2</div>
<div class="line number3 index2 alt2">3</div>
<div class="line number4 index3 alt1">4</div>
<div class="line number5 index4 alt2">5</div>
<div class="line number6 index5 alt1">6</div>
<div class="line number7 index6 alt2">7</div>
<div class="line number8 index7 alt1">8</div>
<div class="line number9 index8 alt2">9</div>
<div class="line number10 index9 alt1">10</div>
<div class="line number11 index10 alt2">11</div>
<div class="line number12 index11 alt1">12</div>
<div class="line number13 index12 alt2">13</div></td>
<td class="code"><div class="container">
<div class="line number1 index0 alt2">#起始分數為0</div>
<div class="line number2 index1 alt1">total = 0.0</div>
<div class="line number3 index2 alt2">#期中成績３０％</div>
<div class="line number4 index3 alt1">number1=float(input("Enter the midterm results: "))</div>
<div class="line number5 index4 alt2">total = total + number1 * 0.3</div>
<div class="line number6 index5 alt1">#期末成績３０％</div>
<div class="line number7 index6 alt2">number2=float(input("Enter the final grade: "))</div>
<div class="line number8 index7 alt1">total = total + number2 * 0.3</div>
<div class="line number9 index8 alt2">#平時成績４０％</div>
<div class="line number10 index9 alt1">number3=float(input("Enter the usual results: "))</div>
<div class="line number11 index10 alt2">total = total + number3 * 0.4</div>
<div class="line number12 index11 alt1">sum = total</div>
<div class="line number13 index12 alt2">print ("學期總成績 " + str(sum) + "分")</div>
</td></tbody></table>
<h2>BMI指數</h2>
<table border="0" cellpadding="0" cellspacing="0"><tbody><tr><td class="gutter">
<div class="line number1 index0 alt2">1</div>
<div class="line number2 index1 alt1">2</div>
<div class="line number3 index2 alt2">3</div>
<div class="line number4 index3 alt1">4</div>
<div class="line number5 index4 alt2">5</div>
<div class="line number6 index5 alt1">6</div>
<div class="line number7 index6 alt2">7</div>
<div class="line number8 index7 alt1">8</div>
<div class="line number9 index8 alt2">9</div>
<div class="line number10 index9 alt1">10</div>
<div class="line number11 index10 alt2">11</div>
<div class="line number12 index11 alt1">12</div></td>
<td class="code"><div class="container">
<div class="line number1 index0 alt2">#起始指數為0</div>
<div class="line number2 index1 alt1">total = 0.0</div>
<div class="line number3 index2 alt2">#身高(公分)</div>
<div class="line number4 index3 alt1">number1=float(input("Enter your height(cm): "))</div>
<div class="line number5 index4 alt2">total = total + number1 / 100 * number1 / 100</div>
<div class="line number6 index5 alt1">#體重(公斤)</div>
<div class="line number7 index6 alt2">number2=float(input("Enter your weight(kg): "))</div>
<div class="line number8 index7 alt1">total = number2 / total</div>
<div class="line number9 index8 alt2">BMI = total</div>
<div class="line number10 index9 alt1">#BMI值取至小數點第一位</div>
<div class="line number11 index10 alt2">BMI = round(BMI,1)</div>
<div class="line number12 index11 alt1">print ("Your BMI is " + str(BMI))</div>
</td></tbody></table>