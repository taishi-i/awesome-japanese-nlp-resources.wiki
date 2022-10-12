## 開発者に選ばれるライブラリの分析
- 日本語言語処理に特化した Python ライブラリを収集（81件）
    - PyPI package のダウンロード数とGitHub のスター数の集計結果 
        - 2022年10月2日時点の情報を収集 
        - [20221002-downloads-japanese_nlp_python_libraries.csv](https://github.com/taishi-i/awesome-japanese-nlp-resources/files/9764855/20221002-downloads-japanese_nlp_python_libraries.csv)

![Untitled presentation](https://user-images.githubusercontent.com/12726223/195354640-f929b1af-d698-4752-aa1e-fe58f07680a7.png)

### jaconv
- ライブラリ詳細：ひらがな、カタカナ、半角、全角の相互変換を行うライブラリ
- リポジトリ：https://github.com/ikegami-yukino/jaconv
- インストール方法
```bash
$ pip install jaconv
```
- 使用方法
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
- ライブラリ詳細：汎用テキスト処理システム MeCab の Python ラッパー
- リポジトリ：https://github.com/SamuraiT/mecab-python3
- インストール方法
```bash
$ pip install mecab-python3 unidic-lite
```
- 使用方法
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

### SudachiPy
- ライブラリ詳細：ワークス徳島人工知能NLP研究所が開発している形態素解析器 Sudachi の Python 版
- リポジトリ：https://github.com/WorksApplications/sudachi.rs
- インストール方法
```bash
$ pip install sudachipy sudachidict_core
```
- 使用方法
```python
>>> import sudachipy
>>> text = '形態素解析の例 '
>>> dict = sudachipy.Dictionary()
>>> tokenizer = dict.create()
>>> result = tokenizer.tokenize(text)
>>> print(result)
<MorphemeList[
<Morpheme(形態素, 0:3, (0, 1204150))>, <Morpheme(解析, 3:5, (0,
672159))>, <Morpheme(の, 5:6, (0, 119135))>, <Morpheme(例, 6:7, (0,
294030))>,
]>
```

### pykakashi
- ライブラリ詳細：ひらがな、カタカナ、漢字をローマ字に変換するライブラリ
- リポジトリ：https://codeberg.org/miurahr/pykakasi
- インストール方法
```bash
$ pip install pykakasi
```
- 使用方法
```python
>>> import pykakasi
>>> text = "形態素解析の例"
>>> kks = pykakasi.kakasi()
>>> result = kks.convert(text)
>>> for token in result:
>>>
print(f"{token['orig']}: {token['hepburn']}")
形態素解析: keitaisokaiseki
の: no
例: rei
```