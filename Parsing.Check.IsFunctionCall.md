_Проверяет соответствует ли список токенов шаблону **вызова функции**_.

```cs
namespace VerteX.Parsing
{
    public static class Check 
    {
        public static bool IsFunctionCall(List<Token> lineTokens)
```

Возвращает _True_ если соответствует и _False_ если нет.

***
**Cсылки:**
* [Check](https://github.com/VerZsuT/VerteX/wiki/Parsing.Check)
* [Token](https://github.com/VerZsuT/VerteX/wiki/Lexing.Token)