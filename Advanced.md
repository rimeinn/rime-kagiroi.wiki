本页面主要针对 kagiroi 的一些稍复杂的用法做出说明
> ⚠️ 本页面暂未编辑完成

## 0.kagiroi文件说明
为了更好的理解其他的功能，有必要对kagiroi的所有文件有个大致的了解

文件列表和说明如下，为简略起见，使用 `./`代表Rime的用户配置文件路径

| 路径 | 文件名 | 说明 |
| :--- | :--- | :--- |
|./|kagiroi.schema.yaml|kagiroi方案定义|
|./|kagiroi.dict.yaml|用户自定义短语词库|
|./|kagiroi.yaml|kagiroi的一些通用配置|
|./|kagiroi_romaji.schema.yaml|罗马字布局定义(引导Rime生成布局词典的prism，下同)|
|./|kagiroi_romaji.dict.yaml|罗马字布局(词典)|
|./|kagiroi_ansikana.schema.yaml|ANSI假名布局定义|
|./|kagiroi_ansikana.dict.yaml|ANSI假名布局(词典)|
|./|kagiroi_ansikana.schema.yaml|ANSI假名布局定义|
|./|kagiroi_ansikana.dict.yaml|ANSI假名布局(词典)|
|./|kagiroi_szromaji.schema.yaml|SZ罗马字布局定义|
|./|kagiroi_szromaji.dict.yaml|SZ罗马字布局(词典)|
|./|kagiroi_kanji.schema.yaml|汉字定义(引导Rime生成汉字词典的prism)|
|./|kagiroi_kanji.dict.yaml|汉字词典|
|./lua/kagiroi/dic.userdb|所有文件|leveldb形式储存的Mozc词典及链接矩阵数据|
|./lua/kagiroi/|kagiroi_dict.lua|访问mozc数据|
|./lua/kagiroi/|kagiroi_kana_speller.lua|利用布局的词典将用户的输入(raw input)处理成平假名|
|./lua/kagiroi/|kagiroi_translator.lua|将平假名序列翻译成候选词|
|./lua/kagiroi/|kagiroi_viterbi.lua|根据输入构建viterbi格(lattice)，利用KSP算法获得句子候选和前缀候选|
|./lua/kagiroi/|kagiroi.lua|Lua中使用到的一些共性方法|
|./lua/kagiroi/|lru.lua|缓存组件，kagiroi_viterbi.lua中有使用|
|./lua/kagiroi/|priority_queue.lua|优先队列，kagiroi_viterbi.lua中有使用|
|./lua/kagiroi/|segmenter.lua|分词器，从Mozc定义文件中自动生成|
|./opencc/|kagiroi_h2k.json|平假名->片假名滤镜定义|
|./opencc/|kagiroi_h2k.txt|平假名->片假名滤镜数据|
|./opencc/|kagiroi_h2kh.json|平假名->半角片假名滤镜定义|
|./opencc/|kagiroi_h2kh.txt|平假名->半角片假名滤镜数据|


## 1.将本方案用作其他方案的副翻译器

## 2.自制一个布局

## 3.用projection来处理拼写的微妙情况

## 4.添加词库
