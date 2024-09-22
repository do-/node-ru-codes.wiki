[`BankCard`](https://github.com/do-/node-ru-codes/blob/main/lib/BankCard.js) — класс-наследник [Luhn](https://github.com/do-/node-ru-codes/wiki/Luhn) с фиксированной длиной кода (16) и методами, переопределёнными для поддержки формата `XXXX XXXX XXXX XXXX`.

# Конструктор

```js
 const c = new BankCard ()
```
Без параметров.


# Методы
### `verify (str)`
Если `str` — строка длины 19, то проверяет её на соответствие формату `XXXX XXXX XXXX XXXX` и если подходит, то дальше проверяет по унаследованному алгоритму за вычетом пробелов.

### `random (options)`
Генерирует строку цифр по унаследованному алгоритму и выдаёт либо её непосредственно, либо, если установлено `options.format`, то приведённой к формату `XXXX XXXX XXXX XXXX`.

