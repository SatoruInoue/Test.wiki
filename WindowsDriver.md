| API | 属性| 例|
| -- | -- | -- |
| FindElementByName| Name| Calculator|
| | | |
| | | |
| | | |

# 要素の操作
- WindowsElement comboBox = windowsDriver.findElementByName("コンボボックス");
- comboBox.click(); // コンボボックスをクリックしてドロップダウンを表示
- WindowsElement item = windowsDriver.findElementByName("アイテム");
- item.click(); // 選択したいアイテムをクリック

# 
- WindowsElement comboBox = windowsDriver.findElementByName("コンボボックス");
- comboBox.Text
- comboBox.Displayed
 

# 要素の作成
- WindowsElement comboBox = windowsDriver.findElementByName("コンボボックス");
- comboBox.click(); // コンボボックスをクリックしてドロップダウンを表示
- WindowsElement item = windowsDriver.findElementByName("アイテム");
- windowsDriver.getMouse().click(item.getCoordinates()); // 選択したいアイテムの座標をクリック
