[ru-codes](https://github.com/do-/node-ru-codes) - один из модулей node.js для проверки корректности ввода ИНН, КПП, ОГРН[ИП] и СНИЛС.

# Установка

```
npm install ru-codes
```

# Использование

```js
const {
    isSNILS,
    isINN10,
    isINN12,
    isOGRN13,
    isOGRN15,
    isKPP,
//  scalarProduct,
//  digit,
} = require ('ru-codes')

try {
  isSNILS (s)
}
catch (err) {
  switch (err.code) {
    case 'type':
    case 'length':
    case 'char':
    case 'checksum': 
    default:
      throw err
  }
}
```