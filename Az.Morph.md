<a name="Az"></a>

## Az : <code>object</code>
**Kind**: global namespace  

* [Az](#Az) : <code>object</code>
    * [.Morph(word, [config])](#Az.Morph) ⇒ <code>Array.&lt;Parse&gt;</code>
        * [.setDefaults(config)](#Az.Morph.setDefaults)
        * [.init([path], callback)](#Az.Morph.init)

<a name="Az.Morph"></a>

### Az.Morph(word, [config]) ⇒ <code>Array.&lt;Parse&gt;</code>
Производит морфологический анализ слова. Возвращает возможные варианты
разбора по убыванию их правдоподобности.

**Kind**: static method of <code>[Az](#Az)</code>  
**Returns**: <code>Array.&lt;Parse&gt;</code> - Варианты разбора.  
**Playground**: var Az = require('az');
Az.Morph.init(function() {
  console.log(Az.Morph('стали'));
});  

| Param | Type | Default | Description |
| --- | --- | --- | --- |
| word | <code>string</code> |  | Слово, которое следует разобрать. |
| [config] | <code>Object</code> |  | Опции разбора. |
| [config.ignoreCase] | <code>boolean</code> | <code>False</code> | Следует ли игнорировать  регистр слов (в основном это означает возможность написания имен собственных и  инициалов с маленькой буквы). |
| [config.replacements] | <code>Object</code> | <code>{ &#x27;е&#x27;: &#x27;ё&#x27; }</code> | Допустимые замены букв  при поиске слов в словаре. Ключи объекта — заменяемые буквы в разбираемом  слове, соответствующие им значения — буквы в словарных словах, которым  допустимо встречаться вместо заменяемых. По умолчанию буква «е» может  соответствовать букве «ё» в словарных словах. |
| [config.stutter] | <code>number</code> | <code>Infinity</code> | «Заикание». Устраняет повторения букв  (как с дефисом - «не-е-ет», так и без - «нееет»).  Infinity не ограничивает максимальное число повторений (суммарно во всем слове).  0 или false чтобы отключить. |
| [config.typos] | <code>number</code> &#124; <code>&#x27;auto&#x27;</code> | <code>0</code> | Опечатки. Максимальное количество опечаток в слове.  Опечаткой считается:  - лишняя буква в слове  - пропущенная буква в слове (TODO: самый медленный тип опечаток, стоит сделать опциональным)  - не та буква в слове (если правильная буква стоит рядом на клавиатуре)  - переставленные местами соседние буквы  0 или false чтобы отключить.  'auto':  - 0, если слово короче 5 букв  - 1, если слово короче 10 букв (но только если не нашлось варианта разбора без опечаток)  - 2 в противном случае (но только если не нашлось варианта разбора без опечаток или с 1 опечаткой) |
| [config.parsers] | <code>Array.&lt;string&gt;</code> |  | Список применяемых парсеров (см. поля  объекта Az.Morph.Parsers) в порядке применения (т.е. стоящие в начале  имеют наивысший приоритет).  Вопросительный знак означает, что данный парсер не терминальный, то есть  варианты собираются до первого терминального парсера. Иными словами, если  мы дошли до какого-то парсера, значит все стоящие перед ним терминальные  парсеры либо не дали результата совсем, либо дали только с опечатками.  (парсер в терминологии pymorphy2 — анализатор) |
| [config.forceParse] | <code>boolean</code> | <code>False</code> | Всегда возвращать хотя бы один вариант  разбора (как это делает pymorphy2), даже если совсем ничего не получилось. |


* [.Morph(word, [config])](#Az.Morph) ⇒ <code>Array.&lt;Parse&gt;</code>
    * [.setDefaults(config)](#Az.Morph.setDefaults)
    * [.init([path], callback)](#Az.Morph.init)

<a name="Az.Morph.setDefaults"></a>

#### Morph.setDefaults(config)
Задает опции морфологического анализатора по умолчанию.

**Kind**: static method of <code>[Morph](#Az.Morph)</code>  
**See**: Morph  

| Param | Type | Description |
| --- | --- | --- |
| config | <code>Object</code> | Опции анализатора. |

<a name="Az.Morph.init"></a>

#### Morph.init([path], callback)
Инициализирует анализатор, загружая необходимые для работы словари из
указанной директории. Эту функцию необходимо вызвать (и дождаться
срабатывания коллбэка) до любых действий с модулем.

**Kind**: static method of <code>[Morph](#Az.Morph)</code>  

| Param | Type | Description |
| --- | --- | --- |
| [path] | <code>string</code> | Директория, содержащая файлы 'words.dawg', 'grammemes.json' и т.д. По умолчанию директория 'dicts' в данном модуле. |
| callback | <code>function</code> | Коллбэк, вызываемый после завершения загрузки  всех словарей. |

