# NPrompt
## Introduction
NPrompt, a product inspired by innovative Python libraries like [Qprompt](https://github.com/jeffrimko/Qprompt "Qprompt Github"), brings simplicity to C# CLI interactions. It provides an efficient solution for creating dynamic CLI prompts and handling user input. Key features of NPrompt include:
* Straightforward multi-entry menus
* Type-specific prompts (integer, float, string)
* Support for optional default values
* Integration with script command-line arguments for automation

## System Requirements
NPrompt is crafted using .NET 7.0, ensuring a seamless experience across platforms.

## Usage
Start by importing NPrompt into your C# Project
```csharp
using NachoPrompt
```
You can prompt the user for various input types
```csharp
bool a = NPrompt.AskYesNo();
int b = NPrompt.AskInt();
float c = NPrompt.AskFloat();
string d = NPrompt.AskString();
string e = NPrompt.AskPass();
```
All prompts requiring user input will start with [?]
```csharp
int i = NPrompt.AskInt();
# [?] Enter an integer:
```
The default prompt message can be changed
```csharp
string name = NPrompt.AskString("Enter your name");
# [?] Enter your name:
```
An optional default value can be supplied
```csharp
NPrompt.AskFloat("Enter your age", def: "5.5")
# [?] Enter your age [5.5]:
```
Robot problem? Try using a captcha
```csharp
NPrompt.AskCaptcha();
# [?] Enter the captcha [hAE5hb]:

NPrompt.AskCaptcha(length: 4);
# [?] Enter the captcha [uyJd]
```

Menus are easy to make
```csharp
var Menu = new NPrompt.Menu();
Menu.Add("p", "Previous");
Menu.Add("n", "Next");
Menu.Add("q", "Quit");
string choice = Menu.Show();
# -- MENU --
#    (p) Previous
#    (n) Next
#    (q) Quit
# [?] Enter menu selection:
```

Your menus can do cool stuff by registering functions
```csharp
public static void Thing1()
{
	NPrompt.Echo("Foo");
	NPrompt.Pause();
	MainMenu();
}

public static void Thing2()
{
	NPrompt.Echo("Bar");
	NPrompt.Pause();
	MainMenu();
}

public static void MainMenu()
{
	var menu = NPrompt.Menu("Main Menu");
	menu.Add("1", "Thing 1", Thing1);
	menu.Add("2", "Thing 2", Thing2);
}

public static void Main()
{
	MainMenu();
}
```

If you just need a quick menu to call functions
```csharp
new NPrompt.Menu(func1, func2, func3, func4).Show();
```


Some print like functions
```csharp
NPrompt.Echo("foo");
# foo

NPrompt.Alert("bar");
# [!] bar

NPrompt.Warn("baz");
# [WARNING] baz

NPrompt.Error("qux");
# [ERROR] qux

NPrompt.Error("ugh");
# [FATAL] ugh
```

Additional convenience functions
```csharp
NPrompt.Pause()
# Waits for user input before continuing

NPrompt.HorizontalRule(10);
# ----------

NPrompt.Wrap("Hello World!", 10);
# ----------
# Hello Worl
# d!
# ----------
```