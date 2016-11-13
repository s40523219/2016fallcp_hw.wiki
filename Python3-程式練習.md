<h1>計算機運算</h1>
<pre>
<h2>算數平均值</h2>
total = 0.0
number1=float(input("Enter the first number: "))
total = total + number1
number2=float(input("Enter the second number: "))
total = total + number2
number3=float(input("Enter the third number: "))
total = total + number3
average = total / 3
print ("The average is " + str(average))
<h2>總成績運算</h2>
#起始分數為0
total = 0.0
#期中成績３０％
number1=float(input("Enter the midterm results: "))
total = total + number1 * 0.3
#期末成績３０％
number2=float(input("Enter the final grade: "))
total = total + number2 * 0.3
#平時成績４０％
number3=float(input("Enter the usual results: "))
total = total + number3 * 0.4
sum = total
print ("學期總成績 " + str(sum) + "分")
<h2>BMI指數</h2>
#起始指數為0
total = 0.0
#身高(公分)
number1=float(input("Enter your height(cm): "))
total = total + number1 / 100 * number1 / 100
#體重(公斤)
number2=float(input("Enter your weight(kg): "))
total = number2 / total
BMI = total
#BMI值取至小數點第一位
BMI = round(BMI,1)
print ("Your BMI is " + str(BMI))
</pre>