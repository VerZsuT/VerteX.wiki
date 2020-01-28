```cs
namespace VerteX.Parsing
{
    public static class Parser
    {
        private static List<string> GetFunctionParameters(List<Token> lineTokens)
```

Метод возвращает список имён параметров объявляемой функции.

_Вызывается в
[ParseFunctionCreation](https://github.com/VerZsuT/VerteX/wiki/Parsing.Parser.ParseFunctionCreation)
._

***
**Ссылки:**
* [Token](https://github.com/VerZsuT/VerteX/wiki/Lexing.Token)
* [Parser](https://github.com/VerZsuT/VerteX/wiki/Parsing.Parser)