[`ScalarProduct`](https://github.com/do-/node-ru-codes/blob/main/lib/ScalarProduct.js) — класс-наследник [`Check`](https://github.com/do-/node-ru-codes/wiki/Check), вычисляющий контрольную сумму как [скалярное произведение](https://ru.wikipedia.org/wiki/%D0%A1%D0%BA%D0%B0%D0%BB%D1%8F%D1%80%D0%BD%D0%BE%D0%B5_%D0%BF%D1%80%D0%BE%D0%B8%D0%B7%D0%B2%D0%B5%D0%B4%D0%B5%D0%BD%D0%B8%D0%B5) заданной последовательности цифр на фиксированный набор коэффициентов.

Применяется для [ИНН](https://ru.wikipedia.org/wiki/%D0%98%D0%B4%D0%B5%D0%BD%D1%82%D0%B8%D1%84%D0%B8%D0%BA%D0%B0%D1%86%D0%B8%D0%BE%D0%BD%D0%BD%D1%8B%D0%B9_%D0%BD%D0%BE%D0%BC%D0%B5%D1%80_%D0%BD%D0%B0%D0%BB%D0%BE%D0%B3%D0%BE%D0%BF%D0%BB%D0%B0%D1%82%D0%B5%D0%BB%D1%8C%D1%89%D0%B8%D0%BA%D0%B0) и [СНИЛС](https://ru.wikipedia.org/wiki/%D0%A1%D1%82%D1%80%D0%B0%D1%85%D0%BE%D0%B2%D0%BE%D0%B9_%D0%BD%D0%BE%D0%BC%D0%B5%D1%80_%D0%B8%D0%BD%D0%B4%D0%B8%D0%B2%D0%B8%D0%B4%D1%83%D0%B0%D0%BB%D1%8C%D0%BD%D0%BE%D0%B3%D0%BE_%D0%BB%D0%B8%D1%86%D0%B5%D0%B2%D0%BE%D0%B3%D0%BE_%D1%81%D1%87%D1%91%D1%82%D0%B0).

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
|`modulus1`|знаменатель для первого деления с остатком: `modulus2 + 1` (то есть `11` для односимвольного контрольного числа)|
|`modulus2`|знаменатель для окончательного деления с остатком: для `checkSumLength >=1 ` — 10 в степени `checkSumLength` (то есть `10` для односимвольного контрольного числа)|

# Методы
## `processDigit (pos, digit)`
Прибавляет к вычисляемой сумме произведение `digit` на коэффициент с индексом `pos`.

