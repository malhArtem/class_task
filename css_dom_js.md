# Практикум:

# Тема 1. Загрузка скриптов

## Теория

Браузер получает HTML как текст и разбирает его **сверху вниз, последовательно**. Когда парсер встречает `<script src="...">` **без атрибутов**, он останавливается: скачивает файл, выполняет его, и только потом продолжает разбор разметки. Значит, если такой скрипт стоит в `<head>`, в момент его выполнения `<body>` ещё не разобран — элементов страницы в DOM нет, `document.querySelector('#box')` вернёт `null`. Это самая частая ошибка новичка: «элемент не найден», хотя в HTML он есть.

Есть три атрибута, которые меняют это поведение. **`defer`** — скрипт скачивается параллельно с разбором HTML, но выполняется только **после** того, как весь HTML разобран, и **в порядке появления в документе**. **`async`** — тоже скачивается параллельно, но выполняется сразу, как только скачался; порядок между несколькими async-скриптами не гарантирован, и они могут прервать разбор. **`type="module"`** по умолчанию ведёт себя как `defer`, но дополнительно даёт свой scope (переменные не попадают в `window`) и поддержку `import`/`export`.

Помимо атрибутов есть два события жизненного цикла. **`DOMContentLoaded`** на `document` срабатывает, когда HTML разобран и DOM готов (картинки и шрифты могут ещё грузиться). **`load`** на `window` ждёт вообще всего, включая картинки, и в обычной работе не нужен.

Правило по умолчанию: `defer` или `type="module"` в `<head>`. Страница не тормозит, скрипт видит весь DOM, порядок сохранён.

## Задание 1.1. Порядок выполнения

**Файлы, которые нужно создать в папке `js-practice`:**

`index.html`:
```html
<!DOCTYPE html>
<html lang="ru">
<head>
  <meta charset="UTF-8">
  <title>Задание 1.1</title>
  <script src="a.js" defer></script>
  <script src="b.js" defer></script>
  <script src="c.js"></script>
</head>
<body>
  <h1 id="title">Привет</h1>
  <script src="d.js"></script>
</body>
</html>
```

`a.js`, `b.js`, `c.js`, `d.js` — четыре файла в той же папке, в каждом одна строка:
```js
// a.js (аналогично для b, c, d — с соответствующей буквой)
console.log('a:', document.querySelector('#title'));
```

**Что сделать:**
1. Откройте `index.html` в браузере, откройте DevTools → Console. Запишите в блокнот порядок, в котором появились строки `a:`, `b:`, `c:`, `d:`.
2. Запишите, в каких из четырёх строк вместо элемента вывелось `null`. Объясните себе, почему именно в этих.
3. Переделайте `index.html` так, чтобы **все четыре** скрипта видели `#title` и выполнялись в порядке `a → b → c → d`. Файлы `.js` не трогайте.

**Как проверить:** в консоли буквы идут не по алфавиту; `null` — не во всех строках. После правки в п.3 — все четыре видят элемент, порядок алфавитный.

## Задание 1.2. `DOMContentLoaded` вместо атрибута

**Файлы:** `index.html` и `app.js`.

`index.html`:
```html
<!DOCTYPE html>
<html lang="ru">
<head>
  <meta charset="UTF-8">
  <title>Задание 1.2</title>
  <script src="app.js"></script>
</head>
<body>
  <div id="box">Контент</div>
</body>
</html>
```

`app.js`:
```js
console.log('body:', document.body);
```

**Что сделать:**
1. Откройте страницу. Что в консоли вместо `<body>`? Объясните, почему.
2. Оберните `console.log` в `document.addEventListener('DOMContentLoaded', () => { ... })`. Откройте снова. Что изменилось?
3. Уберите обёртку, но добавьте в `index.html` атрибут `defer` на `<script>`. Работает ли без `DOMContentLoaded`?

**Как проверить:** п.1 — `null`; п.2 и п.3 — `<body>…</body>`.

---

# Тема 2. DOM-дерево

## Теория

HTML — это текст, но JS с текстом напрямую не работает. Браузер разбирает HTML и строит из него **дерево объектов** — DOM (Document Object Model). Каждый тег становится **узлом-элементом** (у него есть имя тега, атрибуты), а текстовое содержимое тега — **текстовым узлом**.

Ключевой момент, который ломает новичков: **пробелы и переводы строк между тегами — это тоже текстовые узлы**. Если HTML написан с отступами:
```html
<ul>
  <li>Хлеб</li>
  <li>Молоко</li>
</ul>
```
то у `<ul>` на самом деле **пять** детей: текстовый узел с `"\n  "` до первого `<li>`, сам `<li>Хлеб</li>`, снова текстовый узел, `<li>Молоко</li>`, и текстовый узел с `"\n"` в конце.

Поэтому у любого элемента есть два набора свойств. **`childNodes`** возвращает **все** узлы (включая текстовые), **`children`** — только элементы. **`firstChild`** может быть пробелом, **`firstElementChild`** — всегда тег. То же с `nextSibling` / `nextElementSibling`, `parentNode` / `parentElement`.

Правило: везде, где в названии есть **`Element`**, — только теги. Без него — могут подсунуть пробелы. В работе почти всегда нужны варианты с `Element`.

Второе различие — **живые и статические коллекции**. `querySelectorAll` возвращает **снимок**: список фиксируется в момент вызова и не меняется, если потом добавить элементы. `getElementsByClassName` возвращает **живую** коллекцию: она автоматически обновляется при изменениях DOM. Живая удобна, когда нужно «следить», но опасна в циклах, где вы меняете DOM: коллекция «поедет», и вы пропустите элементы. По умолчанию — `querySelectorAll`.

`NodeList` от `querySelectorAll` — **не массив**. Есть `forEach`, но нет `map`/`filter`. Чтобы получить массив, разверните: `[...list]`.

## Задание 2.1. Элементы vs узлы

**Файлы:** `index.html` и `app.js`.

`index.html`:
```html
<!DOCTYPE html>
<html lang="ru">
<head>
  <meta charset="UTF-8">
  <title>Задание 2.1</title>
  <script src="app.js" defer></script>
</head>
<body>
  <div id="box">
    <p class="item">Первый</p>
    <p class="item">Второй</p>
    <p class="item">Третий</p>
  </div>
</body>
</html>
```

`app.js`:
```js
const box = document.querySelector('#box');

console.log('childNodes.length:', box.childNodes.length);
console.log('children.length:', box.children.length);
console.log('firstChild.nodeType:', box.firstChild.nodeType);
console.log('firstElementChild.textContent:', box.firstElementChild.textContent);
console.log('children[0].nextSibling.nodeType:', box.children[0].nextSibling.nodeType);
console.log('children[0].nextElementSibling.textContent:', box.children[0].nextElementSibling.textContent);
```

**Что сделать:**
1. **До запуска** предскажите в блокноте все шесть значений. Потом откройте страницу и сверьте.
2. Объясните себе каждое расхождение: почему `childNodes.length` больше `children.length`, почему `nextSibling.nodeType` — не то же самое, что `nextElementSibling`.
3. Добавьте в конец `app.js` одну строку, которая выводит массив текстов всех `p.item` через `[...box.children].map(...)`.

**Как проверить:** `childNodes.length` = 7 (3 текста-отступа + 3 `<p>` + текст после последнего `<p>`), `children.length` = 3. `nodeType` текста = 3, элемента = 1.

## Задание 2.2. Живая vs статическая коллекция

**Файлы:** `index.html` и `app.js`.

`index.html`:
```html
<!DOCTYPE html>
<html lang="ru">
<head>
  <meta charset="UTF-8">
  <title>Задание 2.2</title>
  <script src="app.js" defer></script>
</head>
<body>
  <div id="box">
    <p class="item">Первый</p>
    <p class="item">Второй</p>
  </div>
</body>
</html>
```

`app.js`:
```js
const box = document.querySelector('#box');
const live = document.getElementsByClassName('item'); // живая
const stat = document.querySelectorAll('.item');       // снимок

console.log('до:', live.length, stat.length);

const p = document.createElement('p');
p.className = 'item';
p.textContent = 'Третий';
box.append(p);

console.log('после:', live.length, stat.length);
```

**Что сделать:**
1. Откройте страницу. Сверьте числа до и после. Объясните, почему `live` и `stat` ведут себя по-разному.
2. **Опасный цикл:** напишите `for (let i = 0; i < live.length; i++) live[i].remove();` и выполните в консоли. Сколько `p` осталось в `#box`? Почему не ноль?
3. Перепишите цикл безопасно: `[...live].forEach(el => el.remove())`. Проверьте, что удалились все.

**Как проверить:** п.1 — `live` вырос на 1, `stat` — нет. П.2 — остался один `<p>` (элементы «сдвигаются»). П.3 — ноль.

---

# Тема 3. Поиск и изменение элементов

## Теория

Когда элемент найден, нужно прочитать или изменить его содержимое. Есть три похожих свойства, и выбор между ними — вопрос и безопасности, и скорости.

**`textContent`** читает и пишет **только текст**: теги игнорируются, а при записи строка воспринимается как текст, даже если содержит `<` и `>`. Это безопасно: пользовательский ввод не станет разметкой. **`innerHTML`** читает и пишет **HTML**: при записи браузер парсит строку как разметку, создаёт новые элементы, выполняет инлайн-обработчики (например, `<img src=x onerror=alert(1)>` сработает). Поэтому `innerHTML` с пользовательскими данными — это XSS-дыра. **`innerText`** похож на `textContent`, но учитывает CSS (не возвращает скрытый текст) и **медленнее** — на практике почти не нужен.

Второе различие — **атрибут и свойство**. `el.getAttribute('value')` читает то, что было в HTML-разметке, и это значение **не меняется**, когда пользователь вводит текст. `el.value` — **текущее** состояние поля. Для форм (`input`, `select`, `checkbox`) работайте со свойствами (`value`, `checked`), для остальных данных — с атрибутами или свойствами-отражениями (`el.href`, `el.src`).

Для передачи данных от HTML к JS есть **`data-*`-атрибуты** и коллекция **`dataset`**. `<li data-id="42">` → `li.dataset.id` вернёт `"42"` (camelCase, всегда строка). Это стандартный способ связать разметку и логику.

Создание и вставка: `document.createElement('li')` создаёт элемент в памяти; `parent.append(el)` вставляет его в конец (принимает и узлы, и строки, и несколько сразу). Если нужно вставить много элементов, используйте **`DocumentFragment`** — невидимый контейнер: складываете туда детей, потом вставляете одним `append`. Это одна операция с DOM вместо N, и, соответственно, один пересчёт layout вместо N.

## Задание 3.1. `textContent` vs `innerHTML`

**Файлы:** `index.html` и `app.js`.

`index.html`:
```html
<!DOCTYPE html>
<html lang="ru">
<head>
  <meta charset="UTF-8">
  <title>Задание 3.1</title>
  <script src="app.js" defer></script>
</head>
<body>
  <input id="input" value="<img src=x onerror=alert('XSS')>">
  <button id="safe">Безопасно</button>
  <button id="unsafe">Небезопасно</button>
  <div id="out"></div>
</body>
</html>
```

`app.js`:
```js
document.querySelector('#safe').addEventListener('click', () => {
  const v = document.querySelector('#input').value;
  document.querySelector('#out').textContent = v;
});

document.querySelector('#unsafe').addEventListener('click', () => {
  const v = document.querySelector('#input').value;
  document.querySelector('#out').innerHTML = v;
});
```

**Что сделать:**
1. Откройте страницу. Нажмите «Безопасно». Что видно в `#out`? Ничего не всплыло?
2. Нажмите «Небезопасно». Что произошло? Объясните, почему `<img>` с `onerror` сработал.
3. Поменяйте значение в поле на `<script>alert('XSS')</script>` и повторите оба варианта. Работает ли `<script>` через `innerHTML`? Объясните почему (скрипты, вставленные через `innerHTML`, **не выполняются** браузером из соображений безопасности — но `<img onerror>` и `<svg onload>` выполняются).
4. Добавьте третью кнопку «Экранировать»: перед записью в `innerHTML` замените `&` → `&amp;`, потом `<` → `&lt;`, потом `>` → `&gt;`. Проверьте, что разметка видна как текст и не выполняется. **Порядок замен важен:** если менять `&` последним, вы сломаете уже вставленные `&lt;`.

**Как проверить:** п.1 — виден текст `<img ...>`, ничего не всплыло. П.2 — `alert` сработал. П.3 — `<script>` не выполнился. П.4 — виден текст, не выполняется.

## Задание 3.2. `data-id` и `DocumentFragment`

**Файлы:** `index.html` и `app.js`.

`index.html`:
```html
<!DOCTYPE html>
<html lang="ru">
<head>
  <meta charset="UTF-8">
  <title>Задание 3.2</title>
  <script src="app.js" defer></script>
</head>
<body>
  <ul id="list">
    <li data-id="1">Хлеб</li>
    <li data-id="2">Молоко</li>
  </ul>
  <button id="add">Добавить 100 пунктов</button>
</body>
</html>
```

`app.js`:
```js
const list = document.querySelector('#list');

// Здесь ваша логика
```

**Что сделать:**
1. Напишите цикл по `list.children`, который выводит в консоль `data-id` каждой `li`.
2. По клику на `#add` добавьте **100** `<li>` в конец списка. У каждого `data-id` уникальный (начиная с 3), текст — «Пункт N». Используйте `document.createDocumentFragment()` и **один** `list.append(frag)`.
3. Убедитесь, что новые `li` тоже попадают в цикл из п.1 (вызовите его повторно после добавления).

**Как проверить:** после клика в `#list` 102 `<li>`, у всех есть `data-id`, в консоли видны все `id`, включая новые.

---

# Тема 4. Управление стилями

## Теория

Управлять стилями из JS можно тремя способами, у каждого своя роль.

**`classList`** — переключение готовых классов: `add`, `remove`, `toggle`, `contains`, `replace`. Стили описаны в CSS, JS только сообщает «элемент сейчас активен». Это основной способ: разделяет ответственность, вид легко менять правкой CSS, а не JS.

**`el.style`** — запись **инлайн-стиля** с максимальным приоритетом (перебивает классы и CSS-файлы). Поэтому `style` нужен только для **динамических значений**, которые нельзя выразить классом: ширина в пикселях, координаты при drag, прогресс в процентах. Ловушка: если поставить `el.style.display = 'block'`, а потом добавить класс `.hidden { display: none }`, класс **не сработает** — inline сильнее. Снять inline можно, записав `''`.

**`getComputedStyle(el)`** возвращает **итоговое** значение после всех каскадов. `el.style.width` покажет только инлайн (пусто, если стиль из CSS), `getComputedStyle` — фактическое. Он **дорогой** (триггерит пересчёт layout), читайте редко.

Мост между JS и CSS — **CSS-переменные**. JS пишет `el.style.setProperty('--p', 0.42)`, CSS читает `width: calc(var(--p) * 100%)`. JS знает «сколько», CSS — «как». Формулу применения (например, `Math.sqrt` или `pow`) можно менять в CSS, не трогая JS.

## Задание 4.1. Классы vs inline-стили

**Файлы:** `index.html`, `style.css`, `app.js`.

`index.html`:
```html
<!DOCTYPE html>
<html lang="ru">
<head>
  <meta charset="UTF-8">
  <title>Задание 4.1</title>
  <link rel="stylesheet" href="style.css">
  <script src="app.js" defer></script>
</head>
<body>
  <div id="box">Блок</div>
  <p>Ширина: <span id="w"></span></p>
</body>
</html>
```

`style.css`:
```css
#box { width: 100px; height: 40px; background: gray; }
.wide { width: 300px; background: teal; }
```

`app.js`:
```js
const box = document.querySelector('#box');
const w = document.querySelector('#w');

function report() {
  w.textContent = getComputedStyle(box).width;
}
report();
```

**Что сделать:**
1. Добавьте в конец `app.js` строку `box.classList.add('wide'); report();`. Откройте страницу — какая ширина в `<p>`?
2. Добавьте `box.style.width = '200px'; report();`. Какая ширина?
3. Добавьте `box.classList.remove('wide'); report();`. Какая ширина? Почему `.wide` удалили, а ширина 200px?
4. Добавьте `box.style.width = ''; report();`. Что произошло? Объясните.

**Как проверить:** п.1 — 300px, п.2 — 200px, п.3 — **200px** (inline пережил удаление класса), п.4 — 100px (inline снят, снова работает `#box`).

## Задание 4.2. CSS-переменная как мост

**Файлы:** `index.html`, `style.css`, `app.js`.

`index.html`:
```html
<!DOCTYPE html>
<html lang="ru">
<head>
  <meta charset="UTF-8">
  <title>Задание 4.2</title>
  <link rel="stylesheet" href="style.css">
  <script src="app.js" defer></script>
</head>
<body>
  <div class="bar"><div class="bar__fill" id="fill"></div></div>
  <input type="range" id="range" min="0" max="100" value="0">
</body>
</html>
```

`style.css`:
```css
.bar { width: 300px; height: 16px; background: #ddd; }
.bar__fill {
  height: 100%;
  background: #3b82f6;
  width: calc(var(--p, 0) * 100%);
  transition: width .2s;
}
```

`app.js`:
```js
const fill = document.querySelector('#fill');
const range = document.querySelector('#range');

// Здесь ваша логика
```

**Что сделать:**
1. По событию `input` на `#range` устанавливайте CSS-переменную: `fill.style.setProperty('--p', range.value / 100)`. Проверьте, что полоска растёт плавно.
2. **Поменяйте формулу только в CSS:** `width: calc(pow(var(--p), 2) * 100%);` (или `calc(var(--p) * var(--p) * 100%)`, если `pow` не поддерживается). JS **не трогайте**. Что изменилось?
3. Для сравнения: перепишите п.1 так, чтобы вместо переменной вы писали `fill.style.width = (range.value / 100) ** 2 * 100 + '%'`. Сравните с п.2 — в каком варианте смена формулы это правка одной строки в CSS, а в каком — правка JS?

**Как проверить:** в п.2 полоска растёт по квадратичной кривой, а JS не менялся.

---

# Тема 5. События

## Теория

Событие — это сообщение от браузера: «кликнули», «ввели текст», «страница загрузилась». JS подписывается на события через `addEventListener`.

Когда пользователь кликает по элементу, событие проходит **три фазы**: **capture** (погружение — от корня документа вниз к целевому элементу), **target** (на самом элементе), **bubble** (всплытие — от цели вверх к корню). По умолчанию обработчик срабатывает в фазе **bubble**. Это значит, что обработчик на `<ul>` поймает клик по `<li>` — событие всплывёт до него. На этом строится делегирование.

В обработчике есть два похожих свойства. **`e.target`** — элемент, по которому **реально кликнули** (самый глубокий). **`e.currentTarget`** — элемент, на котором **висит обработчик**. Если обработчик на `<ul>`, а кликнули по `<li>`: `target` — li, `currentTarget` — ul.

Два метода, которые часто путают. **`e.preventDefault()`** отменяет **поведение браузера** по умолчанию: переход по ссылке, отправку формы, открытие контекстного меню. **`e.stopPropagation()`** останавливает **всплытие**: обработчики выше по дереву не вызовутся. Это разные вещи. `stopPropagation` ломает делегирование — используйте редко.

**Делегирование** — главный паттерн. Вместо обработчика на каждом `<li>` вешаем **один** на `<ul>` и внутри находим нужный `<li>` через **`e.target.closest('li')`**. `closest` идёт вверх по предкам (включая сам элемент) и возвращает ближайший подходящий элемент (или `null`, если не нашёл). Делегирование работает и для элементов, добавленных позже, и экономит память.

Не все события всплывают: `focus`, `blur`, `mouseenter`, `mouseleave` — нет. Для делегирования у них есть аналоги: `focusin`, `focusout`, `pointerover`, `pointerout`.

## Задание 5.1. `target` vs `currentTarget`

**Файлы:** `index.html` и `app.js`.

`index.html`:
```html
<!DOCTYPE html>
<html lang="ru">
<head>
  <meta charset="UTF-8">
  <title>Задание 5.1</title>
  <script src="app.js" defer></script>
</head>
<body>
  <button id="btn" style="padding: 20px;">Нажми <span id="icon">★</span></button>
</body>
</html>
```

`app.js`:
```js
const btn = document.querySelector('#btn');
btn.addEventListener('click', (e) => {
  console.log('target:', e.target.id || e.target.tagName, '| currentTarget:', e.currentTarget.id);
});
```

**Что сделать:**
1. Кликните по тексту «Нажми». Запишите результат.
2. Кликните по звёздочке ★. Запишите результат.
3. Кликните по пустому месту кнопки (по `padding`). Запишите результат.
4. Объясните, почему `currentTarget` во всех случаях одинаковый, а `target` — разный. Почему при клике по тексту `target` — это `<button>`, а не текстовый узел?

**Как проверить:** при клике на ★ — `icon | btn`. При клике по тексту/пустому месту — `BUTTON | btn`. `currentTarget` всегда `btn`.

## Задание 5.2. Делегирование для списка

**Файлы:** `index.html`, `style.css`, `app.js`.

`index.html`:
```html
<!DOCTYPE html>
<html lang="ru">
<head>
  <meta charset="UTF-8">
  <title>Задание 5.2</title>
  <link rel="stylesheet" href="style.css">
  <script src="app.js" defer></script>
</head>
<body>
  <ul id="todo">
    <li>Хлеб</li>
    <li>Молоко</li>
  </ul>
  <button id="add">+ пункт</button>
</body>
</html>
```

`style.css`:
```css
.done { text-decoration: line-through; opacity: .5; }
```

`app.js`:
```js
const todo = document.querySelector('#todo');
const addBtn = document.querySelector('#add');

// Здесь ваша логика
```

**Что сделать:**
1. Повесьте **один** слушатель `click` на `#todo`. Внутри через `e.target.closest('li')` найдите `li`, и если нашли — `classList.toggle('done')`.
2. По клику на `#add` добавляйте новый `<li>` с текстом «Пункт N» (N — счётчик, начиная с 3).
3. Кликните по добавленным `li`. Работает ли `toggle('done')`?
4. Для сравнения: **временно** перепишите п.1 как `document.querySelectorAll('li').forEach(li => li.addEventListener('click', () => li.classList.toggle('done')))`. Добавьте новый `li` и кликните по нему. Работает ли? Верните делегирование.

**Как проверить:** делегирование — новые `li` тоже переключаются. «По-плохому» — нет.

## Задание 5.3. `preventDefault` vs `stopPropagation`

**Файлы:** `index.html` и `app.js`.

`index.html`:
```html
<!DOCTYPE html>
<html lang="ru">
<head>
  <meta charset="UTF-8">
  <title>Задание 5.3</title>
  <script src="app.js" defer></script>
</head>
<body>
  <a href="https://example.com" id="link">Ссылка</a>
  <div id="outer" style="padding: 20px; background: #eee;">
    <button id="inner">Кнопка</button>
  </div>
</body>
</html>
```

`app.js`:
```js
const link = document.querySelector('#link');
const inner = document.querySelector('#inner');
const outer = document.querySelector('#outer');

outer.addEventListener('click', () => console.log('outer'));
inner.addEventListener('click', () => console.log('inner'));
```

**Что сделать:**
1. Кликните по `#inner`. Что вывелось и в каком порядке? Объясните.
2. Добавьте в обработчик `#inner` `e.stopPropagation();` (и параметр `e`). Кликните снова. Что изменилось?
3. Уберите `stopPropagation`. Добавьте на `#link` обработчик, который выводит `'link clicked'` и вызывает `e.preventDefault()`. Кликните по ссылке — переход был? А вывод `'link clicked'` был? Объясните, почему одно отменилось, а другое нет.
4. Уберите `preventDefault` — переход снова работает?

**Как проверить:** п.1 — `inner`, затем `outer`. П.2 — только `inner`. П.3 — перехода нет, но `'link clicked'` есть; `preventDefault` отменяет поведение браузера, но не ваши обработчики.

---

# Тема 6. Рендеринг

## Теория

Когда вы меняете DOM или CSS, браузер не рисует сразу — он проходит конвейер из трёх шагов. **Layout (reflow)** — вычисление геометрии: где что стоит, какие размеры. **Paint** — рисование пикселей: цвета, текст, тени. **Composite** — склейка слоёв в готовый кадр. Чем позже шаг, тем **дешевле** изменение.

Изменение `width`, `height`, `left`, `top`, `margin`, `padding`, `font-size` вызывает **layout** — самый дорогой шаг, потому что пересчитывает геометрию не только элемента, но и соседей. Изменение `color`, `background`, `box-shadow` вызывает только **paint** — дешевле. Изменение **`transform`** и **`opacity`** — только **composite**: элемент выносится в отдельный слой, и GPU двигает его без участия главного потока. **Поэтому анимируйте `transform` и `opacity`, а не `width` и `left`.**

Вторая ловушка — **layout thrashing**. Браузер ленив: он не пересчитывает layout сразу после `el.style.width = ...`, а помечает дерево «грязным» и пересчитает в следующем кадре. Но если вы **читаете** геометрию (`el.offsetWidth`, `el.getBoundingClientRect()`), браузер обязан пересчитать layout **немедленно**, чтобы вернуть актуальное значение. В цикле «запись → чтение → запись → чтение» это даёт reflow на каждой итерации. Правило: **сначала все чтения, потом все записи**.

Для анимаций на JS используйте **`requestAnimationFrame`** — он синхронизирован с частотой обновления экрана (60/120 Гц) и вызывается перед следующим кадром. Позицию считайте от **прошедшего времени** (`performance.now()`), а не от счётчика тиков: если кадр пропущен, анимация «догонит» по времени, а не «дёрнется» на N шагов. `setInterval` не синхронизирован с кадрами, дрейфует и замедляется в фоновой вкладке.

## Задание 6.1. Три способа анимировать

**Файлы:** `index.html`, `style.css`, `app.js`.

`index.html`:
```html
<!DOCTYPE html>
<html lang="ru">
<head>
  <meta charset="UTF-8">
  <title>Задание 6.1</title>
  <link rel="stylesheet" href="style.css">
  <script src="app.js" defer></script>
</head>
<body>
  <div id="card">Карточка</div>
  <div id="controls">
    <button data-mode="width">width</button>
    <button data-mode="bg">background</button>
    <button data-mode="transform">transform</button>
  </div>
</body>
</html>
```

`style.css`:
```css
#card { width: 120px; height: 80px; background: tomato; padding: 10px; }
#controls { margin-top: 20px; }
```

`app.js`:
```js
const card = document.querySelector('#card');
const controls = document.querySelector('#controls');

// Здесь ваша логика
```

**Что сделать:**
1. Один обработчик `click` на `#controls` (делегирование). Внутри через `e.target.closest('button')` прочитайте `dataset.mode`.
2. Напишите функцию `animate(duration, onFrame)`, которая внутри использует `requestAnimationFrame` и передаёт в `onFrame(t)` долю прогресса от 0 до 1, вычисленную по `performance.now()`.
3. Режим `width`: анимируйте `card.style.width` от 120px до 240px за 400 мс через `animate`.
4. Режим `bg`: анимируйте `card.style.background` от `rgb(255,99,71)` до `rgb(70,130,180)` за 400 мс. RGB интерполируйте по трём каналам отдельно.
5. Режим `transform`: `card.style.transform = \`scaleX(${1 + t})\`` (от 1 до 2) за 400 мс. **`width` не трогайте.**
6. В DevTools → Performance запишите каждый режим отдельно (старт — клик, стоп — после окончания анимации). Сравните суммарную высоту блока **Layout** по каждому режиму.

**Как проверить:** у `transform` Layout = 0. У `width` — большой блок Layout. У `bg` — Layout = 0, но есть Paint.

## Задание 6.2. Layout thrashing

**Файлы:** `index.html` и `app.js`.

`index.html`:
```html
<!DOCTYPE html>
<html lang="ru">
<head>
  <meta charset="UTF-8">
  <title>Задание 6.2</title>
  <style>
    .row { padding: 6px; border: 1px solid #ccc; margin: 2px 0; }
  </style>
  <script src="app.js" defer></script>
</head>
<body>
  <div id="rows"></div>
</body>
</html>
```

`app.js`:
```js
const rows = document.querySelector('#rows');
for (let i = 0; i < 200; i++) {
  const d = document.createElement('div');
  d.className = 'row';
  d.textContent = `Строка ${i}`;
  rows.append(d);
}

function measureA() {
  // ваш код
}
function measureB() {
  // ваш код
}

console.log('A:', measureA(), 'B:', measureB());
```

**Что сделать:**
1. `measureA()`: цикл по всем `.row`, в теле `el.style.width = el.offsetWidth + 1 + 'px'`. Замерьте `performance.now()` до и после, верните разницу.
2. `measureB()`: сначала отдельным циклом соберите все `offsetWidth` в массив, потом вторым циклом запишите ширины. Замерьте так же.
3. Повторите оба замера 5 раз и выведите средние значения. Сравните `B / A`.
4. Увеличьте количество `.row` до 2000. Повторите. Как меняется `B / A`?
5. В DevTools → Performance запишите оба варианта. Найдите блоки **Layout** — в каком из них «пила», а в каком один блок в конце?

**Как проверить:** B стабильно быстрее A. На 2000 элементов разница в разы больше, чем на 200.

---

# Тема 7. Формы

## Теория

Форму можно отправить **тремя путями**: клик по submit-кнопке, нажатие **Enter** в поле ввода, программный вызов `form.requestSubmit()`. Во всех случаях браузер сначала выполняет **HTML5-валидацию** по атрибутам (`required`, `type="email"`, `minlength`, `min`, `max`, `pattern`): если есть невалидные поля, фокус ставится на первое, показывается подсказка, а событие `submit` **не срабатывает**. Только после успешной валидации на форме генерируется событие **`submit`**.

Поэтому слушатель надо вешать **на `submit` формы**, а не на `click` кнопки: `click` не сработает при Enter и при `requestSubmit()`. Внутри обработчика вызывайте `e.preventDefault()` — иначе браузер перезагрузит страницу.

Для программной проверки и своих сообщений есть **Constraint Validation API**. `form.checkValidity()` возвращает `true/false` и запускает проверку всех полей. `form.reportValidity()` делает то же плюс **показывает** встроенные подсказки браузера у невалидных полей. `input.validity` — объект с флагами: `valueMissing` (нарушен `required`), `typeMismatch` (не email), `tooShort`, `patternMismatch`, `customError` и др. `input.setCustomValidity('сообщение')` делает элемент невалидным с вашим сообщением; чтобы снять — вызовите с пустой строкой. Это **мутирующая** операция: пока сообщение не сброшено, форма не отправится.

Данные формы собираются через **`new FormData(form)`** — все поля с `name`, кроме `disabled`. Поля с одинаковым `name` (чекбоксы, `select multiple`) хранятся как несколько записей: `data.get(name)` вернёт первое, `data.getAll(name)` — **массив всех**. `Object.fromEntries(data)` превращает в объект, но **теряет** множественные значения (оставляет последнее). Отмеченный чекбокс без `value` попадает со значением `"on"`.

## Задание 7.1. Submit на форме, а не на кнопке

**Файлы:** `index.html` и `app.js`.

`index.html`:
```html
<!DOCTYPE html>
<html lang="ru">
<head>
  <meta charset="UTF-8">
  <title>Задание 7.1</title>
  <script src="app.js" defer></script>
</head>
<body>
  <form id="formA">
    <input name="name" required>
    <button id="btnA">A: клик на кнопке</button>
  </form>
  <form id="formB">
    <input name="name" required>
    <button id="btnB">B: submit на форме</button>
  </form>
  <pre id="log"></pre>
</body>
</html>
```

`app.js`:
```js
const log = document.querySelector('#log');
const formA = document.querySelector('#formA');
const formB = document.querySelector('#formB');

document.querySelector('#btnA').addEventListener('click', (e) => {
  e.preventDefault();
  log.textContent += 'A click\n';
});

formB.addEventListener('submit', (e) => {
  e.preventDefault();
  log.textContent += 'B submit\n';
});
```

**Что сделать:**
1. Прогоните **оба** варианта по трём сценариям: клик мышкой по кнопке, **Enter** в поле ввода, вызов `formA.requestSubmit()` / `formB.requestSubmit()` из консоли.
2. Запишите в блокнот: в каком сценарии сработала A, в каком — B.
3. Сделайте вывод: почему B — правильный вариант.

**Как проверить:** A — только клик. B — все три сценария.

## Задание 7.2. `FormData` и множественные значения

**Файлы:** `index.html` и `app.js`.

`index.html`:
```html
<!DOCTYPE html>
<html lang="ru">
<head>
  <meta charset="UTF-8">
  <title>Задание 7.2</title>
  <script src="app.js" defer></script>
</head>
<body>
  <form id="order">
    <input name="name" required placeholder="Имя">
    <fieldset>
      <legend>Опции</legend>
      <label><input type="checkbox" name="opts" value="gift"> Подарок</label>
      <label><input type="checkbox" name="opts" value="card"> Открытка</label>
      <label><input type="checkbox" name="opts" value="wrap"> Упаковка</label>
    </fieldset>
    <button>Заказать</button>
  </form>
  <pre id="out"></pre>
</body>
</html>
```

`app.js`:
```js
const form = document.querySelector('#order');
const out = document.querySelector('#out');

form.addEventListener('submit', (e) => {
  e.preventDefault();
  if (!form.checkValidity()) { form.reportValidity(); return; }
  const data = new FormData(form);
  // Здесь ваша логика
});
```

**Что сделать:**
1. Внутри обработчика при валидной форме выведите в `#out` через `JSON.stringify(Object.fromEntries(data), null, 2)`.
2. Отметьте `gift` и `wrap`, отправьте. Что оказалось в `opts`? Объясните.
3. Дополнительно выведите строкой `data.getAll('opts')`. Сравните.
4. Сделайте функцию `serialize(form)`, которая возвращает объект: если у поля одно значение — строка, если несколько — массив. Используйте `data.keys()`, чтобы не пропустить множественные поля.
5. Уберите `value` у чекбоксов `opts`. Отправьте с отмеченным. Что теперь в `opts`? Объясните.

**Как проверить:** п.2 — в `opts` только `"wrap"` (последнее отмеченное). П.3 — `["gift", "wrap"]`. П.5 — `"on"`.

---

# Тема 8. Принципы

## Теория

HTML — структура, CSS — вид, JS — поведение. Чем чище граница, тем проще код менять. На практике это значит:

**Состояния** (`активный`, `скрытый`, `с ошибкой`) — **классами в CSS**, а не инлайн-стилями из JS. `classList.toggle('hidden')` вместо `el.style.display = 'none'`. Это даёт одну точку изменения вида (в CSS) и не создаёт «залипших» inline-стилей.

**Динамические значения** (прогресс, координаты, вычисленные размеры) — **CSS-переменными** через `el.style.setProperty('--p', value)`, а в CSS — `calc()`. JS знает «сколько», CSS — «как».

**Данные**, которые нужны JS (id, действие) — в **`data-*` атрибутах**, а не в тексте кнопки или позиции в массиве. `dataset.id` переживёт рефакторинг вёрстки; «найти кнопку по тексту» — нет.

**Пользовательский ввод** — **только через `textContent`**. `innerHTML` с вводом — XSS: злоумышленник может вставить `<img src=x onerror=...>` и выполнить код.

**Слушатели нужно снимать**, когда элемент больше не нужен. Если модалку открывать/закрывать много раз и каждый раз добавлять `addEventListener` без снятия — обработчики копятся (утечка памяти и повторные срабатывания). Самый чистый способ — **`AbortController`**: создаёте контроллер при открытии, передаёте его `signal` во все `addEventListener`, при закрытии вызываете `controller.abort()` — все слушатели снимаются одной строкой. Альтернатива — хранить ссылки на функции и вызывать `removeEventListener` вручную, но это многословнее.

**Делегирование по умолчанию:** один слушатель на контейнер + `closest`, вместо слушателя на каждом ребёнке. Работает для динамики, экономит память.

## Задание 8.1. Разделение HTML / CSS / JS

**Файлы:** `index.html`, `style.css`, `app.js`.

`index.html`:
```html
<!DOCTYPE html>
<html lang="ru">
<head>
  <meta charset="UTF-8">
  <title>Задание 8.1</title>
  <link rel="stylesheet" href="style.css">
  <script src="app.js" defer></script>
</head>
<body>
  <button id="toggle" data-label-hide="Скрыть" data-label-show="Показать">Скрыть</button>
  <div id="box">Контент</div>
</body>
</html>
```

`style.css`:
```css
#box { padding: 10px; background: #eee; }
```

`app.js`:
```js
const btn = document.querySelector('#toggle');
const box = document.querySelector('#box');

// Здесь ваша логика
```

**Что сделать:**
1. Добавьте в `style.css` класс `.hidden { display: none; }`.
2. В `app.js` повесьте слушатель на `#toggle`. По клику переключайте `box.classList.toggle('hidden')`.
3. Меняйте текст кнопки: если `#box` скрыт — `btn.dataset.labelShow`, иначе — `btn.dataset.labelHide`. То есть **тексты берутся из разметки**, в JS-коде нет строк `'Скрыть'` и `'Показать'`.
4. Проверьте: в HTML — ни одного `onclick`, ни одного `style=`. В `app.js` — ни одной строки с русским текстом кнопки.

**Как проверить:** при клике `#box` исчезает/появляется, текст кнопки меняется, состояние живёт в классе (в DevTools видно `.hidden` на `#box`).

## Задание 8.2. `AbortController` для модалки

**Файлы:** `index.html`, `style.css`, `app.js`.

`index.html`:
```html
<!DOCTYPE html>
<html lang="ru">
<head>
  <meta charset="UTF-8">
  <title>Задание 8.2</title>
  <link rel="stylesheet" href="style.css">
  <script src="app.js" defer></script>
</head>
<body>
  <button id="open">Открыть модалку</button>

  <div id="modal" class="hidden">
    <div class="modal-content">
      <p>Модалка. Клики: <span id="count">0</span></p>
      <button id="inc">+1</button>
      <button id="close">Закрыть</button>
    </div>
  </div>
</body>
</html>
```

`style.css`:
```css
.hidden { display: none; }
#modal {
  position: fixed; inset: 0; background: rgba(0,0,0,.5);
  display: flex; align-items: center; justify-content: center;
}
.modal-content { background: white; padding: 20px; }
```

`app.js`:
```js
const modal = document.querySelector('#modal');
const openBtn = document.querySelector('#open');
const closeBtn = document.querySelector('#close');
const incBtn = document.querySelector('#inc');
const countEl = document.querySelector('#count');

let count = 0;

// Здесь ваша логика
```

**Что сделать:**
1. По клику на `#open`: создайте **новый** `AbortController`, повесьте с его `signal` слушатели:
   - на `#close` — закрытие модалки;
   - на `#inc` — увеличить `count` и вывести в консоль `'inc'`;
   - на `document` — `keydown` Escape для закрытия.
   Покажите модалку через `classList.remove('hidden')`.
2. Функция `closeModal()`: `controller.abort()`, скрыть модалку через `classList.add('hidden')`. Слушатель на `#close` и Escape должны её вызывать.
3. Откройте/закройте модалку **5 раз**. Затем откройте ещё раз и нажмите `#inc` **один раз**. Сколько раз в консоли появилось `'inc'`?
4. Для сравнения: временно уберите `AbortController` и просто добавляйте `addEventListener` при каждом открытии без снятия. Повторите п.3. Сколько раз теперь появляется `'inc'`?

**Как проверить:** с `AbortController` — один `'inc'`. Без — пять (утечка: обработчики накапливаются при каждом открытии).

---
