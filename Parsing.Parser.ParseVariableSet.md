```cs
namespace VerteX.Parsing
{
    public static class Parser
    {
        private static void ParseVariableSet(List<Token> lineTokens)
```

Метод парсит токены присвоения переменной. А именно вызывает методы у
[CodeGenerator](https://github.com/VerZsuT/VerteX/wiki/Compiling.CodeGenerator)

***
**Ссылки:**
* [Token](https://github.com/VerZsuT/VerteX/wiki/Lexing.Token)
* [Parser](https://github.com/VerZsuT/VerteX/wiki/Parsing.Parser)
