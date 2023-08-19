[ru-codes](https://github.com/do-/node-ru-codes) - один из модулей node.js для проверки корректности ввода ИНН, КПП, ОГРН[ИП] и СНИЛС.

Особенности:
* итог проверки представлен не результатом функции (который в случае успеха всегда `undefined`), а объектом Error с дополнительными полями;
* в реализации не используются ни регулярные выражения, ни текстовые операции с подстроками.

# Установка

```
npm install ru-codes
```

# Использование

```js
const {
    isINN10,
    isINN12,
    isKPP,
    isOGRN13,
    isOGRN15,
    isSNILS,
//  scalarProduct,
//  digit,
} = require ('ru-codes')

try {
  isSNILS (s)
}
catch (err) {
  switch (err.code) {
    case 'type':
      // err.type -- это typeof аргумента, оказавшийся не string
    case 'length':
      // err.tobe -- требуемая длина строки
      // err.asis -- реальная длина строки
    case 'char':
      // err.value -- символ не попавший в интервал '0'..'9'
      // err.pos -- позиция этого символа (от 0)
    case 'checksum': 
      // err.tobe -- контрольная сумма, вычисленная по основной части строки
      // err.asis -- значение контрольной суммы, прочитанное непосредственно из строки
      // err.phase -- для isINN12: номер контрольной суммы (1 или 2) 
    default:
      throw err
  }
}
```
# API
## Основные функции
### isINN10
### isINN12
### isKPP
### isOGRN13
### isOGRN15
### isSNILS

## Вспомогательные функции
### digit
### scalarProduct