```cs
namespace VerteX.Parsing
{
    public static class Parser
    {
        public static void Parse(List<Token> lineTokens)
```

Метод анализирует токены с помощью класса 
[Check](https://github.com/VerZsuT/VerteX/wiki/Parsing.Check) 
и вызывает один из методов парсинга, таких как:
* [ParseVariableSet](https://github.com/VerZsuT/VerteX/wiki/Parsing.Parser.ParseVariableSet)
* [ParseFunctionCall](https://github.com/VerZsuT/VerteX/wiki/Parsing.Parser.ParseFunctionCall)
* [ParseFunctionCreation](https://github.com/VerZsuT/VerteX/wiki/Parsing.Parser.ParseFunctionCreation)
* [ParseEndFunctionCreation](https://github.com/VerZsuT/VerteX/wiki/Parsing.Parser.ParseEndFunctionCreation)

***
**Ссылки:**
* [Token](https://github.com/VerZsuT/VerteX/wiki/Lexing.Token)
* [Parser](https://github.com/VerZsuT/VerteX/wiki/Parsing.Parser)