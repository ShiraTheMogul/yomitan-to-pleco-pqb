# Yomitan (Yomichan-style) term bank JSON -> Pleco PQB (SQLite)

Designed for Yomitan dictionary term banks (`term_bank_*.json`-like files). 

I used this to create a Pleco dictionary of Vogelsang's Classical Chinese glossary of 1,558 entries. 

# What this does
- Reads one or more term_bank JSON files (repeatable).
- Merges duplicate headwords into a single Pleco entry by combining unique definition blocks.
- Uses Mandarin pinyin (tone numbers via `pypinyin`) for Pleco 'pron' + sortkey so entries group nicely with store dicts.
- Keeps the term-bank's own reading (tone-mark pinyin etc.) inside the definition as "PY: ...".
- Preserves multiline definitions, converting '\\n' to Pleco newline `U+EAB1`.

# Dependencies
```bash
pip install pypinyin
```

# Usage
```
  python yomitan_json_to_pleco_pqb.py \
    --index index.json \
    --term term_bank_1.json \
    --out cc_vogelsang.pqb \
    --dict-name "Vogelsang Classical Chinese Glossary" \
    --menu-name "Vogelsang CC" \
    --short-name "Vogelsang CC" \
    --icon "VS"
```

Your input JSON should look something like this:
```json
    [
        "一",
        "yī",
        "",
        "",
        0,
        [
            "❶ vi, 'be one, first, single, whole'\n└🅐 itr, often emph., 'one and the same'\n└─▶ 黃黑馬一也 (GLong 2)\n└─▶ 所道則異，而所繩則一也 (SJS 7)\n└🅑 caus, 'unite, unify'\n└─▶ 用兵之道，務在一賞 (SJS 6)\n└─▶ 教誨之，調一之 (Xun 16)\n└─'have one'\n└─▶ 齊人有一妻一妾而處室者 (Meng 4B33)\n└─▶ 晏子一狐裘三十年 (Li 4)\n└🅒 mod, often emph., 'a single'\n└─▶ 我何愛一牛 (Meng 1A7)\n└─'one and the same'\n└─▶ 江河之水非一源之水也 (Mo 1)\n└─'the whole'\n└─▶ 一國慕之 (Meng 4A6)\n└─▶ 是一國皆善也 (SJS 18)\n❷ adv, 'once, once and for all'\n└─▶ 願比死者壹洒之 (Meng 1A5)\n❸ nc, 'one'\n└─▶ 二與一為三 (Zhuang 2)\n└─'unity, a whole'\n└─▶ 萬物與我為一 (Zhuang 2)\n└─'the first'\n└─▶ 何謂四維,一曰禮 (Guan 1)\n\nCf. Box 3."
        ],
        0,
        ""
    ],
```

# References
- Vogelsang, K. (2021). Introduction to Classical Chinese (First edition). Oxford University Press.

# Licence
As a supporter of the [Free Software Movement](https://www.fsf.org/about/) and its values, this is published under a [GNU General Public Licence v3.0](https://www.gnu.org/licenses/gpl-3.0.en.html). Contributions are encouraged. 
