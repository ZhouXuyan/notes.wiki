# 一 安装

默认已有python环境和chrome浏览器

1、pip install selenium

2、下载与chrome版本相对应的webdriver

3、新建一个chromedriver文件夹，把下载的driver放入

4、将路径放入PATH

# 二 起飞

## 一、简单小例子

      from selenium import webdriver
      from selenium.webdriver.common.keys import Keys
      #Keys类提供键盘操作，如RETURN, F1, ALT

      driver=webdriver.Chrome()
      #创建谷歌浏览器的实例

      driver.get("http://www.python.org")
      #driver.get方法指向指定页面，webdriver在进行下一步操作之前，会等到这个页面全部加载完成（onload事件发生）

      elem = driver.find_element_by_name("q")
      #定位。
      elem.clear()
      elem.send_keys("pycon")
      elem.send_keys(Keys.RETURN)
      #清楚默认文本，输入，回车

      assert "No results found." not in driver.page_source
      #提交之可能会得到result，为了确保收到了result，做出如上声明

      driver.close()
      #退出。也可以用quit方法。quit方法将推出整个浏览器而不是一个tab。当然只有一个tab时，关闭该tab也就使浏览器关闭了。

## 二 selenium做测试

Selenium多用于做测试。但是Selenium本身不提供测试工具，我们用python的unitest模块。（第三方模块pytest也很棒）
      class PythonOrgSearch(unittest.TestCase):
测试用例继承自unittest.TestCase

      def setUp(self):
初始化的方法，在所有你将会在测试用例中实现的方法之前调用
在这里我们初始化一个webdriver的实例

      def test_search_in_python_org(self):
这是一个测试用例方法。这个测试用例方法的命名应用‘test_’开头

      def tearDown(self):
在所有方法调用完毕后调用该方法，用于做一些清理操作。

例子：

      import unittest
      from selenium import webdriver
      from selenium.webdriver.common.keys import Keys

      class PythonOrgSearch(unittest.TestCase):

          def setUp(self):
              self.driver = webdriver.Chrome()

          def test_search_in_python_org(self):
              driver = self.driver
              driver.get("http://www.python.org")
              self.assertIn("Python", driver.title)
              elem = driver.find_element_by_name("q")
              elem.send_keys("pycon")
              elem.send_keys(Keys.RETURN)
              assert "No results found." not in driver.page_source


          def tearDown(self):
              self.driver.close()

      if __name__ == "__main__":
          unittest.main()

# 三 基本的调用方法