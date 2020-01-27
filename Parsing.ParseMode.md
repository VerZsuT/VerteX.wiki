_Перечисление режимов работы парсера._

```cs
namespace VerteX.Parsing
{
    public enum ParseMode
```

Значения:
* _**Default**_ - обычный режим работы парсера (определение действия и вызов метода у CodeGenerator.**Main**).
* _**FunctionCreation**_ - режим создания функции (тоже определение действия, но вызов метода у CodeGenerator.**NewFunction**).

_Используется только парсером._

***
**Ссылки:**
* [Раздел Parsing](https://github.com/VerZsuT/VerteX/wiki/Раздел-Parsing)