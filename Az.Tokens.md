## Objects

<dl>
<dt><a href="#Az">Az</a> : <code>object</code></dt>
<dd></dd>
</dl>

## Typedefs

<dl>
<dt><a href="#Token">Token</a> : <code>Object</code></dt>
<dd><p>Токен, соответствующий некоторой подстроке в представленном на вход тексте.</p>
</dd>
</dl>

<a name="Az"></a>

## Az : <code>object</code>
**Kind**: global namespace  

* [Az](#Az) : <code>object</code>
    * [.Tokens](#Az.Tokens)
        * [new Tokens([text], [config])](#new_Az.Tokens_new)
        * [.append(text, [config])](#Az.Tokens+append)
        * [.done([filter], [exclude])](#Az.Tokens+done) ⇒ <code>[Array.&lt;Token&gt;](#Token)</code>
        * [.count([filter], [exclude])](#Az.Tokens+count) ⇒ <code>Number</code>
        * [.nextToken(moveIndex, [filter], [exclude])](#Az.Tokens+nextToken) ⇒ <code>[Token](#Token)</code> &#124; <code>null</code>
        * [.punctAhead()](#Az.Tokens+punctAhead) ⇒ <code>[Token](#Token)</code> &#124; <code>False</code>
        * [.prevToken(moveIndex, [filter], [exclude])](#Az.Tokens+prevToken) ⇒ <code>[Token](#Token)</code> &#124; <code>null</code>
        * [.punctBehind()](#Az.Tokens+punctBehind) ⇒ <code>[Token](#Token)</code> &#124; <code>False</code>
        * [.hasTokensAhead([filter], [exclude])](#Az.Tokens+hasTokensAhead) ⇒ <code>boolean</code>
        * [.hasTokensBehind([filter], [exclude])](#Az.Tokens+hasTokensBehind) ⇒ <code>boolean</code>

<a name="Az.Tokens"></a>

### Az.Tokens
**Kind**: static class of <code>[Az](#Az)</code>  
**Playground**: var Az = require('az');var tokens = Az.Tokens('Текст (от лат. textus — «ткань; сплетение, связь, паутина, сочетание») — зафиксированная на каком-либо материальном носителе человеческая мысль; в общем плане связная и полная последовательность символов.');tokens.done();  

* [.Tokens](#Az.Tokens)
    * [new Tokens([text], [config])](#new_Az.Tokens_new)
    * [.append(text, [config])](#Az.Tokens+append)
    * [.done([filter], [exclude])](#Az.Tokens+done) ⇒ <code>[Array.&lt;Token&gt;](#Token)</code>
    * [.count([filter], [exclude])](#Az.Tokens+count) ⇒ <code>Number</code>
    * [.nextToken(moveIndex, [filter], [exclude])](#Az.Tokens+nextToken) ⇒ <code>[Token](#Token)</code> &#124; <code>null</code>
    * [.punctAhead()](#Az.Tokens+punctAhead) ⇒ <code>[Token](#Token)</code> &#124; <code>False</code>
    * [.prevToken(moveIndex, [filter], [exclude])](#Az.Tokens+prevToken) ⇒ <code>[Token](#Token)</code> &#124; <code>null</code>
    * [.punctBehind()](#Az.Tokens+punctBehind) ⇒ <code>[Token](#Token)</code> &#124; <code>False</code>
    * [.hasTokensAhead([filter], [exclude])](#Az.Tokens+hasTokensAhead) ⇒ <code>boolean</code>
    * [.hasTokensBehind([filter], [exclude])](#Az.Tokens+hasTokensBehind) ⇒ <code>boolean</code>

<a name="new_Az.Tokens_new"></a>

#### new Tokens([text], [config])
Создает токенизатор текста с заданными опциями.


| Param | Type | Default | Description |
| --- | --- | --- | --- |
| [text] | <code>string</code> |  | Строка для разбивки на токены. |
| [config] | <code>Object</code> |  | Опции, применяемые при разбивке. |
| [config.html] | <code>boolean</code> | <code>False</code> | Распознавать и выделять в отдельные  токены (типа TAG) HTML-теги. Кроме того, содержимое тегов &lt;style&gt;  и &lt;script&gt; будет размечено как единый токен типа CONTENT. |
| [config.wiki] | <code>boolean</code> | <code>False</code> | Распознавать и выделять в отдельные  токены элементы вики-разметки. |
| [config.markdown] | <code>boolean</code> | <code>False</code> | Распознавать и выделять в отдельные  токены элементы Markdown-разметки. |
| [config.hashtags] | <code>boolean</code> | <code>True</code> | Распознавать и выделять в отдельные  токены хэштеги (строки, начинающиеся с символа «#»). |
| [config.mentions] | <code>boolean</code> | <code>True</code> | Распознавать и выделять в отдельные  токены упоминания (строки, начинающиеся с символа «@»). |
| [config.emails] | <code>boolean</code> | <code>True</code> | Распознавать и выделять в отдельные  токены е-мейлы (нет, распознавание всех корректных по RFC адресов не  гарантируется). |
| [config.links] | <code>Object</code> |  | Настройки распознавания ссылок. False, чтобы  не распознавать ссылки совсем. |
| [config.links.protocols] | <code>boolean</code> | <code>True</code> | Распознавать и выделять в отдельные  токены ссылки с указанным протоколом (http://, https:// и вообще любым другим). |
| [config.links.www] | <code>boolean</code> | <code>False</code> | Распознавать и выделять в отдельные  токены ссылки, начинающиеся с «www.». |
| [config.links.tlds] | <code>Object</code> |  | Объект, в котором ключами должны быть  домены верхнего уровня, в которых будут распознаваться ссылки. По умолчанию  текущий список всех таких доменов. |

<a name="Az.Tokens+append"></a>

#### tokens.append(text, [config])
Отправляет ещё один кусок текста на токенизацию. Таким образом вполнедопустимо обрабатывать большие документы частями, многократно вызывая этотметод. При этом токен может начаться в одной части и продолжиться вследующей (а закончиться в ещё одной).

**Kind**: instance method of <code>[Tokens](#Az.Tokens)</code>  
**See**: Tokens  

| Param | Type | Description |
| --- | --- | --- |
| text | <code>string</code> | Строка для разбивки на токены. |
| [config] | <code>Object</code> | Опции, применяемые при разбивке. Перекрывают  опции, заданные в конструкторе токенизатора. |

<a name="Az.Tokens+done"></a>

#### tokens.done([filter], [exclude]) ⇒ <code>[Array.&lt;Token&gt;](#Token)</code>
Завершает токенизацию, возвращая список токенов.

**Kind**: instance method of <code>[Tokens](#Az.Tokens)</code>  
**Returns**: <code>[Array.&lt;Token&gt;](#Token)</code> - Список токенов после фильтрации.  

| Param | Type | Default | Description |
| --- | --- | --- | --- |
| [filter] | <code>Array.&lt;String&gt;</code> |  | Список типов токенов, по которым нужно  отфильтровать результат. |
| [exclude] | <code>boolean</code> | <code>False</code> | Инвертирует фильтр, т.е. возвращаются  токены со всеми типами, за исключением перечисленных в filter. |

<a name="Az.Tokens+count"></a>

#### tokens.count([filter], [exclude]) ⇒ <code>Number</code>
Подсчитывает текущее количество токенов.

**Kind**: instance method of <code>[Tokens](#Az.Tokens)</code>  
**Returns**: <code>Number</code> - Число токенов после фильтрации.  

| Param | Type | Default | Description |
| --- | --- | --- | --- |
| [filter] | <code>Array.&lt;String&gt;</code> |  | Список типов токенов, по которым нужно  отфильтровать результат. |
| [exclude] | <code>boolean</code> | <code>False</code> | Инвертирует фильтр, т.е. подсчитываются  токены со всеми типами, за исключением перечисленных в filter. |

<a name="Az.Tokens+nextToken"></a>

#### tokens.nextToken(moveIndex, [filter], [exclude]) ⇒ <code>[Token](#Token)</code> &#124; <code>null</code>
Получает следующий токен относительно текущей позиции.

**Kind**: instance method of <code>[Tokens](#Az.Tokens)</code>  
**Returns**: <code>[Token](#Token)</code> &#124; <code>null</code> - Следующий токен или null, если подходящих токенов впереди нет.  

| Param | Type | Default | Description |
| --- | --- | --- | --- |
| moveIndex | <code>boolean</code> |  | Следует ли переместить указатель к  следующему токену (в противном случае следующий вызов nextToken вернет  тот же результат) |
| [filter] | <code>Array.&lt;String&gt;</code> |  | Список типов токенов, по которым нужно  итерироваться. |
| [exclude] | <code>boolean</code> | <code>False</code> | Инвертирует фильтр, т.е. возвращаются  токены со всеми типами, за исключением перечисленных в filter. |

<a name="Az.Tokens+punctAhead"></a>

#### tokens.punctAhead() ⇒ <code>[Token](#Token)</code> &#124; <code>False</code>
Проверяет, является ли следующий (за исключением пробелов) токен знакомпрепинания или нет.

**Kind**: instance method of <code>[Tokens](#Az.Tokens)</code>  
**Returns**: <code>[Token](#Token)</code> &#124; <code>False</code> - False, если следующий токен не является знаком препинания, либо сам токен в противном случае.  
<a name="Az.Tokens+prevToken"></a>

#### tokens.prevToken(moveIndex, [filter], [exclude]) ⇒ <code>[Token](#Token)</code> &#124; <code>null</code>
Получает предыдущий токен относительно текущей позиции.

**Kind**: instance method of <code>[Tokens](#Az.Tokens)</code>  
**Returns**: <code>[Token](#Token)</code> &#124; <code>null</code> - Предыдущий токен или null, если подходящих токенов позади нет.  

| Param | Type | Default | Description |
| --- | --- | --- | --- |
| moveIndex | <code>boolean</code> |  | Следует ли переместить указатель к  предыдущему токену (в противном случае следующий вызов prevToken вернет  тот же результат) |
| [filter] | <code>Array.&lt;String&gt;</code> |  | Список типов токенов, по которым нужно  итерироваться. |
| [exclude] | <code>boolean</code> | <code>False</code> | Инвертирует фильтр, т.е. возвращаются  токены со всеми типами, за исключением перечисленных в filter. |

<a name="Az.Tokens+punctBehind"></a>

#### tokens.punctBehind() ⇒ <code>[Token](#Token)</code> &#124; <code>False</code>
Проверяет, является ли предыдущий (за исключением пробелов) токен знакомпрепинания или нет.

**Kind**: instance method of <code>[Tokens](#Az.Tokens)</code>  
**Returns**: <code>[Token](#Token)</code> &#124; <code>False</code> - False, если предыдущий токен не является знаком препинания, либо сам токен в противном случае.  
<a name="Az.Tokens+hasTokensAhead"></a>

#### tokens.hasTokensAhead([filter], [exclude]) ⇒ <code>boolean</code>
Проверяет, есть ли впереди текущей позиции токены, удовлетворяющие фильтру.

**Kind**: instance method of <code>[Tokens](#Az.Tokens)</code>  
**Returns**: <code>boolean</code> - True если впереди есть хотя бы один подходящий токен, и False в противном случае.  

| Param | Type | Default | Description |
| --- | --- | --- | --- |
| [filter] | <code>Array.&lt;String&gt;</code> |  | Список типов токенов, по которым нужно  итерироваться. |
| [exclude] | <code>boolean</code> | <code>False</code> | Инвертирует фильтр, т.е. учитываются  токены со всеми типами, за исключением перечисленных в filter. |

<a name="Az.Tokens+hasTokensBehind"></a>

#### tokens.hasTokensBehind([filter], [exclude]) ⇒ <code>boolean</code>
Проверяет, есть ли позади текущей позиции токены, удовлетворяющие фильтру.

**Kind**: instance method of <code>[Tokens](#Az.Tokens)</code>  
**Returns**: <code>boolean</code> - True если позади есть хотя бы один подходящий токен, и False в противном случае.  

| Param | Type | Default | Description |
| --- | --- | --- | --- |
| [filter] | <code>Array.&lt;String&gt;</code> |  | Список типов токенов, по которым нужно  итерироваться. |
| [exclude] | <code>boolean</code> | <code>False</code> | Инвертирует фильтр, т.е. учитываются  токены со всеми типами, за исключением перечисленных в filter. |

<a name="Token"></a>

## Token : <code>Object</code>
Токен, соответствующий некоторой подстроке в представленном на вход тексте.

**Kind**: global typedef  
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| type | <code>string</code> | Тип токена. |
| subType | <code>string</code> | Подтип токена. |
| st | <code>number</code> | Индекс первого символа, входящего в токен. |
| en | <code>number</code> | Индекс последнего символа, входящего в токен. |
| length | <code>number</code> | Длина токена. |
| firstUpper | <code>boolean</code> | True, если первый символ токена является заглавной буквой. |
| allUpper | <code>boolean</code> | True, если все символы в токене являются заглавными буквами. |

