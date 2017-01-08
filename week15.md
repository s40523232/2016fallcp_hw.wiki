學習程式語言:python

<pre class="brush: python">
~script type="text/python3"@
from browser import document
from browser import alert

def get_input(ev):
    the_input= input("請輸入")
    alert("輸入為:"+str(the_input))

先定義一個input事件

input事件為 "請輸入"

之後會產生"輸入為(你輸入的字串)"


document['ch01'].bind('click',get_input)
~/script@
~button id="ch01">取輸入後, 列印出來~/button@
</pre>