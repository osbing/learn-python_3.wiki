Welcome to the learn-python_3 wiki!

### learn-python wiki test!
#### 简单示例
```python
#!/usr/bin/env python3
# Python内置的Tkinter可以满足基本的GUI程序的要求，如果是非常复杂的GUI程序，建议用操作系统原生支持的语言和库来编写
# 导入Tkinter 包所有内容
from tkinter import *
import tkinter.messagebox as messagebox
class Application(Frame):
    def __init__(self, master=None):
        Frame.__init__(self, master)
        self.pack()
        self.createWidgets()
        
    def createWidgets(self):
        self.nameInput = Entry(self)
        self.nameInput.pack()
        self.alertButton = Button(self, text='Hello', command=self.hello)
        self.alertButton.pack()
	
    def hello(self):
        name = self.nameInput.get() or "world"
        messagebox.showinfo('Message', 'Hello, %s' % name)
        
# 实例化 Application
app = Application()
# 设置窗口标题:
app.master.title('Hello World')
# 主消息循环:
app.mainloop()
```
