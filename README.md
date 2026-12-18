<div align="center">

<a href="https://hexlet.io/?utm_source=github&utm_medium=link&utm_campaign=js-pairs-data">
    <picture>
        <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Hexlet/brand-assets/master/images/svg/hexlet_wordmark_white_rus.svg">
        <img src="https://raw.githubusercontent.com/Hexlet/brand-assets/master/images/svg/hexlet_wordmark_primary_rus.svg" alt="Хекслет" height="64">
    </picture>
</a>

# js-pairs-data

[![CI](https://github.com/hexlet-components/js-pairs-data/actions/workflows/nodeci.yml/badge.svg)](https://github.com/hexlet-components/js-pairs-data/actions/workflows/nodeci.yml)
[![Check](https://github.com/hexlet-components/js-pairs-data/actions/workflows/check.yml/badge.svg)](https://github.com/hexlet-components/js-pairs-data/actions/workflows/check.yml)

</div>

Проект создаёт и поддерживает команда [Хекслета](https://hexlet.io/?utm_source=github&utm_medium=link&utm_campaign=js-pairs-data), образовательного проекта.

## Зачем это нужно

Список, собранный из пар: каждый элемент это пара «значение и остаток списка». Библиотека нужна курсам, где списки строятся поверх [@hexlet/pairs](https://github.com/hexlet-components/js-pairs), а не берутся готовыми из языка.

На таком списке видно, откуда берутся `head` и `tail`, почему обход рекурсивен и во что обходится доступ к элементу по номеру.

## Install

```sh
npm install @hexlet/pairs-data
```

## Usage example

```javascript
import {
  l, isList, toString, cons, filter, head, tail
} from '@hexlet/pairs-data';

const numbers = l(3, 4, 5, 6, 7);
toString(numbers); // (3, 4, 5, 6, 7)

const first = head(numbers); // 3
const rest = tail(numbers);
toString(rest); // (4, 5, 6, 7)

isList(first); // false
isList(rest); // true

const newList = cons(8, rest);
toString(newList); // (8, 4, 5, 6, 7)

const filtered = filter((el) => el < 7, newList);
isList(filtered); // true
toString(filtered); // (4, 5, 6)
```

For more information, see the [Full Documentation](https://github.com/hexlet-components/js-pairs-data/tree/master/docs)
