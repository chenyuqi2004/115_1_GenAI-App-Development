# 第 9 週作業｜文件清理、切塊與來源回查

我選了一份虛構的「資管系二手書義賣活動說明」，因為裡面有很多日期、時間、百分比和人數，很適合檢查清理有沒有刪掉內容、切塊會不會把數字切斷。
同一份文件固定 chunk_size=120，只把 overlap 從 0 改成 40。overlap=0 時，取書截止日「2026年12月11日」被切成「12月1」和「1日」兩段；overlap=40 時，這個日期完整出現在同一段，代價是片段從 4 個變 5 個，有重複文字。
限制：App 和 Notebook 都是自動化執行（Streamlit AppTest、nbclient），**還沒有用真人瀏覽器操作**；文件是 AI 寫的虛構資料；全程 0 次 API，沒有測 AI。

## 繳交檔案

| 檔案 | 內容 |
|---|---|
| [二手書義賣活動說明.txt](二手書義賣活動說明.txt) | 原文件（UTF-8，442 字元），故意放了 tab、行首空白和連續 3 個空白行 |
| [chunks_size120_overlap0.json](chunks_size120_overlap0.json) | App 輸出，size=120、overlap=0 |
| [chunks_size120_overlap40.json](chunks_size120_overlap40.json) | App 輸出，size=120、overlap=40 |
| [cleaned_text.txt](cleaned_text.txt) | 清理後文字（435 字元），**保留給第 10 週**貼進語意搜尋 App |
| [學生版 Notebook](../生成式AI應用開發_第09週_文件處理與資料前處理_課堂簡化版_修訂版_學生版.ipynb) | 已完成練習 A、活動 B 觀察表，並執行完畢；第 6-3 節讀回本資料夾的兩份 JSON |
| [student/app.py](../week09_document_revised/student/app.py) | 同一個 App，只放入練習 A 的 `clean_text` |

## 實測紀錄（Notebook 7-2）

| 項目 | 我的實測紀錄 |
|---|---|
| 用途／文件來源／授權 | 用途：練習讀取、清理、切塊與回查。文件是 2026-11-18 由 Claude Code 撰寫的虛構活動說明，沒有真實個資，可自由使用。 |
| Python 與套件實際版本、啟動命令 | macOS／Python 3.14.10／Streamlit 1.63.0／pypdf 6.18.1／python-docx 1.2.0，`pip check` 顯示 No broken requirements found。環境建在 `week09_document_revised/.venv`。啟動：`cd week09/week09_document_revised`，`source .venv/bin/activate`，`python -m streamlit run student/app.py`。 |
| 原文日期／數字核對 | 原文和清理後文字的數字依序比對完全相同（共 30 個，如 2026年12月9日、30%、15%、50元、300本、12人、80%／20%、M302、12月18日）。清理只改了空白：tab 變成一個空白、行首兩個空白刪掉、3 個空白行縮成 1 個，所以 442 → 435 字元。 |
| 同份文件：size、overlap、字元數、chunk 數（兩組） | 第一組：size 120、overlap 0、435 字元、4 個 chunk。第二組：size 120、overlap 40、435 字元、5 個 chunk。兩份 JSON 讀回後每段都符合 `text == cleaned_text[start:end]`，兩份的 cleaned_text 也和 cleaned_text.txt 相同。 |
| 問題／兩組支持答案的 chunk_id（start–end）與原文 | 問題：**沒賣出的書要在什麼時候前取回？** 答案：2026年12月11日下午5點前。<br>overlap=0：要合併 chunk 2（240–360）的結尾「未賣出的書請在2026年12月1」和 chunk 3（360–435）的開頭「1日下午5點前到M302取回」才找得到答案。只看 chunk 2 會誤以為是「12月1」。<br>overlap=40：chunk 4（320–435）就有完整的「未賣出的書請在2026年12月11日下午5點前到M302取回」。<br>回原文件核對，日期是 2026年12月11日、時間是下午5點，兩組片段都和原文相同。 |
| 邊界例子與選擇理由 | overlap=0 有兩個交界剛好切在數字上：chunk 1／2 在「最低｜售價50元」（240），chunk 2／3 在「2026年12月1｜1日」（360）。我選第二個當邊界實例，因為切斷後的前半段會被誤讀成另一個日期（12月1日）。overlap=40 時，「最低售價50元」完整出現在 chunk 2（160–280），「12月11日」完整出現在 chunk 4。 |
| 錯誤或邊界：輸入→預期→實際→修正→重測 | ① overlap=120（等於 size）→ 預期拒絕 → 實際顯示「overlap須滿足0 <= overlap < chunk_size」，沒有結果也沒有下載 → 改回 40 重測，成功產生 5 個 chunk。② 先成功一次再送出 overlap=120 → 預期清掉舊結果 → 實際下載按鈕從 2 個變 0 個，沒有沿用舊結果。③ 用 cp950 讀 UTF-8 檔 → 預期解碼失敗而不是亂碼 → 實際顯示「'cp950' codec can't decode byte 0x87」→ 改回 utf-8-sig 就正常。④ 只有空白、tab 和換行的檔案 → 預期拒絕 → 實際顯示「清理後須有1到20000字元」。 |
| 清理後文字是否已保留給第 10 週 | 是，[cleaned_text.txt](cleaned_text.txt)。段落之間以一個空白行分隔，共 5 段（標題 1 段、內文 4 段）。 |
| 尚存限制、已測／未測項目 | **已測：** 練習 A 自我檢查通過；整本 Notebook 用 nbclient 從頭執行，沒有錯誤；App 用 Streamlit AppTest 操作（上傳、送出、讀取 session_state 結果）；兩份 JSON 讀回並核對 start:end；4 個錯誤和邊界情況。<br>**未測：** 真人在瀏覽器裡上傳、按下載按鈕存檔（JSON 是用和下載按鈕相同的 `json.dumps(record, ensure_ascii=False, indent=2)` 存出來的）；PDF／DOCX 格式的作業文件；Colab；部署。<br>**API：** 0 次，未測 AI。<br>**限制：** 字元切塊不看語意，會把數字切斷；overlap 能減少這種情況，但會增加重複，也不保證一定不切斷。片段看起來比較完整，不代表第 10 週的搜尋會比較準。 |

## AI 協助說明

Claude Code 協助了以下工作：撰寫 `clean_text`、撰寫虛構文件、建立環境、用 AppTest 操作 App 產生兩份 JSON 並測試邊界情況、執行 Notebook、填寫活動 B 觀察表和本 README。我需要自己用瀏覽器實際操作一次，確認結果一致。
