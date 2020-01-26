_Проверяет соответствует ли список токенов шаблону **присвоения значения переменной**_.

```cs
namespace VerteX.Parsing
{
    public static class Check 
    {
        public static bool IsVaraiableSet(List<Token> lineTokens)
```

Возвращает _True_ если соответствует и _False_ если нет.