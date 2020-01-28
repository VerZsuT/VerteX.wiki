```cs
namespace VerteX.Parsing
{
    public static class Parser
    {
        private static void ParseEndFunctionCreation(List<Token> lineTokens)
```

Метод парсит токены окончания объявления функции. А именно вызывает методы у
[CodeGenerator](https://github.com/VerZsuT/VerteX/wiki/Compiling.CodeGenerator)

***
**Ссылки:**
* [Token](https://github.com/VerZsuT/VerteX/wiki/Lexing.Token)
* [Parser](https://github.com/VerZsuT/VerteX/wiki/Parsing.Parser)
