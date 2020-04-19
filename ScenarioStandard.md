
| | | |
| -- | -- | -- |
| header| | WindowsElement|
| calculatorResult| | WindowsElement|
| Addition| | |
| Clear| | |
| GetCalculatorResultText | 表示は〇〇 です| string|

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

# Clear

- session.FindElementByName("クリア").Click();
- Assert.AreEqual("0", GetCalculatorResultText());

# GetCalculatorResultText

- return calculatorResult.Text.Replace("表示は ", string.Empty).Replace(" です", string.Empty).Trim();
