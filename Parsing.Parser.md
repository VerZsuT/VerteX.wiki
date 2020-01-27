_Класс парсера._

```cs
namespace VerteX.Parsing
{
    public static class Parser
```

Parser получает на вход список токенов, анализирует его и вызывает методы у 
[CodeGenerator](https://github.com/VerZsuT/VerteX/wiki/Compiling.CodeGenerator) 
для генерации C# кода.

Поля и свойства:
* [parseMode](https://github.com/VerZsuT/VerteX/wiki/Parsing.Parser.parseMode)
* [lineIndex](https://github.com/VerZsuT/VerteX/wiki/Parsing.Parser.lineIndex)

Методы:
* [Parse](https://github.com/VerZsuT/VerteX/wiki/Parsing.Parser.Parse)
* [ParseFunctionCall](https://github.com/VerZsuT/VerteX/wiki/Parsing.Parser.ParseFunctionCall)
* [ParseVariableSet](https://github.com/VerZsuT/VerteX/wiki/Parsing.Parser.ParseVariableSet)
* [ParseFunctionCreation](https://github.com/VerZsuT/VerteX/wiki/Parsing.Parser.ParseFunctionCreation)
* [ParseEndFunctionCreation](https://github.com/VerZsuT/VerteX/wiki/Parsing.Parser.ParseEndFunctionCreation)
* [GetFunctionParameters](https://github.com/VerZsuT/VerteX/wiki/Parsing.Parser.GetFunctionParameters)
* [GetFunctionAttributes](https://github.com/VerZsuT/VerteX/wiki/Parsing.Parser.GetFunctionAttributes)

_Используется классом 
[Program](https://github.com/VerZsuT/VerteX/wiki/Program) 
для парсинга._

***
**Ссылки:**
* [Раздел Parsing](https://github.com/VerZsuT/VerteX/wiki/Раздел-Parsing)