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

## 2.自制一个布局

## 3.用input_mapping来调整拼写

如果使用过罗马字输入法，你可能就会发现，在句子中间只有输入两个`n`才会被转换为ん

这是为了避免 ん ( `n` ) 与 な 行假名发生冲突，同时如果是在句子末尾，则需要输入一个`n`，就可以得到以ん结尾的候选，但是此时，输入法的`preedit`区域一般还不会把`n`转换成ん，这是因为输入法此时还不知道用户的输入是否结束

这种特性很有用，可以帮助我们在末尾输出ん的时候省一个按键

kagiroi 通过 kagiroi/translator/input_mapping 的配置也支持了这种特性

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
这里定义了一个形式类似`algebra`的正则转换，在translator里对speller的输出做了处理

这里的`xform/^(.*)n$/$1ん/`意即将句尾出现的n解释成ん

如果用户继续输入a，那么speller将会把n和a组成na得到な，对于speller来说，并没有发生歧义，因为翻译阶段发生的事情与拼写阶段（speller）无关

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
