# 座標OCR（COORDOCR）

PDF・写真の座標表を切り抜き、PC内のAIで読み取り、原画像と照合・修正してSIMAへ出力するWindowsアプリです。一般の表はExcel・CSVに出力できます。

**v1.2.1 正式版／使用期限なし**

[English overview](#english) · [GLM-OCR guide](#reading-survey-coordinate-tables-with-glm-ocr)

## ダウンロード / Download

| 言語 / Language | ZIP (各約2.12 GB / each) | 起動ファイル / Run |
| --- | --- | --- |
| 日本語 | [COORDOCR-v1.2.1-ja.zip](https://github.com/chosashi-tsurumi/coordocr/releases/download/v1.2.1/COORDOCR-v1.2.1-ja.zip) | `座標OCR.exe` |
| English | [COORDOCR-v1.2.1-en.zip](https://github.com/chosashi-tsurumi/coordocr/releases/download/v1.2.1/COORDOCR-v1.2.1-en.zip) | `COORDOCR.exe` |

使いたい言語のZIPを1つ選んでください。機能とOCRモデルは共通です。画面の言語は固定です。

Choose one ZIP. Both editions have the same features and OCR model. The interface language is fixed.

[最新リリース](https://github.com/chosashi-tsurumi/coordocr/releases/latest) ／ [公式配布ページ・操作案内](https://chosashi-tsurumi.jp/coordocr?utm_source=github&utm_medium=referral&utm_campaign=coordocr&utm_content=readme_ja)

GitHubの「Source code」ではなく、上記の配布ZIPを選んでください。

## 主な機能

- PDF・写真から座標表を切り抜き、四隅指定によるゆがみ補正、離れた列の横結合
- 対象画像を選んでOCRし、原画像と見比べながら点名・座標を修正
- 不要な切り抜き画像を一覧から削除して切り抜き直し
- 点名のプリフィクス・連番設定、SIMA出力、座標一覧のCSV・Excel保存
- CPU・CUDA・Vulkan対応（初期設定はCPU）

## 動作環境

Windows 11 64bit（x64）、RAM16GB以上、空き容量8GB以上＋作業データの保存分を目安にしてください。

CPUのみの場合は、**Intel第12世代以降の上位モデル、またはAMD Zen 4世代の8コア以上**が目安です。古いCPUやコア数の少ないCPUでは、極端に遅い・停止したように見える・完了しない場合があるため、CPUのみでの利用を避けてください。

初期設定はCPUです。GPU利用には対応ドライバーが必要です。書き込み可能な場所へ展開すれば、通常は管理者権限なしで起動できます。ダウンロード後のOCR・SIMA出力はオフラインで利用できます。

## 使い方

1. 日本語版のZIPを「すべて展開」し、`座標OCR.exe`を起動します。
2. 「PDF・写真を開く」で資料を選び、**見出しを除いた点名・X・Yのデータ行だけ**を囲んで「切り抜き」を押します。
3. 「読み取り・確認」で対象画像にチェックし、OCRを実行します。
4. 元資料と照合し、修正するセルをダブルクリックします。プロットで点の位置も確認できます。
5. SIMAの出力時にファイル名と保存先を指定します。チェックした画像が出力対象です。

一般の表は「表全体（Excel・CSV）」を選びます。列数や列の位置が変わるところで分けて切り抜いてください。Excelは画像ごとに別シート、CSVは画像ごとに別ファイルで保存します。

切り抜き直す場合は「表示中の画像を一覧から削除」を使います。元資料・保存済み画像・履歴は残り、出力済みファイルは変わりません。

画像や座標一覧は配布フォルダ内の`data`へ保存されます。更新時は旧版とは別のフォルダへ展開し、旧版の`data`を保管してください。保存済み作業の再開機能はありません。

## 注意事項

- 読取・出力結果は必ず元資料と照合し、業務上重要な判断をアプリの結果だけで行わないでください。
- 利用環境や資料によって、正常に動作しない、または処理に時間がかかる場合があります。
- 四隅補正では紙の折れ・波打ちは補正できません。
- EXEは未署名のため、Windowsで警告が表示される場合があります。

## 質問・不具合報告

[座標OCR専用Googleフォーム](https://docs.google.com/forms/d/e/1FAIpQLScKcNl2N-g1etGMZigus0Ck8GP5lEX3IcysscK9PXw_t1vo-Q/viewform?usp=header)へお寄せください。

配布元：[土地家屋調査士 鶴見事務所](https://chosashi-tsurumi.jp/)

このリポジトリは配布用です。アプリのソースは非公開です。同梱ソフトウェア・モデルのライセンスはZIP内の`licenses`をご確認ください。

## English

COORDOCR is a Windows app that extracts point IDs and X/Y coordinates from tables in PDFs and photos. OCR runs locally on your PC and works offline after download. You can check and correct the results against the original image before exporting them.

- Crop the data rows of a coordinate table and correct perspective in photos by selecting four corners.
- Review point IDs and X/Y values alongside the original image, then apply any corrections.
- Export selected tables in SIMA format. CSV and Excel copies of the coordinate lists are saved in the app's `data` folder.

The official guide is in Japanese. Full-table mode exports one Excel sheet or CSV file per image. COORDOCR requires 64-bit Windows 11 (x64). We recommend at least 16 GB of RAM and 8 GB of free disk space, plus space for your project data. CPU mode is enabled by default. Compatible GPUs can use CUDA or Vulkan.

To get started, download the [English ZIP](https://github.com/chosashi-tsurumi/coordocr/releases/download/v1.2.1/COORDOCR-v1.2.1-en.zip), extract the entire archive, and run `COORDOCR.exe`. Always check the results against the original document before using them.

[Official download page and illustrated guide (Japanese)](https://chosashi-tsurumi.jp/coordocr?utm_source=github&utm_medium=referral&utm_campaign=coordocr&utm_content=readme_en)

### Reading survey coordinate tables with GLM-OCR

[GLM-OCR](https://huggingface.co/zai-org/GLM-OCR) can read a cropped survey table and return its rows as HTML. If you are building your own tool, you can use this workflow with your local survey formats. In SIMA mode, COORDOCR v1.2.1 expects **one point ID and two coordinates per row**.

#### Prepare the image

1. **Read the headings before cropping.** Record the column order, units, coordinate system and any offsets printed above the table. For example, `Point | Northing | Easting` and `Point | Easting | Northing` look equally plausible after the headings are removed.
2. **Start with a clear image.** COORDOCR renders PDF pages at 360 dpi. For photos, it applies the camera's orientation and works at the original resolution. Zoom in to check that minus signs and decimal points are visible.
3. **Straighten the table.** Rotate a tilted scan until the rows are horizontal. If the edges converge in a phone photo, use the four-corner correction described below.
4. **Crop one table at a time.** Keep complete data rows and all three columns. Exclude titles, headings, notes and adjacent tables. Save the crop as a PNG. For long tables, split between rows and keep the crops in order.

#### Add four-corner correction for phone photos

A useful feature in COORDOCR is a preview that lets the user compare the original and corrected images before running OCR. To implement it in your own tool, follow these steps.

1. Ask the user to click the four corners of the data area in order, **top left → top right → bottom right → bottom left**.
2. Map those points to the corners of a rectangle in the same order. Use the longer of the top and bottom edges for the width, and the longer of the left and right edges for the height.
3. Compute the transform with OpenCV's `getPerspectiveTransform` and apply it with `warpPerspective`. Keep the original image for comparison.
4. Preview the result. Check that the rows are straight and that no digits or signs were clipped along the edges.

This works for flat sheets photographed at an angle. For folds or curved pages, flatten the sheet and retake the photo.

#### Run GLM-OCR locally

COORDOCR uses [llama.cpp](https://github.com/ggml-org/llama.cpp) with [GLM-OCR-Q8_0.gguf and its matching mmproj file](https://huggingface.co/ggml-org/GLM-OCR-GGUF/tree/main). With both files in the current directory and `llama-server` on your PATH, start a local server.

```sh
llama-server -m GLM-OCR-Q8_0.gguf --mmproj mmproj-GLM-OCR-Q8_0.gguf --host 127.0.0.1 --port 8080 --ctx-size 8192 --parallel 1 --image-max-tokens 1024
```

Send the PNG first, followed by the exact prompt **`Table Recognition:`**. Post this JSON to `http://127.0.0.1:8080/v1/chat/completions`. Replace `BASE64_PNG` with the Base64-encoded bytes of the cropped PNG.

```json
{
  "messages": [{
    "role": "user",
    "content": [
      {"type": "image_url", "image_url": {"url": "data:image/png;base64,BASE64_PNG"}},
      {"type": "text", "text": "Table Recognition:"}
    ]
  }],
  "temperature": 0,
  "max_tokens": 6144,
  "stream": false,
  "stop": ["</table>"]
}
```

#### Check the result before exporting

Read `choices[0].message.content` with an HTML parser. The stop sequence can leave out the closing `</table>` tag. If the response hits the token limit or ends mid-row, retry with a smaller crop.

- Check the row count and point IDs against the original. Flag missing, duplicated or merged rows for review.
- Keep coordinate values as text during review to preserve signs and trailing zeros. Check **every digit** against the image. A misread number can still be valid.
- Map the columns using the original headings. For example, if the source lists northing first and your CAD software expects easting first, swap the two columns on export. Changing column order does not transform coordinates.
