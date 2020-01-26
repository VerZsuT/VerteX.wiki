_Проверяет соответствует ли список токенов шаблону **имеет параметры**_.

```cs
namespace VerteX.Parsing
{
    public static class Check 
    {
        public static bool IsHaveParams(List<Token> lineTokens)
```

Возвращает _True_ если соответствует и _False_ если нет.