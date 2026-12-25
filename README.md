# arabic-search

Arabic search that ignores hamza, vowel marks and spelling variants. **[Use it in your browser](https://osman1159ss-bot.github.io/search/)**

<p dir="rtl">مكتبة بحث للمطورين: تلقى «أَحْمَد» إذا كتبت «احمد»، وتحدد مكانها في النص الأصلي. <a href="https://osman1159ss-bot.github.io/search/">جرّبها في المتصفح</a>.</p>

Finds `أَحْمَد` when someone types `احمد`, and `مدرسة` when they type `مدرسه`. Match positions refer to the original text, so highlighting works. It also makes URL slugs that keep Arabic letters.

One JavaScript file with no dependencies. It works in Node and in browsers.

## In code

```js
const ArSearch = require('./arsearch.js');

ArSearch.search(books, 'احمد', { key: 'title' });  // [{ item, score, ranges }], best first
ArSearch.find('رحلة أَحْمَد', 'احمد');               // [[start, end]] in the original text
ArSearch.slug('مُقَدِّمة في React!');                // 'مقدمة-في-react'
ArSearch.sqlExpression('title', 'postgres');       // the same matching inside a query
```

In a page, load `arsearch.js` with a script tag and use `window.ArSearch`.

## On the command line

```sh
node arsearch.js "احمد" names.txt
node arsearch.js --slug "مقدمة في React" --latin
```

## Limits

- It doesn't know meanings or plurals: «كتاب» won't find «كتب». It doesn't fix typos either.
- Some different words become the same, such as «على» and «علي». A standalone hamza is kept, so «ماء» doesn't turn into «ما».
- It looks past ال، و، ب، ل، ك، ف at the start of a word with a simple rule and no dictionary, so the ranking is sometimes wrong. A search for «رقة» counts «ورقة» as a whole word.
- Only Arabic and Persian letter variants are matched. Letters special to Urdu and Kurdish are mostly left as they are.
- Two similar titles can get the same link, so add your own number to it. Latin links have no short vowels: «مدرسة» becomes `mdrsa`.
- The database expression doesn't convert the joined letters some PDFs produce, such as «ﻻ», or accents such as é. We tested it on PostgreSQL 16 and SQLite 3.33 to 3.55.

## Background

Public reports of this problem:

- https://meta.discourse.org/t/arabic-search-normalization-missing-support-for-hamza-variants-ya-kaf-forms-and-orthographic-equivalence/384253
- https://forum.obsidian.md/t/support-for-ignoring-arabic-diacritics-in-search/121962

## Tests

```sh
npm test
```

## License

[MIT](LICENSE)
