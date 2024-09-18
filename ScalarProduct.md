`ScalarProduct` — класс-наследник [`Check`](https://github.com/do-/node-ru-codes/wiki/Check), вычисляющий контрольную сумму как [скалярное произведение](https://ru.wikipedia.org/wiki/%D0%A1%D0%BA%D0%B0%D0%BB%D1%8F%D1%80%D0%BD%D0%BE%D0%B5_%D0%BF%D1%80%D0%BE%D0%B8%D0%B7%D0%B2%D0%B5%D0%B4%D0%B5%D0%BD%D0%B8%D0%B5) заданной последовательности цифр на фиксированный набор коэффициентов.

Применяется для ИНН и СНИЛС.

# Конструктор

```js
 const c = new ScalarProduct (coefficients, checkSumLength)
```
Смысл параметров такой же, как у одноимённых полей.

## Поля
|Имя|Описание|
|-|-|
|`coefficients`|Массив коэффициентов|
|`valueLength` | Длина массива коэффициентов |
|`checkSumLength` | Количество цифр в контрольной сумме|
|`totalLength`|Общее количество цифр в коде (`valueLength + checkSumLength`)|
|`modulus`|10 в степени `checkSumLength`|


# Методы
## `processDigit (pos, digit)`
Прибавляет к вычисляемой сумме произведение `digit` на коэффициент с индексом `pos`.

