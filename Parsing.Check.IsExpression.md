_Проверяет соответствует ли список токенов шаблону **выражения**_.

```cs
namespace VerteX.Parsing
{
    public static class Check 
    {
        public static bool IsExpression(List<Token> tokens)
```

Возвращает _True_ если соответствует и _False_ если нет.