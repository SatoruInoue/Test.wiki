
| | | |
| -- | -- | -- |
| header| | WindowsElement|
| calculatorResult| | WindowsElement|
| Addition| | |
| | | |

| | |
| -- | -- |
| [[CalculatorSession]] | 親クラス|

# Addition

- session.FindElementByName("1").Click();
- Assert.AreEqual("8", GetCalculatorResultText());

# Division

- session.FindElementByAccessibilityId("num8Button").Click();
- Assert.AreEqual("8", GetCalculatorResultText());

# ClassInitialize

- Setup
- header = session.FindElementByAccessibilityId("Header");
- header.Text.Equals("標準", StringComparison.OrdinalIgnoreCase)
- session.FindElementByAccessibilityId("TogglePaneButton").Click();
- Thread.Sleep(TimeSpan.FromSeconds(1));
- var splitViewPane = session.FindElementByClassName("SplitViewPane");
- splitViewPane.FindElementByName("Standard Calculator").Click();
- Thread.Sleep(TimeSpan.FromSeconds(1));
- Assert.IsTrue(header.Text.Equals("Standard", StringComparison.OrdinalIgnoreCase));
- calculatorResult = session.FindElementByAccessibilityId("CalculatorResults");
- Assert.IsNotNull(calculatorResult);

