Welcome to the TestTeeChart wiki!

# TeeChart Pro v5 的调用方法
网上找到的教程很多写的有错误，重新写一个VS 2017中的教程。

## 添加Teechart控件
### VS 2017中增加TypeLib的方法
- 不在 Class View 中， 改为从菜单 Project -> Add New Item... 中添加。然后选择 MFC Class From TypeLib.

![1536233519038](C:\Users\DelyE\AppData\Local\Temp\1536233519038.png)



- 在 `Add Class From Typelib Wizard` 对话框中的 `Available type libraries` 选择 `TeeChart Pro Active Control v5<1.0>` , `Interface` 选择 `ISeries`.

![1536233910279](C:\Users\DelyE\AppData\Local\Temp\1536233910279.png)

- 再次选择 `Add New Item...`，这次选择 `MFC Class Active Control`。

![1536234462908](C:\Users\DelyE\AppData\Local\Temp\1536234462908.png)

- `Interface` 中选择 `ITChart`生成类。