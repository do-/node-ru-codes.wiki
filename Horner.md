[`Horner`](https://github.com/do-/node-ru-codes/blob/main/lib/Horner.js) — класс-наследник [`Check`](https://github.com/do-/node-ru-codes/wiki/Check), вычисляющий контрольную сумму по [схеме Горнера](https://ru.wikipedia.org/wiki/%D0%A1%D1%85%D0%B5%D0%BC%D0%B0_%D0%93%D0%BE%D1%80%D0%BD%D0%B5%D1%80%D0%B0).

Применяется для [ОГРН](https://ru.wikipedia.org/wiki/%D0%9E%D1%81%D0%BD%D0%BE%D0%B2%D0%BD%D0%BE%D0%B9_%D0%B3%D0%BE%D1%81%D1%83%D0%B4%D0%B0%D1%80%D1%81%D1%82%D0%B2%D0%B5%D0%BD%D0%BD%D1%8B%D0%B9_%D1%80%D0%B5%D0%B3%D0%B8%D1%81%D1%82%D1%80%D0%B0%D1%86%D0%B8%D0%BE%D0%BD%D0%BD%D1%8B%D0%B9_%D0%BD%D0%BE%D0%BC%D0%B5%D1%80) и [ОГРНИП](https://ru.wikipedia.org/wiki/%D0%9E%D1%81%D0%BD%D0%BE%D0%B2%D0%BD%D0%BE%D0%B9_%D0%B3%D0%BE%D1%81%D1%83%D0%B4%D0%B0%D1%80%D1%81%D1%82%D0%B2%D0%B5%D0%BD%D0%BD%D1%8B%D0%B9_%D1%80%D0%B5%D0%B3%D0%B8%D1%81%D1%82%D1%80%D0%B0%D1%86%D0%B8%D0%BE%D0%BD%D0%BD%D1%8B%D0%B9_%D0%BD%D0%BE%D0%BC%D0%B5%D1%80_%D0%B8%D0%BD%D0%B4%D0%B8%D0%B2%D0%B8%D0%B4%D1%83%D0%B0%D0%BB%D1%8C%D0%BD%D0%BE%D0%B3%D0%BE_%D0%BF%D1%80%D0%B5%D0%B4%D0%BF%D1%80%D0%B8%D0%BD%D0%B8%D0%BC%D0%B0%D1%82%D0%B5%D0%BB%D1%8F).

Неочевидный факт: переводить таким способом строку в натуральное число (во всяком случае, средствами node v18.16.0 под Windows 10 на i7-11800H) получается на 9% быстрее, чем применять просто [parseInt()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/parseInt).

# Конструктор

```js
 const c = new Horner (totalLength, checkSumLength)
```
Смысл параметров такой же, как у одноимённых полей.

## Поля
|Имя|Описание|
|-|-|
|`coefficients`|Массив коэффициентов|
|`valueLength` | Количество цифр в коде за вычетом контрольной суммы |
|`checkSumLength` | Количество цифр в контрольной сумме|
|`totalLength`|Общее количество цифр в коде (`valueLength + checkSumLength`)|
|`modulus`|10 в степени `checkSumLength`|


# Методы
## `processDigit (pos, digit)`
Умножает накопленную сумму на 10 и прибавляет к ней `digit`.
