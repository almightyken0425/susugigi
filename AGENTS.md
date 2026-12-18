# SuSuGiGi 產品指令

- 本 repo 是頂層 Product git。
- 本 repo 承載提案與規劃。
- 本 repo 也承載 Roadmap。
- 專案管理位於工作區根層。

## 多層 git 邊界

- 各 module 層皆為獨立 git。
- 依公司 `company-impact` 核對有效層與 `~/Doc/ai-company/company_control/data/products/products_registry.md` 的配對。
- 不在本 repo 追蹤 module 內容。
- 跨層分支必須逐字一致。
- 配對 commit 使用相同內容。
- 合併一律等待使用者明示。

## 命名規則

- 對外產品顯示名稱為 `Swish`，所有語系一致。
- `SuSuGiGi` 維持內部產品識別，改名依據見 `no1_product_initiation/no4_brand_name.md`。
- GitHub repository 與正式 checkout 資料夾使用 `susugigi`。
- 自建資料夾與檔名使用 `snake_case`。
- 前後關係使用不補零的 `noN_` 前綴。
- `no0_` 保留給入口與總覽。
- `no99_` 保留給封存內容。
- 原始匯入資料保留來源檔名，避免失去稽核依據。

## 動工路由

- 依任務核對適用的前置成果。涉及產品變更時，以 `product-scope` 查明影響，搭配公司方法核對產品配對。
- 已確認的適用決議可沿用。需求、產品地圖或模組對應有缺口時，只補查受影響部分。
- 設定遷移不改產品語意。
- 所有 Markdown 必須使用 `doc-markdown`。
- Spec 路徑另使用 `code-spec`。
- 記帳 App 的 Quality Git 已重建測試母體與測試準備規則。
- 現行入口見 `no6_product_quality/no2_accounting_app/AGENTS.md`。
- 舊版 Quality 內容與舊測試 Skills 封存於 `no99_archive/manual_qa/no99_archive/`，不得當作使用中的方法。

## 產品術語

- 付費等級只用以下形式。
  - `LEVEL_0`
  - `LEVEL_1`
  - `LEVEL_2`
  - `LEVEL_3`
  - `LEVEL_B`
- 商業定義由提案層仲裁。
- module 能力由對應規格承載。

## Product Map 讀取

- Product Map 依平台拆分。
- 先讀 `structure.md`。
- 再讀目標平台索引。
- 只讀任務需要的 module。
- 禁止一次載入整個目錄。

## 指令檔維護

- `AGENTS.md` 是規則單一真相。
- `CLAUDE.md` 僅保留相容入口。
- 不在相容入口複製規則。
- 規則變動只修改原生入口。

## ai-company 共用入口

從獨立 Git 或 worktree 工作時，先核對 `~/Doc/ai-company/AGENTS.md`，再按需要讀取公司方法。

- 產品規劃用 `~/Doc/ai-company/.agents/skills/company-product/SKILL.md`。
- 修改前依 `~/Doc/ai-company/.agents/skills/company-impact/SKILL.md` 核對實際影響。
- 規格工作用 `~/Doc/ai-company/.agents/skills/company-spec/SKILL.md`。
- 跨層唯讀審查用 `~/Doc/ai-company/.agents/skills/company-alignment/SKILL.md`。

公司來源缺失時，繼續本 Git 可獨立完成的通用工作。列明缺口，只暫停依賴公司規則的操作。
