本页面主要针对 kagiroi 的一些稍复杂的用法做出说明
> ⚠️ 本页面暂未编辑完成

## 0.kagiroi文件说明
为了更好的理解其他的功能，有必要对kagiroi的所有文件有个大致的了解

文件列表和说明如下，为简略起见，使用 `./`代表Rime的用户配置文件路径

| 路径 | 文件名 | 说明 |
| :--- | :--- | :--- |
|./|kagiroi.schema.yaml| kagiroi 方案定义|
|./|kagiroi.dict.yaml| kagiroi 主词库|
|./|kagiroi.mozc.dict.yaml| mozc 词库|
|./|kagiroi.nico.dict.yaml|ニコニコ大百科词库|
|./|kagiroi.manual.dict.yaml|手工增补词库|
|./|kagiroi.yaml|kagiroi的一些通用配置|
|./|kagiroi_romaji.schema.yaml|罗马字布局定义(引导Rime生成布局词典的prism，下同)|
|./|kagiroi_romaji.dict.yaml|罗马字布局(词典)|
|./|kagiroi_ansikana.schema.yaml|ANSI假名布局定义|
|./|kagiroi_ansikana.dict.yaml|ANSI假名布局(词典)|
|./|kagiroi_ansikana.schema.yaml|ANSI假名布局定义|
|./|kagiroi_ansikana.dict.yaml|ANSI假名布局(词典)|
|./|kagiroi_szromaji.schema.yaml|SZ罗马字布局定义|
|./|kagiroi_szromaji.dict.yaml|SZ罗马字布局(词典)|
|./|kagiroi_kanji.schema.yaml|汉字伪方案(引导Rime生成汉字词典的prism)|
|./|kagiroi_kanji.dict.yaml|汉字词典|
|./|kagiroi_matrix.schema.yaml|链接矩阵伪方案|
|./|kagiroi_matrix.dict.yaml|链接矩阵词典|
|./|kagiroi.ico|图标(仅在小狼毫中生效)|
|./|kagiroi_custom_phrases.txt|用户自定义词典(可能需要手动创建)|
|./lua/kagiroi/|kagiroi_kana_speller.lua|利用布局的词典将用户的输入(raw input)处理成平假名|
|./lua/kagiroi/|kagiroi_translator.lua|kagiroi的主翻译器，将平假名翻译成候选|
|./lua/kagiroi/|kagiroi_viterbi.lua|kagiroi整句算法封装，供 kagiroi_translator.lua 使用|
|./lua/kagiroi/|kagiroi.lua|Lua中使用到的一些共性方法|
|./lua/kagiroi/|lru.lua|缓存组件，供 kagiroi_viterbi.lua 使用|
|./lua/kagiroi/|priority_queue.lua|优先队列，供 kagiroi_viterbi.lua 使用|
|./lua/kagiroi/|segmenter.lua|分词器，从Mozc定义文件中自动生成|
|./lua/kagiroi/|pangu.lua|盘古之白滤镜，自动在中英文、数字间添加空格|
|./opencc/|kagiroi_h2k.json|平假名 → 片假名滤镜定义|
|./opencc/|kagiroi_h2k.txt|平假名 → 片假名滤镜数据|
|./opencc/|kagiroi_h2kh.json|平假名 → 半角片假名滤镜定义|
|./opencc/|kagiroi_h2kh.txt|平假名 → 半角片假名滤镜数据|

## 1.将本方案用作其他方案的副翻译器

将本方案用作其他方案的副翻译器，即作为辅助输出，可以在不切换输入方案的情况下快速输出日语，是一个比较方便的功能

实现这个功能的思路是这样：
- 将`kagiroi`添加到主方案的依赖列表中
- 使`kagiroi`的`kagiroi_kana_speller`和`kagiroi_translator`添加到你的`engine`组件列表中，使得`kagiroi`的逻辑介入到主方案中
- 为你的主方案找一个用不到的前缀，分配给`kagiroi`，使用`rime`提供的`affix_segmentor`给以该前缀开始的段落打上`kagiroi`标签，从而被`kagiroi`的`speller`和`translator`所识别并处理

下面说具体操作

1. 添加`kagiroi`依赖到 `schema/dependencies/`
```yaml
# xxx.custom.yaml (你的主方案的custom文件，下同，不再赘述)
patch:
  schema/dependencies/+:
    - kagiroi
```
2. 添加`kagiroi_kana_speller`
```yaml
engine/processors/@before 5: lua_processor@*kagiroi/kagiroi_kana_speller
```
需要注意，@before 5 的意思即为放在`processors`的第5个组件之前，这个数字具体应该是多少，需要根据你的方案确定，但至少需要放在`recognizer`的前面
> ⚠️ DEBUG: 如果配置好后发现可以触发`kagiroi`的`tips`但`preedit`区没有被转换成平假名，很可能是`kagiroi_kana_speller`没有正常工作，一种可能是按键被上游的`processor`处理了，可以尝试提高`kagiroi_kana_speller`的顺序

3. 添加`kagiroi_translator`，该translator会翻译`kagiroi`段落，我们可以把`kagiroi_translator`放在末尾
```yaml
engine/translators/+:
    - lua_translator@*kagiroi/kagiroi_translator
```

4. 添加`affix_segmentor@kagiroi`，用于标识`kagiroi`段落
```
engine/segmentors/@before 6: affix_segmentor@kagiroi
```
这个`affix_segmentor`可以放在`abc_segmentor`的后面，因为`affix_segmentor`会擦除掉段落的`abc`标签，如果放在`abc_segmentor`的前面会使`kagiroi`段落又被`abc_segmentor`写上`abc`标签，最终导致段落被你的主方案处理

配置`kagiroi`，并加上`prefix`和`tips`配置项
```yaml
kagiroi:
  prefix: ok
  tips: 〔カギロイ〕
  tag: kagiroi
  layout: romaji
  speller:
    __include: kagiroi:/alphabet/3_dan
```
这里进行的配置和在`kagiroi.schema.yaml`的`kagiroi`下面的配置是通用的，其中`prefix`和`tips`是提供给`affix_segmentor`的配置，分别是`kagiroi`段落的前缀，和触发`affix_segmentor`时展示的`tips`

这里的前缀使用了`ok`，可以按需进行修改

配置`recognizer`，用于和`affix_segmentor`配合标记`kagiroi`段落
```yaml
 recognizer/patterns/kagiroi: '(^ok[a-zぁ-ゟー\-;]*|[ぁ-ゟー][a-zぁ-ゟー\-;]*$)'
```
需要注意的是`^ok`要和上面`prefix`的配置对应

> | 后面的部分是为了让`partial selection`后剩余的部分也被打上`kagiroi`继续处理

至此配置结束，整体看起来大概是这样
```yaml
patch:
  schema/dependencies/+:
    - kagiroi
  engine/segmentors/@before 5: affix_segmentor@kagiroi
  engine/processors/@before 6: lua_processor@*kagiroi/kagiroi_kana_speller
  engine/translators/+:
    - lua_translator@*kagiroi/kagiroi_translator
  kagiroi:
    prefix: ok
    tips: 〔カギロイ〕
    tag: kagiroi
    layout: romaji
    speller:
      __include: kagiroi:/alphabet/3_dan
  recognizer/patterns/kagiroi: '(^ok[a-zぁ-ゟー\-;]*|[ぁ-ゟー][a-zぁ-ゟー\-;]*$)'
```
## 2.自制一个布局

## 3.用input_mapping来调整拼写

如果使用过罗马字输入法，你可能就会发现，在句子中间只有输入两个`n`才会被转换为ん

这是为了避免 ん ( `n` ) 与 な 行假名发生冲突。如果是在句子末尾，则只需要输入一个`n`，就可以得到以ん结尾的候选，但是此时，输入法的`preedit`区域一般还不会把`n`转换成ん，这是因为输入法还不知道用户的输入是否结束

这种特性很有用，可以帮助我们在末尾输出ん的时候省一个按键

`kagiroi` 通过 `kagiroi/translator/input_mapping` 的配置也支持了这种特性

```yaml
kagiroi:
  translator:
    # Mapping input during translation, it's a convenient way to tweak input 
    # without affecting the behavior of the kana speller
    input_mapping:
      # Explain trailing n as ん, this is useful when using romaji layout
      # since you can avoid typing n twice to get ん
      - xform/^(.*)n$/$1ん/
```
这里定义了一个形式类似`algebra`的正则转换，在`translator`里对`speller`的输出做了处理

这里的`xform/^(.*)n$/$1ん/`意即将句尾出现的`n`解释成ん

> 拼写运算的语法，可以参考 [这里](https://rimeinn.github.io/rime/spelling-algebra.html)

如果用户继续输入a，那么speller将会把`n`和`a`组成`na`得到な，对于`speller`来说，并没有发生歧义，因为翻译阶段发生的事情与拼写阶段无关

`input_mapping`可以实现更多有意思的功能，让我们发挥想象力，实现一个**踊り字**功能

> `踊り字`是重复上一个假名的符号，`ゝ`重复上一个假名，`ゞ`重复上一个假名的浊音形式，例如 `いすゞ` →`いすず`

我们在布局里定义
```yaml
ゝ	7
ゞ	8
```
让7和8分别在speller里输出`ゝ`和`ゞ`，

然后我们在`input_mapping`来实现对`踊り字`的解释

对于表示清音重复的 `ゝ`，规则可以这样写：
```yaml
# 将“任意假名 + ゝ”替换为两个假名
- xform/((.){3})ゝ/$1$1/  # 例如：いゝ → いい
```

对于表示浊音重复的 `ゞ`，规则需要逐一定义，但也非常直观：
```yaml
# 将“假名 + ゞ”替换为对应的浊音重复形式
- xform/たゞ/ただ/
- xform/きゞ/きぎ/
- xform/すゞ/すず/
- xform/はゞ/はば/
# ... 等等
```
这样，我们就在不修改核心拼写逻辑的情况下，轻松实现了对 `踊り字` 的支持

![](https://github.com/user-attachments/assets/53bea4c8-6d4d-4487-81d4-e22a576874c9)


## 4.添加词库
