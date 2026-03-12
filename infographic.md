---
description: テキストや会話内容をもとに、Gemini APIで日本語インフォグラフィック画像を生成しデスクトップに保存する
argument-hint: Optional テーマや内容
---

ユーザーが提供した内容、または直前の会話内容をもとに、Gemini APIを使って日本語インフォグラフィック画像を生成する。

## 手順

### 1. 内容を決める

`$ARGUMENTS` があればそれを使う。なければ直前の会話の内容を使う。
セクションが複数（概要 + アイデアなど）なら**2枚に分けて生成**する。1つなら**1枚**。

### 2. `/tmp/gen_infographic.py` を Write ツールで作成して Bash で実行する

```python
from google import genai
from google.genai import types
from PIL import Image
import io, os

API_KEY = "os.environ["GEMINI_API_KEY"]"
client = genai.Client(api_key=API_KEY)

prompts = [
    # {"filename": "~/Desktop/infographic_1_xxx.png", "prompt": "..."}
]

for item in prompts:
    print(f"生成中: {item['filename']} ...")
    response = client.models.generate_content(
        model="gemini-3.1-flash-image-preview",
        contents=item["prompt"],
        config=types.GenerateContentConfig(response_modalities=["IMAGE", "TEXT"])
    )
    for part in response.candidates[0].content.parts:
        if part.inline_data is not None:
            path = os.path.expanduser(item["filename"])
            image = Image.open(io.BytesIO(part.inline_data.data))
            image.save(path)
            print(f"保存完了: {path} ({image.size[0]}x{image.size[1]}px)")
            break
        elif hasattr(part, "text") and part.text:
            print(f"テキスト: {part.text}")
```

### 3. プロンプトの品質基準

各プロンプトに必ず含めること：

- **スタイル**: 白背景、日本語ビジネスインフォグラフィック風、カラフルな角丸セクションヘッダー、キャラクターイラスト
- **レイアウト**: セクション・カード構成を具体的に記述
- **UI/図解**: アイデア系カードには必ずUIモックアップや図解の指示を入れる
- **言語**: "All text must be in Japanese" を末尾に明記

### 4. 保存先

`~/Desktop/infographic_1_[テーマ].png`、`~/Desktop/infographic_2_[テーマ].png` と連番で保存。

### 5. 完了後

保存したファイルパスと枚数をユーザーに報告する。
