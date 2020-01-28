```cs
namespace VerteX.Parsing
{
    public static class Parser
    {
        public static void ParseFunctionCall(List<Token> lineTokens)
```

Метод парсит токены вызова функции. А именно добавляет код вызова функции в
[CodeGenerator](https://github.com/VerZsuT/VerteX/wiki/Compiling.CodeGenerator).[Main](https://github.com/VerZsuT/VerteX/wiki/Compiling.CodeGenerator.Main).

***
**Ссылки:**
* [Token](https://github.com/VerZsuT/VerteX/wiki/Lexing.Token)
* [Parser](https://github.com/VerZsuT/VerteX/wiki/Parsing.Parser)
