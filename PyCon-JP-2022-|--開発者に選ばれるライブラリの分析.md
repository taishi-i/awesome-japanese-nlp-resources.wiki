## 開発者に選ばれるライブラリの分析
- 2022年10月2日 時点の情報を収集 
- 日本語言語処理に特化した Python ライブラリを収集（81件）
- PyPI package のダウンロード数とGitHub のスター数の集計結果 [20221002-downloads-japanese_nlp_python_libraries.csv](https://github.com/taishi-i/awesome-japanese-nlp-resources/files/9764855/20221002-downloads-japanese_nlp_python_libraries.csv)

### jaconv
リポジトリ：https://github.com/ikegami-yukino/jaconv

インストール方法
```bash
$ pip install jaconv
```

使用方法
```python
>>> import jaconv
>>> text = "かたかな"
>>> kata = jaconv.hira2kata(text)
>>> print(kata)
カタカナ
>>> text = "ヒラガナ"
>>> hira = jaconv.kata2hira(text)
>>> print(hira)
ひらがな
```

### mecab-python3
リポジトリ：https://github.com/SamuraiT/mecab-python3

インストール方法
```bash
$ pip install mecab-python3 unidic-lite
```

使用方法
```python
>>> import MeCab
>>> text = '形態素解析の例'
>>> tagger = MeCab.Tagger()
>>> result = tagger.parse(text)
>>> print(result)
形態 ケータイ ケイタイ 形態 名詞-普通名詞-一般
素 ソ ソ 素 接尾辞-名詞的-一般
解析 カイセキ カイセキ 解析 名詞-普通名詞-サ変可能
の ノ
ノ
の 助詞-格助詞
例 レー レイ 例 名詞-普通名詞-一般
1
EOS
```
