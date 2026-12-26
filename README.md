# 《和田恭仲先生記聞》轉錄（京都大学附属図書館 富士川文庫，年代未詳寫本）

## Wada Kyōchū Sensei kibun, an undated manuscript in the Fujikawa Collection at Kyoto University Library

曲宸宇 · Chen-Yu Chu  |  v0.2.0  |  AI 校讀本 · AI-reviewed transcription

《和田恭仲先生記聞》是記錄醫案與診療見聞的日文寫本。京都大學富士川文庫藏本的著者欄作「門人筆記」，未列筆記者姓名。正文以漢字夾片假名書寫，欄上另有短註。本資料集按影幅與直欄定位，保留原字、異讀、缺口與旁記，可供比對醫案的分條方式和師門記錄的傳寫。全冊 24 幅、404 欄，AI 校讀後仍有 837 筆疑讀和 12 筆缺口，未經人工通校。

Wada Kyōchū Sensei kibun records clinical cases and observations in Japanese. The Kyoto University Library catalogue credits the notes to a pupil or pupils without naming a compiler. Short notes above the vertical columns can complicate the identification of case boundaries. The dataset links the diplomatic text, reading text and variant readings to the 24 images of this undated manuscript in the Fujikawa Collection. Its 404 columns retain 837 uncertainty annotations and 12 gaps after AI review. The text has yet to undergo full human collation.

## 檔案導讀 · Files

- `text.txt`　原字版，按幅、按欄排列。  Diplomatic text by image and column.
- `text-reading.txt`　正文閱讀版。  Reading text with recorded display marks.
- `document.json`　原字、疑讀、缺口、影幅連結及定位資訊。  Text, uncertainties, gaps and canvas references.
- `text.tei.xml`　TEI P5，欄號與 JSON 對應。  TEI with matching column IDs.
- `source-annotations.tsv`　原件標記，含不在閱讀版顯示的點畫。  Includes non-displaying marks.
- `NOTES.md` · `METHODS.md` · `RIGHTS.md`　底本說明、方法及權利。  Source notes, methods and rights.
- `CITATION.cff` · `SHA256SUMS`　引用與完整性校驗。  Citation and checksums.

## 查一處疑字 · Inspect an uncertain reading

在 document.json 搜尋 p011-c004，查看「家」「方」的候選讀法，再與 p011-c007 條首的「一」對讀。依幅內 id 回查館方第 11 幅。

Find p011-c004 in document.json to inspect alternatives for 家 and 方. Compare the opening 一 of p011-c007 on the same canvas. The image identifier links to the source.

[京都大学附属図書館所蔵『和田恭仲先生記聞』](https://rmda.kulib.kyoto-u.ac.jp/item/rb00005860)

<!-- ancient-archive-citation:start -->

## 版本與引用 / Version and citation

引用本次轉錄請使用 [v0.2.0 版本 DOI](https://doi.org/10.5281/zenodo.25664080)。查閱同一作品的歷次版本，請使用[全版本 DOI](https://doi.org/10.5281/zenodo.25664079)。

Cite [v0.2.0](https://doi.org/10.5281/zenodo.25664080) for this transcription. The [series DOI](https://doi.org/10.5281/zenodo.25664079) links all versions.

封包內的校驗清單適用於 [GitHub 固定發行包](https://github.com/poplolioi11/wada-kyochu-sensei-kibun-kyoto-rb00005860/releases/tag/v0.2.0)和 Zenodo 的同一份 ZIP。主分支的說明與引用資料會隨封存資訊更新。

The checksums in the release apply to the identical ZIP on GitHub and Zenodo. Documentation and citation metadata on the main branch may be updated after archiving.

<!-- ancient-archive-citation:end -->
