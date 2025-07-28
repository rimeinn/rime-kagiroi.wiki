本页面主要针对 kagiroi 的功能及相关配置项作出说明


## 1.输入片假名
词库中存在片假名候选，不过和其他日语输入法一样，用户也可以通过快捷键将编辑区的文本变成片假名从实现快速输入

切换方式如下：
| 快捷键 | 模式  | 状态栏显示 |
| :--- | :--- | :--- |
| `Control+u` | **默认**  |![平假名模式](https://github.com/user-attachments/assets/c6653862-5a8a-4bd5-aecf-e003882a600f) |
| `Control+i` | **片假名**  |![片假名模式](https://github.com/user-attachments/assets/98ca6ae1-ef40-4e03-bc43-4f4dcf6b2de8) |
| `Control+o` | **半角片假名**  |![半角片假名模式](https://github.com/user-attachments/assets/85c5c6de-516a-459e-9327-47fdc344d035) |

## 2.切换布局
kagiroi中预置了三种布局可以切换
1. romaji 罗马字，适配了训令式和赫本式的罗马字输入方式，与主流罗马字输入方式大体相同，除了下面两点改动
 - `q`可以输入长音
 - `x`可以输入拨音
2. ansikana 适配ANSI键盘的假名布局 [查看定义](https://github.com/rimeinn/rime-kagiroi/blob/main/kagiroi_ansikana.dict.yaml)
3. szromaji 作者自定义的一套扩展假名布局

#### 如何切换？
布局的设置定义在文件`kagiroi.schema.yaml`中，可以直接修改，或者通过创建一个`kagiroi.custom.yaml`通过patch的方式修改

后者更好，因为这样更新方案的时候就不会被替换了

找到文件的末尾 `kagiroi/layout` 配置项， 修改成希望的值即可
```yaml
kagiroi:
  layout: ansikana
```
需要额外注意的是，ansikana布局比较特殊，它需要用到数字和某些标点符号键，即所谓的四段式布局，需要额外做以下额外调整

找到下方的 `kagiroi/speller` 配置项，将其配置成 `__include: kagiroi:/alphabet/4_dan` 以使kagiroi的speller能正确处理额外的按键
```yaml
kagiroi:
  speller:
    # __include: kagiroi:/alphabet/3_dan
    # use 4_dan if you want to use ansikana or other layout that requires 4 rows of keys
    __include: kagiroi:/alphabet/4_dan
```

rime本身的speller也需要知道额外按键的存在，找到上方的 `speller`，将其配置成 `__include: kagiroi:/alphabet/4_dan_hira`
```yaml
speller:
  # __include: kagiroi:/alphabet/3_dan_hira
  # use 4_dan_hira if you want to use ansikana or other layout that requires 4 rows of keys
  __include: kagiroi:/alphabet/4_dan_hira
```

由于数字和部分的符号键被占用，标点处理器的配置也需要做调整以让出键位，找到 `punctuator`，将其配置成 `__include: kagiroi:/alphabet/4_dan_hira`
```yaml
speller:
  # __include: kagiroi:/alphabet/3_dan_hira
  # use 4_dan_hira if you want to use ansikana or other layout that requires 4 rows of keys
  __include: kagiroi:/alphabet/4_dan_hira
```

这样我们就把kagiroi的键位布局调整成了ANSI键盘的假名布局，当然，如果不是用到4段式键盘的布局，只需要改`layout`的值就可以了




