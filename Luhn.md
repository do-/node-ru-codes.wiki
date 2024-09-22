[`Luhn`](https://github.com/do-/node-ru-codes/blob/main/lib/Luhn.js) — класс-наследник [`Check`](https://github.com/do-/node-ru-codes/wiki/Check), вычисляющий контрольную сумму по [алгоритму Луна](https://ru.wikipedia.org/wiki/%D0%90%D0%BB%D0%B3%D0%BE%D1%80%D0%B8%D1%82%D0%BC_%D0%9B%D1%83%D0%BD%D0%B0).

# Конструктор

```js
 const c = new Luhn (totalLength)
```

## Поля
|Имя|Описание|
|-|-|
|`totalLength`|Общее количество цифр в коде (`valueLength + checkSumLength`)|
|`checkSumLength` | Количество цифр в контрольной сумме: 1|
|`valueLength` | Количество цифр в коде за вычетом контрольной суммы |
|`modulus1`|10|
|`isToDouble`|Boolean-значение, указывающее, следует ли удваивать следующее слагаемое|

# Методы
## `processDigit (pos, digit)`
Прибавляет к накопленной сумме значение `digit`:
* удвоенное при `isToDouble`
* за вычетом `9` при превышении `9`
и переключает `isToDouble` на обратное значение.