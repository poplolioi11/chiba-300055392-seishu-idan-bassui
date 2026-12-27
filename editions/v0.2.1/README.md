# 《青洲先生醫談拔萃》（華岡青洲，日本寫本，千葉大學附屬圖書館亥鼻分館，國書 300055392） / Seishū sensei idan bassui — Selections from the Medical Talks of Hanaoka Seishū and Related Texts

**0.2.1 定點補校**　[補校表](ERRATA.md)　·　[逐項紀錄](errata.json)　·　[前版](https://doi.org/10.5281/zenodo.25651917)

本版由 AI 參照原圖補校 7 處。前版裁定保留在原校訂紀錄，請併讀補校表。未經真人全文複核。

This release updates the locations listed in the errata after targeted AI image review. The previous review history is preserved. No human verification has been performed.

《青洲先生醫談拔萃》是千葉大學亥鼻分館所藏日本寫本，國書資料庫著者欄列華岡青洲。抄本以醫談選段起首，接錄京都小林家論腳氣與水腫的文字及〈乳岩辨〉。後半按策次分錄醫學問題與答文，問者、答者的題署分見於不同段落。這些篇章可供比對醫學問答的傳抄、編次與同一問題的不同表述。

一冊 50 幅均可定位原圖，提供逐欄本、閱讀本、TXT、JSON、TSV、TEI XML 與 PDF。兩份 AI 讀稿回圖後另作定點補校，未經人工審定。疑讀另標，未經人工全文校訂。

Seishū sensei idan bassui is a Japanese manuscript at Chiba University catalogued under Hanaoka Seishū. Selections from his medical talks precede a text on beriberi and edema associated with the Kobayashi family of Kyoto and a discussion of breast disease. Numbered medical questions and answers appear in separate sections, each with its own attribution. The manuscript supports comparison of how medical teaching circulated through excerpts and parallel questions and answers.

All 50 frames link to their images. The release includes column and reading editions in TXT, JSON, TSV, TEI XML and PDF. Two independent AI readings checked against the image, with a decision log. Doubtful readings are marked. No full human collation.

**v0.2.1** · [本版下載](https://github.com/poplolioi11/chiba-300055392-seishu-idan-bassui/releases/tag/v0.2.1) · [書誌](https://kokusho.nijl.ac.jp/biblio/300055392) · [IIIF](https://kokusho.nijl.ac.jp/biblio/300055392/manifest) · [GitHub](https://github.com/poplolioi11/chiba-300055392-seishu-idan-bassui)

## 閱讀與查證 · Reading and verification



[閱讀 PDF](reading.pdf)　[純文字](reading.txt)　[逐欄本](columns.txt)　[原圖索引](frames.tsv)

全冊 50 幅，先讀右面，再讀左面，各面由右至左。003 與 005 都題「青洲先生醫談抜萃」，開頭重錄之處各依原幅保留。004 左面僅「青洲先生醫」五字。012 左面起「京師小林家脚気水腫病治法」，014、015 見「薬方」，016 起「乳岩辨」，018 右面另見「血止術」。

以下三段各有題署，策次隨原稿。題內「證」「症」及異寫按欄保留。尾題中的〔 〕標小字。

| 幅號 | 題頭或尾題 | 題署 |
|---|---|---|
| 019 | 儉證百問 | 青洲華岡先生問 |
| 028 | 險症百問 | 謙齋吉益先生答 |
| 040 | 險症百問答 | 青洲先生 |
| 048 | 險證百問〔大尾〕 | |

[逐幅註](frames.tsv)及 book.json 的 note 保存書眉與另筆。可查 006、012、024、033、036 的上眉。003 左面四個主欄之外另有三列粗墨，049 左面只有三列另筆。兩組另筆各自記錄，均不計入 949 主欄。透字不錄。破損與連筆處請循各幅原圖核讀。

逐欄本以〔 〕標小字、旁訓及返點。閱讀本略去可辨的單字小訓與返點，保留正文假名、異體、重文、合文、句讀、數字及夾註。圓括號標註文，｜隔開雙行。〖 〗表暫讀，□ 表未辨。 逐欄本共 949 主欄。閱讀本收有主欄的 003–048，共 46 幅。PDF 頁首連至原圖，頁邊列欄號，長欄分行。小字中「云云」、條次說明及雙行夾註均保留。小訓與註文的區分屬編輯判讀，可對讀[小字索引](small-text.tsv)。

Read the right side first, then the left, from right to left on each side. The index covers all 50 frames. The repeated opening in 003 and 005 is retained twice. Only five characters appear in 004. New sections begin at 012 and 016. The table follows the question and answer headings in 019, 028 and 040 and the closing title in 048, preserving their spelling, attributions and original numbering.

The reading edition covers 949 columns in 46 frames, 003–048. Each PDF page links to its scan. See the frame notes for marginal writing in 006, 012, 024, 033 and 036. The three additional lines in 003 and the three in 049 are recorded separately in the notes and excluded from the column count.

The column edition marks small writing with 〔 〕. The reading edition omits identified reading-order marks and short pronunciation glosses. It keeps inline kana, variant characters, repetition marks, ligatures, numbers, punctuation, abbreviations and annotations. Parentheses mark notes and ｜ separates paired subcolumns. The signs 〖 〗 indicate tentative readings and □ an unread character.

- [版面索引](regions.tsv) 列各幅的圖像區域。x、y 自左上起算，w、h 為寬及高，按 view_width、view_height 與原圖尺寸的比例換算。observed_index 為獨立版面觀察順序。邊界是估計值。
- The region index gives estimated rectangles in pixels on scaled views. It does not supply individual character coordinates.
- [small-text.tsv](small-text.tsv) 列 89 段小字及訓讀標記。start、end 以逐欄原字串 Unicode 碼位從零起算，含括號，終點不含。depth 1 為最外層，2 為其內的註記。欄內位置與讀序不推定為單字座標。
- Small-text offsets include the brackets and count Unicode code points from zero with an exclusive end. Nested notes have greater depth. Column positions do not specify individual glyph coordinates.

## 檔案與限制 · Files and limitations

- [book.json](book.json) 與 [columns.tsv](columns.tsv) 保存逐欄文字。[book.tei.xml](book.tei.xml) 以 pb 標幅、ab 標欄或項目、hi 標小字、unclear 標暫讀、gap 標未辨。XML 已解析及核對字串，未作專門 TEI schema 認證。
- [uncertainty.tsv](uncertainty.tsv) 索引 154 組行內標記，offset 自欄首第 0 個 Unicode 碼位起，含編輯符號。另見 [annotations.tsv](annotations.tsv) 所列 151 則逐幅說明，兩表可重疊，不可相加為錯字數。
- [frames.tsv](frames.tsv) links each IIIF canvas and the source image used for review. SHA-256 values describe those image bytes. [statistics.json](statistics.json) counts marked spans and notes separately.
- [changes.json](changes.json) 列逐題處理與圖像定位，含保留及待核。對讀[初錄版](https://github.com/poplolioi11/chiba-300055392-seishu-idan-bassui/tree/v0.1.0)。 The review log records editorial decisions, including unchanged and unresolved readings.
- JSON and TSV retain the marked columns. TEI XML was parsed and checked against them without a formal TEI schema validation. The uncertainty index counts marked spans from offset zero within each column. Frame notes may overlap with those spans. Neither count measures errors.

## Methods

<p>兩份獨立 AI 讀稿分開封存，逐幅對照原圖，保留校記與疑讀。按原欄區分正文、雙行夾註、眉批和另筆。保留漢字、片假名、重文與可辨的句讀、訓點。蟲損和連筆難定處標疑，透字不錄。</p><p>Two independent AI readings were checked against the scans. Decisions and uncertainties are recorded. Transcription follows the columns and distinguishes the main hand, small notes, marginalia and added writing. Kanji, katakana, repetition signs, visible punctuation and reading marks are retained. Uncertainty is recorded for damage and cursive forms. Show-through is excluded.</p>

## Notes

<p>千葉大學附屬圖書館亥鼻分館藏，81348，DIG-CBUL-11007。館目題「青洲先生医談抜萃」。第 003、005 幅有重錄，兩處分存。第 019、028、040 幅分見問答各段起首。著者欄依館目，合抄各篇題署請參照原圖。未附館方影像。</p><p>Chiba University Library, Inohana Branch, 81348, DIG-CBUL-11007. Source DOI 10.20730/300055392. The catalogue title is 青洲先生医談抜萃. Repeated text in frames 003 and 005 is kept separately. Frames 019, 028 and 040 mark successive sections of questions and answers. Consult the headings for individual attributions. Library images are excluded.</p>

無人工全文雙校、專家審定或準確率測量。字形以可編碼近似形式表達。影像與私人工作檔未附，未提供完整重跑流程。Independent AI readings may share errors. No expert certification, accuracy estimate or complete reproduction workflow is provided.

## 引用和訂正 · Citation and corrections

曲宸宇（Chen-Yu Chu，GitHub [poplolioi11](https://github.com/poplolioi11)）整理。Chu, Chen-Yu (2026). *《青洲先生醫談拔萃》（華岡青洲，日本寫本，千葉大學附屬圖書館亥鼻分館，國書 300055392） / Seishū sensei idan bassui — Selections from the Medical Talks of Hanaoka Seishū and Related Texts*. v0.2.1. GitHub. https://github.com/poplolioi11/chiba-300055392-seishu-idan-bassui/releases/tag/v0.2.1

請透過 [GitHub Issues](https://github.com/poplolioi11/chiba-300055392-seishu-idan-bassui/issues) 提供版本、幅欄、現讀、建議讀法與原圖依據。Use the version URL and column ID to report a correction. See [rights](LICENSE.md).
