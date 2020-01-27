_Класс исключения парсинга токенов строки._

```cs
namespace VerteX.Parsing.ParseExceptions
{
    public class LineParsingException : Exception
    {
        public LineParsingException(int lineIndex)
```

Выбрасывается парсером если не удалось распознать действие с помощью класса [Check](https://github.com/VerZsuT/VerteX/wiki/Parsing.Check).

При создании исключения в консоль выводится `VerteX[ParsingError]: Не удалось распознать строку {lineIndex}.`

***
**Ссылки:**
* [ParseExceptions](https://github.com/VerZsuT/VerteX/wiki/Parsing.ParseExceptions)