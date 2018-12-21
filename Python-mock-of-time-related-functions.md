#   Python mock of time related functions

##  緣由

在寫Python 程式的時候  
我們很常會使用到與日期時間相關的methods  
例如 `datetime.now()` 或是 `time.time()` ...等

但在寫這些方法的 __Unit test__ 時  
為了要確保每次執行都能得到預期的結果
這時就會需要 Mock 來協助我們   

##  要被測試的 function

我們寫一個 `get_offline_time()` 的 function
它會回傳現在時間的15分鐘前給呼叫端

**utility.py**
``` python
from datetime import datetime, timedelta


def get_offline_time() -> datetime:
    return datetime.now() - timedelta(minutes=15)
```

##  測試程式 1.0

我們將 `datetime.now()` 給 mock 起來  
確保它不會被真實的時間給影響  
每次的回傳結果都會是 `datetime(2018, 1, 1, 10, 15)`

**test_utility.py**
``` python
class TestUtility(unittest.TestCase):
    @mock.patch.object(utility.datetime, 'now')
    def test_device_is_online(self, mock_now):
        mock_now.return_value = datetime(2018, 1, 1, 10, 15)
        expect = datetime(2018, 1, 1, 10, 0, 0)
        
        actual = utility.get_offline_time()
        
        self.assertEqual(expect, actual)
```

**Test Result**

```
**TypeError: can't set attributes of built-in/extension type 'datetime.datetime'**
```

由於 python 目前不支援 bulit-in function 的 mock  
所以執行測試時會跳出錯誤訊息  


##  測試程式 1.1

為了解決上述的問題  
我們可以將 mock 的對象由原本的 method (`now()`) 變成 class (`datetime`)  
然後再去設定我們 mock 出的 `datetime` 有一個 `now()`的 method  
這時測試程式就能成功執行了

``` python
class TestUtility(unittest.TestCase):
    @mock.patch.object(utility, 'datetime')
    def test_device_is_online(self, mock_datetime):
        mock_datetime.now.return_value = datetime(2018, 1, 1, 10, 15)
        expect = datetime(2018, 1, 1, 10, 0, 0)
        
        actual = utility.get_offline_time()
        
        self.assertEqual(expect, actual)
```