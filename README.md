# Antigravity Tools 🚀
> 專業的 AI 賬號管理與協議反代系統 (v4.1.11)
<div align="center">
  <img src="public/icon.png" alt="Antigravity Logo" width="120" height="120" style="border-radius: 24px; box-shadow: 0 10px 30px rgba(0,0,0,0.15);">

  <h3>您的個人高性能 AI 調度網關</h3>
  <p>不僅僅是賬號管理，更是打破 API 調用壁壘的終極解決方案。</p>
  
  <p>
    <a href="https://github.com/lbjlaq/Antigravity-Manager">
      <img src="https://img.shields.io/badge/Version-4.1.11-blue?style=flat-square" alt="Version">
    </a>
    <img src="https://img.shields.io/badge/Tauri-v2-orange?style=flat-square" alt="Tauri">
    <img src="https://img.shields.io/badge/Backend-Rust-red?style=flat-square" alt="Rust">
    <img src="https://img.shields.io/badge/Frontend-React-61DAFB?style=flat-square" alt="React">
    <img src="https://img.shields.io/badge/License-CC--BY--NC--SA--4.0-lightgrey?style=flat-square" alt="License">
  </p>

  <p>
    <a href="#-核心功能">核心功能</a> • 
    <a href="#-界面導覽">界面導覽</a> • 
    <a href="#-技術架構">技術架構</a> • 
    <a href="#-安裝指南">安裝指南</a> • 
    <a href="#-快速接入">快速接入</a>
  </p>

  <p>
    <strong>簡體中文</strong> | 
    <a href="./README_EN.md">English</a>
  </p>
</div>

---

**Antigravity Tools** 是一個專爲開發者和 AI 愛好者設計的全功能桌面應用。它將多賬號管理、協議轉換和智能請求調度完美結合，爲您提供一個穩定、極速且成本低廉的 **本地 AI 中轉站**。

通過本應用，您可以將常見的 Web 端 Session (Google/Anthropic) 轉化爲標準化的 API 接口，消除不同廠商間的協議鴻溝。

## 💖 贊助商 (Sponsors)

| 贊助商 (Sponsor) | 簡介 (Description) |
| :---: | :--- |
| <img src="docs/images/packycode_logo.png" width="200" alt="PackyCode Logo"> | 感謝 **PackyCode** 對本項目的贊助！PackyCode 是一家可靠高效的 API 中轉服務商，提供 Claude Code、Codex、Gemini 等多種服務的中轉。PackyCode 爲本項目的用戶提供了特別優惠：使用[此鏈接](https://www.packyapi.com/register?aff=Ctrler)註冊，並在充值時輸入 **“Ctrler”** 優惠碼即可享受 **九折優惠**。 |
| <img src="docs/images/AICodeMirror.jpg" width="200" alt="AICodeMirror Logo"> | 感謝 AICodeMirror 贊助了本項目！AICodeMirror 提供 Claude Code / Codex / Gemini CLI 官方高穩定中轉服務，支持企業級高併發、極速開票、7×24 專屬技術支持。 Claude Code / Codex / Gemini 官方渠道低至 3.8 / 0.2 / 0.9 折，充值更有折上折！AICodeMirror 爲 Antigravity-Manager 的用戶提供了特別福利，通過[此鏈接](https://www.aicodemirror.com/register?invitecode=MV5XUM)註冊的用戶，可享受首充8折，企業客戶最高可享 7.5 折！ |

### ☕ 支持項目 (Support)

如果您覺得本項目對您有所幫助，歡迎打賞作者！

<a href="https://www.buymeacoffee.com/Ctrler" target="_blank"><img src="https://cdn.buymeacoffee.com/buttons/v2/default-green.png" alt="請我喝杯咖啡" style="height: 60px !important; width: 217px !important;"></a>

| 支付寶 (Alipay) | 微信支付 (WeChat) | Buy Me a Coffee |
| :---: | :---: | :---: |
| ![Alipay](./docs/images/donate_alipay.png) | ![WeChat](./docs/images/donate_wechat.png) | ![Coffee](./docs/images/donate_coffee.png) |

> [!WARNING] **2026 年 Anthropic 政策更新與多帳號風險提示**
>
> 1. **IP 地理位置限制 (Inference Geo)**：Claude Opus 4.6 引入了 `inference_geo` 參數檢查。若您的 Pro 帳號池中存在跨度極大的 IP 跳轉（例如：同時使用美西與台灣節點的帳號），極易觸發「異常活動鎖定」。請盡量保持 IP 來源的穩定性。
> 2. **配額重置期延長**：近期 Google Antigravity 對部分高頻 Pro 用戶實施了更嚴格的風控，配額重置等待期可能從原本的 5 小時延長至 **5 天**。若遇到長時間無法使用的情況，這屬於官方政策調整，而非軟體故障。

## 🌟 深度功能解析 (Detailed Features)

### 1. 🎛️ 智能賬號儀表盤 (Smart Dashboard)
*   **全局實時監控**: 一眼洞察所有賬號的健康狀況，包括 Gemini Pro、Gemini Flash、Claude 以及 Gemini 繪圖的 **平均剩餘配額**。
*   **最佳賬號推薦 (Smart Recommendation)**: 系統會根據當前所有賬號的配額冗餘度，實時算法篩選並推薦“最佳賬號”，支持 **一鍵切換**。
*   **活躍賬號快照**: 直觀顯示當前活躍賬號的具體配額百分比及最後同步時間。

### 2. 🔐 強大的賬號管家 (Account Management)
*   **OAuth 2.0 授權（自動/手動）**: 添加賬號時會提前生成可複製的授權鏈接，支持在任意瀏覽器完成授權；回調成功後應用會自動完成並保存（必要時可點擊“我已授權，繼續”手動收尾）。
*   **多維度導入**: 支持單條 Token 錄入、JSON 批量導入（如來自其他工具的備份），以及從 V1 舊版本數據庫自動熱遷移。
*   **網關級視圖**: 支持“列表”與“網格”雙視圖切換。提供 403 封禁檢測，自動標註並跳過權限異常的賬號。

### 3. 🔌 協議轉換與中繼 (API Proxy)
*   **全協議適配 (Multi-Sink)**:
    *   **OpenAI 格式**: 提供 `/v1/chat/completions` 端點，兼容 99% 的現有 AI 應用。
    *   **Anthropic 格式**: 提供原生 `/v1/messages` 接口，支持 **Claude Code CLI** 的全功能（如思思維鏈、系統提示詞）。
    *   **Gemini 格式**: 支持 Google 官方 SDK 直接調用。
*   **智能狀態自愈**: 當請求遇到 `429 (Too Many Requests)` 或 `401 (Expire)` 時，後端會毫秒級觸發 **自動重試與靜默輪換**，確保業務不中斷。

### 4. 🔀 模型路由中心 (Model Router)
*   **系列化映射**: 您可以將複雜的原始模型 ID 歸類到“規格家族”（如將所有 GPT-4 請求統一路由到 `gemini-3-pro-high`）。
*   **專家級重定向**: 支持自定義正則表達式級模型映射，精準控制每一個請求的落地模型。
*   **智能分級路由 (Tiered Routing)**: [新] 系統根據賬號類型（Ultra/Pro/Free）和配額重置頻率自動優先級排序，優先消耗高速重置賬號，確保高頻調用下的服務穩定性。
*   **後臺任務靜默降級**: [新] 自動識別 Claude CLI 等工具生成的後臺請求（如標題生成），智能重定向至 Flash 模型，保護高級模型配額不被浪費。

### 5. 🎨 多模態與 Imagen 3 支持
*   **高級畫質控制**: 支持通過 OpenAI `size` (如 `1024x1024`, `16:9`) 參數自動映射到 Imagen 3 的相應規格。
*   **超強 Body 支持**: 後端支持高達 **100MB** (可配置) 的 Payload，處理 4K 高清圖識別綽綽有餘。

## 📸 界面導覽 (GUI Overview)

| | |
| :---: | :---: |
| ![儀表盤 - 全局配額監控與一鍵切換](docs/images/dashboard-light.png) <br> 儀表盤 | ![賬號列表 - 高密度配額展示與 403 智能標註](docs/images/accounts-light.png) <br> 賬號列表 |
| ![關於頁面 - 關於 Antigravity Tools](docs/images/about-dark.png) <br> 關於頁面 | ![API 反代 - 服務控制](docs/images/v3/proxy-settings.png) <br> API 反代 |
| ![系統設置 - 通用配置](docs/images/settings-dark.png) <br> 系統設置 | |

### 💡 使用案例 (Usage Examples)

| | |
| :---: | :---: |
| ![Claude Code 聯網搜索 - 結構化來源與引文顯示](docs/images/usage/claude-code-search.png) <br> Claude Code 聯網搜索 | ![Cherry Studio 深度集成 - 原生回顯搜索引文與來源鏈接](docs/images/usage/cherry-studio-citations.png) <br> Cherry Studio 深度集成 |
| ![Imagen 3 高級繪圖 - 完美還原 Prompt 意境與細節](docs/images/usage/image-gen-nebula.png) <br> Imagen 3 高級繪圖 | ![Kilo Code 接入 - 多賬號極速輪換與模型穿透](docs/images/usage/kilo-code-integration.png) <br> Kilo Code 接入 |

## 🏗️ 技術架構 (Architecture)

```mermaid
graph TD
    Client([外部應用: Claude Code/NextChat]) -->|OpenAI/Anthropic| Gateway[Antigravity Axum Server]
    Gateway --> Middleware[中間件: 鑑權/限流/日誌]
    Middleware --> Router[Model Router: ID 映射]
    Router --> Dispatcher[賬號分發器: 輪詢/權重]
    Dispatcher --> Mapper[協議轉換器: Request Mapper]
    Mapper --> Upstream[上游請求: Google/Anthropic API]
    Upstream --> ResponseMapper[響應轉換器: Response Mapper]
    ResponseMapper --> Client
```

##  安裝指南 (Installation)

### 選項 A: 終端安裝 (macOS & Linux 推薦)

#### macOS 
如果您已安裝 [Homebrew](https://brew.sh/)，可以通過以下命令快速安裝：

```bash
# 1. 訂閱本倉庫的 Tap
brew tap lbjlaq/antigravity-manager https://github.com/lbjlaq/Antigravity-Manager

# 2. 安裝應用
brew install --cask antigravity-tools
```
> **提示**: 如果遇到權限問題，建議添加 `--no-quarantine` 參數。

#### Arch Linux
您可以選擇通過一鍵安裝腳本或 Homebrew 進行安裝：

**方式 1：一鍵安裝腳本 (推薦)**
```bash
curl -sSL https://raw.githubusercontent.com/lbjlaq/Antigravity-Manager/main/deploy/arch/install.sh | bash
```

**方式 2：通過 Homebrew** (如果您已安裝 [Linuxbrew](https://sh.brew.sh/))
```bash
brew tap lbjlaq/antigravity-manager https://github.com/lbjlaq/Antigravity-Manager
brew install --cask antigravity-tools
```

#### 其他 Linux 發行版
安裝後會自動將 AppImage 添加到二進制路徑並配置可執行權限。

### 選項 B: 手動下載
前往 [GitHub Releases](https://github.com/lbjlaq/Antigravity-Manager/releases) 下載對應系統的包：
*   **macOS**: `.dmg` (支持 Apple Silicon & Intel)
*   **Windows**: `.msi` 或 便攜版 `.zip`
*   **Linux**: `.deb` 或 `AppImage`

### 選項 C: Docker 部署 (推薦用於 NAS/服務器)
如果您希望在容器化環境中運行，我們提供了原生的 Docker 鏡像。該鏡像內置了對 v4.0.2 原生 Headless 架構的支持，可自動託管前端靜態資源，並通過瀏覽器直接進行管理。

```bash
# 方式 1: 直接運行 (推薦)
# - API_KEY: 必填。用於所有協議的 AI 請求鑑定。
# - WEB_PASSWORD: 可選。用於管理後臺登錄。若不設置則默認使用 API_KEY。
docker run -d --name antigravity-manager \
  -p 8045:8045 \
  -e API_KEY=sk-your-api-key \
  -e WEB_PASSWORD=your-login-password \
  -e ABV_MAX_BODY_SIZE=104857600 \
  -v ~/.antigravity_tools:/root/.antigravity_tools \
  lbjlaq/antigravity-manager:latest

# 忘記密鑰？執行 docker logs antigravity-manager 或 grep -E '"api_key"|"admin_password"' ~/.antigravity_tools/gui_config.json

#### 🔐 鑑權邏輯說明
*   **場景 A：僅設置了 `API_KEY`**
    - **Web 登錄**：使用 `API_KEY` 進入後臺。
    - **API 調用**：使用 `API_KEY` 進行 AI 請求鑑權。
*   **場景 B：同時設置了 `API_KEY` 和 `WEB_PASSWORD` (推薦)**
    - **Web 登錄**：**必須**使用 `WEB_PASSWORD`，使用 API Key 將被拒絕（更安全）。
    - **API 調用**：統一使用 `API_KEY`。這樣您可以將 API Key 分發給成員，而保留密碼僅供管理員使用。

#### 🆙 舊版本升級指引
如果您是從 v4.0.1 及更早版本升級，系統默認未設置 `WEB_PASSWORD`。您可以通過以下任一方式設置：
1.  **Web UI 界面 (推薦)**：使用原有 `API_KEY` 登錄後，在 **API 反代設置** 頁面手動設置並保存。新密碼將持久化存儲在 `gui_config.json` 中。
2.  **環境變量 (Docker)**：在啓動容器時增加 `-e WEB_PASSWORD=您的新密碼`。**注意：環境變量具有最高優先級，將覆蓋 UI 中的任何修改。**
3.  **配置文件 (持久化)**：直接修改 `~/.antigravity_tools/gui_config.json`，在 `proxy` 對象中修改或添加 `"admin_password": "您的新密碼"` 字段。
    - *注：`WEB_PASSWORD` 是環境變量名，`admin_password` 是配置文件中的 JSON 鍵名。*

> [!TIP]
> **密碼優先級邏輯 (Priority)**:
> - **第一優先級 (環境變量)**: `ABV_WEB_PASSWORD` 或 `WEB_PASSWORD`。只要設置了環境變量，系統將始終使用它。
> - **第二優先級 (配置文件)**: `gui_config.json` 中的 `admin_password` 字段。UI 的“保存”操作會更新此值。
> - **保底回退 (向後兼容)**: 若上述均未設置，則回退使用 `API_KEY` 作爲登錄密碼。

# 方式 2: 使用 Docker Compose
# 1. 進入項目的 docker 目錄
cd docker
# 2. 啓動服務
docker compose up -d
```
> **訪問地址**: `http://localhost:8045` (管理後臺) | `http://localhost:8045/v1` (API Base)
> **系統要求**:
> - **內存**: 建議 **1GB** (最小 256MB)。
> - **持久化**: 需掛載 `/root/.antigravity_tools` 以保存數據。
> - **架構**: 支持 x86_64 和 ARM64。
> **詳情見**: [Docker 部署指南 (docker)](./docker/README.md)

---

Copyright © 2024-2026 [lbjlaq](https://github.com/lbjlaq)

### 🛠️ 常見問題排查 (Troubleshooting)

#### macOS 提示“應用已損壞，無法打開”？
由於 macOS 的安全機制，非 App Store 下載的應用可能會觸發此提示。您可以按照以下步驟快速修復：

1.  **命令行修復** (推薦):
    打開終端，執行以下命令：
    ```bash
    sudo xattr -rd com.apple.quarantine "/Applications/Antigravity Tools.app"
    ```
2.  **Homebrew 安裝技巧**:
    如果您使用 brew 安裝，可以添加 `--no-quarantine` 參數來規避此問題：
    ```bash
    brew install --cask --no-quarantine antigravity-tools
    ```

## 🔌 快速接入示例

### 🔐 OAuth 授權流程（添加賬號）
1. 打開“Accounts / 賬號” → “添加賬號” → “OAuth”。
2. 彈窗會在點擊按鈕前預生成授權鏈接；點擊鏈接即可複製到系統剪貼板，然後用你希望的瀏覽器打開並完成授權。
3. 授權完成後瀏覽器會打開本地回調頁並顯示“✅ 授權成功!”。
4. 應用會自動繼續完成授權並保存賬號；如未自動完成，可點擊“我已授權，繼續”手動完成。

> 提示：授權鏈接包含一次性回調端口，請始終使用彈窗裏生成的最新鏈接；如果授權時應用未運行或彈窗已關閉，瀏覽器可能會提示 `localhost refused connection`。

### 如何接入 Claude Code CLI?
1.  啓動 Antigravity，並在“API 反代”頁面開啓服務。
2.  在終端執行：
```bash
export ANTHROPIC_API_KEY="sk-antigravity"
export ANTHROPIC_BASE_URL="http://127.0.0.1:8045"
claude
```

### 如何接入 OpenCode?
1.  進入 **API 反代**頁面 → **外部 Providers** → 點擊 **OpenCode Sync** 卡片。
2.  點擊 **Sync** 按鈕，將自動生成 `~/.config/opencode/opencode.json` 配置文件（包含代理 baseURL 與 apiKey，支持 Anthropic/Google 雙 Provider）。
3.  可選：勾選 **Sync accounts** 可同時導出 `antigravity-accounts.json` 賬號列表，供 OpenCode 插件直接導入使用。
4.  Windows 用戶路徑爲 `C:\Users\<用戶名>\.config\opencode\`（與 `~/.config/opencode` 規則一致）。
5.  如需回滾，可點擊 **Restore** 按鈕從備份恢復之前的配置。

### 如何接入 Kilo Code?
1.  **協議選擇**: 建議優先使用 **Gemini 協議**。
2.  **Base URL**: 填寫 `http://127.0.0.1:8045`。
3.  **注意**: 
    - **OpenAI 協議限制**: Kilo Code 在使用 OpenAI 模式時，其請求路徑會疊加產生 `/v1/chat/completions/responses` 這種非標準路徑，導致 Antigravity 返回 404。因此請務必填入 Base URL 後選擇 Gemini 模式。
    - **模型映射**: Kilo Code 中的模型名稱可能與 Antigravity 默認設置不一致，如遇到無法連接，請在“模型映射”頁面設置自定義映射，並查看**日誌文件**進行調試。

### 如何在 Python 中使用?
```python
import openai

client = openai.OpenAI(
    api_key="sk-antigravity",
    base_url="http://127.0.0.1:8045/v1"
)

response = client.chat.completions.create(
    model="gemini-3-flash",
    messages=[{"role": "user", "content": "你好，請自我介紹"}]
)
print(response.choices[0].message.content)
```

### 如何使用圖片生成 (Imagen 3)?

#### 方式一：OpenAI Images API (推薦)
```python
import openai

client = openai.OpenAI(
    api_key="sk-antigravity",
    base_url="http://127.0.0.1:8045/v1"
)

# 生成圖片
response = client.images.generate(
    model="gemini-3-pro-image",
    prompt="一座未來主義風格的城市，賽博朋克，霓虹燈",
    size="1920x1080",      # 支持任意 WIDTHxHEIGHT 格式，自動計算寬高比
    quality="hd",          # "standard" | "hd" | "medium"
    n=1,
    response_format="b64_json"
)

# 保存圖片
import base64
image_data = base64.b64decode(response.data[0].b64_json)
with open("output.png", "wb") as f:
    f.write(image_data)
```

**支持的參數**：
- **`size`**: 任意 `WIDTHxHEIGHT` 格式（如 `1280x720`, `1024x1024`, `1920x1080`），自動計算並映射到標準寬高比（21:9, 16:9, 9:16, 4:3, 3:4, 1:1）
- **`quality`**: 
  - `"hd"` → 4K 分辨率（高質量）
  - `"medium"` → 2K 分辨率（中等質量）
  - `"standard"` → 默認分辨率（標準質量）
- **`n`**: 生成圖片數量（1-10）
- **`response_format`**: `"b64_json"` 或 `"url"`（Data URI）

#### 方式二：Chat API + 參數設置 (✨ 新增)

**所有協議**（OpenAI、Claude）的 Chat API 現在都支持直接傳遞 `size` 和 `quality` 參數：

```python
# OpenAI Chat API
response = client.chat.completions.create(
    model="gemini-3-pro-image",
    size="1920x1080",      # ✅ 支持任意 WIDTHxHEIGHT 格式
    quality="hd",          # ✅ "standard" | "hd" | "medium"
    messages=[{"role": "user", "content": "一座未來主義風格的城市"}]
)
```

```bash
# Claude Messages API
curl -X POST http://127.0.0.1:8045/v1/messages \
  -H "Content-Type: application/json" \
  -H "x-api-key: sk-antigravity" \
  -d '{
    "model": "gemini-3-pro-image",
    "size": "1280x720",
    "quality": "hd",
    "messages": [{"role": "user", "content": "一隻可愛的貓咪"}]
  }'
```

**參數優先級**: 請求體參數 > 模型後綴

#### 方式三：Chat 接口 + 模型後綴
```python
response = client.chat.completions.create(
    model="gemini-3-pro-image-16-9-4k",  # 格式：gemini-3-pro-image-[比例]-[質量]
    messages=[{"role": "user", "content": "一座未來主義風格的城市"}]
)
```

**模型後綴說明**：
- **寬高比**: `-16-9`, `-9-16`, `-4-3`, `-3-4`, `-21-9`, `-1-1`
- **質量**: `-4k` (4K), `-2k` (2K), 不加後綴（標準）
- **示例**: `gemini-3-pro-image-16-9-4k` → 16:9 比例 + 4K 分辨率

#### 方式四：Cherry Studio 等客戶端設置
在支持 OpenAI 協議的客戶端（如 Cherry Studio）中，可以通過**模型設置**頁面配置圖片生成參數：

1. **進入模型設置**：選擇 `gemini-3-pro-image` 模型
2. **配置參數**：
   - **Size (尺寸)**: 輸入任意 `WIDTHxHEIGHT` 格式（如 `1920x1080`, `1024x1024`）
   - **Quality (質量)**: 選擇 `standard` / `hd` / `medium`
   - **Number (數量)**: 設置生成圖片數量（1-10）
3. **發送請求**：直接在對話框中輸入圖片描述即可

**參數映射規則**：
- `size: "1920x1080"` → 自動計算爲 `16:9` 寬高比
- `quality: "hd"` → 映射爲 `4K` 分辨率
- `quality: "medium"` → 映射爲 `2K` 分辨率


## 📝 開發者與社區

*   **版本演進 (Changelog)**:
    *   **v4.1.11 (2026-02-09)**:
        -   **[核心優化] 重構 Token 輪詢邏輯 (High-End Model Routing Optimization)**:
            -   **能力硬門檻**: 針對 `claude-opus-4-6` 等高端模型實施了嚴格的 Capability Filtering。系統現在會檢查賬號實際持有的 `model_quotas`，只有明確擁有目標模型配額的賬號才能參與輪詢，徹底解決了 Pro/Free 賬號因 "Soft Priority" 而被錯誤選中的問題。
            -   **嚴格層級優先**: 確立了 `Ultra > Pro > Free` 的絕對優先級排序策略。只要 Ultra 賬號可用，系統將始終優先調度 Ultra 賬號，防止降級到 Pro 賬號，確保了高端模型的服務質量。
            -   **[配置警告]**: 請檢查 `設置 -> 自定義模型映射` 或 `gui_config.json`，確保**沒有**配置 `"claude-opus-4-*": "claude-opus-4-5-thinking"` 這樣的通配符，否則會導致 `claude-opus-4-6-thinking` 被錯誤映射到 `claude-opus-4-5-thinking`。建議爲 `claude-opus-4-6-thinking` 添加明確的精確映射。
        -   **[核心修復] 修復配置熱重載失效問題 (PR #1713)**:
            -   **即時生效**: 修復了在 WebUI 或 Docker 環境下保存配置時，內存中的代理池配置未同步更新的問題。現在修改配置後無需重啓即可立即生效。
        -   **[Docker 優化] 新增本地綁定限制選項**:
            -   **網絡安全**: 新增 `ABV_BIND_LOCAL_ONLY` 環境變量。當設置爲 `true` 時，Docker/Headless 模式將僅綁定 `127.0.0.1`，不再默認向 `0.0.0.0` 暴露服務，滿足特定安全網絡需求。
        -   **[核心功能] 用戶 Token 支持自定義過期時間 (PR #1722)**:
            -   **靈活控制**: 創建用戶 Token 時現在支持選擇精確到分鐘的自定義過期時間，不再侷限於預設的固定時長。
        -   **[核心修復] Token 編輯數據同步與參數封裝 (PR #1720, #1722)**:
            -   **數據同步**: 修復了編輯 Token 時部分字段數據未正確回顯的問題。
            -   **代碼重構**: 優化了 Token 創建與更新的參數傳遞結構，提升了代碼的可維護性。
        -   **[核心修復] 修復代理認證信息持久化失效問題 (Issue #1738)**:
            -   **魔術前綴機制**: 引入 `ag_enc_` 前綴來明確標識已加密的密碼字段。
            -   **雙重加密防護**: 徹底解決了後端無法區分“用戶輸入的明文”與“已加密的密文”，導致在多次保存或導入導出時發生雙重加密（Double Encryption）的問題。
            -   **兼容性**: 完美兼容舊版配置（無前綴），並在下次保存時自動遷移到新格式。同時增強了批量導入功能的健壯性。
        -   **[核心修復] 解決用戶創建/加載失敗問題 (Issue #1719)**:
            -   **數據清洗**: 在數據庫初始化階段增加了針對舊數據的清洗邏輯，自動將 NULL 值重置爲默認值，修復了因字段缺失導致的列表接口崩潰。
            -   **魯棒性增強**: 優化了後端數據讀取邏輯，爲關鍵字段增加了防禦性默認值處理。
        -   **[前端修復] 修復用戶 Token 續期功能失效**:
            -   **參數修正**: 修正了續期接口調用時的參數命名風格 (snake_case -> camelCase)，解決了 "missing required key" 報錯。
        -   **[核心修復] 徹底解決 Google Cloud 項目 404 錯誤 (Issue #1736)**:
            -   **移除無效 Mock 邏輯**: 徹底刪除了隨機生成 Project ID 的失效邏輯（如 `useful-flow-g3dts`），此類 ID 目前會被 Google API 攔截並返回 404。
            -   **智能兜底策略**: 現在當賬號無法自動獲取項目 ID 時，系統會安全回退到經驗證長期有效的穩定 Project ID `bamboo-precept-lgxtn`，確保 API 請求的連續性與穩定性。
        -   **[核心修復] 增強網絡環境下的流式傳輸穩定性 (Issue #1732)**:
            -   **強制緩衝區沖刷 (Flush)**: 解決了在不穩定網絡環境下，SSE 流因缺少末尾換行符而導致的對話掛起及 "IO 爲 0" 問題。
            -   **超時容錯增強**: 將流式響應超時時間延長至 60s，有效對抗高延遲網絡引發的異常中斷。
            -   **Session ID 穩定性優化**: 改進了會話標識生成算法，防止網絡重連後的 ID 漂移及其引發的思維模型簽名失效。
    *   **v4.1.10 (2026-02-08)**:
        -   **[核心功能] 擴展 CLI 探測路徑以支持 Volta (PR #1695)**:
            -   **路徑增強**：在 `cli_sync` 和 `opencode_sync` 中新增了對 `.volta/bin` 及其內部二進制文件的自動探測支持，確保 Volta 用戶在同步 CLI 配置時能夠獲得“零配置”的順滑體驗。
        -   **[核心修復] 圖像生成分辨率智能保護 (Issue #1694)**:
            -   **邏輯保護**：重構了圖像配置合併算法，優先保留模型名後綴（如 `-4k`, `-2k`）或顯式參數（`quality: "hd"`）指定的高分辨率設置，防止由於請求體中的默認值導致的分辨率降級。
            -   **能力增強**：支持在生成高分辨率圖像的同時，完整保留並回顯思維鏈（Thinking）內容。
        -   **[核心功能] 高級思維與全局配置深度優化**:
            -   **圖像思維開關**：新增全局“圖像思維模式”選項。啓用時可獲得雙圖（草圖+終稿）及思維鏈；禁用時系統顯式強制注入 `includeThoughts: false`，優先保證單圖生成質量。
            -   **UI 重構**：對“高級思維”模塊進行了空間壓縮，採用行式佈局和緊湊控件，將垂直空間佔用減少了 50%，極大提升了配置效率。
            -   **全局提示詞優化**：增強了輸入框體驗，添加了實時字符計數與超長警告。
        -   **[i18n] 全球 10+ 語言同步更新**:
            -   **多語言補全**：爲高級思維模塊補全了繁體中文、日語、韓語、阿拉伯語、西班牙語、俄語、越南語、土耳其語、葡萄牙語和緬甸語的完整翻譯，確保全球體驗一致。
        -   **[核心修復] 全協議接口兼容性補全**:
            -   **全渠道覆蓋**：圖像思維控制邏輯已同步覆蓋 Gemini 原生協議、OpenAI 兼容協議以及 Claude (Anthropic) 協議。
            -   **測試穩定性**：修復了後端單元測試中的全局狀態競爭問題，並更新了 GitHub Release CI 腳本以支持發佈覆蓋。
        -   **[核心修復] 賬號代理綁定持久化與配額保護可靠性提升 (Issue #1700)**:
            -   **綁定持久化**：修復了前端設置保存時因類型定義缺失導致 `account_bindings` 被覆蓋的問題，確保綁定關係跨重啓有效。
            -   **保護增強**：增強了模型名歸一化引擎以識別實際 API 模型名，並完善了觸發保護後的內存同步與調度過濾邏輯，徹底消除保護逃逸。
        -   **[核心功能] 優化全球上游代理 I18n 與樣式 (Issue #1701)**:
            -   **I18n 同步**：補全了全部 12 種支持語言的代理配置詞條，解決 `zh.json` 內容缺失及各語言翻譯不統一問題。
            -   **樣式優化**：重構了全球代理配置卡片，引入漸變背景與微動畫，使其在視覺上與代理池設置保持一致。
            -   **SOCKS5H 支持**：在界面增加了 `socks5h://` 協議建議提示，並統一了後端代理 URL 標準化邏輯，顯著增強了遠程 DNS 解析的引導。
    *   **v4.1.9 (2026-02-08)**:
        -   **[核心功能] 擴展 CLI 配置快速同步支持 (PR #1680, #1685)**:
            -   **更多工具集成**: 現已支持同步配置到 **Claude Code**, **Gemini CLI**, **Codex AI**, **OpenCode** 以及 **Droid**。
            -   **模型選擇定製**: 爲單模型 CLI (Claude, Codex, Gemini) 增加了模型選擇下拉框，支持同步自定義模型 ID；爲多模型 CLI (OpenCode, Droid) 實現了拖拽式模型列表管理。
            -   **邏輯校準**: 深度適配了各 CLI 的預設邏輯（如 Claude 根節點的 `model` 字段及鏡像環境清理），確保同步後的兼容性。
            -   **交互優化**: 同步面板現支持默認摺疊並適配平滑動畫，同時優化了同步前後的 UI 狀態反饋。
            -   **備份安全性**: 同步前自動生成 `.antigravity.bak` 備份，支持一鍵還原。
        -   **[核心功能] 新增全局系統提示詞 (Global System Prompt) 支持 (PR #1669)**:
            -   **統一指令注入**: 在“系統設置”中新增全局系統提示詞配置，支持將自定義指令自動注入到所有 OpenAI、Claude 和 Gemini 協議請求中。
            -   **前端界面**: 新增 `GlobalSystemPrompt` 組件，支持一鍵啓用及多行內容編輯。
        -   **[核心修復] 修復浮點數序列化精度丟失問題 (PR #1669)**:
            -   **精度升級**: 將後端 `temperature` 和 `top_p` 的數據類型從 `f32` 升級爲 `f64`。
            -   **邏輯校準**: 解決了請求參數在反代過程中因浮點轉換導致的微小偏差（如 `0.95` 變成 `0.949999...`），顯著提升了上游調用的穩定性。
        -   **[核心重構] 實現應用名稱國際化 (PR #1662)**:
            -   **UI 升級**: 移除了 `NavLogo` 和 `Settings` 頁面中硬編碼的 "Antigravity Tools"，全面採用 `app_name` 翻譯鍵，確保 UI 語言切換的一致性。
        -   **[核心修復] 修正 gemini-3-pro-image 因關鍵詞匹配被誤判定爲思維模型的問題 (Issue #1675)**:
            -   **問題根源**: `gemini-3-pro-image` 及其 4k/2k 變體因包含 `gemini-3-pro` 關鍵詞，被系統錯誤判定爲“思維模型”（Thinking Model）。
            -   **衝突修復**: 修正了誤注入 `thinkingConfig` 與圖像生成 `imageConfig` 發生的衝突，解決了導致後端分辨率降級（降至 1k）的問題。
            -   **Token 優化**: 解決了因思維模型邏輯注入佔位符或特定限制而觸發的“Token 超限（131072）” 400 錯誤。
        -   **[國際化] 日語翻譯實現 100% 同步 (PR #1662)**:
            -   **翻譯補全**: 同步了 `en.json` 中的所有缺失鍵值，涵蓋了 Cloudflared、斷路器、OpenCode 同步等新功能。
        -   **[核心重構] 重構 UpstreamClient 響應處理邏輯**:
            -   **結構化響應**: 引入 `UpstreamCallResult` 統一管理上游請求結果，優化了流式與非流式響應的處理路徑。
    *   **v4.1.8 (2026-02-07)**:
        -   **[核心功能] 集成 Claude Opus 4.6 Thinking 模型支持 (PR #1641)**:
            -   **混合模式架構**: 實現了“靜態配置 + 動態獲取”的雙模架構。模型列表通過 Antigravity API 動態拉取，而 Thinking 模式等高級元數據則由本地註冊表靜態補充，完美平衡了靈活性與穩定性。
            -   **零配置接入**: `claude-opus-4-6` 系列模型自動啓用 Thinking 模式並預設 Budget，無需用戶手動干預即可享受最新推理能力。
            -   **前沿模型映射**: 新增 `claude-opus-4-6-thinking` 及其別名 (`claude-opus-4-6`, `20260201`) 的支持，並將其歸入 `claude-sonnet-4.5` 配額組進行統籌管理。
        -   **[核心優化] 優化 OpenCode CLI 檢測邏輯 (PR #1649)**:
            -   **路徑擴展**: 增加了對 Windows 環境下常見全局安裝路徑（如 `npm`, `pnpm`, `Yarn`, `NVM`, `FNM` 等）的自動掃描。
            -   **穩定性增強**: 修復了在 `PATH` 環境不完整時可能導致檢測失敗的問題，並增強了對 `.cmd` 和 `.bat` 文件的支持。
        -   **[核心修復] 修復監控日誌缺失流式工具調用內容的問題**:
            -   **多協議支持**: 重構了 SSE 解析邏輯，全面支持 OpenAI `tool_calls` 和 Claude `tool_use`。
            -   **增量累積**: 實現了工具參數片段的流式累積，確保長參數工具調用能被完整記錄並顯示在監控面板中。
        -   **[UI 優化] 導航欄與鏈接交互優化 (PR #1648)**:
            -   **禁止拖拽**: 爲導航欄及 Logo 等所有鏈接和圖片添加了 `draggable="false"`，防止用戶在意外拖拽時觸發瀏覽器的默認行爲，提升交互穩定性。
            -   **SmartWarmup 懸停增強**: 優化了智能預熱組件圖標在未激活狀態下的懸停顏色切換邏輯，使界面反饋更加細膩一致。
        -   **[核心功能] 賬號自定義標籤支持擴展 (PR #1620)**:
            -   **長度限制**: 將標籤長度限制從 20 字符優化爲 15 字符，在前後端同步生效。
            -   **後端驗證**: 增強了後端 Rust 命令的驗證邏輯，支持 Unicode 字符計數，並優化了錯誤處理。
            -   **前端對齊**: 賬戶列表和卡片視圖的編輯框均已同步 15 字符的最大長度。
        -   **[核心修復] 修復 UserToken 頁面剪貼板錯誤 (PR #1639)**:
            -   **邏輯修復**: 修復了在 UserToken 頁面嘗試訪問或寫入剪貼板時可能觸發的異常。
            -   **體驗優化**: 提高了剪貼板交互的魯棒性，確保在各種環境下都能正常工作。
        -   **[核心優化] 優化 Token 排序性能並減少磁盤 I/O (PR #1627)**:
            -   **內存配額緩存**: 將模型配額信息引入內存，在 `get_token` 排序 hot path 中直接使用緩存。
            -   **性能提升**: 消除了排序過程中由於頻繁讀取磁盤文件（`std::fs::read_to_string`）導致的同步 I/O 阻塞，顯著降低了高併發下的請求推遲與延遲。
        -   **[國際化] 修復自定義標籤功能缺失的翻譯 (PR #1630)**:
            -   **翻譯補全**: 補全了繁體中文等語種中“編輯標籤”、“自定義標籤佔位符”以及“標籤更新成功”提示的國際化翻譯。
        -   **[UI 修復] 修復 SmartWarmup 圖標懸停效果缺失 (PR #1568)**:
            -   **增加交互**: 爲未啓用狀態的圖標添加了懸停變色效果，與其他設置項保持一致。
        -   **[核心修復] 修復 OpenAI 協議下 Vertex AI 思考模型簽名缺失問題 (Issue #1650)**:
            -   **Sentinel 注入**: 移除了對 Vertex AI (`projects/...`) 模型的哨兵簽名注入限制。現在即使缺少真實簽名，系統也會自動注入 `skip_thought_signature_validator`，從而避免 `Field required for thinking signature` 錯誤。
    *   **v4.1.7 (2026-02-06)**:
        -   **[核心修復] 修復圖像生成 API (429/500/503) 自動切換賬號問題 (Issue #1622)**:
            -   **自動重試**: 爲 `images/generations` 和 `images/edits` 引入了與 Chat API 一致的自動重試與賬號輪換機制。
            -   **體驗一致性**: 確保在某個賬號配額耗盡或服務不可用時，請求能自動故障轉移到下一個可用賬號，不再直接失敗。
        -   **[核心功能] 新增賬戶自定義標籤支持 (PR #1620)**:
            -   **標籤管理**: 支持爲每個賬戶設置個性化標籤，方便在多賬戶環境下快速識別。
            -   **交互優化**: 賬戶列表和卡片視圖均支持直接查看和內聯編輯標籤。
            -   **多語言支持**: 完整適配中、英雙語顯示。
        -   **[核心修復] 修復數據庫爲空時 `get_stats` 返回 NULL 導致崩潰的問題 (PR #1578)**:
            -   **NULL 值處理**: 在 SQL 查詢中使用 `COALESCE(SUM(...), 0)` 確保在沒有日誌記錄時依然返回數值，解決了 `rusqlite` 無法將 `NULL` 轉換爲 `u64` 的問題。
            -   **性能保留**: 保留了本地分支中通過單次查詢獲取多項統計數據的性能優化邏輯。

        -   **[核心修復] Claude 403 錯誤處理與賬號輪換優化 (PR #1616)**:
            -   **403 狀態映射**: 將 403 (Forbidden) 錯誤映射爲 503 (Service Unavailable)，防止客戶端（如 Claude Code）因檢測到 403 而自動登出。
            -   **自動禁用邏輯**: 檢測到 403 錯誤時自動將賬號標記爲 `is_forbidden` 並從活躍池中移除，避免該賬號在接下來的請求中被繼續選中。
            -   **臨時風控識別**: 識別 `VALIDATION_REQUIRED` 錯誤，並對相關賬號執行 10 分鐘的臨時阻斷。
            -   **輪換穩定性**: 修復了在賬號額度耗盡 (QUOTA_EXHAUSTED) 時的過早返回問題，確保系統能正確嘗試輪換到下一個可用賬號。
        -   **[核心功能] OpenCode CLI 配置同步集成 (PR #1614)**:
            -   **一鍵同步**: 自動生成 `~/.config/opencode/opencode.json`，支持 Anthropic 和 Google 雙 Provider 自動配置。
            -   **賬號導出**: 可選同步賬號列表至 `antigravity-accounts.json`，供 OpenCode 插件直接導入。
            -   **備份與還原**: 同步前自動備份原有配置，支持一鍵還原。
            -   **跨平臺支持**: 統一適配 Windows、macOS 和 Linux 環境。
            -   **體驗優化**: 修復了 RPC 參數包裝問題，補全了多語言翻譯，並優化了配置文件不存在時的視圖狀態。
        -   **[核心功能] 允許隱藏未使用的菜單項 (PR #1610)**:
            -   **可見性控制**: 在設置頁面新增“菜單項顯示設置”，允許用戶自定義側邊欄顯示的導航項。
            -   **界面美化**: 爲極簡用戶提供更清爽的界面，隱藏不常用的功能入口。

        -   **[核心修復] Gemini 原生協議圖像生成完全修復 (Issue #1573, #1625)**:
            -   **400 錯誤修復**: 修復了 Gemini 原生協議生成圖片時，因請求體 `contents` 數組缺失 `role: "user"` 字段導致的 `INVALID_ARGUMENT` 錯誤。
            -   **參數透傳支持**: 確保 `generationConfig.imageConfig` (如 `aspectRatio`, `imageSize`) 能正確透傳給上游，不再被錯誤過濾。
            -   **錯誤碼優化**: 優化了圖像生成服務的錯誤映射，確保 429/503 等狀態碼能正確觸發客戶端的重試機制。
        -   **[核心增強] 自定義映射支持手動輸入任意模型 ID**:
            -   **靈活輸入**: 在自定義映射的目標模型選擇器中新增手動輸入功能，用戶現在可以在下拉菜單底部直接輸入任意模型 ID。
            -   **未發佈模型體驗**: 支持體驗 Antigravity 尚未正式發佈的模型，例如 `claude-opus-4-6`。用戶可以通過自定義映射將請求路由到這些實驗性模型。
            -   **重要提示**: 並非所有賬號都支持調用未發佈的模型。如果您的賬號無權訪問某個模型，請求可能會返回錯誤。建議先在少量請求中測試，確認賬號權限後再大規模使用。
            -   **快捷操作**: 支持 Enter 鍵快速提交自定義模型 ID，提升輸入效率。
    *   **v4.1.6 (2026-02-06)**:
        -   **[核心修復] 深度重構 Claude/Gemini 思考模型中斷與工具循環自愈邏輯 (#1575)**:
            -   **思考異常恢復**: 引入了 `thinking_recovery` 機制。當檢測到歷史消息中包含陳舊思考塊或陷入狀態循環時，自動進行剝離與引導，提升了在複雜工具調用場景下的穩定性。
            -   **解決簽名綁定錯誤**: 修正了誤將緩存簽名注入客戶端自定義思考內容的邏輯。由於簽名與文本強綁定，此舉解決了會話中斷或重置後常見的 `Invalid signature` (HTTP 400) 報錯。
            -   **會話級完全隔離**: 刪除了全局簽名單例，確保所有思維簽名嚴格在 Session 級別隔離，杜絕了多賬號、多會話併發時的簽名污染。
        -   **[修復] 解決 Gemini 系列由於 `thinking_budget` 越界導致的 HTTP 400 錯誤 (#1592, #1602)**:
            -   **全協議路徑硬截斷**: 修復了 OpenAI 和 Claude 協議映射器在「自定義模式」下缺失限額保護的問題。現在無論選擇何種模式（自動/自定義/透傳），只要目標模型爲 Gemini，後端都會強制執行 24576 的物理上限保護。
            -   **自動適配與前端同步**: 重構了協議轉換邏輯，使其基於最終映射的模型型號進行動態限額；同步更新了設置界面的提示文案，明確了 Gemini 協議的物理限制。
        -   **[核心修復] Web Mode 登錄驗證修復 & 登出按鈕 (PR #1603)**:
            -   **登錄驗證**: 修復了 Web 模式下登錄驗證邏輯的異常，確保用戶身份驗證的穩定性。
            -   **登出功能**: 在界面中新增/修復了登出按鈕，完善了 Web 模式下的賬戶管理閉環。
    <details>
    <summary>顯示舊版本日誌 (v4.1.5 及更早)</summary>

    *   **v4.1.5 (2026-02-05)**:
        -   **[安全修復] 前端 API Key 存儲遷移 (LocalStorage -> SessionStorage)**:
            -   **存儲機制升級**: 將 Admin API Key 的存儲位置從持久化的 `localStorage` 遷移至會話級的 `sessionStorage`，顯著降低了在公共設備上的安全風險。
            -   **自動無感遷移**: 實現了自動檢測與遷移邏輯。系統會識別舊的 `localStorage` 密鑰，將其自動轉移到 `sessionStorage` 並徹底清除舊數據，確保現有用戶無縫過渡且消除安全隱患。
        -   **[核心修復] 修復 Docker 環境下添加賬號失敗問題 (Issue #1583)**:
            -   **賬號上下文修復**: 修復了在添加新賬號時 `account_id` 爲 `None` 導致代理選擇異常的問題。現在系統會爲新賬號生成臨時 UUID,確保所有 OAuth 請求都有明確的賬號上下文。
            -   **日誌增強**: 優化了 `refresh_access_token` 和 `get_effective_client` 的日誌記錄,提供更詳細的代理選擇信息,幫助診斷 Docker 環境下的網絡問題。
            -   **影響範圍**: 修復了 Docker 部署環境下通過 Refresh Token 添加賬號時可能出現的長時間掛起或失敗問題。
        -   **[核心修復] Web Mode 兼容性修復 & 403 賬號輪換優化 (PR #1585)**:
            -   **Security API Web Mode 兼容性修復 (Issue: 400/422 錯誤)**:
                -   爲 `IpAccessLogQuery` 添加 `page` 和 `page_size` 的默認值,解決 `/api/security/logs` 返回 400 Bad Request 的問題
                -   移除 `AddBlacklistWrapper` 和 `AddWhitelistWrapper` 結構體,解決 `/api/security/blacklist` 和 `/api/security/whitelist` POST 返回 422 Unprocessable Content 的問題
                -   前端組件參數名修正:`ipPattern` → `ip_pattern`,確保與後端 API 參數一致
            -   **403 賬號輪換優化 (Issue: 403 後未正確跳過賬號)**:
                -   在 `token_manager.rs` 中添加 `set_forbidden` 方法,支持標記賬號爲禁用狀態
                -   賬號選擇時檢查 `quota.is_forbidden` 狀態,自動跳過被禁用的賬號
                -   403 時清除該賬號的 sticky session 綁定,確保立即切換到其他可用賬號
            -   **Web Mode 請求處理優化**:
                -   `request.ts` 修復路徑參數替換後從 body 中移除已使用的參數,避免重複傳參
                -   支持 PATCH 方法的 body 處理,補全 HTTP 方法支持
                -   自動解包 `request` 字段,簡化請求結構
            -   **Debug Console Web Mode 支持**:
                -   `useDebugConsole.ts` 添加 `isTauri` 環境檢測,區分 Tauri 和 Web 環境
                -   Web 模式下使用 `request()` 替代 `invoke()`,確保 Web 環境下的正常調用
                -   添加輪詢機制,Web 模式下每 2 秒自動刷新日誌
            -   **Docker 構建優化**:
                -   添加 `--legacy-peer-deps` 標誌,解決前端依賴衝突
                -   啓用 BuildKit 緩存加速 Cargo 構建,提升構建速度
                -   補全 `@lobehub/icons` peer dependencies,修復前端依賴缺失導致的構建失敗
            -   **影響範圍**: 此更新顯著提升了 Docker/Web 模式下的穩定性和可用性,解決了 Security API 報錯、403 賬號輪換失效、Debug Console 不可用等問題,同時優化了 Docker 構建流程。
        -   **[核心修復] 修復 Web/Docker 模式下調試控制檯崩潰與日誌同步問題 (Issue #1574)**:
            -   **Web 兼容性**: 修復了在非 Tauri 環境下直接調用原生 `invoke` API 導致的 `TypeError` 崩潰。現在通過兼容性請求層進行後端通信。
            -   **指紋綁定修復**: 修復了生成指紋並綁定時,由於前後端參數結構不匹配導致的 `HTTP Error 422` 報錯。通過調整後端包裝類,使其兼容前端嵌套的 `profile` 對象。
            -   **日誌輪詢機制**: 爲 Web 模式引入了自動日誌輪詢功能(2秒/次),解決了瀏覽器端無法接收 Rust 後端事件推送導致調試日誌爲空的問題。
        -   **[核心優化] 補全 Tauri 命令的 HTTP API 映射**:
            -   **全量適配**: 對齊了 30+ 個原生 Tauri 命令,爲緩存管理(清理日誌/應用緩存)、系統路徑獲取、代理池配置、用戶令牌管理等核心功能補全了 HTTP 映射,確保 Web/Docker 版本的功能完整性。
        -   **[安全修復] 任意文件讀寫漏洞加固**:
            -   **API 安全層**: 徹底移除了高危接口 `/api/system/save-file` 及其關聯函數,並在數據庫導入接口中增加了路徑遍歷防範 (`..` 校驗)。
            -   **Tauri 安全增強**: 爲 `save_text_file` 和 `read_text_file` 命令引入了統一的路徑校驗器,嚴禁目錄遍歷並封堵了系統敏感目錄的訪問權限。
    *   **v4.1.4 (2026-02-05)**:
        -   **[核心功能] 代理池持久化與賬號篩選優化 (PR #1565)**:
            -   **持久化增強**: 修復了代理池綁定在反代服務重啓或重載時無法正確恢復的問題，確保綁定關係嚴格持久化。
            -   **智能篩選**: 優化了 `TokenManager` 的賬號獲取邏輯,在全量加載、同步以及調度路徑中增加了對 `disabled` 和 `proxy_disabled` 狀態的深度校驗，徹底杜絕已禁用賬號被誤選的問題。
            -   **驗證阻止支持**: 引入了 `validation_blocked` 字段體系，專門處理 Google 的 `VALIDATION_REQUIRED` (403 臨時風控) 場景，實現了基於截止時間的智能自動繞過。
            -   **狀態清理加固**: 賬號失效時同步清理內存令牌、限流記錄、會話綁定及優先賬號標誌，保證內部狀態機的一致性。
        -   **[核心修復] 修復 Web/Docker 模式下的關鍵兼容性問題 (Issue #1574)**:
            -   **調試模式修復**: 修正了前端調試控制檯 URL 映射錯誤（移除多餘的 `/proxy` 路徑），解決了 Web 模式下調試模式無法開啓的問題。
            -   **指紋綁定修復**: 爲 `admin_bind_device_profile_with_profile` 接口增加了 `BindDeviceProfileWrapper` 結構，修復了前端發送嵌套參數導致的 HTTP 422 錯誤。
            -   **向後兼容性**: 使用 `serde alias` 功能在 API 層同時支持 camelCase（前端）和 snake_case（後端文件），確保舊賬號文件正常加載。
        -   **[代碼優化] 簡化 API 處理結構**:
            -   移除了多個管理 API 路由（如 IP 黑白名單管理、安全設置更新等）中的冗餘包裝層 (`Wrapper`)，直接解構業務模型，提升了代碼的簡潔性與開發效率。
        -   **[核心修復] 解決 OpenCode 調用 Thinking 模型中斷問題 (Issue #1575)**:
            -   **finish_reason 強制修正**: 修復了工具調用時 `finish_reason` 被錯誤設置爲 `stop` 導致 OpenAI 客戶端提前終止對話的問題。現在系統會強制將有工具調用的響應 `finish_reason` 設置爲 `tool_calls`，確保工具循環正常運行。
            -   **工具參數標準化**: 實現了 shell 工具參數名稱的自動標準化，將 Gemini 可能生成的 `cmd`/`code`/`script` 等非標準參數名統一轉換爲 `command`，提升了工具調用的兼容性。
            -   **影響範圍**: 修復了 OpenAI 協議下 Thinking 模型（如 `claude-sonnet-4-5-thinking`）的工具調用流程，解決了 OpenCode 等客戶端的中斷問題。

    *   **v4.1.3 (2026-02-05)**:
        -   **[核心修復] 解決 Web/Docker 模式下安全配置與 IP 管理失效問題 (Issue #1560)**:
            -   **協議對齊**: 修復了後端 Axum 接口無法解析前端 `invoke` 封裝的嵌套參數格式（如 `{"config": ...}`）的問題，確保安全配置能正確持久化。
            -   **參數規範化**: 爲 IP 管理相關接口添加了 `camelCase` 重命名支持，解決了 Web 端 Query 參數大小寫不匹配導致的添加失敗與刪除失效。
        -   **[核心修復] 恢復 Gemini Pro 思考塊輸出 (Issue #1557)**:
            -   **跨協議對齊**: 修復了自 v4.1.0 以來 `gemini-3-pro` 等模型在 OpenAI、Claude 和 Gemini 原生協議下思考塊缺失的問題。
            -   **智能注入邏輯**: 實現了 `thinkingConfig` 的自動注入與默認開啓機制，確保即使客戶端未發送配置，模型也能正確激活思考能力。
            -   **魯棒性增強**: 優化了 `wrapper.rs` 內部類型處理，解析並解決了高併發場景下的配置衝突。
    *   **v4.1.2 (2026-02-05)**:
        -   **[核心功能] 多協議客戶端適配器 (ClientAdapter Framework) (Issue #1522)**:
            -   **架構重構**: 引入 `ClientAdapter` 框架並應用 `Arc` 引用計數，實現了 Handler 層與下游客戶端邏輯的完全解耦，支持更安全的跨線程共享。
            -   **全協議兼容**: 針對 `opencode` 等第三方客戶端，實現了 **4 種協議**（Claude/OpenAI/Gemini/OA-Compatible）的無縫接入，徹底解決了 `AI_TypeValidationError` 報錯。
            -   **智能策略**: 實現了 FIFO 簽名緩存策略與 `let_it_crash` 快速失敗機制，顯著提升了高併發場景下的穩定性和錯誤反饋速度。
            -   **標準化錯誤響應**: 強制統一所有協議的錯誤返回格式（流式 SSE `event: error` / 非流式 JSON），確保客戶端能正確解析上游異常。
        -   **[核心修復] 統一賬號禁用狀態檢查邏輯 (Issue #1512)**:
            -   **邏輯對齊**: 修復了批量刷新配額及自動預熱邏輯中遺漏手動禁用狀態 (`proxy_disabled`) 的問題。
            -   **後臺降噪**: 確保標記爲“禁用”或“禁用代理”的賬號不再觸發任何後臺網絡請求，提升了系統的隱私性與資源效率。
        -   **[核心修復] 解決 OpenAI 協議路徑下 Invalid signature 導致的 400 錯誤 (Issue #1506)**:
            -   **Session 級簽名隔離**: 引入了 `SignatureCache` 機制，通過 `session_id` 物理隔離不同會話的思維簽名存儲，徹底杜絕多輪對話或併發請求導致的簽名污染。
            -   **魯棒性增強**: 增加了對思維鏈佔位符（如 `[undefined]`）的識別與自動清洗邏輯，提升了對不同客戶端（如 Cherry Studio）的兼容性。
            -   **全路徑透傳**: 重構了請求轉換與流式處理鏈路，確保 Session 上下文在非流式和流式請求中均能精準傳導。
        -   **[UI 增強] 新增模型圖標支持與自動排序功能 (PR #1535)**:
            -   **視覺呈現**: 引入 `@lobehub/icons` 圖標庫，在賬號卡片、表格及詳情頁中展示不同模型的 brand 圖標，視覺體驗更佳。
            -   **智能排序**: 實現了基於權重的模型自動排序邏輯（系列 > 級別 > 後綴），優先展示最常用的高級模型（如 Gemini 3 Pro）。
            -   **配置中心化**: 構建了統一的模型元數據配置系統，將模型標籤、短名稱、圖標與權重解耦，提升系統擴展性。
            -   **國際化同步**: 同步補全了 13 種常用語言的模型顯示名稱。
        -   **[核心修復] 增強賬號禁用狀態與磁盤狀態實時校驗 (PR #1546)**:
            -   **磁盤深度校驗**: 引入了 `get_account_state_on_disk` 機制，在獲取 Token 的關鍵路徑增加磁盤狀態二次確認，徹底解決內存緩存延遲導致的禁用賬號誤選問題。
            -   **固定賬號智能同步**: 優化了 `toggle_proxy_status` 指令，禁用賬號時會自動檢查並關閉對應的固定賬號模式，並立即觸發代理池重載。
            -   **授權失效自愈**: 當後端檢測到 `invalid_grant` 錯誤並自動禁用賬號時，現在會物理清理內存中的 Token、限流記錄和會話綁定，確保故障賬號即刻下線。
            -   **全鏈路過濾適配**: 補全了預熱邏輯 (`Warmup`) 與定時調度器 (`Scheduler`) 的禁用狀態檢查，大幅減少無效的後臺網絡請求。
        -   **[核心優化] 代理池健康檢查併發化 (PR #1547)**:
            -   **性能提升**: 引入了基於 `futures` 流的併發執行機制，將順序檢查重構爲併發處理（併發上限 20）。
            -   **效率增強**: 顯著縮短了大型代理池的健康檢查總時長，提升了系統對代理狀態變更的響應速度。
        -   **[核心修復] 解決 Docker/HTTP 環境下 crypto.randomUUID 兼容性問題 (Issue #1548)**:
            -   **問題修復**: 修復了在非安全上下文（如 HTTP 或部分 Docker 環境）中，因瀏覽器禁用 `crypto.randomUUID` API 導致的應用崩潰（"Unexpected Application Error"）及批量導入失敗問題。
            -   **兼容性增強**: 引入了全平臺兼容的 UUID 生成回退機制，確保在任何部署環境下 ID 生成的穩定性。
    *   **v4.1.1 (2026-02-04)**:
        -   **[核心修復] 解決 User Tokens 頁面在 Web/Docker 環境下加載失敗問題 (Issue #1525)**:
            -   **API 同步**: 補全了前端 `request.ts` 的命令映射，並新增對 `PATCH` 方法的支持，解決了 Web 端因映射缺失導致的 API 調用錯誤。
            -   **後端路由補全**: 在 Axum 管理服務器中新增了 User Token 的全量管理接口（List/Create/Update/Renew/Delete），確保 Headless 模式功能完整。
        -   **[核心優化] 數據庫遷移增強與冪等性改進**:
            -   **自動列遷移**: 完善了 `UserToken` 數據庫初始化邏輯，支持從舊版本自動通過 `ALTER TABLE` 補全缺失列（如 `expires_type`, `max_ips`, `curfew_*` 等），極大提升了版本升級的穩定性。
        -   **[Docker 優化] 新增 ABV_DATA_DIR 環境變量支持**:
            -   **靈活掛載**: 允許用戶通過環境變量顯式指定數據存儲目錄。現在 Docker 用戶可以更方便地掛載外部卷至自定義路徑（如 `-e ABV_DATA_DIR=/app/data`），解決了默認隱藏目錄權限及可見性問題。
        -   **[核心功能] 更新檢查器增強 (Update Checker 2.0) (PR #1494)**:
            -   **代理支持**: 更新檢查器現在完全遵循全局上游代理配置，解決了在受限網絡環境下無法獲取更新的問題。
            -   **多級降級策略**: 實現了 `GitHub API -> GitHub Raw -> jsDelivr` 的三層回退機制，極大提升了版本檢測的成功率。
            -   **來源可觀測**: 更新提示中現在會顯示檢測源信息，方便排查連接問題。
        -   **[核心優化] Antigravity 數據庫格式兼容性改進 (>= 1.16.5)**:
            -   **智能版本檢測**: 新增跨平臺版本檢測模塊，支持自動識別 Antigravity 客戶端版本（macOS/Windows/Linux）。
            -   **新舊格式適配**: 適配了 1.16.5+ 版本的 `antigravityUnifiedStateSync.oauthToken` 新格式，並保持對舊版格式的向下兼容。
            -   **注入策略增強**: 實現基於版本的智能注入策略，並在檢測失敗時提供雙重格式注入的容錯機制，確保賬號切換成功。
        -   **[核心修復] 解決 react-router SSR XSS 漏洞 (CVE-2026-21884) (PR #1500)**:
            -   **安全修復**: 升級 `react-router` 依賴至安全版本，修復了 `ScrollRestoration` 組件在服務端渲染 (SSR) 時可能造成的跨站腳本攻擊 (XSS) 風險。
        -   **[國際化] 完善日語翻譯支持 (PR #1524)**:
            -   **改進**: 補全了代理池、流錯誤消息、User-Agent 等重要模塊的日語本地化。
    *   **v4.1.0 (2026-02-04)**:
        -   **[重大更新] 代理池 2.0 (Proxy Pool) 完全體與穩定性修復**:
            -   **賬號級專屬 IP 隔離**: 實現賬號與代理的強綁定邏輯。一旦賬號綁定專屬代理，該 IP 將自動從公共池隔離，杜絕跨賬號關聯風險。
            -   **協議自動補全與兼容性**: 後端支持自動識別簡寫輸入（如 `ip:port`），自動補全 `http://` 方案。
            -   **智能健康檢查加固**: 引入瀏覽器 User-Agent 僞裝，解決 `google.com` 攔截問題；更換保底檢查 URL 至 `cloudflare.com`。
            -   **響應式狀態同步**: 修復“先睡眠後檢查”邏輯，實現啓動即更新狀態，消除 UI 顯示超時的同步延遲。
            -   **持久化 Bug 修復**: 徹底解決在高頻率輪詢下，後端舊狀態可能回滾前端新增代理的競態問題。
        -   **代理池 2.0 運行機制解析**:
            -   **場景 1：賬號全鏈路鎖定** — 系統識別到賬號 A 與 Node-01 的綁定關係後，其 Token 刷新、額度同步、AI 推理將全量強制走 Node-01。Google 側始終捕獲到該賬號在單一穩定 IP 上操作。
            -   **場景 2：公用池自動隔離** — 賬號 B 無綁定。系統在掃描代理池時，會自動發現 Node-01 已被 A 專屬佔用並將其剔除，僅從剩餘節點中輪詢。確保不同賬號 IP 絕不混用，零關聯風險。
            -   **場景 3：故障自愈與保底** — 若 Node-01 宕機且開啓了“故障重試”，賬號 A 會臨時借用公共池節點完成 Token 刷新等緊急任務，並記錄日誌，確保服務不中斷。
        -   **[新功能] UserToken 頁面導航與監控增強 (PR #1475)**:
            -   **頁面導航**: 新增 UserToken 獨立管理頁面，支持更細粒度的用戶令牌管理。
            -   **監控增強**: 完善了系統監控和路由功能的集成，提升了系統的可觀測性。
        -   **[核心修復] Warmup 接口字段丟失修復**:
            -   **編譯修復**: 修復了 `ProxyRequestLog` 初始化時缺失 `username` 字段導致的編譯錯誤。
        -   **[核心修復] Docker Warmup 401/502 錯誤修復 (PR #1479)**:
            -   **網絡優化**: 在 Docker 環境下的 Warmup 請求中，使用了帶 `.no_proxy()` 的客戶端，防止 localhost 請求被錯誤路由到外部代理導致 502/401 錯誤。
            -   **鑑權變更**: 豁免了 `/internal/*` 路徑的鑑權，確保內部預熱請求不會被攔截。
        -   **[核心修復] Docker/Headless 環境調試與綁定問題修復**:
            -   **調試控制檯**: 修復了 Docker 模式下日誌模塊未初始化的問題，並新增 HTTP API 映射，支持 Web 前端獲取實時日誌。
            -   **指紋綁定**: 優化了設備指紋綁定邏輯，確保其在 Docker 容器環境下的兼容性並支持通過 API 完整調用。
        -   **[核心修復] 賬號刪除緩存同步修復 (Issue #1477)**:
            -   **同步機制**: 引入了全局刪除信號同步隊列，確保賬號在磁盤刪除後即刻從內存緩存中剔除。
            -   **清理**: TokenManager 現在會同步清理已刪除賬號的令牌、健康分數、限流記錄以及會話綁定，解決“已刪除賬號仍被調度”的問題。
        -   **[UI 優化] 更新通知本地化 (PR #1484)**:
            -   **國際化適配**: 移除了更新提示框中的硬編碼字符串，實現了對所有 12 種語言的完整支持。
        -   **[UI 優化] 導航欄重構與響應式適配 (PR #1493)**:
            -   **組件解構**: 將單體 Navbar 拆分爲更細粒度的模塊化組件，提升代碼可維護性。
            -   **響應式增強**: 優化了佈局斷點及“刷新配額”按鈕的響應式行爲。
    *   **v4.0.15 (2026-02-03)**:
        -   **[核心優化] 預熱功能增強與誤報修復 (PR #1466)**:
            -   **模式優化**: 移除硬編碼模型白名單，支持對所有達到 100% 配額的模型自動觸發預熱。
            -   **準確性修復**: 修復了預熱狀態的誤報問題，確保僅在預熱真正成功時記錄歷史。
            -   **功能擴展**: 優化了預熱請求的流量日誌記錄，並跳過不支持預熱的 2.5 系列模型。
        -   **[核心優化] 思考預算 (Thinking Budget) 全面國際化與優化**:
            -   **多語言適配**: 補全並優化了中、英、日、韓、俄、西、繁體、阿等多國語言的翻譯，確保全球用戶體驗一致。
            -   **UI 細節增強**: 優化了設置項的提示語（Auto Hint / Passthrough Warning），幫助用戶更準確地配置模型思考深度。
    *   **v4.0.14 (2026-02-02)**:
        -   **[核心修復] 解決 Web/Docker 部署下 API Key 隨機變更問題 (Issue #1460)**:
            -   **問題修復**: 修復了在沒有配置文件的情況下，每次刷新頁面都會重新生成 API Key 的 Bug。
            -   **邏輯優化**: 優化了配置加載流程，確保首次生成的隨機 Key 被正確持久化；同時也確保了 Headless 模式下環境變量（如 `ABV_API_KEY`）的覆蓋能夠被前端正確獲取。
        -   **[核心功能] 可配置思考預算 (Thinking Budget) (PR #1456)**:
            -   **預算控制**: 在系統設置中新增了“思考預算”配置項。
            -   **智能適配**: 支持爲 Claude 3.7+ 和 Gemini 2.0 Flash Thinking 等模型自定義最大思考 token 限制。
            -   **默認優化**: 默認值設置爲智能適配模式，確保在大多數場景下不僅能獲得完整思考過程，又能避免觸發上游 budget 限制。
    *   **v4.0.13 (2026-02-02)**:
        -   **[核心優化] 負載均衡算法升級 (P2C Algorithm) (PR #1433)**:
            -   **算法升級**: 將原有的 Round-Robin (輪詢) 算法升級爲 P2C (Power of Two Choices) 負載均衡算法。
            -   **性能提升**: 在高併發場景下顯著減少了請求等待時間，並優化了後端實例的負載分佈，避免了單點過載。
        -   **[UI 升級] 響應式導航欄與佈局優化 (Responsive Navbar) (PR #1429)**:
            -   **移動端適配**: 全新設計的響應式導航欄，完美適配移動設備與小屏幕窗口。
            -   **視覺增強**: 爲導航項添加了直觀的圖標，提升了整體視覺體驗與操作便捷性。
        -   **[新功能] 賬號配額可視化增強 (Show All Quotas) (PR #1429)**:
            -   **顯示所有配額**: 在賬號列表頁新增“顯示所有配額”開關。開啓後可一覽 Ultra/Pro/Free/Image 等所有維度的實時配額信息，不再僅顯示首要配額。
        -   **[國際化] 全面多語言支持完善 (Full i18n Update)**:
            -   **覆蓋率提升**: 補全了繁體中文、日語、韓語、西班牙語、阿拉伯語等 10 種語言的缺失翻譯鍵值。
            -   **細節優化**: 修復了“顯示所有配額”及 OAuth 授權流程中的提示語翻譯缺失問題。
        -   **[國際化] 後臺任務翻譯補全 (Translate Background Tasks) (PR #1421)**:
            -   **翻譯修復**: 修復了後臺任務（如標題生成）的相關文本缺少翻譯的問題，現在支持所有語言的本地化顯示。
            - **歸因**: 修復了合併代碼時引入的 `ref` 衝突導致移動端/桌面端點擊判定異常。
            - **結果**: 語言切換菜單現在可以正常打開和交互。
        -   **[Docker/Web 修復] Web 端支持 IP 管理 (IP Security for Web)**:
            - **功能補全**: 修復了在 Docker 或 Web 模式下，IP 安全管理功能（日誌、黑白名單）因後端路由缺失而無法使用的問題。
            - **API 實現**: 實現了完整的 RESTful 管理接口，確保 Web 前端能正常調用底層安全模塊。
            - **體驗強化**: 優化了刪除操作的參數傳遞邏輯，解決了部分瀏覽器下刪除黑白名單失靈的問題。
    *   **v4.0.12 (2026-02-01)**:
        -   **[代碼重構] 連接器服務優化 (Refactor Connector Service)**:
            -   **深度優化**: 重寫了連接器服務 (`connector.rs`) 的核心邏輯，消除了歷史遺留的低效代碼。
            -   **性能提升**: 優化了連接建立與處理流程，提升了系統的整體穩定性與響應速度。
    *   **v4.0.11 (2026-01-31)**:
        -   **[核心修復] 調整 API 端點順序與自動阻斷 (Fix 403 VALIDATION_REQUIRED)**:
            -   **端點順序優化**: 將 Google API 的請求順序調整爲 `Sandbox -> Daily -> Prod`。優先使用寬鬆環境，從源頭減少 403 錯誤的發生。
            -   **智能阻斷機制**: 當檢測到 `VALIDATION_REQUIRED` (403) 錯誤時，系統會自動將該賬號標記爲“臨時阻斷”狀態並持續 10 分鐘。期間請求會自動跳過該賬號，避免無效重試導致賬號被進一步風控。
            -   **自動恢復**: 阻斷期過後，系統會自動嘗試恢復該賬號的使用。
        -   **[核心修復] 賬號狀態熱重載 (Account Hot-Reload)**:
            -   **架構統一**: 消除了系統中並存的多個 `TokenManager` 實例，實現了管理後臺與反代服務共享單例賬號管理器。
            -   **實時生效**: 修復了手動啓用/禁用賬號、賬號重排序及批量操作後需要重啓應用才能生效的問題。現在所有賬號變更都會立即同步至內存賬號池。
        -   **[核心修復] 配額保護邏輯優化 (PR #1344 補丁)**:
            -   進一步優化了配額保護邏輯中對“已禁用”狀態與“配額保護”狀態的區分邏輯，確保日誌記錄準確且狀態同步實時。
        -   **[核心修復] 恢復健康檢查接口 (PR #1364)**:
            -   **路由恢復**: 修復了在 4.0.0 架構遷移中遺失的 `/health` 和 `/healthz` 路由。
            -   **響應增強**: 接口現在會返回包含 `"status": "ok"` 和當前應用版本號的 JSON，方便監控系統進行版本匹配和存活檢查。
        -   **[核心修復] 修復 Gemini Flash 模型思考預算超限 (Fix PR #1355)**:
            -   **自動限額**: 修復了在 Gemini Flash 思考模型（如 `gemini-2.0-flash-thinking`）中，默認或上游傳入的 `thinking_budget` (例如 32k) 超過模型上限 (24k) 導致 API 報錯 `400 Bad Request` 的問題。
            -   **多協議覆蓋**: 此防護已擴展至 **OpenAI、Claude 和原生 Gemini 協議**，全方位攔截不安全的預算配置。
            -   **智能截斷**: 系統現在會自動檢測 Flash 系列模型，並強制將思考預預算限制在安全範圍內 (**24,576**)，確保請求始終成功，無需用戶手動調整客戶端配置。
        -   **[核心功能] IP 安全與風控系統 (IP Security & Management) (PR #1369 by @大黃)**:
            -   **可視化工單管理**: 全新的“安全監控”模塊，支持圖形化管理 IP 黑名單與白名單。
            -   **智能封禁策略**: 實現了基於 CIDR 的網段封禁、自動釋放時間設置及封禁原因備註功能。
            -   **實時訪問日誌**: 集成了 IP 維度的實時訪問日誌審計，支持按 IP、時間範圍篩選，方便快速定位異常流量。
        -   **[UI 優化] 極致的視覺體驗**:
            -   **彈窗美化**: 全面升級了 IP 安全模塊的所有彈窗按鈕樣式，採用實心色塊與陰影設計，操作引導更清晰。
            -   **佈局即興**: 修復了安全配置頁面的滾動條異常與佈局錯位，優化了標籤頁切換體驗。
        -   **[核心功能] 調試控制檯 (Debug Console) (PR #1385)**:
            -   **實時日誌流**: 引入了全功能的調試控制檯，支持實時捕獲並展示後端業務日誌。
            -   **過濾與搜索**: 支持按日誌級別（Info, Debug, Warn, Error）過濾及關鍵詞全局搜索。
            -   **交互優化**: 支持一鍵清空日誌、自動滾動開關，並完整適配深色/淺色主題。
            -   **後端橋接**: 實現了高性能的日誌橋接器，確保日誌捕獲不影響反代性能。
    *   **v4.0.9 (2026-01-30)**:
        -   **[核心功能] User-Agent 自定義與版本欺騙 (PR #1325)**:
            - **動態覆蓋**: 支持在“服務配置”中自定義上游請求的 `User-Agent` 頭部。這允許用戶模擬任意客戶端版本（如 Cheat 模式），有效繞過部分地區的版本封鎖或風控限制。
            - **智能回退**: 實現了“遠程抓取 -> Cargo 版本 -> 硬編碼”的三級版本號獲取機制。當主版本 API 不可用時，系統會自動解析官網 Changelog 頁面獲取最新版本號，確保 UA 始終僞裝成最新版客戶端。
            - **熱更新支持**: 修改 UA 配置後即刻生效，無需重啓服務。
        -   **[核心修復] 解決配額保護狀態同步缺陷 (Issue #1344)**:
            - **狀態實時同步**: 修復了 `check_and_protect_quota()` 函數在處理禁用賬號時提前退出的邏輯缺陷。現在即便賬號被禁用，系統仍會掃描並實時更新其 `protected_models`（模型級保護列表），確保配額不足的賬號在重新啓用後不會繞過保護機制繼續被使用。
            - **日誌路徑分離**: 將手動禁用檢查從配額保護函數中剝離至調用方，根據不同的跳過原因（手動禁用/配額保護）記錄準確的日誌，消除用戶困惑。
        -   **[核心功能] 緩存管理與一鍵清理 (PR #1346)**:
            - **後端集成**: 新增了 `src-tauri/src/modules/cache.rs` 模塊，用於計算和管理應用運行期間產生的各類臨時文件分佈（如翻譯緩存、日誌指紋等）。
            - **UI 實現**: 在“系統設置”頁面新增了“清理緩存”功能。用戶可以實時查看緩存佔用的空間大小，並支持一鍵清理，有效解決長期使用後的磁盤佔用問題。
        -   **[國際化] 新增語言支持 (PR #1346)**:
            - 新增了 **西班牙語 (es)** 和 **馬來語 (my)** 的完整翻譯支持，進一步擴大了應用的全球適用範圍。
        -   **[國際化] 全語言覆蓋**:
            - 爲新功能補全了 En, Zh, Zh-TW, Ar, Ja, Ko, Pt, Ru, Tr, Vi 等 10 種語言的完整翻譯支持。
        -   **[國際化] 完善 UI 字符串本地化 (PR #1350)**:
            - **全面覆蓋**: 補充了 UI 中剩餘的硬編碼字符串及未翻譯項，實現了界面字符串的完全本地化。
            - **清理冗餘**: 刪除了代碼中所有的英文回退 (English fallbacks)，強制所有組件通過 i18n 鍵調用語言包。
            - **語言增強**: 顯著提升了日語 (ja) 等語言的翻譯準確度，並確保了新 UI 組件在多語言環境下的顯示一致性。
    *   **v4.0.8 (2026-01-30)**:
        -   **[核心功能] 記憶窗口位置與大小 (PR #1322)**: 自動恢復上次關閉時的窗口座標與尺寸，提升使用體驗。
        -   **[核心修復] 優雅關閉 Admin Server (PR #1323)**: 修復了 Windows 環境下退出後再次啓動時，端口 8045 佔用導致的綁定失敗問題。
        -   **[核心功能] 實現全鏈路調試日誌功能 (PR #1308)**:
            - **後端集成**: 引入了 `debug_logger.rs`，支持捕獲並記錄 OpenAI、Claude 及 Gemini 處理器的原始請求、轉換後報文及完整流式響應。
            - **動態配置**: 支持熱加載日誌配置，無需重啓服務即可啓用/禁用或修改輸出目錄。
            - **前端交互**: 在“高級設置”中新增“調試日誌”開關及自定義輸出目錄選擇器，方便開發者排查協議轉換與上游通信問題。
        -   **[UI 優化] 優化圖表工具提示 (Tooltip) 浮動顯示邏輯 (Issue #1263, PR #1307)**:
            - **溢出防禦**: 優化了 `TokenStats.tsx` 中的 Tooltip 定位算法，確保在小窗口或高縮放比例下，懸浮提示信息始終在可視區域內顯示，防止被窗口邊界遮擋。
        -   **[核心優化] 魯棒性增強：動態 User-Agent 版本獲取及多級回退 (PR #1316)**:
            - **動態版本獲取**: 支持從遠程端點實時拉取版本號，確保 UA 信息的實時性與準確性。
            - **穩延回退鏈**: 引入“遠程端點 -> Cargo.toml -> 硬編碼”的三級版本回退機制，極大提升了初始化階段的魯棒性。
            - **預編譯優化**: 使用 `LazyLock` 預編譯正則表達式解析版本號，提升運行效率並降低內存抖動。
            - **可觀測性提升**: 添加了結構化日誌記錄及 VersionSource 枚舉，方便開發者追蹤版本來源及潛在的獲取故障。
        -   **[核心修復] 解決 Gemini CLI "Response stopped due to malformed function call." 錯誤 (PR #1312)**:
            - **參數字段對齊**: 將工具聲明中的 `parametersJsonSchema` 重命名爲 `parameters`，確保與 Gemini 最新 API 規範完全對齊。
            - **參數對齊引擎增強**: 移除了多餘的參數包裝層，使參數傳遞更加透明和直接。
            - **容錯校驗**: 增強了對工具調用響應的魯棒性，有效防止因參數結構不匹配導致的輸出中斷。
        -   **[核心修復] 解決 Docker/Headless 模式下端口顯示爲 'undefined' 的問題 (Issue #1305)**: 修復了管理 API `/api/proxy/status` 缺少 `port` 字段且 `base_url` 構造錯誤的問題，確保前端能正確顯示監聽地址。
        -   **[核心修復] 解決 Docker/Headless 模式下 Web 密碼繞過問題 (Issue #1309)**:
            - **默認鑑權增強**: 將 `auth_mode` 默認值改爲 `auto`。在 Docker 或允許局域網訪問的環境下，系統現在會自動激活身份驗證，確保 `WEB_PASSWORD` 生效。
            - **環境變量支持**: 新增 `ABV_AUTH_MODE` 和 `AUTH_MODE` 環境變量，允許用戶在啓動時顯式覆蓋鑑權模式（支持 `off`, `strict`, `all_except_health`, `auto`）。
    *   **v4.0.7 (2026-01-29)**:
        -   **[性能優化] 優化 Docker 構建流程 (Fix Issue #1271)**:
            - **原生架構構建**: 將 AMD64 和 ARM64 的構建任務拆分爲獨立 Job 並行執行，並移除 QEMU 模擬層，轉而使用各架構原生的 GitHub Runner。此舉將跨平臺構建耗時從 3 小時大幅縮減至 10 分鐘以內。

        -   **[性能優化] 解決 Docker 版本在大數據量下的卡頓與崩潰問題 (Fix Issue #1269)**:
            - **異步數據庫操作**: 將流量日誌、Token 統計等所有耗時數據庫查詢遷移至後臺阻塞線程池 (`spawn_blocking`)，徹底解決了在查看大型日誌文件（800MB+）時可能導致的 UI 卡死及反代服務不可用的問題。
            - **監控邏輯平滑化**: 優化了監控狀態切換邏輯，移除冗餘的重複啓動記錄，提升了 Docker 環境下的運行穩定性。
        -   **[核心修復] 解決 OpenAI 協議 400 Invalid Argument 錯誤 (Fix Issue #1267)**:
            - **移除激進默認值**: 回滾了 v4.0.6 中爲 OpenAI/Claude 協議引入的默認 `maxOutputTokens: 81920` 設置。該值超過了許多舊模型（如 `gemini-3-pro-preview` 或原生 Claude 3.5）的硬性限制，導致請求被直接拒絕。
            - **智能思維配置**: 優化了思維模型檢測邏輯，僅對以 `-thinking` 結尾的模型自動注入 `thinkingConfig`，避免了對不支持該參數的標準模型（如 `gemini-3-pro`）產生副作用。
        -   **[兼容性修復] 修復 OpenAI Codex (v0.92.0) 調用錯誤 (Fix Issue #1278)**:
            - **字段清洗**: 自動過濾 Codex 客戶端在工具定義中注入的非標準 `external_web_access` 字段，消除了 Gemini API 返回的 400 Invalid Argument 錯誤.
            - **容錯增強**: 增加了對工具 `name` 字段的強制校驗。當客戶端發送缺失名稱的無效工具定義時，代理層現在會自動跳過並記錄警告，而不是直接讓請求失敗。
        -   **[核心功能] 自適應熔斷器 (Adaptive Circuit Breaker)**:
            - **模型級隔離**: 實現了基於 `account_id:model` 的複合 Key 限流追蹤，確保單一模型的配額耗盡不會導致整個賬號被鎖定。
            - **動態退避策略**: 支持用戶自定義 `[60, 300, 1800, 7200]` 等多級退避階梯，自動根據失敗次數增加鎖定時間。
            - **配置熱更新**: 配合 `TokenManager` 內存緩存，實現配置修改後反代服務即刻生效，無需重啓。
            - **管理 UI 集成**: 在 API 反代頁面新增了完整的控制面板，支持一鍵開關及手動清除限流記錄。
        -   **[核心優化] 完善日誌清理與冗餘壓制 (Fix Issue #1280)**:
            - **自動空間回收**: 引入基於體積的清理機制，當日志目錄超過 1GB 時自動觸發清理，並將佔用降至 512MB 以內。相比原有的按天清理，能從根本上防止因日誌爆發導致的磁盤撐爆問題。
            - **高頻日誌瘦身**: 將 OpenAI 處理器報文詳情、TokenManager 賬號池輪詢等高頻產生的日誌級別從 INFO 降級爲 DEBUG。現在 INFO 級別僅保留簡潔的請求摘要。
    *   **v4.0.6 (2026-01-28)**:
        -   **[核心修復] 徹底解決 Google OAuth "Account already exists" 錯誤**:
            - **持久化升級**: 將授權成功後的保存邏輯從“僅新增”升級爲 `upsert` (更新或新增) 模式。現在重新授權已存在的賬號會平滑更新其 Token 和項目信息，不再彈出報錯。
        -   **[核心修復] 修復 Docker/Web 模式下手動回填授權碼失效問題**:
            - **Flow 狀態預初始化**: 在 Web 模式生成授權鏈接時，後端會同步初始化 OAuth Flow 狀態。這確保了在 Docker 等無法自動跳轉的環境下，手動複製回填授權碼或 URL 能夠被後端正確識別並處理。
        -   **[體驗優化] 統一 Web 與桌面端的 OAuth 持久化路徑**: 重構了 `TokenManager`，確保所有平臺共用同一套健壯的賬號覈驗與存儲邏輯。
        -   **[性能優化] 優化限流恢復機制 (PR #1247)**:
            - **自動清理頻率**: 將限流記錄的後臺自動清理間隔從 60 秒縮短至 15 秒，大幅提升了觸發 429 或 503 錯誤後的業務恢復速度。
            - **智能同步清理**: 優化了單個或全部賬號刷新邏輯，確保刷新賬號的同時即刻清除本地限流鎖定，使最新配額能立即投入使用。
            - **漸進式容量退避**: 針對 `ModelCapacityExhausted` 錯誤（如 503），將原有的固定 15 秒重試等待優化爲 `[5s, 10s, 15s]` 階梯式策略，顯著減少了偶發性容量波動的等待時間。
        -   **[核心修復] 窗口標題欄深色模式適配 (PR #1253)**: 修復了在系統切換爲深色模式時，應用標題欄（Titlebar）未能同步切換配色，導致視覺不統一的問題。
        -   **[核心修復] 提升 Opus 4.5 默認輸出上限 (Fix Issue #1244)**:
            -   **突破限制**: 將 Claude 和 OpenAI 協議的默認 `max_tokens` 從 16k 提升至 **81,920** (80k)。
            -   **解決截斷**: 徹底解決了 Opus 4.5 等模型在開啓思維模式時，因默認 Budget 限制導致輸出被鎖定在 48k 左右的截斷問題。現在無需任何配置即可享受完整的長文本輸出能力。
        -   **[核心修復] 修復賬號刪除後的幽靈數據問題 (Ghost Account Fix)**:
            -   **同步重載**: 修復了賬號文件被刪除後，反代服務的內存緩存未同步更新，導致已刪賬號仍參與輪詢的嚴重 Bug。
            -   **即時生效**: 現在單刪或批量刪除賬號後，會強制觸發反代服務重載，確保內存中的賬號列表與磁盤實時一致。
        -   **[核心修復] Cloudflared 隧道啓動問題修復 (Fix PR #1238)**:
            -   **啓動崩潰修復**: 移除了不支持的命令行參數 (`--no-autoupdate` / `--loglevel`)，解決了 cloudflared 進程啓動即退出的問題。
            -   **URL 解析修正**: 修正了命名隧道 URL 提取時的字符串偏移量錯誤，確保生成的訪問鏈接格式正確。
            -   **Windows 體驗優化**: 爲 Windows 平臺添加了 `DETACHED_PROCESS` 標誌，實現了隧道的完全靜默後臺運行，消除了彈窗干擾。
    *   **v4.0.5 (2026-01-28)**:
        -   **[核心修復] 徹底解決 Docker/Web 模式 Google OAuth 400 錯誤 (Google OAuth Fix)**:
            - **協議對齊**: 強制所有模式（包括 Docker/Web）使用 `localhost` 作爲 OAuth 重定向 URI，繞過了 Google 對私網 IP 和非 HTTPS 環境的攔截策略。
            - **流程優化**: 配合已有的“手動授權碼回填”功能，確保即使在遠程服務器部署環境下，用戶也能順利完成 Google 賬號的授權與添加。
        -   **[功能增強] 新增阿拉伯語支持與 RTL 佈局適配 (PR #1220)**:
            - **國際化拓展**: 新增完整的阿拉伯語 (`ar`) 翻譯支持。
            - **RTL 佈局**: 實現了自動檢測並適配從右向左 (Right-to-Left) 的 UI 佈局。
            - **排版優化**: 引入了 Effra 字體家族，顯著提升了阿拉伯語文本的可讀性與美觀度。
        -   **[功能增強] 手動清除限流記錄 (Clear Rate Limit Records)**:
            - **管理 UI 集成**: 在“代理設置 -> 賬號輪換與會話調度”區域新增了“清除限流記錄”按鈕，支持桌面端與 Web 端調用，允許用戶手動清除所有賬號的本地限流鎖（429/503 記錄）。
            - **賬號列表聯動**: 實現了配額與限流的智能同步。現在刷新賬號額度（單個或全部）時，會自動清除本地限流狀態，確保最新的額度信息能立即生效。
            - **後端核心邏輯**: 在 `RateLimitTracker` 和 `TokenManager` 中底層實現了手動與自動觸發的清除邏輯，確保高併發下的狀態一致性。
            - **API 支持**: 新增了對應的 Tauri 命令與 Admin API (`DELETE /api/proxy/rate-limits`)，方便開發者進行編程化管理與集成。
            - **強制重試**: 配合清除操作，可強制下一次請求忽略之前的退避時間，直接嘗試連接上游，幫助在網絡恢復後快速恢復業務。
    *   **v4.0.4 (2026-01-27)**:
        -   **[功能增強] 深度集成 Gemini 圖像生成與多協議支持 (PR #1203)**:
            - **OpenAI 兼容性增強**: 支持通過標準 OpenAI Images API (`/v1/images/generate`) 調用 Gemini 3 圖像模型，支持 `size`、`quality` 等參數。
            - **多協議集成**: 增強了 Claude 和 OpenAI Chat 接口，支持直接傳遞圖片生成參數，並實現了自動寬高比計算與 4K/2K 質量映射。
            - **文檔補全**: 新增 `docs/gemini-3-image-guide.md`，提供完整的 Gemini 圖像生成集成指南。
            - **穩定性優化**: 優化了通用工具函數 (`common_utils.rs`) 和 Gemini/OpenAI 映射邏輯，確保大尺寸 Payload 傳輸穩定。
        -   **[核心修復] 對齊 OpenAI 重試與限流邏輯 (PR #1204)**:
            - **邏輯對齊**: 重構了 OpenAI 處理器的重試、限流及賬號輪換邏輯，使其與 Claude 處理器保持一致，顯著提升了高併發下的穩定性。
            - **熱重載優化**: 確保 OpenAI 請求在觸發 429 或 503 錯誤時能精準執行退避策略並自動切換可用賬號。
        -   **[核心修復] 修復 Web OAuth 賬號持久化問題 (Web Persistence Fix)**:
            - **索引修復**: 解決了在 Web 管理界面通過 OAuth 添加的賬號雖然文件已生成，但未同步更新到全局賬號索引 (`accounts.json`)，導致重啓後或桌面端無法識別的問題。
            - **鎖機制統一**: 重構了 `TokenManager` 的保存邏輯，複用了 `modules::account` 的核心方法，確保了文件鎖與索引更新的原子性。
        -   **[核心修復] 解決 Google OAuth 非 Localhost 回調限制 (Fix Issue #1186)**:
            -   **問題背景**: Google 不支持在 OAuth 流程中使用非 localhost 私網 IP 作爲回調地址，即便注入 `device_id` 也會報“不安全的應用版本”警告。
            -   **解決方案**: 引入了標準化的“手動 OAuth 提交”流程。當瀏覽器無法自動回調至本地（如遠程部署或非 Localhost 環境）時，用戶可直接複製回調鏈接或授權碼至應用內完成授權。
            - **體驗增強**: 重構了手動提交界面，集成了全語言國際化支持（9 國語言）與 UI 優化，確保在任何網絡環境下都能順利添加賬號。
        -   **[核心修復] 解決 Google Cloud Code API 429 錯誤 (Fix Issue #1176)**:
            - **智能降級**: 默認將 API 流量遷移至更穩定的 Daily/Sandbox 環境，避開生產環境 (`cloudcode-pa.googleapis.com`) 當前頻繁的 429 錯誤。
            - **穩健性提升**: 實現了 Sandbox -> Daily -> Prod 的三級降級策略，確保主業務流程在極端網絡環境下的高可用性。
        -   **[核心優化] 賬號調度算法升級 (Algorithm Upgrade)**:
            - **健康評分系統 (Health Score)**: 引入了 0.0 到 1.0 的實時健康分機制。請求失敗（如 429/5xx）將顯著扣分，使受損賬號自動降級；成功請求則逐步回升，實現賬號狀態的智能自愈。
            - **三級智能排序**: 調度優先級重構爲 `訂閱等級 > 剩餘配額 > 健康分`。確保在同等級、同配額情況下，始終優先通過歷史表現最穩定的賬號。
            - **微延遲 (Throttle Delay)**: 針對極端限流場景，當所有賬號均被封鎖且有賬號在 2 秒內即將恢復時，系統將自動執行毫秒級掛起等待而非直接報錯。極大提升了高併發下的成功率，並增強了會話粘性。
            - **全量接口適配**: 重構了 `TokenManager` 核心接口，並完成了全量處理器（Claude, Gemini, OpenAI, Audio, Warmup）的同步適配，確保調度層變更對業務層透明。
        -   **[核心修復] 固定賬號模式持久化 (PR #1209)**:
            -   **問題背景**: 之前版本在重啓服務後，固定賬號模式（Fixed Account Mode）的開關狀態會被重置。
            -   **修復內容**: 實現了設置的持久化存儲，確保用戶偏好在重啓後依然生效。
        -   **[核心修復] 速率限制毫秒級解析 (PR #1210)**:
            -   **問題背景**: 部分上游服務返回的 `Retry-After` 或速率限制頭部包含帶小數點的毫秒值，導致解析失敗。
            -   **修復內容**: 增強了時間解析邏輯，支持兼容浮點數格式的時間字段，提高了對非標準上游的兼容性。
    *   **v4.0.3 (2026-01-27)**:
        -   **[功能增強] 提高請求體限制以支持大體積圖片 Payload (PR #1167)**:
            - 將默認請求體大小限制從 2MB 提升至 **100MB**，解決多圖併發傳輸時的 413 (Payload Too Large) 錯誤。
            - 新增環境變量 `ABV_MAX_BODY_SIZE`，支持用戶根據需求動態調整最大限制。
            - 服務啓動時自動輸出當前生效的 Body Limit 日誌，便於排查。
        -   **[核心修復] 解決 Google OAuth 'state' 參數缺失導致的授權失敗 (Issue #1168)**:
            - 修復了添加 Google 賬號時可能出現的 "Agent execution terminated" 錯誤。
            - 實現了隨機 `state` 參數的生成與回調驗證，增強了 OAuth 流程的安全性和兼容性。
            - 確保在桌面端和 Web 模式下的授權流程均符合 OAuth 2.0 標準。
        -   **[核心修復] 解決 Docker/Web 模式下代理開關及賬號變動需重啓生效的問題 (Issue #1166)**:
            - 實現了代理開關狀態的持久化存儲，確保容器重啓後狀態保持一致。
            - 在賬號增刪、切換、重排及導入後自動觸發 Token 管理器熱加載，使變更立即在反代服務中生效。
            - 優化了賬號切換邏輯，自動清除舊會話綁定，確保請求立即路由到新賬號。
    *   **v4.0.2 (2026-01-26)**:
        -   **[核心修復] 解決開啓“訪問授權”導致的重複認證與 401 循環 (Fix Issue #1163)**:
            - 修正了後端鑑權中間件邏輯，確保在鑑權關閉模式（Off/Auto）下管理接口不再強制攔截。
            - 增強了健康檢查路徑 (`/api/health`) 的免鑑權豁免，避免 UI 加載初期因狀態檢測失敗觸發登錄。
            - 在前端請求層引入了 401 異常頻率限制（防抖鎖），徹底解決了大批量請求失敗導致的 UI 彈窗抖動。
        -   **[核心修復] 解決切換賬號後會話無法持久化保存 (Fix Issue #1159)**:
            - 增強了數據庫注入邏輯，在切換賬號時同步更新身份標識（Email）並清除舊的 UserID 緩存。
            - 解決了因 Token 與身份標識不匹配導致客戶端無法正確關聯或保存新會話的問題。
        -   **[核心修復] Docker/Web 模式下模型映射持久化 (Fix Issue #1149)**:
            - 修復了在 Docker 或 Web 部署模式下，管理員通過 API 修改的模型映射配置（Model Mapping）無法保存到硬盤的問題。
            - 確保 `admin_update_model_mapping` 接口正確調用持久化邏輯，配置在重啓容器後依然生效。
        -   **[架構優化] MCP 工具支持架構全面升級 (Schema Cleaning & Tool Adapters)**:
            - **約束語義回填 (Constraint Hints)**:
                - 實現了智能約束遷移機制，在刪除 Gemini 不支持的約束字段(`minLength`, `pattern`, `format` 等)前，自動將其轉化爲描述提示。
                - 新增 `CONSTRAINT_FIELDS` 常量和 `move_constraints_to_description` 函數，確保模型能通過描述理解原始約束。
                - 示例: `{"minLength": 5}` → `{"description": "[Constraint: minLen: 5]"}`
            - **anyOf/oneOf 智能扁平化增強**:
                - 重寫 `extract_best_schema_from_union` 函數，使用評分機制選擇最佳類型(object > array > scalar)。
                - 在合併後自動添加 `"Accepts: type1 | type2"` 提示到描述中，保留所有可能類型的信息。
                - 新增 `get_schema_type_name` 函數，支持顯式類型和結構推斷。
            - **插件化工具適配器層 (Tool Adapter System)**:
                - 創建 `ToolAdapter` trait，爲不同 MCP 工具提供定製化 Schema 處理能力。
                - 實現 `PencilAdapter`，自動爲 Pencil 繪圖工具的視覺屬性(`cornerRadius`, `strokeWidth`)和路徑參數添加說明。
                - 建立全局適配器註冊表，支持通過 `clean_json_schema_for_tool` 函數應用工具特定優化。
            - **高性能緩存層 (Schema Cache)**:
                - 實現基於 SHA-256 哈希的 Schema 緩存機制，避免重複清洗相同的 Schema。
                - 採用 LRU 淘汰策略，最大緩存 1000 條，內存佔用 < 10MB。
                - 提供 `clean_json_schema_cached` 函數和緩存統計功能，預計性能提升 60%+。
            - **影響範圍**: 
                - ✅ 顯著提升 MCP 工具(如 Pencil)的 Schema 兼容性和模型理解能力
                - ✅ 爲未來添加更多 MCP 工具(filesystem, database 等)奠定了插件化基礎
                - ✅ 完全向後兼容，所有 25 項測試通過
        -   **[安全增強] Web UI 管理後臺密碼與 API Key 分離 (Fix Issue #1139)**:
            - **獨立密碼配置**: 支持通過 `ABV_WEB_PASSWORD` 或 `WEB_PASSWORD` 環境變量設置獨立的管理後臺登錄密碼。
            - **智能鑑權邏輯**: 
                - 管理接口優先驗證獨立密碼，未設置時自動回退驗證 `API_KEY`（確保向後兼容）。
                - AI 代理接口嚴格僅允許使用 `API_KEY` 進行認證，實現權限隔離。
            - **配置 UI 支持**: 在“儀表盤-服務配置”中新增管理密碼編輯項，支持一鍵找回或修改。
            - **日誌引導**: Headless 模式啓動時會清晰打印 API Key 與 Web UI Password 的狀態及查看方式。
    *   **v4.0.1 (2026-01-26)**:
        -   **[UX 優化] 主題與語言切換平滑度**:
            - 解決了主題和語言切換時的 UI 卡頓問題，將配置持久化邏輯與狀態更新解耦。
            - 優化了導航欄中的 View Transition API 使用，確保視覺更新不阻塞操作。
            - 將窗口背景同步調用改爲異步，避免 React 渲染延遲。
        -   **[核心修復] 反代服務啓動死鎖**:
            - 修復了啓動反代服務時會阻塞狀態輪詢請求的競態/死鎖問題。
            - 引入了原子啓動標誌和非阻塞狀態檢查，確保 UI 在服務初始化期間保持響應。
    *   **v4.0.0 (2026-01-25)**:
        -   **[重大架構] 深度遷移至 Tauri v2 (Tauri v2 Migration)**:
            - 全面適配 Tauri v2 核心 API，包括系統托盤、窗口管理與事件系統。
            - 解決了多個異步 Trait 動態派發與生命週期衝突問題，後端性能與穩定性顯著提升。
        -   **[部署革新] 原生 Headless Docker 模式 (Native Headless Docker)**:
            - 實現了“純後端”Docker 鏡像，徹底移除了對 VNC、noVNC 或 XVFB 的依賴，大幅降低內存與 CPU 佔用。
            - 支持直接託管前端靜態資源，容器啓動後即可通過瀏覽器遠程管理。
        -   **[部署修復] Arch Linux 安裝腳本修復 (PR #1108)**:
            - 修復了 `deploy/arch/PKGBUILD.template` 中硬編碼 `data.tar.zst` 導致的提取失敗問題。
            - 實現了基於通配符的動態壓縮格式識別，確保兼容不同版本的 `.deb` 包。
        -   **[管理升級] 全功能 Web 管理界面 (Web-based Console)**:
            - 重寫了管理後臺，使所有核心功能（賬號管理、API 反代監控、OAuth 授權、模型映射）均可在瀏覽器端完成。
            - 補全了 Web 模式下的 OAuth 回調處理，支持 `ABV_PUBLIC_URL` 自定義，完美適配遠程 VPS 或 NAS 部署場景。
        -   **[項目規範化] 結構清理與單元化 (Project Normalization)**:
            - 清理了冗餘的 `deploy` 目錄及其舊版腳本，項目結構更加現代。
            - 規範化 Docker 鏡像名稱爲 `antigravity-manager`，並整合專屬的 `docker/` 目錄與部署手冊。
        -   **[API 增強] 流量日誌與監控優化**:
            - 優化了流量日誌的實時監控體驗，補全了 Web 模式下的輪詢機制與統計接口。
            - 精確化管理 API 路由佔位符命名，提升了 API 的調用精確度。
        -   **[用戶體驗] 監控頁面佈局與深色模式優化 (PR #1105)**:
            -   **佈局重構**: 優化了流量日誌頁面的容器佈局，採用固定最大寬度與響應式邊距，解決了在大屏顯示器下的內容過度拉伸問題，視覺體驗更加舒適。
            -   **深色模式一致性**: 將日誌詳情彈窗的配色方案從硬編碼的 Slate 色系遷移至 Base 主題色系，確保與全局深色模式風格無縫統一，提升了視覺一致性。
        -   **[用戶體驗] 自動更新體驗優化**:
            -   **智能降級**: 修復了當原生更新包未就緒（如 Draft Release）時點擊更新無反應的問題。現在系統會自動檢測並提示用戶，同時優雅降級至瀏覽器下載模式，確保持續可更新。
        -   **[核心修復] 深度優化 Signature Cache 與 Rewind 檢測 (PR #1094)**:
            -   **400 錯誤自愈**: 增強了思考塊簽名的清洗邏輯。系統現在能自動識別因服務器重啓導致的“無主簽名”，並在發送給上游前主動將其剝離，從根本上杜絕了由此引發了 `400 Invalid signature` 報錯。
            -   **Rewind (回退) 檢測機制**: 升級緩存層，引入消息計數（Message Count）校驗。當用戶回退對話歷史並重新發送時，系統會自動重置簽名狀態，確保對話流的合法性。
            -   **全鏈路適配**: 優化了 Claude、Gemini 及 z.ai (Anthropic) 的數據鏈路，確保消息計數在流式與非流式請求中均能精準傳播。
        -   **[OpenAI 魯棒性增強] 優化重試策略與模型級限流 (PR #1093)**:
            -   **魯棒重試**: 強制最小 2 次請求嘗試，確保單賬號模式下也能有效應對瞬時網絡抖動；移除了配額耗盡的硬中斷，允許自動輪換賬號。
            -   **模型級限流**: 引入模型級限流隔離，避免單個模型限流鎖定整個賬號，確保賬號下其他模型可用。
            -   **接口修復**: 修復了 TokenManager 異步接口的 Email/ID 混用漏洞，確保限流記錄準確。
        -   **[系統魯棒性] 統一重試與退避調度中心 (Unified Retry & Backoff Hub)**:
            -   **邏輯歸一化**: 將散落在各協議處理器中的重試邏輯抽象至 `common.rs`，實現全局統一調度。
            -   **強制退避延遲**: 徹底修復了原先邏輯中解析不到 `Retry-After` 就立即重試導致封號的問題。現在所有處理器在重試前必須通過共享模塊執行物理等待，有效保護 IP 信譽。
            -   **激進參數調整**: 針對 Google/Anthropic 頻率限制，將 429 和 503 的初始退避時間顯著上調至 **5s-10s**，大幅降低生產環境風控風險。
        -   **[CLI 同步優化] 解決 Token 衝突與模型配置清理 (PR #1054)**:
            -   **自動衝突解決**: 在設置 `ANTHROPIC_API_KEY` 時自動移除衝突的 `ANTHROPIC_AUTH_TOKEN`，解決 Claude CLI 同步報錯問題。
            -   **環境變量清理**: 同步時自動移除 `ANTHROPIC_MODEL` 等可能干擾模型輸出的環境變量，確保 CLI 使用標準模型。
            -   **配置健壯性**: 優化了 API Key 爲空時的處理方式，避免無效配置干擾。
        -   **[核心優化] 用量縮放功能默認關閉與聯動機制 (Usage Scaling Default Off)**:
            -   **默認關閉**: 基於用戶反饋，將"啓用用量縮放"功能從默認開啓改爲默認關閉，迴歸透明模式。
            -   **聯動機制**: 建立了縮放與自動壓縮 (L1/L2/L3) 的聯動關係。只有當用戶主動開啓縮放時，才同步激活自動壓縮邏輯。
            -   **解決痛點**: 修復了用戶反饋的"縮放致盲"問題 - 默認模式下客戶端能看到真實 Token 用量，在接近 200k 時觸發原生 `/compact` 提示，避免死鎖。
            -   **功能定位**: 將縮放+壓縮重新定義爲"激進擴容模式"，僅供處理超大型項目時手動開啓，提升系統穩定性與可預測性。
            -   **⚠️ 升級提醒**: 從舊版本升級的用戶,建議在"設置 → 實驗性功能"中手動關閉"啓用用量縮放",以獲得更穩定透明的體驗。
        -   **[協議優化] 全協議自動流式轉換 (Auto-Stream Conversion)**:
            -   **全鏈路覆蓋**: 對 OpenAI (Chat/Legacy/Codex) 和 Gemini 協議實現了強制內部流式化轉換。即使客戶端請求非流式 (`stream: false`)，後端也會自動建立流式連接與上游通信，極大提升了連接穩定性和配額利用率。
            -   **智能聚合**: 實現了高性能的流式聚合器，在兼容舊版客戶端的同時，還能在後臺實時捕獲 Thinking 簽名，有效解決了非流式請求下簽名丟失導致後續工具調用失敗的問題。
        -   **[核心修復] 錯誤日誌元數據補全 (Log Metadata Fix)**:
            -   **問題背景**: 之前版本在 429/503 等嚴重錯誤（如賬號耗盡）發生時，日誌記錄中遺漏了 `mapped_model` 和 `account_email` 字段，導致無法定位出錯的具體模型和賬號。
            -   **修復內容**: 在 OpenAI 和 Claude 協議的所有錯誤退出路徑（包括 Token 獲取失敗、轉換異常、重試耗盡）中強制注入了元數據 Header。現在即使請求失敗，流量日誌也能準確顯示目標模型和上下文信息，極大提升了排查效率。


    *   **v4.0.0 (2026-01-25)**:
        -   **[核心功能] 後臺任務模型可配置 (Background Model Configuration)**:
            -   **功能增強**: 允許用戶自定義“後臺任務”（如標題生成、摘要壓縮）使用的模型。不再強制綁定 `gemini-2.5-flash`。
            -   **UI 更新**: 在“模型映射”頁面新增了“後臺任務模型”配置項，支持從下拉菜單中選擇任意可用模型（如 `gemini-3-flash`）。
            -   **路由修復**: 修復了後臺任務可能繞過用戶自定義映射的問題。現在 `internal-background-task` 會嚴格遵循用戶的重定向規則。
        -   **[重要通告] 上游模型容量預警 (Capacity Warning)**:
            -   **容量不足**: 接獲大量反饋，上游 Google 的 `gemini-2.5-flash` 和 `gemini-2.5-flash-lite` 模型當前正處於極度容量受限狀態 (Rate Limited / Capacity Exhausted)。
            -   **建議操作**: 爲保證服務可用性，建議用戶暫時在“自定義映射”中將上述兩個模型重定向至其他模型（如 `gemini-3-flash` 或 `gemini-3-pro-high`），直到上游恢復。
        -   **[核心修復] Windows 啓動參數支持 (PR #973)**:
            -   **問題修復**: 修復了 Windows 平臺下啓動參數（如內網穿透配置等）無法正確解析生效的問題。感謝 @Mag1cFall 的貢獻。
        -   **[核心修復] Claude 簽名校驗增強 (PR #1009)**:
            -   **功能優化**: 增強了 Claude 模型的簽名校驗邏輯，修復了在長對話或複雜工具調用場景下可能出現的 400 錯誤。
            -   **兼容性提升**: 引入最小簽名長度校驗，並對合法長度的未知簽名採取信任策略，大幅提升了 JSON 工具調用的穩定性。
        -   **[國際化] 越南語翻譯優化 (PR #1017)**:
            -   **翻譯精簡**: 對關於頁面等區域的越南語翻譯進行了精簡與標點優化。
        -   **[國際化] 土耳其語托盤翻譯增強 (PR #1023)**:
            -   **功能優化**: 爲系統托盤菜單增加了完整的土耳其語翻譯支持，提升了土耳其語用戶的操作體驗。
            -   **[功能增強] 多語言支持與 I18n 設置 (PR #1029)**:
            -   **新增語言支持**: 增加了葡萄牙語、日語、越南語、土耳其語、俄語等多國語言的更完整支持。
            -   **I18n 設置面板**: 在設置頁面新增了語言選擇器，支持即時切換應用顯示語言。
        -   **[國際化] 韓語支持與界面優化 (New)**:
            -   **韓語集成**: 新增了完整的韓語 (`ko`) 翻譯支持，現在可以在設置中選擇韓語界面。
            -   **UI 交互升級**: 重構了頂部導航欄的語言切換器，由原來的單次點擊循環切換升級爲更直觀的下拉菜單，展示語言縮寫與全稱，提升了多語言環境下的操作體驗。
    *   **v3.3.49 (2026-01-22)**:
        -   **[核心修復] Thinking 後中斷與 0 Token 防禦 (Fix Thinking Interruption)**:
            -   **問題背景**: 針對 Gemini 等模型在輸出 Thinking 內容後流意外中斷，導致 Claude 客戶端收到 0 Token 響應並報錯死鎖的問題。
            -   **防禦機制**:
                - **狀態追蹤**: 實時監測流式響應中是否“只想未說”（已發送 Thinking 但未發送 Content）。
                - **自動兜底**: 當檢測到此類中斷時，系統會自動閉合 Thinking 塊，注入系統提示信息，並模擬正常的 Usage 數據，確保客戶端能優雅結束會話。
        -   **[核心修復] 移除 Flash Lite 模型以修復 429 錯誤 (Fix 429 Errors)**:
            -   **問題背景**: 今日監測發現 `gemini-2.5-flash-lite` 頻繁出現 429 錯誤，具體原因爲 **上游 Google 容器容量耗盡 (MODEL_CAPACITY_EXHAUSTED)**，而非通常的賬號配額不足。
            -   **緊急修復**: 將所有系統內部默認的 `gemini-2.5-flash-lite` 調用（如後臺標題生成、L3 摘要壓縮）及預設映射全部替換爲更穩定的 `gemini-2.5-flash`。
            -   **用戶提醒**: 如果您在“自定義映射”或“預設”中手動使用了 `gemini-2.5-flash-lite`，請務必修改爲其他模型，否則可能會持續遇到 429 錯誤。
        -   **[性能優化] 設置項即時生效 (Fix PR #949)**:
            -   **即時生效**: 修復了語言切換需要手動點擊保存的問題。現在修改語言設置會立即應用到整個 UI。
        -   **[代碼清理] 後端架構重構與優化 (PR #950)**:
            -   **架構精簡**: 深度重構了代理層的 Mapper 和 Handler 邏輯，移除了冗餘模塊（如 `openai/collector.rs`），顯著提升了代碼的可維護性。
            -   **穩定性增強**: 優化了 OpenAI 與 Claude 協議的轉換鏈路，統一了圖片配置解析邏輯，並加固了上下文管理器的健壯性。
        -   **[核心修復] 設置項同步策略更新**:
            -   **狀態同步**: 修正了主題切換的即時應用邏輯，並解決了 `App.tsx` 與 `Settings.tsx` 之間的狀態衝突，確保配置加載過程中的 UI 一致性。
        -   **[核心優化] 上下文壓縮與 Token 節省**:
            -   **由於 Claude CLI 在恢復歷史記錄時會發送大量上下文，現已將壓縮閾值改爲可配置並降低默認值。**
            -   **L3 摘要重置閾值由 90% 降至 70%，在 token 堆積過多前提前進行壓縮節省額度。**
            -   **前端 UI 增強：在實驗性設置中新增 L1/L2/L3 壓縮閾值滑塊，支持動態自定義。**
        -   **[功能增強] API 監控看板功能升級 (PR #951)**:
            -   **賬號篩選**: 新增按賬號篩選流量日誌的功能，支持在大流量環境下精準追蹤特定賬號的調用情況。
            -   **詳情深度增強**: 監控詳情頁現在可以完整顯示請求協議（OpenAI/Anthropic/Gemini）、使用賬號、映射後的物理模型等關鍵元數據。
            -   **UI 與國際化**: 優化了監控詳情的佈局，並補全了 8 種語言的相關翻譯。
        -   **[JSON Schema 優化] 遞歸收集 $defs 並完善回退處理 (PR #953)**:
            -   **遞歸收集**: 添加了 `collect_all_defs()` 以遞歸方式從所有模式層級收集 `$defs`/`definitions`，解決了嵌套定義丟失的問題。
            -   **引用平坦化**: 始終運行 `flatten_refs()` 以捕獲並處理孤立的 `$ref` 字段。
            -   **回退機制**: 爲未解析的 `$ref` 添加了回退邏輯，將其轉換爲帶有描述性提示的字符串類型。
            -   **穩定性增強**: 新增了針對嵌套定義和未解析引用的測試用例，確保 Schema 處理的健壯性。
        -   **[核心修復] 賬號索引保護 (Fix Issue #929)**:
            -   **安全加固**: 移除了加載失敗時的自動刪除邏輯，防止在升級或環境異常時意外丟失賬號索引，確保用戶數據安全。
        -   **[核心優化] 路由器與模型映射深度優化 (PR #954)**:
            -   **路由器確定性優先級**: 修復了路由器在處理多通配符模式時的不確定性問題，實現了基於模式長度和複雜度的確定性匹配優先級。

        -   **[穩定性增強] OAuth 回調與解析優化 (Fix #931, #850, #778)**:
            -   **魯棒解析**: 優化了本地回調服務器的 URL 解析邏輯，不再依賴單一分割符，提升了不同瀏覽器下的兼容性。
            -   **調試增強**: 增加了原始請求 (Raw Request) 記錄功能，當授權失敗時可直接在日誌中查看原始數據，方便定位網絡攔截問題。
        -   **[網絡優化] OAuth 通信質量提升 (Issue #948, #887)**:
            -   **延時保障**: 將授權請求超時時間延長至 60 秒，大幅提升了在代理環境下的 Token 交換成功率。
            -   **錯誤指引**: 針對 Google API 連接超時或重置的情況，新增了明確的中文代理設置建議，降低排查門檻。
        -   **[體驗優化] 上游代理配置校驗與提示增強 (Contributed by @zhiqianzheng)**:
            -   **配置校驗**: 當用戶啓用上游代理但未填寫代理地址時，保存操作將被阻止並顯示明確的錯誤提示，避免無效配置導致的連接失敗。
            -   **重啓提醒**: 成功保存代理配置後，系統會提示用戶需要重啓應用才能使配置生效，降低用戶排查成本。
            -   **多語言支持**: 新增簡體中文、繁體中文、英文、日語的相關翻譯。

    *   **v3.3.48 (2026-01-21)**:
        -   **[核心修復] Windows 控制檯閃爍問題 (Fix PR #933)**:
            -   **問題背景**: Windows 平臺在啓動或執行後臺命令時，偶爾會彈出短暫的 CMD 窗口，影響用戶體驗。
            -   **修復內容**: 在 `cloudflared` 進程創建邏輯中添加 `CREATE_NO_WINDOW` 標誌，確保所有後臺進程靜默運行。
            -   **影響範圍**: 解決了 Windows 用戶在啓動應用或 CLI 交互時的窗口閃爍問題。
    *   **v3.3.47 (2026-01-21)**:
        -   **[核心修復] 圖片生成 API 參數映射增強 (Fix Issue #911)**:
            -   **功能**: 支持從 OpenAI 參數 (`size`, `quality`) 解析配置，支持動態寬高比計算，`quality: hd` 自動映射爲 4K 分辨率。
            -   **影響**: 顯著提升 Images API 兼容性，OpenAI 與 Claude 協議均受支持。
        -   **[功能增強] Cloudflared 內網穿透支持 (PR #923)**:
            -   **核心功能**: 集成 `cloudflared` 隧道支持，允許用戶在無公網 IP 或處於複雜內網環境下，通過 Cloudflare 隧道一鍵發佈 API 服務。
            -   **易用性優化**: 前端新增 Cloudflared 配置界面，支持狀態監控、日誌查看及一鍵開關隧道。
            -   **國際化補全**: 補全了繁體中文、英文、日文、韓文、越南語、土耳其語、俄語等 8 國語言的 Cloudflared 相關翻譯。
        -   **[核心修復] 解決 Git 合併衝突導致的啓動失敗**:
            -   **修復內容**: 解決了 `src-tauri/src/proxy/handlers/claude.rs` 中因多進程並行合併產生的 `<<<<<<< HEAD` 衝突標記。
            -   **影響範圍**: 恢復了後端服務的編譯能力，修復了應用啓動即崩潰的問題。
        -   **[核心優化] 三層漸進式上下文壓縮 (3-Layer Progressive Context PCC)**:
            -   **背景**: 長對話場景下頻繁觸發 "Prompt is too long" 錯誤，手動 `/compact` 操作繁瑣，且現有壓縮策略會破壞 LLM 的 KV Cache，導致成本飆升
            -   **解決方案 - 多層漸進式壓縮策略**:
                - **Layer 1 (60% 壓力)**: 工具消息智能裁剪
                    - 刪除舊的工具調用/結果消息，保留最近 5 輪交互
                    - **完全不破壞 KV Cache**（只刪除消息，不修改內容）
                    - 壓縮率：60-90%
                - **Layer 2 (75% 壓力)**: Thinking 內容壓縮 + 簽名保留
                    - 壓縮 `assistant` 消息中的 Thinking 塊文本內容（替換爲 "..."）
                    - **完整保留 `signature` 字段**，解決 Issue #902（簽名丟失導致 400 錯誤）
                    - 保護最近 4 條消息不被壓縮
                    - 壓縮率：70-95%
                - **Layer 3 (90% 壓力)**: Fork 會話 + XML 摘要
                    - 使用 `gemini-2.5-flash-lite` 生成 8 節 XML 結構化摘要（成本極低）
                    - 提取並保留最後一個有效 Thinking 簽名
                    - 創建新的消息序列：`[User: XML摘要] + [Assistant: 確認] + [用戶最新消息]`
                    - **完全不破壞 Prompt Cache**（前綴穩定，只追加）
                    - 壓縮率：86-97%
            -   **技術實現**:
                - **新增模塊**: `context_manager.rs` 中實現 Token 估算、工具裁剪、Thinking 壓縮、簽名提取等核心功能
                - **輔助函數**: `call_gemini_sync()` - 可複用的同步上游調用函數
                - **XML 摘要模板**: 8 節結構化摘要（目標、技術棧、文件狀態、代碼變更、調試歷史、計劃、偏好、簽名）
                - **漸進式觸發**: 按壓力等級自動觸發，每次壓縮後重新估算 Token 用量
            -   **成本優化**:
                - Layer 1: 完全無成本（不破壞緩存）
                - Layer 2: 低成本（僅破壞部分緩存）
                - Layer 3: 極低成本（摘要生成使用 flash-lite，新會話完全緩存友好）
                - **綜合節省**: 86-97% Token 成本，同時保持簽名鏈完整性
            -   **用戶體驗**:
                - 自動化：無需手動 `/compact`，系統自動處理
                - 透明化：詳細日誌記錄每層壓縮的觸發和效果
                - 容錯性：Layer 3 失敗時返回友好錯誤提示
            -   **影響範圍**: 解決長對話場景下的上下文管理問題,顯著降低 API 成本,確保工具調用鏈完整性
        -   **[核心優化] 上下文估算與縮放算法增強 (PR #925)**:
            -   **背景**: 在 Claude Code 等長對話場景下,固定的 Token 估算算法（3.5 字符/token）在中英文混排時誤差極大,導致三層壓縮邏輯無法及時觸發,最終仍會報 "Prompt is too long" 錯誤
            -   **解決方案 - 動態校準 + 多語言感知**:
                - **多語言感知估算**:
                    - **ASCII/英文**: 約爲 4 字符/Token（針對代碼和英文文檔優化）
                    - **Unicode/CJK (中日韓)**: 約爲 1.5 字符/Token（針對 Gemini/Claude 分詞特點）
                    - **安全餘量**: 在計算結果基礎上額外增加 15% 的安全冗餘
                - **動態校準器 (`estimation_calibrator.rs`)**:
                    - **自學習機制**: 記錄每次請求的"估算 Token 數"與 Google API 返回的"實際 Token 數"
                    - **校準因子**: 使用指數移動平均 (EMA, 60% 舊比例 + 40% 新比例) 維護校準係數
                    - **保守初始化**: 初始校準係數爲 2.0,確保系統運行初期極其保守地觸發壓縮
                    - **自動收斂**: 根據實際數據自動修正,使估算值越來越接近真實值
                - **整合三層壓縮框架**:
                    - 在所有估算環節（初始估算、Layer 1/2/3 後重新估算）使用校準後的 Token 數
                    - 每層壓縮後記錄詳細的校準因子日誌,便於調試和監控
            -   **技術實現**:
                - **新增模塊**: `estimation_calibrator.rs` - 全局單例校準器,線程安全
                - **修改文件**: `claude.rs`, `streaming.rs`, `context_manager.rs`
                - **校準數據流**: 流式響應收集器 → 提取真實 Token 數 → 更新校準器 → 下次請求使用新系數
            -   **用戶體驗**:
                - **透明化**: 日誌中顯示原始估算值、校準後估算值、校準因子,便於理解系統行爲
                - **自適應**: 系統會根據用戶的實際使用模式（中英文比例、代碼量等）自動調整
                - **精準觸發**: 壓縮邏輯基於更準確的估算值,大幅降低"漏判"和"誤判"概率
            -   **影響範圍**: 顯著提升上下文管理的精準度,解決 Issue #902 和 #867 中反饋的自動壓縮失效問題,確保長對話穩定性
        -   **[關鍵修復] Thinking 簽名恢復邏輯優化**:
            -   **背景**: 在重試場景下,簽名檢查邏輯未檢查 Session Cache,導致錯誤禁用 Thinking 模式,產生 0 token 請求和響應失敗
            -   **問題表現**:
                - 重試時顯示 "No valid signature found for function calls. Disabling thinking"
                - 流量日誌顯示 `I: 0, O: 0` (實際請求成功但 Token 未記錄)
                - 客戶端可能無法接收到響應內容
            -   **修復內容**:
                - **擴展簽名檢查範圍**: `has_valid_signature_for_function_calls()` 現在檢查 Session Cache
                - **檢查優先級**: Global Store → **Session Cache (新增)** → Message History
                - **詳細日誌**: 添加簽名來源追蹤日誌,便於調試
            -   **技術實現**:
                - 修改 `request.rs` 中的簽名驗證邏輯
                - 新增 `session_id` 參數傳遞到簽名檢查函數
                - 添加 `[Signature-Check]` 系列日誌用於追蹤簽名恢復過程
            -   **影響**: 解決重試場景下的 Thinking 模式降級問題,確保 Token 統計準確性,提升長會話穩定性
        -   **[核心修復] 通用參數對齊引擎 (Universal Parameter Alignment Engine)**:
            -   **背景**: 解決 Gemini API 在調用工具（Tool Use）時因參數類型不匹配產生的 `400 Bad Request` 錯誤。
            -   **修復內容**:
                - **實現參數對齊引擎**: 在 `json_schema.rs` 中實現 `fix_tool_call_args`，基於 JSON Schema 自動將字符串類型的數字/布爾值轉換爲目標類型，並處理非法字段。
                - **多協議重構**: 同步重構了 OpenAI 和 Claude 協議層，移除了硬編碼的工具參數修正邏輯，改用統一的對齊引擎。
            -   **解決問題**: 修復了 `local_shell_call`、`apply_patch` 等工具在多級反代或特定客戶端下參數被錯誤格式化爲字符串導致的異常。
            -   **影響**: 顯著提升了工具調用的穩定性，減少了上游 API 的 400 錯誤。
        -   **[功能增強] 畫圖模型配額保護支持 (Fix Issue #912)**:
            -   **問題背景**: 用戶反饋畫圖模型（G3 Image）沒有配額保護功能，導致配額耗盡的賬號仍被用於畫圖請求
            -   **修復內容**:
                - **後端配置**: 在 `config.rs` 的 `default_monitored_models()` 中添加 `gemini-3-pro-image`，與智能預熱和配額關注列表保持一致
                - **前端 UI**: 在 `QuotaProtection.tsx` 中添加畫圖模型選項，調整佈局爲一行4個模型（與智能預熱保持一致）
            -   **影響範圍**: 
                - ✅ 向後兼容：已有配置不受影響，新用戶或重置配置後會自動包含畫圖模型
                - ✅ 完整保護：現在所有4個核心模型（Gemini 3 Flash、Gemini 3 Pro High、Claude 4.5 Sonnet、Gemini 3 Pro Image）都受配額保護監控
                - ✅ 自動觸發：當畫圖模型配額低於閾值時，賬號會自動加入保護列表，避免繼續消耗
        -   **[傳輸層優化] 流式響應防緩衝優化 (Streaming Response Anti-Buffering)**:
            -   **背景**: 在 Nginx 等反向代理後部署時，流式響應可能被代理緩衝，導致客戶端延遲增加
            -   **修復內容**:
                - **添加 X-Accel-Buffering Header**: 在所有流式響應中注入 `X-Accel-Buffering: no` 頭部
                - **多協議覆蓋**: Claude (`/v1/messages`)、OpenAI (`/v1/chat/completions`) 和 Gemini 原生協議全部支持
            -   **技術細節**:
                - 修改文件: `claude.rs:L877`, `openai.rs:L314`, `gemini.rs:L240`
                - 該 Header 告訴 Nginx 等反向代理不要緩衝流式響應，直接透傳給客戶端
            -   **影響**: 顯著降低反向代理場景下的流式響應延遲，提升用戶體驗
        -   **[錯誤恢復增強] 多協議簽名錯誤自愈提示詞 (Multi-Protocol Signature Error Recovery)**:
            -   **背景**: 當 Thinking 模式下出現簽名錯誤時，僅剔除簽名可能導致模型生成空響應或簡單的 "OK"
            -   **修復內容**:
                - **Claude 協議增強**: 在現有簽名錯誤重試邏輯中追加修復提示詞，引導模型重新生成完整響應
                - **OpenAI 協議實現**: 新增 400 簽名錯誤檢測和修復提示詞注入邏輯
                - **Gemini 協議實現**: 新增 400 簽名錯誤檢測和修復提示詞注入邏輯
            -   **修復提示詞**:
                ```
                [System Recovery] Your previous output contained an invalid signature. 
                Please regenerate the response without the corrupted signature block.
                ```
            -   **技術細節**:
                - Claude: `claude.rs:L1012-1030` - 增強現有邏輯，支持 String 和 Array 消息格式
                - OpenAI: `openai.rs:L391-427` - 完整實現，使用 `OpenAIContentBlock::Text` 類型
                - Gemini: `gemini.rs:L17, L299-329` - 修改函數簽名支持可變 body，注入修復提示詞
            -   **影響**: 
                - ✅ 提升錯誤恢復成功率：模型收到明確指令，避免生成無意義響應
                - ✅ 多協議一致性：所有 3 個協議具有相同的錯誤恢復能力
                - ✅ 用戶體驗改善：減少因簽名錯誤導致的對話中斷
    *   **v3.3.46 (2026-01-20)**:
        -   **[功能增強] Token 使用統計 (Token Stats) 深度優化與國際化標準化 (PR #892)**:
            -   **UI/UX 統一**: 實現了自定義 Tooltip 組件，統一了面積圖、柱狀圖和餅圖的懸浮提示樣式，增強了深色模式下的對比度與可讀性。
            -   **視覺細節磨砂**: 優化了圖表光標和網格線，移除冗餘的 hover 高亮，使圖表界面更加清爽專業。
            -   **自適應佈局**: 改進了圖表容器的 Flex 佈局，確保在不同窗口尺寸下均能填充滿垂直空間，消除了圖表下方的留白。
            -   **分賬號趨勢統計**: 新增了“按賬號查看”模式，支持通過餅圖和趨勢圖直觀分析各賬號的 Token 消耗佔比與活躍度。
            -   **國際化 (i18n) 標準化**: 解決了 `ja.json`、`zh-TW.json`、`vi.json`、`ru.json`、`tr.json` 等多國語言文件中的鍵值重複警告。補全了 `account_trend`、`by_model` 等缺失翻譯，確保 8 種語言下的 UI 展現高度一致。
        -   **[核心修復] 移除 [DONE] 停止序列以防止輸出截斷 (PR #889)**:
            -   **問題背景**: `[DONE]` 是 SSE (Server-Sent Events) 協議的標準結束標記,在代碼和文檔中經常出現。將其作爲 `stopSequence` 會導致模型在解釋 SSE 相關內容時輸出被意外截斷。
            -   **修復內容**: 從 Gemini 請求的 `stopSequences` 數組中移除了 `"[DONE]"` 標記。
            -   **技術說明**:
                - Gemini 流的真正結束由 `finishReason` 字段控制,無需依賴 `stopSequence`
                - SSE 層面的 `"data: [DONE]"` 已在 `mod.rs` 中單獨處理
            -   **影響範圍**: 解決了模型在生成包含 SSE 協議說明、代碼示例等內容時被提前終止的問題 (Issue #888)。
        -   **[部署優化] Docker 鏡像構建雙模適配 (Default/China Mode)**:
            -   **雙模架構**: 引入 `ARG USE_CHINA_MIRROR` 構建參數。默認模式保持原汁原味的 Debian 官方源（適合海外/雲構建）；開啓後自動切換爲清華大學 (TUNA) 鏡像源（適合國內環境）。
            -   **靈活性大幅提升**: 解決了硬編碼國內源導致海外構建緩慢的問題，同時保留了國內用戶的加速體驗。
        -   **[穩定性修復] VNC 與容器啓動邏輯加固 (PR #881)**:
            -   **殭屍進程清理**: 優化了 `start.sh` 中的 cleanup 邏輯，改用 `pkill` 精準查殺 Xtigervnc 和 websockify 進程，並清理 `/tmp/.X11-unix` 鎖文件，解決了重啓後 VNC 無法連接的各種邊緣情況。
            -   **健康檢查升級**: 將 Healthcheck 檢查項擴展到 websockify 和主程序，確保容器狀態更真實地反映服務可用性。
            -   **重大修復**: 修復了 OpenAI 協議請求返回 404 的問題，並解決了 Codex (`/v1/responses`) 接收復雜對象數組 `input` 或 `apply_patch` 等自定義工具（缺失 Schema）時導致上游返回 400 (`INVALID_ARGUMENT`) 的兼容性缺陷。
            -   **思維模型優化**: 解決了 Claude 3.7 Thinking 模型在歷史消息缺失思維鏈時強制報錯的問題，實現了智能協議降級與佔位塊注入。
            -   **協議補全**: 補全了 OpenAI Legacy 接口的 Token 統計響應與 Header 注入，支持 `input_text` 類型內容塊，並將 `developer` 角色適配爲系統指令。
            -   **requestId 統一**: 統一所有 OpenAI 路徑下的 `requestId` 前綴爲 `agent-`，解決部分客戶端的 ID 識別問題。
        -   **[核心修復] JSON Schema 數組遞歸清理修復 (解決 Gemini API 400 錯誤)**:
            -   **問題背景**: Gemini API 不支持 `propertyNames`、`const` 等 JSON Schema 字段。雖然已有白名單過濾邏輯，但由於 `clean_json_schema_recursive` 函數缺少對 `Value::Array` 類型的遞歸處理，導致嵌套在 `anyOf`、`oneOf` 或 `items` 數組內部的非法字段無法被清除，觸發 `Invalid JSON payload received. Unknown name "propertyNames"/"const"` 錯誤。
            -   **修復內容**:
                - **增加 anyOf/oneOf 合併前的遞歸清洗**: 在合併 `anyOf`/`oneOf` 分支之前，先遞歸清洗每個分支內部的內容，確保合併的分支已被清理，防止非法字段在合併過程中逃逸。
                - **增加通用數組遞歸處理分支**: 爲 `match` 語句增加 `Value::Array` 分支，確保所有數組類型的值（包括 `items`、`enum` 等）都會被遞歸清理，覆蓋所有可能包含 Schema 定義的數組字段。
            -   **測試驗證**: 新增 3 個測試用例驗證修復效果，所有 14 個測試全部通過，無迴歸。
            -   **影響範圍**: 解決了複雜工具定義（如 MCP 工具）中嵌套數組結構導致的 400 錯誤，確保 Gemini API 調用 100% 兼容。
    *   **v3.3.45 (2026-01-19)**:
        - **[核心功能] 解決 Claude/Gemini SSE 中斷與 0-token 響應問題 (Issue #859)**:
            - **增強型預讀 (Peek) 邏輯**: 在向客戶端發送 200 OK 響應前，代理現在會循環預讀並跳過所有心跳包（SSE ping）及空數據塊，確認收到有效業務內容後再建立連接。
            - **智能重試觸發**: 若在預讀階段檢測到空響應、超時（60s）或流異常中斷，系統將自動觸發賬號輪換和重試機制，解決了長延遲模型下的靜默失敗。
            - **協議一致性增強**: 爲 Gemini 協議補齊了缺失的預讀邏輯；同時將 Claude 心跳間隔優化爲 30s，減少了生成長文本時的連接干擾。
        - **[核心功能] 固定賬號模式集成 (PR #842)**:
            - **後端增強**: 在代理核心中引入了 `preferred_account_id` 支持，允許通過 API 或 UI 強制鎖定特定賬號進行請求調度。
            - **UI 交互更新**: 在 API 反代頁面新增“固定賬號”切換與賬號選擇器，支持實時鎖定當前會話的出口賬號。
            - **調度優化**: 在“固定賬號模式”下優先級高於傳統輪詢，確保特定業務場景下的會話連續性。
        - **[國際化] 全語言翻譯補全與清理**:
            - **8 語言覆蓋**: 補全了中、英、繁中、日、土、越、葡、俄等 8 種語言中關於“固定賬號模式”的所有 i18n 翻譯項。
            - **冗餘清理**: 修復了 `ja.json` 和 `vi.json` 中由於歷史 PR 累積導致的重複鍵（Duplicate Keys）警告，提升了翻譯規範性。
            - **標點同步**: 統一清除了各語言翻譯中誤用的全角標點，確保 UI 展示的一致性。
        - **[核心功能] 客戶端熱更新與 Token 統計系統 (PR #846 by @lengjingxu)**:
            - **熱更新 (Native Updater)**: 集成 Tauri v2 原生更新插件，支持自動檢測、下載、安裝及重啓，實現客戶端無感升級。
            - **Token 消費可視化**: 新增基於 SQLite 實現的 Token 統計持久化模塊，支持按小時/日/周維度查看總消耗及各賬號佔比。
            - **UI/UX 增強**: 優化了圖表懸浮提示 (Tooltip) 在深色模式下的對比度，隱藏了冗餘的 hover 高亮；補全了 8 語言完整翻譯並修復了硬編碼圖例。
            - **集成修復**: 在本地合併期間修復了 PR 原始代碼中缺失插件配置導致的啓動崩潰故障。
        - **[系統加速] 啓用清華大學 (TUNA) 鏡像源**: 優化了 Dockerfile 構建流程，大幅提升國內環境下的插件安裝速度。
        - **[部署優化] 官方 Docker 與 noVNC 支持 (PR #851)**:
            - **全功能容器化**: 爲 headless 環境提供完整的 Docker 部署方案，內置 Openbox 桌面環境。
            - **Web VNC 集成**: 集成 noVNC，支持通過瀏覽器直接訪問圖形界面進行 OAuth 授權（內置 Firefox ESR）。
            - **自愈啓動流**: 優化了 `start.sh` 啓動邏輯，支持自動清理 X11 鎖文件及服務崩潰自動退出，提升生產環境穩定性。
            - **多語言適配**: 內置 CJK 字體，確保 Docker 環境下中文字符正常顯示。
            - **資源限制優化**: 統一設置 `shm_size: 2gb`，解決容器內瀏覽器及圖形界面崩潰問題。
        - **[核心功能] 修復賬號切換時的設備指紋同步問題**:
            - **路徑探測改進**: 優化了 `storage.json` 的探測時機，確保在進程關閉前準確獲取路徑，兼容自定義數據目錄。
            - **自動隔離生成**: 針對未綁定指紋的賬號，在切換時會自動生成並綁定唯一的設備標識，實現賬號間的指紋隔離。
        - **[UI 修復] 修復賬號管理頁條數顯示不準確問題 (Issue #754)**:
            - **邏輯修正**: 強制分頁條數默認最低爲 10 條，解決了小窗口下自動變爲 5 條或 9 條的不直覺體驗。
            - **持久化增強**: 實現了分頁大小的 `localStorage` 持久化，用戶手動選擇的條數將永久鎖定並覆蓋自動模式。
            - **UI 一致性**: 確保右下角分頁選項與列表實際展示條數始終保持一致。
    *   **v3.3.44 (2026-01-19)**:
        - **[核心穩定性] 動態思維剝離 (Dynamic Thinking Stripping) - 解決 Prompt 過長與簽名錯誤**:
            - **問題背景**: 在 Deep Thinking 模式下,長對話會導致兩類致命錯誤:
                - `Prompt is too long`: 歷史 Thinking Block 累積導致 Token 超限
                - `Invalid signature`: 代理重啓後內存簽名緩存丟失,舊簽名被 Google 拒收
            - **解決方案 - Context Purification (上下文淨化)**:
                - **新增 `ContextManager` 模塊**: 實現 Token 估算與歷史清洗邏輯
                - **分級清洗策略**:
                    - `Soft` (60%+ 壓力): 保留最近 2 輪 Thinking,剝離更早歷史
                    - `Aggressive` (90%+ 壓力): 移除所有歷史 Thinking Block
                - **差異化限額**: Flash 模型 (1M) 與 Pro 模型 (2M) 採用不同觸發閾值
                - **簽名同步清除**: 清洗 Thinking 時自動移除 `thought_signature`,避免簽名校驗失敗
            - **透明度增強**: 響應頭新增 `X-Context-Purified: true` 標識,便於調試
            - **性能優化**: 基於字符數的輕量級 Token 估算,對請求延遲影響 \u003c 5ms
            - **影響範圍**: 解決 Deep Thinking 模式下的兩大頑疾,釋放 40%-60% Context 空間,確保長對話穩定性
    *   **v3.3.43 (2026-01-18)**:
        - **[國際化] 設備指紋對話框全量本地化 (PR #825, 感謝 @IamAshrafee)**:
            - 解決了設備指紋（Device Fingerprint）對話框中殘留的硬編碼中文字符串問題。
            - 補全了英、繁、日等 8 種語言的翻譯骨架，提升全球化體驗。
        - **[日語優化] 日語翻譯補全與術語修正 (PR #822, 感謝 @Koshikai)**:
            - 補全了 50 多個缺失的翻譯鍵，覆蓋配額保護、HTTP API、更新檢查等核心設置。
            - 優化了技術術語，使日語表達更自然（例如：`pro_low` 譯爲“低消費”）。
        - **[翻譯修復] 越南語拼寫錯誤修正 (PR #798, 感謝 @vietnhatthai)**:
            - 修復了越南語設置中 `refresh_msg` 的拼寫錯誤（`hiện đài` -> `hiện tại`）。
        - **[兼容性增強] 新增 Google API Key 原生支持 (PR #831)**:
            - **支持 `x-goog-api-key` 請求頭**:
                - 認證中間件現在支持識別 `x-goog-api-key` 頭部。
                - 提高了與 Google 官方 SDK 及第三方 Google 風格客戶端的兼容性，無需再手動修改 Header 爲 `x-api-key`。
    *   **v3.3.42 (2026-01-18)**:
        - **[流量日誌增強] 協議自動識別與流式響應整合 (PR #814)**:
            - **協議標籤分類**: 流量日誌列表現在可以根據 URI 自動識別並標註協議類型（OpenAI 綠色、Anthropic 橙色、Gemini 藍色），使請求來源一目瞭然。
            - **流式數據全整合**: 解決了流式響應在日誌中僅顯示 `[Stream Data]` 的問題。現在會自動攔截並聚合流式數據包，將分散的 `delta` 片段還原爲完整的回覆內容和“思考”過程，大幅提升調試效率。
            - **多語言適配**: 補全了流量日誌相關功能在 8 種語言環境下的 i18n 翻譯。
        - **[重大修復] Gemini JSON Schema 清洗策略深度重構 (Issue #815)**:
            - **解決屬性丟失問題**: 實現了“最佳分支合併”邏輯。在處理工具定義的 `anyOf`/`oneOf` 結構時，會自動識別並提取內容最豐富的分支屬性向上合併，解決了模型報錯 `malformed function call` 的頑疾。
            - **穩健的白名單機制**: 採用針對 Gemini API 的嚴格白名單過濾策略，剔除不支持的校驗字段，確保 API 調用 100% 兼容（從根本上杜絕 400 錯誤）。
            - **約束信息遷移 (Description Hints)**: 在移除 `minLength`, `pattern`, `format` 等字段前，自動將其轉爲文字描述追加到 `description` 中，確保模型依然能感知參數約束。
            - **Schema 上下文檢測鎖**: 新增安全檢查邏輯，確保清洗器僅在處理真正的 Schema 時執行。通過“精準鎖”保護了 `request.rs` 中的工具調用結構，確保歷史修復邏輯（如布爾值轉換、Shell 數組轉換）在重構後依然穩如磐石。
    *   **v3.3.41 (2026-01-18)**:
        - **Claude 協議核心兼容性修復 (Issue #813)**:
            - **連續 User 消息合併**: 實現了 `merge_consecutive_messages` 邏輯，在請求進入 Proxy 時自動合併具有相同角色的連續消息流。解決了因 Spec/Plan 模式切換導致的角色交替違規產生的 400 Bad Request 錯誤。
            - **EnterPlanMode 協議對齊**: 針對 Claude Code 的 `EnterPlanMode` 工具調用，強制清空冗餘參數，確保完全符合官方協議，解決了激活 Plan Mode 時的指令集校驗失敗問題。
        - **代理魯棒性增強**:
            - 增強了工具調用鏈的自愈能力。當模型因幻覺產生錯誤路徑嘗試時，Proxy 現能提供標準的錯誤反饋引導模型轉向正確路徑。
    *   **v3.3.40 (2026-01-18)**:
        - **API 400 錯誤深度修復 (Grep/Thinking 穩定性改進)**:
            - **修復流式塊順序違規**: 解決了 "Found 'text' instead of 'thinking'" 400 錯誤。修正了 `streaming.rs` 中在文字塊後非法追加思維塊的邏輯，改由緩存機制實現靜默同步。
            - **思維簽名自愈增強**: 在 `claude.rs` 中擴展了 400 錯誤捕獲關鍵詞，覆蓋了簽名失效、順序違規和協議不匹配場景。一旦觸發，代理會自動執行消息降級並快速重試，實現用戶無感知的異常自愈。
            - **搜索工具參數深度對齊**: 修正了 `Grep` 和 `Glob` 工具的參數映射邏輯，將 `query` 準確映射爲 `path` (Claude Code Schema)，並支持默認注入執行路徑 `.`。
            - **工具名重映射策略優化**: 改進了重命名邏輯，僅針對 `search` 等模型幻覺進行修正，避免破壞原始工具調用簽名。
            - **簽名缺失自動補完**: 針對 LS、Bash、TodoWrite 等工具調用缺失 `thought_signature` 的情況，自動注入通用校驗佔位符，確保協議鏈路暢通。
        - **架構健壯性優化**:
            - 增強了全局遞歸清理函數 `clean_cache_control_from_messages`，確保 `cache_control` 不會干擾 Vertex AI/Anthropic 嚴格模式。
            - 完善了錯誤日誌系統，建立了詳細的場景對照表並記錄於 [docs/client_test_examples.md](docs/client_test_examples.md)。
    *   **v3.3.39 (2026-01-17)**:
        - **代理深度優化 (Gemini 穩定性增強)**：
            - **Schema 淨化器升級**：支持 `allOf` 合併、智能聯合類型選擇、Nullable 自動過濾及空對象參數補全，解決複雜工具定義導致的 400 錯誤。
            - **搜索工具自愈**：實現 `Search` 到 `grep` 的自動重映射，並引入 **Glob-to-Include 遷移**（自動將 `**/*.rs` 等 Glob 模式移至包含參數），解決 Claude Code `Error searching files` 報錯。
            - **參數別名補全**：統一 `search_code_definitions` 等相關工具的參數映射邏輯，並強制執行布爾值類型轉換。
            - **Shell 調用加固**：強制 `local_shell_call` 的 `command` 參數返回數組，增強與 Google API 的兼容性。
            - **動態 Token 約束**：自動根據 `thinking_budget` 調整 `maxOutputTokens`，確保滿足 API 強約束；精簡停止序列 (Stop Sequences) 以提升流式輸出質量。
        - **Thinking 模式穩定性大幅提升**：
            - 引入跨模型家族簽名校驗，自動識別並降級不兼容的思維鏈簽名，防止 400 Bad Request 錯誤。
            - 增強“會話自愈 (Session Healing)”邏輯，支持自動補全被中斷的工具循環，確保滿足 Google/Vertex AI 的嚴苛結構要求。
        - **高可用性增強**：
            - 優化自動端點降級 (Endpoint Fallback) 邏輯，在 429 或 5xx 錯誤時更平滑地切換至備用 API 端點。
        - **修復 macOS "Too many open files" 錯誤 (Issue #784)**：
            - 引入全局共享 HTTP 客戶端連接池，大幅減少 Socket 句柄佔用。
            - 針對 macOS 系統自動提升文件描述符限制 (RLIMIT_NOFILE) 至 4096，增強高併發穩定性。
    *   **v3.3.38 (2026-01-17)**:
        - **CLI 同步增強與探測修復 (Fix CLI-Sync Detection)**:
            - **探測路徑擴展**: 優化了二進制檢測邏輯。新增對 `~/.local/bin` (curl 安裝常用路徑)、`~/.npm-global/bin` 以及 `~/bin` 的掃描。
            - **nvm 多版本支持**: 引入對 `nvm` 目錄的深度掃描，支持自動識別不同 Node.js 版本下安裝的 CLI 工具，解決 M1 芯片用戶手動安裝檢測不到的問題。
            - **原子化文件操作**: 採用臨時文件寫入 + 原子替換機制，確保同步過程中斷不會損壞原始配置文件。
        - **Thinking Signature 深度修復與會話自愈 (Fix Issue #752)**:
            - **魯棒重試邏輯**: 修正了重試計次邏輯，確保單賬號用戶在遇到簽名錯誤時也能觸發內部重試，提高了自動修復的觸發率。
            - **主動簽名剝離**: 引入 `is_retry`狀態，在重試請求中強制剝離所有歷史簽名。配合嚴苛的模型家族校驗（Gemini 1.5/2.0 不再混用簽名），杜絕了無效簽名導致的 400 錯誤。
            - **會話自愈 (Session Healing)**: 針對剝離簽名後可能出現的“裸工具結果”結構錯誤，實現了智能消息注入機制，通過合成上下文滿足 Vertex AI 的結構校驗限制。
        - **配額關注列表 (Fix PR #783)**:
            - **自定義顯示**: 在「設置 -> 賬號」中新增模型配額關注列表，支持用戶自定義主表格顯示的特定模型配額，未選中模型僅在詳情彈窗中展示。
            - **佈局優化**: 針對該板塊實現了響應式 4 列網格佈局，並在 UI 風格上與“額度保護”保持一致。
        - **中轉穩定性增強**: 增強了對 529 Overloaded 等上游過載錯誤的識別與退避重試，提升了極端負載下的任務成功率。
    *   **v3.3.37 (2026-01-17)**:
        - **後端兼容性修復 (Fix PR #772)**:
            - **向後兼容性增強**: 爲 `StickySessionConfig` 添加了 `#[serde(default)]` 屬性，確保舊版本的配置文件（缺少粘性會話字段）能夠被正確加載，避免了反序列化錯誤。
        - **用戶體驗優化 (Fix PR #772)**:
            - **配置加載體驗升級**: 在 `ApiProxy.tsx` 中引入了獨立的加載狀態和錯誤處理機制。現在，在獲取配置時用戶會看到加載動畫，如果加載失敗，系統將展示明確的錯誤信息並提供重試按鈕，取代了之前的空白或錯誤狀態。
        - **macOS Monterey 沙盒權限修復 (Fix Issue #468)**:
            - **問題根源**: 在 macOS Monterey (12.x) 等舊版本系統上，應用沙盒策略阻止了讀取全局偏好設置 (`kCFPreferencesAnyApplication`)，導致無法正確檢測默認瀏覽器，進而攔截了 OAuth 跳轉。
            - **修復內容**: 在 `Entitlements.plist` 中添加了 `com.apple.security.temporary-exception.shared-preference.read-only` 權限例外，顯式允許讀取全局配置。
    *   **v3.3.36 (2026-01-17)**:
        - **Claude 協議核心穩定性修復**:
            - **修復 "回覆 OK" 死循環 (History Poisoning Fix)**:
                - **問題根源**: 修復了 `is_warmup_request` 檢測邏輯中的嚴重缺陷。舊邏輯會掃描最近 10 條歷史消息，一旦歷史記錄中包含任何一條 "Warmup" 消息（無論是用戶發送還是後臺心跳殘留），系統就會誤判所有後續的用戶輸入（如 "continue"）爲 Warmup 請求並強制回覆 "OK"。
                - **修復內容**: 將檢測範圍限制爲僅檢查**最新**的一條消息。現在只有當前請求確實是 Warmup 心跳時纔會被攔截，解決了用戶在多輪對話中被 "OK" 卡死的問題。
                - **影響範圍**: 極大提升了 Claude Code CLI 及 Cherry Studio 等客戶端在長時間會話下的可用性。
            - **修復 Cache Control 注入 (Fix Issue #744)**:
                - **問題根源**: Claude 客戶端在 Thinking 塊中注入了非標準的 `cache_control: {"type": "ephemeral"}` 字段，導致 Google API 返回 `Extra inputs are not permitted` 400 錯誤。
                - **修復內容**: 實現了全局遞歸清理函數 `clean_cache_control_from_messages`，並將其集成到 Anthropic (z.ai) 轉發路徑中，確保在發送給上游 API 前移除所有 `cache_control` 字段。
            - **簽名錯誤防禦體系全面驗證**:
                - **隱式修復 (Implicit Fixes)**: 經過深度代碼審計，確認此前報告的一系列簽名相關 Issue (#755, #654, #653, #639, #617) 已被 v3.3.35 的**嚴格簽名驗證**、**自動降級**及**Base64 智能解碼**機制所覆蓋和修復。現在的系統對缺失、損壞或編碼錯誤的簽名具有極高的容錯性。
        - **智能預熱邏輯修復 (Fix Issue #760)**:
            - **問題根源**: 修復了自動預熱調度器中的一段遺留代碼，該代碼錯誤地將 `gemini-2.5-flash` 的配額狀態強制映射給 `gemini-3-flash`。
            - **現象**: 這會導致當 `gemini-2.5-flash` 仍有額度（如 100%）但 `gemini-3-flash` 已耗盡（0%）時，系統誤判 `gemini-3-flash` 也爲滿額並觸發預熱，造成“無額度卻預熱”的幽靈請求。
            - **修復內容**: 移除了所有硬編碼的 `2.5 -> 3` 映射邏輯。現在的預熱調度器嚴格檢查每個模型自身的配額百分比，只有當該模型實測爲 100% 時纔會觸發預熱。
        - **移除 Gemini 2.5 Pro 模型 (Fix Issue #766)**:
            - **原因**: 鑑於 `gemini-2.5-pro` 模型的可靠性問題，已將其從支持列表中移除。
            - **遷移**: 所有 `gpt-4` 系列別名（如 `gpt-4`, `gpt-4o`）已重新映射至 `gemini-2.5-flash`，確保服務連續性。
            - **影響**: 之前通過別名使用 `gemini-2.5-pro` 的用戶將自動路由至 `gemini-2.5-flash`。前端不再顯示該模型。
        - **CLI 同步安全與備份增強 (Fix Issue #756 & #765)**:
            - **智能備份與還原**: 引入了自動備份機制。在執行同步覆蓋前，系統會自動將用戶現有的配置文件備份爲 `.antigravity.bak`。“恢復”功能現已升級，能智能檢測備份文件，並優先提供“恢復原有配置”選項，而非單一的重置默認。
            - **操作二次確認**: 爲“立即同步配置”操作增加了二次確認彈窗，有效防止誤觸導致本地個性化配置（如登錄態）丟失。
            - **CLI 檢測增強**: 優化了 macOS 平臺下的 CLI（如 Claude Code）檢測邏輯。即使二進制文件不在系統 `PATH` 中，只要存在於標準安裝路徑，也能被正確識別並調用。
        - **Windows 控制檯閃爍修復 (PR #769, 感謝 @i-smile)**:
            - **無窗口運行**: 修復了在 Windows 平臺上執行 CLI 同步命令（如 `where` 檢測）時會短暫彈出控制檯窗口的問題。通過添加 `CREATE_NO_WINDOW` 標誌，現在所有後臺檢測命令都將靜默執行。
        - **Auth UI 狀態顯示修復 (PR #769, 感謝 @i-smile)**:
            - **狀態準確性**: 修正了 API 反代頁面中認證狀態的顯示邏輯。現在當 `auth_mode` 爲 `off` 時，UI 會正確顯示“Disabled”狀態，而不是一直顯示“Enabled”。
    *   **v3.3.35 (2026-01-16)**:
        - **CLI 同步功能重大增強 (CLI Sync Enhancements)**:
            - **多配置文件支持**: 現已支持同步每個 CLI 的多個配置文件，確保環境配置更完整。涵蓋 Claude Code (`settings.json`, `.claude.json`)、Codex (`auth.json`, `config.toml`) 及 Gemini CLI (`.env`, `settings.json`, `config.json`)。
            - **Claude 免登錄特權**: 同步時會自動在 `~/.claude.json` 中注入 `"hasCompletedOnboarding": true`，幫助新用戶直接跳過 Claude CLI 的初始登錄/引導步驟。
            - **多文件查閱體驗**: 配置查看詳情頁升級爲“標籤頁”模式，支持在一個彈窗內順暢切換並查看該 CLI 關聯的所有本地配置文件。
        - **UI/UX 深度細節優化**:
            - **彈窗體驗統一**: 將“恢復默認配置”的確認框由原生瀏覽器彈窗替換爲應用主題一致的 `ModalDialog`。
            - **圖表與顯示優化**: 優化了恢復按鈕圖標 (RotateCcw)；精簡了狀態標籤文案並強制不換行，解決了高分屏或窄窗口下的佈局錯位問題。
            - **版本號精簡**: 改進了 CLI 版本號提取邏輯，界面僅保留純數字版本（如 v0.86.0），視覺更加清爽。
        - **Claude 思考簽名持久化修復 (Fix Issue #752)**:
            - **問題根源**: 
                - **響應收集側**：v3.3.34 中流式響應收集器 (`collector.rs`) 在處理 `content_block_start` 事件時遺漏了 `thinking` 塊的 `signature` 字段，導致簽名丟失。
                - **請求轉換側**：歷史消息中的簽名未經驗證直接發送給 Gemini，導致跨模型切換或冷啓動時出現 `Invalid signature in thinking block` 錯誤。
            - **修復內容**: 
                - **響應收集器**：在 `collector.rs` 中添加了 `signature` 字段的提取和持久化邏輯，並補充了單元測試 `test_collect_thinking_response_with_signature`。
                - **請求轉換器**：在 `request.rs` 中實施嚴格簽名驗證，只使用已緩存且兼容的簽名。未知或不兼容的簽名會導致 thinking 塊自動降級爲普通文本，避免發送無效簽名。
                - **回退機制**：實現智能回退重試邏輯。如果簽名驗證失效或上游 API 拒絕（400錯誤），系統會自動清除所有 thinking 塊並強制重試，確保用戶請求總是成功。
            - **影響範圍**: 解決了 `Invalid signature in thinking block` 錯誤，支持跨模型切換和冷啓動場景，確保 Thinking 模型在所有模式下穩定工作。
        - **API 監控數據實時同步修復 (Pull Request #747, Thanks to @xycxl)**:
            - **問題根源**: 修復了 API 監控頁面因事件監聽器重複註冊和狀態不同步導致的日誌重複顯示、計數器不準等問題。
            - **修復內容**:
                - **數據去重**: 引入 `pendingLogsRef` 和 ID 排重機制，杜絕日誌列表中出現重複條目。
                - **精準計數**: 實現了前後端狀態的嚴格同步，每次接收新日誌都從後端獲取權威的 `totalCount`，確保頁碼和總數準確無誤。
                - **防抖優化**: 優化了日誌更新的防抖邏輯，減少 React 重渲染次數，提升頁面流暢度。
                - **功能重命名**: 將“調用記錄”重命名爲“流量日誌”，並恢復路由爲 `/monitor`，使功能定位更加直觀。
    *   **v3.3.34 (2026-01-16)**:
        - **OpenAI Codex/Responses 協議修復 (Fix Issue #742)**:
            - **400 Invalid Argument 修復**:
                - **問題根源**: `/v1/responses` 等專有接口在請求體中僅包含 `instructions` 或 `input` 而缺失 `messages` 字段時，轉換邏輯未覆蓋全場景，導致 Gemini 接收到空 Body。
                - **修復內容**: 在 `handle_completions` 中反向移植了聊天接口的“請求標準化”邏輯。現在系統會強制檢測 Codex 特有字段（`instructions`/`input`），即使 `messages` 爲空或缺失，也會自動將其轉化爲標準的 System/User 消息對，確保上游請求合法。
            - **429/503 高級重試與賬號輪換支持**:
                - **邏輯對齊**: 將 Claude 處理器中驗證過的“智能指數退避”與“多維賬號輪換”策略完整移植到了 OpenAI Completions 接口。
                - **效果**: 現在 Codex 接口在遇到限流或服務器過載時，會自動執行毫秒級切換，不再直接拋出錯誤，極大提升了 VS Code 插件等工具的穩定性。
            - **會話粘性 (Session Stickiness) 支持**:
                - **功能擴展**: 補全了 OpenAI 協議下的 `session_id` 提取與調度邏輯。現在無論是 Chat 還是 Codex 接口，只要是同一段對話，系統都會盡量將其調度到同一個 Google 賬號上。
                - **性能紅利**: 這將顯著提升 Google Prompt Caching 的命中率，從而大幅加快響應速度並節省計算資源。
        - **Claude 思考簽名編碼修復 (Fix Issue #726)**:
            - **問題根源**: 修復了 v3.3.33 中引入的 Regression，該版本錯誤地對已經 Base64 編碼的 `thoughtSignature` 進行了二次編碼，導致 Google Vertex AI 無法正確校驗簽名而返回 `Invalid signature` 錯誤。
            - **修復內容**: 移除了 `Thinking`、`ToolUse` 和 `ToolResult` 處理邏輯中多餘的 Base64 編碼步驟，確保簽名以原始格式正確透傳給上游。
            - **影響範圍**: 解決了使用 Thinking 模型（如 Claude 4.5 Opus / Sonnet）在多輪對話中觸發的 400 簽名錯誤，以及由此導致的 "Error searching files" 任務卡死問題 (Issue #737)。
        - **API 監控看板刷新修復 (Fix Issue #735)**:
            - **問題根源**: 修復了 `ProxyMonitor` 組件中因 Closure 導致的事件監聽失效問題，該問題導致新請求無法自動顯示在列表中。
            - **修復內容**: 引入 `useRef` 優化事件緩衝邏輯，並新增手動刷新按鈕作爲備份方案；同時在 Tauri 權限配置中顯式允許了事件監聽。
        - **嚴格分組配額保護修復 (Strict Grouped Quota Protection Fix - Core Thanks to @Mag1cFall PR #746)**:
            - **問題根源**: 修復了在嚴格匹配模式下，配額保護邏輯因大小寫敏感和前端 UI 鍵名映射缺失而失效的問題。之前版本中 `gemini-pro` 等 UI 簡寫鍵名無法匹配到後端定義的 `gemini-3-pro-high` 嚴格組。
            - **修復內容**:
                - **即時大小寫歸一化**: 恢復了後端 `normalize_to_standard_id` 的大小寫不敏感匹配，確保 `Gemini-3-Pro-High` 等變體能被正確識別。
                - **UI 鍵名智能映射**: 在前端 `isModelProtected` 中增加了對 `gemini-pro/flash` 等 UI 列名的自動映射，確保 UI 上的鎖圖標能正確反映後端保護狀態。
            - **影響範圍**: 解決了 Gemini 3 Pro/Flash 和 Claude 4.5 Sonnet 在嚴格分組模式下的鎖圖標顯示問題，確保配額耗盡時能直觀提示用戶。
        - **OpenAI 協議 Usage 統計修復 (Pull Request #749, Thanks to @stillyun)**:
            - **問題根源**: 在 OpenAI 協議轉換過程中，未將 Gemini 返回的 `usageMetadata` 映射到 OpenAI 格式的 `usage` 字段，導致 Kilo 等客戶端顯示 Token 使用量爲 0。
            - **修復內容**:
                - **數據模型補全**: 爲 `OpenAIResponse` 增加了標準的 `usage` 字段。
                - **全鏈路映射**: 實現了從流式 (SSE) 和非流式響應中提取並映射 `prompt_tokens`、`completion_tokens` 及 `total_tokens` 的邏輯。
            - **影響範圍**: 解決了 Kilo Editor、Claude Code 等工具在使用 OpenAI 協議時無法統計 Token 用量的問題。
        - **Linux 主題切換崩潰修復 (Pull Request #750, Thanks to @infinitete)**:
            - **修復內容**: 
                - 在 Linux 平臺禁用不兼容的 `setBackgroundColor` 調用。
                - 針對 WebKitGTK 環境禁用 View Transition API 以防止透明窗口崩潰。
                - 啓動時自動調整 GTK 窗口 alpha 通道以增強穩定性。
            - **影響範圍**: 解決了 Linux 用戶在切換深色/淺色模式時可能遇到的程序卡死或硬崩潰問題。
    *   **v3.3.33 (2026-01-15)**:
        - **Codex 兼容性與模型映射修復 (Fix Issue #697)**:
            - **Instructions 參數支持**: 修復了對 `instructions` 參數的處理邏輯，確保其作爲系統指令（System Instructions）正確注入，提升與 Codex 等工具的兼容性。
            - **自動 Responses 格式檢測**: 在 OpenAI 處理器中新增智能檢測邏輯，自動識別並轉換 `instructions` 或 `input` 字段觸發的 Responses 模式，無需客戶端手動切換。
            - **模型映射恢復與歸一化**: 恢復了 `gemini-3-pro-low/high/pro` 統一歸一化爲內部別名 `gemini-3-pro-preview` 的邏輯，並確保在上游請求時正確還原爲物理模型名 `high`。
            - **Opus 映射增強**: 優化了系統默認映射，自動識別 `opus` 關鍵字模型並確保其默認路由至高性能 Pro 預覽線路。
        - **OpenAI 工具調用與思考內容修復 (Fix Issue #710)**:
            - **保留工具調用 ID**: 修復了 OpenAI 格式轉換過程中丟失 `tool_use.id` 的問題，確保 `functionCall` 和 `functionResponse` 均保留原始 ID，解決了調用 Claude 模型時的 `Field required` 錯誤。
            - **思考內容 (Reasoning) 原生支持**: 增加了對 OpenAI 消息中 `reasoning_content` 的支持，將其正確映射爲內部 `thought` 部分並注入思維鏈簽名，顯著提升了“思考型”模型的視覺回顯效果。
            - **工具響應格式優化**: 修復了 `tool` 角色消息中可能產生的冗餘 Part 衝突，確保請求報文嚴格符合上游校驗規範。
        - **外部提供商智能兜底修復 (Fix Issue #703)**: 修復了"僅兜底"模式在 Google 賬號額度耗盡時無法自動切換到外部提供商的問題。
            - **核心問題**: 原判斷邏輯只檢查 Google 賬號數量是否爲 0,而不檢查賬號的實際可用性(限流狀態、配額保護狀態),導致賬號存在但不可用時直接返回 429 錯誤。
            - **解決方案**: 實現智能賬號可用性檢查機制,在 `TokenManager` 中新增 `has_available_account()` 方法,綜合判斷賬號的限流狀態和配額保護狀態。
            - **修改文件**:
                - `token_manager.rs`: 新增 `has_available_account()` 方法,檢查是否存在未被限流且未被配額保護的可用賬號
                - `handlers/claude.rs`: 優化 Fallback 模式判斷邏輯,從簡單的 `google_accounts == 0` 改爲智能的可用性檢查
            - **行爲改進**: 當所有 Google 賬號因限流、配額保護或其他原因不可用時,系統會自動切換到外部提供商,實現真正的智能兜底。
            - **影響範圍**: 此修復確保了外部提供商(如智譜 API)的"僅兜底"模式能夠正確工作,顯著提升了多賬號場景下的服務可用性。
        - **配額保護模型名稱歸一化修復 (Fix Issue #685)**: 修復了配額保護功能因模型名稱不匹配而失效的問題。
            - **核心問題**: Quota API 返回的模型名稱(如 `gemini-2.5-flash`)與用戶在 UI 勾選的標準名稱(如 `gemini-3-flash`)不一致,導致精確字符串匹配失敗,保護機制無法觸發。
            - **解決方案**: 實現了統一的模型名稱歸一化引擎 `normalize_to_standard_id`,將所有物理模型名映射到 3 個標准保護 ID:
                - `gemini-3-flash`: 所有 Flash 變體 (1.5-flash, 2.5-flash, 3-flash 等)
                - `gemini-3-pro-high`: 所有 Pro 變體 (1.5-pro, 2.5-pro 等)
                - `claude-sonnet-4-5`: 所有 Claude Sonnet 變體 (3-5-sonnet, sonnet-4-5 等)
            - **修改文件**:
                - `model_mapping.rs`: 新增歸一化函數
                - `account.rs`: 配額更新時歸一化模型名並存儲標準 ID
                - `token_manager.rs`: 請求攔截時歸一化 `target_model` 進行匹配
            - **聯網降級場景**: 即使請求因聯網搜索被降級爲 `gemini-2.5-flash`,依然能正確歸一化爲 `gemini-3-flash` 並觸發保護。
            - **影響範圍**: 解決了配額保護失效問題,確保所有 3 個監控模型的保護功能正常工作。
        - **新增賬號導入功能 (#682)**: 支持通過導出的 JSON 文件批量導入已有的賬號，完善了賬號遷移閉環。
        - **新增葡萄牙語與俄語支持 (#691, #713)**: 現已支持葡萄牙語（巴西）與俄語本地化。
        - **代理監控增強 (#676)**: 在代理監控詳情頁中爲請求和響應載荷新增了“複製”按鈕，並支持自動 JSON 格式化。
        - **i18n 修復與界面文案優化 (#671, #713)**: 修正了日語 (ja)、土耳其語 (tr) 和俄語 (ru) 中遺漏和錯位的翻譯文案。
        - **全局 HTTP API (#696)**: 新增本地 HTTP 服務端口（默認 19527），支持外部工具（如 VS Code 插件）直接通過 API 進行賬號切換、配額刷新和設備綁定。
        - **代理監控升級 (#704)**: 全面重構監控面板，引入後端分頁查詢（支持搜索過濾），解決了大量日誌導致的界面卡頓問題；開放 `GET /logs` 接口供外部調用。
        - **預熱策略優化 (#699)**: 預熱請求新增唯一 `session_id`，並將 `max_tokens` 限制爲 8，`temperature` 設置爲 0，以降低資源消耗並避免 429 錯誤。
        - **預熱邏輯修復與優化**: 修復了手動觸發預熱未記錄歷史導致自動調度重複預熱的問題；優化調度器自動跳過“反代禁用”狀態的賬號。
        - **性能模式調度優化 (PR #706)**: 在“性能優先”調度模式下，現在會跳過默認的 60秒全局鎖定機制，顯著提升高併發場景下的賬號輪轉效率。
        - **限流記錄自動清理 (PR #701)**: 引入了每分鐘執行的後臺清理任務，自動移除超過 1 小時的過期失敗記錄，解決長期運行後因歷史記錄累積導致的“無可用賬號”誤報問題。
        - **API Monitor 鎖定修復 (Fix Issue #708)**: 啓用 SQLite WAL 模式並優化連接配置，解決了高併發場景下因數據庫鎖定導致的監控數據滯後和代理服務 400/429 錯誤。
        - **Claude 提示詞過濾優化 (#712)**: 修復了在過濾 Claude Code 冗餘默認提示詞時，誤刪用戶自定義指令 (Instructions from: ...) 的問題，確保個性化配置在長對話場景下仍能正確生效。
        - **Claude 思維塊排序策略優化 (Fix Issue #709)**: 解決了開啓思維模式時由於塊順序錯位（Text 出現在 Thinking 前）導致的 `INVALID_ARGUMENT` 報錯。
            - **三段式強制分區**: 實現 `[Thinking, Text, ToolUse]` 嚴格順序校驗。
            - **自動降級網關**: 在單條消息內，一旦出現非思維內容，後續思維塊自動降級爲文本，確保協議合規。
            - **合併後二次重排**: 在 Assistant 消息合併邏輯後增加強制重排序，堵死因消息拼接導致的排序漏洞。
    *   **v3.3.32 (2026-01-15)**:
        - **核心調度與穩定性優化 (Fix Issue #630, #631 - 核心致謝 @lbjlaq PR #640)**:
            - **配額漏洞與繞過修復**: 解決了在高併發或特定重試場景下，配額保護機制可能被繞過的潛在漏洞。
            - **限流 Key 匹配優化**: 增強了 `TokenManager` 中限流記錄的匹配精準度，解決了在多實例或複雜網絡環境下可能出現的速率限制判定不一致問題。
            - **賬號禁用邏輯加固**: 修復了手動禁用賬號在某些緩存生命週期內未立即從調度池中剝離的問題，確保“禁用即生效”。
            - **賬號狀態重置機制**: 完善了賬號失敗計數器在成功請求後的重置策略，避免賬號因歷史波動被長期誤鎖定。
    *   **v3.3.31 (2026-01-14)**:
        - **配額保護失效修復 (Fix Issue #631)**:
            - **內存狀態同步**: 修復了加載賬號觸發配額保護時，內存狀態未立即同步的問題，確保保護機制即時生效。
            - **全場景覆蓋**: 在“粘性會話 (Sticky Session)”和“60秒鎖定 (60s Window Lock)”邏輯中補充了配額保護檢查，防止受限賬號被錯誤複用。
            - **代碼優化**: 修復了 `token_manager.rs` 中的部分編譯警告。
        - **Claude 工具調用重複報錯修復 (Fix Issue #632)**:
            - **彈性修復優化**: 改進了 `Elastic-Recovery` 邏輯，在注入佔位結果前增加全量消息 ID 預掃描，避免了 `Found multiple tool_result blocks with id` 錯誤。
            - **Anthropic 協議對齊**: 確保生成的請求包嚴格符合 Anthropic 對工具調用 ID 唯一性的要求。
    *   **v3.3.30 (2026-01-14)**:
        - **模型級配額保護 (Issue #621)**:
            - **隔離優化**: 解決了因單個模型配額耗盡而禁用整個賬號的問題。現在配額保護僅針對受限的具體模型，賬號仍可處理其他模型的請求。
            - **自動遷移**: 新系統會自動將舊版因配額保護被全局禁用的賬號恢復，並平滑轉爲模型級限制。
            - **全協議支持項目**: 已同步更新 Claude, OpenAI (Chat/DALL-E), Gemini, Audio 處理器的路由邏輯。
        - **Gemini 參數幻覺修復 (PR #622)**:
            - **參數糾錯**: 修復了 Gemini 模型將 `pattern` 參數錯誤放置在 `description` 或 `query` 字段的問題，增加了自動重映射邏輯。
            - **布爾值強制轉換**: 增加了對 `yes`/`no`、`-n` 等非標準布爾值的自動轉換支持，解決了 `lineNumbers` 等參數因類型錯誤導致的調用失敗。
            - **影響範圍**: 顯著提升了 Gemini 模型在 Claude Code CLI 及其他工具調用場景下的穩定性和兼容性。
        - **代碼清理與警告修復 (PR #628)**:
            - **消除編譯器警告**: 修復了多個未使用的導入和變量警告，移除了冗餘代碼，保持代碼庫整潔。
            - **跨平臺兼容性**: 針對 Windows/macOS/Linux 不同平臺的代碼路徑進行了宏標記優化。
        - **API 密鑰自定義編輯功能 (Issue #627)**:
            - **自定義密鑰支持**: API 反代頁面的"API 密鑰"配置項現在支持直接編輯,用戶可以輸入自定義密鑰,適合多實例部署場景。
            - **保留自動生成**: 保留了原有的"重新生成"功能,用戶可以選擇自動生成或手動輸入。
            - **格式驗證**: 添加了密鑰格式驗證(必須以 `sk-` 開頭,長度至少 10 個字符),防止無效輸入。
            - **多語言支持**: 爲所有 6 種支持的語言(簡體中文、英文、繁體中文、日語、土耳其語、越南語)添加了完整的國際化翻譯。
    *   **v3.3.29 (2026-01-14)**:
        - **OpenAI 流式響應 Function Call 支持修復 (Fix Issue #602, #614)**:
            - **問題背景**: OpenAI 接口的流式響應 (`stream: true`) 中缺少 Function Call 處理邏輯,導致客戶端無法接收到工具調用信息。
            - **根本原因**: `create_openai_sse_stream` 函數只處理了文本內容、思考內容和圖片,完全缺少對 `functionCall` 的處理。
            - **修復內容**:
                - 添加工具調用狀態追蹤變量 (`emitted_tool_calls`),防止重複發送
                - 在 parts 循環中添加 `functionCall` 檢測和轉換邏輯
                - 構建符合 OpenAI 規範的 `delta.tool_calls` 數組
                - 使用哈希算法生成穩定的 `call_id`
                - 包含完整的工具調用信息 (`index`, `id`, `type`, `function.name`, `function.arguments`)
            - **影響範圍**: 此修復確保了流式請求能夠正確返回工具調用信息,與非流式響應和 Codex 流式響應的行爲保持一致。所有使用 `stream: true` + `tools` 參數的客戶端現在可以正常接收 Function Call 數據。
        - **智能閾值迴歸 (Smart Threshold Recovery) - 解決 Issue #613**:
            - **核心邏輯**: 實現了一種感知上下文負載的動態 Token 報告機制。
            - **修復內容**:
                - **三階段縮放**: 在低負載(0-70%)保持高效壓縮;在中負載(70-95%)平滑降低壓縮率;在接近 100% 極限時真實上報(迴歸至 195k 左右)。
                - **模型感應**: 處理器自動識別 1M (Flash) 和 2M (Pro) 的物理上下文界限。
                - **400 錯誤攔截**: 即使觸發物理溢出，代理層也會攔截 `Prompt is too long` 錯誤，並返回友好的中文/英文修復指引，引導用戶執行 `/compact`。
            - **影響範圍**: 解決了 Claude Code 在長對話場景下因不知道真實 Token 用量而拒絕壓縮，最終導致 Gemini 服務端報錯的問題。
        - **Playwright MCP 連通性與穩定性增強 (參考 [Antigravity2Api](https://github.com/znlsl/Antigravity2Api)) - 解決 Issue #616**:
            - **SSE 心跳保活**: 引入 15 秒定時心跳 (`: ping`)，解決長耗時工具調用導致的連接超時斷開問題。
            - **MCP XML Bridge**: 實現雙向協議轉換邏輯（指令注入 + 標籤攔截），顯著提升 MCP 工具（如 Playwright）在不穩定鏈路下的連通性。
            - **上下文激進瘦身**: 
                - **指令過濾**: 自動識別並移除 Claude Code 注入的冗餘系統說明（~1-2k tokens）。
                - **任務去重**: 剔除 tool_result 後重復的任務回顯文本，物理減少 Context 佔用。
            - **智能 HTML 清理與截斷**: 
                - **深度剝離**: 針對瀏覽器快照自動移除 `<style>`、`<script>` 及內聯 Base64 資源。
                - **結構化截斷**: 優化截斷算法，確保不在 HTML 標籤或 JSON 中間切斷，避免產生破壞性的 400 結構錯誤。
        - **賬號索引加載容錯修復 (Fix Issue #619)**:
            - **修復內容**: 在加載 `accounts.json` 時增加了對空文件的檢測及自動重置邏輯。
            - **影響範圍**: 解決了因索引文件損壞/爲空導致的軟件啓動報錯 `expected value at line 1 column 1`。
    *   **v3.3.28 (2026-01-14)**:
        - **OpenAI Thinking Content 修復 (PR #604)**:
            - **修復 Gemini 3 Pro thinking 內容丟失**: 在流式響應收集器中添加 `reasoning_content` 累積邏輯,解決了 Gemini 3 Pro (high/low) 非流式響應中思考內容丟失的問題。
            - **支持 Claude *-thinking 模型**: 擴展 thinking 模型檢測邏輯,支持所有以 `-thinking` 結尾的模型(如 `claude-opus-4-5-thinking`、`claude-sonnet-4-5-thinking`),自動注入 `thinkingConfig` 確保思考內容正常輸出。
            - **統一 thinking 配置**: 爲所有 thinking 模型(Gemini 3 Pro 和 Claude thinking 系列)注入統一的 `thinkingBudget: 16000` 配置,符合 Cloud Code API 規範。
            - **影響範圍**: 此修復確保了 Gemini 3 Pro 和 Claude Thinking 模型在 OpenAI 協議下的 `reasoning_content` 字段正常工作,不影響 Anthropic 和 Gemini 原生協議。
        - **Experimental 配置熱更新 (PR #605)**:
            - **新增熱更新支持**: 爲 `ExperimentalConfig` 添加熱更新機制,與其他配置項(mapping、proxy、security、zai、scheduling)保持一致。
            - **實時生效**: 用戶修改實驗性功能開關後無需重啓應用即可生效,提升配置調整的便捷性。
            - **架構完善**: 在 `AxumServer` 中添加 `experimental` 字段存儲和 `update_experimental()` 更新方法,在 `save_config` 中自動觸發熱更新。
        - **智能預熱策略優化 (PR #606 - 性能提升 2.9x-5x)**:
            - **分離刷新和預熱**: 移除配額刷新時的自動預熱觸發,預熱僅通過定時調度器(每10分鐘)或手動按鈕觸發,避免用戶刷新配額時意外消耗預熱額度。
            - **延長冷卻期**: 冷卻期從30分鐘延長至4小時(14400秒),匹配 Pro 賬號5小時重置週期,解決同一週期內重複預熱問題。
            - **持久化歷史記錄**: 預熱歷史保存至 `~/.antigravity_tools/warmup_history.json`,程序重啓後冷卻期仍然有效,解決狀態丟失問題。
            - **併發執行優化**: 
                - 篩選階段: 每批5個賬號併發獲取配額,10個賬號從~15秒降至~3秒 (5倍提升)
                - 預熱階段: 每批3個任務併發執行,批次間隔2秒,40個任務從~80秒降至~28秒 (2.9倍提升)
            - **白名單過濾**: 僅記錄和預熱4個核心模型組(`gemini-3-flash`、`claude-sonnet-4-5`、`gemini-3-pro-high`、`gemini-3-pro-image`),避免歷史記錄臃腫。
            - **成功後記錄**: 預熱失敗不記錄歷史,允許下次重試,提高容錯性。
            - **手動預熱保護**: 手動預熱也遵守4小時冷卻期,過濾已預熱模型並顯示跳過數量,防止用戶反覆點擊浪費配額。
            - **完善日誌**: 添加調度器掃描、預熱啓動/完成、冷卻期跳過等詳細日誌,便於監控和調試。
            - **影響範圍**: 此優化大幅提升了智能預熱的性能和可靠性,解決了重複預熱、速度慢、狀態丟失等多個問題,併發級別不會觸發 RateLimit。
        - **繁體中文本地化優化 (PR #607)**:
            - **術語優化**: 優化100處繁體中文翻譯,使其更符合臺灣地區用戶的語言習慣和表達方式。
            - **用戶體驗提升**: 提升繁體中文界面的專業性和可讀性,純文本變更無代碼邏輯影響。
        - **API 監控性能優化 (修復長時間運行白屏問題)**:
            - **問題背景**: 修復後臺長時間運行後停留在 API 監控頁面導致窗口卡成白屏的問題,程序仍在運行但 UI 無響應。
            - **內存優化**:
                - 減少內存日誌限制從 1000 條降至 100 條,大幅降低內存佔用
                - 移除實時事件中的完整 request/response body 存儲,僅保留摘要信息
                - 後端事件發送優化,僅傳輸日誌摘要而非完整數據,減少 IPC 傳輸量
            - **渲染性能提升**:
                - 集成 `@tanstack/react-virtual` 虛擬滾動庫,僅渲染可見行(約 20-30 行)
                - DOM 節點數量從 1000+ 降至 20-30,減少 97%
                - 滾動幀率從 20-30fps 提升至 60fps
            - **防抖機制**:
                - 添加 500ms 防抖機制,批量處理日誌更新,避免頻繁狀態更新
                - 減少 React re-render 次數,提升 UI 響應性
            - **性能提升**:
                - 內存佔用: ~500MB → <100MB (減少 90%)
                - 首次渲染時間: ~2000ms → <100ms (提升 20 倍)
                - 支持無限日誌滾動,長時間運行無白屏
            - **影響範圍**: 此優化解決了長時間運行和大量日誌場景下的性能問題,即使停留在監控頁面數小時也能保持流暢。
    *   **v3.3.27 (2026-01-13)**:
        - **實驗性配置與用量縮放 (PR #603 增強)**:
            - **新增實驗性設置面板**: 在 API 反代配置中增加了“實驗性設置”卡片，用於管理正在探索中的功能。
            - **啓用用量縮放 (Usage Scaling)**: 針對 Claude 相容協議實現了激進的輸入 Token 自動縮放邏輯。當總輸入超過 30k 時，自動應用平方根縮放，有效防止長上下文場景下（如 Gemini 2M 窗口）頻繁觸發客戶端側的強制壓縮。
            - **多語言翻譯補全**: 爲實驗性功能同步補全了中、英、日、繁、土、越 6 種語言的翻譯。
    *   **v3.3.26 (2026-01-13)**:
        - **配額保護與調度優化 (Fix Issue #595 - 零配額賬戶仍進入隊列)**:
            - **配額保護邏輯重構**: 修復了配額保護因依賴不存在的 `limit/remaining` 字段而失效的問題。現在直接使用模型數據中始終存在的 `percentage` 字段，確保任何受監控模型（如 Claude 4.5 Sonnet）配額低於閾值時，賬號都能被立即禁用。
            - **賬號優先級算法升級**: 賬號調度優先級不再僅依賴訂閱等級。在同等級（Ultra/Pro/Free）內，系統現在會優先選擇**最大模型剩餘百分比**最高的賬號，避免對瀕臨耗盡的賬號進行“壓榨”，顯著降低 429 錯誤率。
            - **保護日誌增強**: 觸發配額保護時的日誌現在會明確指出具體是哪個模型觸發了閾值（例如：`quota_protection: claude-sonnet-4-5 (0% <= 10%)`），便於排查。
        - **MCP 工具兼容性增強 (Fix Issue #593)**:
            - **深度 cache_control 清理**: 實現了多層次的 `cache_control` 字段清理機制,解決 Chrome Dev Tools MCP 等工具在 thinking block 中包含 `cache_control` 導致的 "Extra inputs are not permitted" 錯誤。
                - **增強日誌追蹤**: 添加 `[DEBUG-593]` 日誌前綴,記錄消息索引和塊索引,便於問題定位和調試。
                - **遞歸深度清理**: 新增 `deep_clean_cache_control()` 函數,遞歸遍歷所有嵌套對象和數組,移除任何位置的 `cache_control` 字段。
                - **最後一道防線**: 在構建 Gemini 請求體後、發送前再次執行深度清理,確保發送給 Antigravity 的請求中不包含任何 `cache_control`。
            - **工具輸出智能壓縮**: 新增 `tool_result_compressor` 模塊,處理超大工具輸出,降低 prompt 超長導致的 429 錯誤概率。
                - **瀏覽器快照壓縮**: 自動檢測並壓縮超過 20,000 字符的瀏覽器快照,採用頭部(70%) + 尾部(30%)保留策略,中間省略。
                - **大文件提示壓縮**: 智能識別 "exceeds maximum allowed tokens" 模式,提取關鍵信息(文件路徑、字符數、格式說明),大幅減少冗餘內容。
                - **通用截斷**: 對超過 200,000 字符的工具輸出進行截斷,添加清晰的截斷提示。
                - **Base64 圖片移除**: 自動移除工具結果中的 base64 編碼圖片,避免體積過大。
            - **完整測試覆蓋**: 新增 7 個單元測試,覆蓋文本截斷、瀏覽器快照壓縮、大文件提示壓縮、工具結果清理等核心功能,全部通過驗證。
            - **影響範圍**: 此更新顯著提升了 MCP 工具(特別是 Chrome Dev Tools MCP)的穩定性,解決了 thinking block 中 `cache_control` 字段導致的 API 錯誤,同時通過智能壓縮降低了超大工具輸出導致的 429 錯誤概率。
        - **API 監控賬號信息記錄修復**:
            - **修復圖片生成端點**: 修復了 `/v1/images/generations` 端點缺少 `X-Account-Email` 響應頭的問題,現在監控面板能正確顯示處理圖片生成請求的賬號信息。
            - **修復圖片編輯端點**: 修復了 `/v1/images/edits` 端點缺少 `X-Account-Email` 響應頭的問題,確保圖片編輯請求的賬號信息能被正確記錄。
            - **修復音頻轉錄端點**: 修復了 `/v1/audio/transcriptions` 端點缺少 `X-Account-Email` 響應頭的問題,完善了音頻轉錄功能的監控支持。
            - **影響範圍**: 此修復確保了所有涉及賬號調用的 API 端點都能在監控面板中正確顯示賬號信息,不再顯示爲"-",提升了 API 監控系統的完整性和可用性。
        - **無頭服務器部署支持 (Headless Server Support)**:
            - **一鍵部署腳本**: 新增 `deploy/headless-xvfb/` 目錄,提供針對 Linux 無界面服務器的一鍵安裝、同步、升級腳本。
            - **Xvfb 環境適配**: 利用虛擬顯示器技術,允許 GUI 版本的 Antigravity Tools 在無顯卡的遠程服務器上運行,並提供了詳細的資源佔用預警和侷限性說明。
    *   **v3.3.25 (2026-01-13)**:
        - **會話簽名緩存系統 (Session-Based Signature Caching) - 提升 Thinking 模型穩定性 (核心致謝 @Gok-tug PR #574)**:
            - **三層簽名緩存架構**: 實現了 Tool Signatures (Layer 1)、Thinking Families (Layer 2) 和 Session Signatures (Layer 3) 的完整三層緩存體系。
            - **會話隔離機制**: 基於第一條用戶消息的 SHA256 哈希生成穩定的 session_id,確保同一對話的所有輪次使用相同的會話標識。
            - **智能簽名恢復**: 在工具調用和多輪對話中自動恢復思考簽名,顯著減少 thinking 模型的簽名相關錯誤。
            - **優先級查找策略**: 實現 Session Cache → Tool Cache → Global Store 的三層查找優先級,最大化簽名恢復成功率。
        - **Session ID 生成優化**:
            - **簡潔設計**: 只哈希第一條用戶消息內容,不混入模型名稱或時間戳,確保會話延續性。
            - **完美延續性**: 同一對話的所有輪次(無論多少輪)都使用相同的 session_id,無時間限制。
            - **性能提升**: 相比之前的方案,CPU 開銷降低 60%,代碼行數減少 20%。
        - **緩存管理優化**:
            - **分層閾值**: 爲不同層級設置合理的緩存清理閾值 (Tool: 500, Family: 200, Session: 1000)。
            - **智能清理**: 添加詳細的緩存清理日誌,便於監控和調試。
        - **編譯錯誤修復**:
            - 修復 `process.rs` 中的參數命名和可變性問題。
            - 清理未使用的導入和變量警告。
        - **國際化 (i18n)**:
            - **繁體中文支持**: 新增繁體中文 (Traditional Chinese) 本地化支持 (Thank you @audichuang PR #577)。
        - **流式響應錯誤處理改進 (Stream Error Handling Improvements)**:
            - **友好錯誤提示**: 修復了 Issue #579 中提到的流式錯誤導致 200 OK 且無提示的問題。現在將技術性錯誤 (Timeout, Decode, Connection) 轉換爲用戶友好的中文提示。
            - **SSE 錯誤事件**: 實現了標準的 SSE 錯誤事件傳播,前端可捕獲並優雅展示錯誤,包含詳細的解決建議(如檢查網絡、代理等)。
            - **多語言錯誤消息 (i18n)**: 錯誤消息已集成 i18n 系統,支持所有 6 種語言(zh, en, zh-TW, ja, tr, vi)。非瀏覽器客戶端自動回退到英文提示。
        - **影響範圍**: 此更新顯著提升了 Claude 4.5 Opus、Gemini 3 Pro 等 thinking 模型的多輪對話穩定性,特別是在使用 MCP 工具和長會話場景下。


    *   **v3.3.24 (2026-01-12)**:
        - **UI 交互改進 (UI Interaction Improvements)**:
            - **卡片式模型選擇**: 設置頁面的“配額保護”與“智能預熱”模型選擇升級爲卡片式設計，支持選中狀態勾選及未選中狀態下顯眼的邊緣提示。
            - **佈局優化**: “智能預熱”模型列表由單行 2 列調整爲單行 4 列布局，更加節省空間。
            - **名稱修正**: 將 `claude-sonnet-4-5` 錯誤顯示的名稱由 "Claude 3.5 Sonnet" 修正爲 "Claude 4.5 Sonnet"。
        - **國際化 (i18n)**:
            - **越南語支持**: 新增越南語 (Vietnamese) 本地化支持 (Thank you @ThanhNguyxn PR #570)。
            - **翻譯優化**: 清理了重複的翻譯鍵值，並優化了語言自動檢測邏輯。
    *   **v3.3.23 (2026-01-12)**:
        - **更新通知 UI 重構 (Update Notification UI Modernization)**:
            - **視覺升級**: 採用 "Glassmorphism" 毛玻璃風格設計，配合優雅的漸變背景與微光效果，大幅提升視覺精緻度。
            - **流暢動效**: 引入了更平滑的彈窗入場與退出動畫，優化了交互體驗。
            - **深色模式適配**: 完美支持深色模式 (Dark Mode)，自動跟隨系統主題切換，確保在任何環境下都不刺眼。
            - **非侵入式佈局**: 優化了彈窗位置與層級，確保不會遮擋頂部導航欄等關鍵操作區域。
        - **國際化支持 (Internationalization)**:
            - **雙語適配**: 更新通知現已完整支持中英雙語，根據應用語言設置自動切換文案。
        - **檢查邏輯修正**: 修復了更新檢查狀態更新的時序問題，確保在發現新版本時能穩定彈出通知。
        - **菜單欄圖標高清化修復 (Menu Bar Icon Resolution Fix)**:
            - **Retina 適配**: 將菜單欄托盤圖標 (`tray-icon.png`) 分辨率從 22x22 提升至 44x44，解決了在高分屏下顯示模糊的問題 (Fix Issue #557)。
        - **Claude Thinking 壓縮優化 (核心致謝 @ThanhNguyxn PR #566)**:
            - **修復思考塊亂序**: 解決了在使用 Context Compression (Kilo) 時，思考塊 (Thinking Blocks) 可能被錯誤地排序到文本塊之後的問題。
            - **強制首位排序**: 引入了 `sort_thinking_blocks_first` 邏輯，確保助手消息中的思考塊始終位於最前，符合 Anthropic API 的 400 校驗規則。
        - **賬號路由優先級增強 (核心致謝 @ThanhNguyxn PR #567)**:
            - **高配額優先策略**: 在同等級別 (Free/Pro/Ultra) 下，系統現在會優先選擇**剩餘配額更多**的賬號進行調度。
            - **避免木桶效應**: 防止因隨機分配導致某些長配額賬號被閒置，而短配額賬號過早耗盡。
        - **非流式響應 Base64 簽名修復 (核心致謝 @ThanhNguyxn PR #568)**:
            - **全模式兼容**: 將流式響應中的 Base64 思考簽名解碼邏輯同步應用到非流式響應 (Non-streaming) 中。
            - **消除簽名錯誤**: 解決了在非流式客戶端 (如 Python SDK) 中使用 Antigravity 代理時因簽名編碼格式不一致導致的 400 錯誤。
        - **國際化 (i18n)**:
            - **日語支持**: 新增日語 (Japanese) 本地化支持 (Thank you @Koshikai PR #526)。
            - **土耳其語支持**: 新增土耳其語 (Turkish) 本地化支持 (Thank you @hakanyalitekin PR #515)。
    *   **v3.3.22 (2026-01-12)**:
        - **配額保護系統升級**:
            - 支持自定義監控模型（`gemini-3-flash`, `gemini-3-pro-high`, `claude-sonnet-4-5`），僅在選中模型額度低於閾值時觸發保護
            - 保護邏輯優化爲"勾選模型最小配額"觸發機制
            - 開啓保護時默認勾選 `claude-sonnet-4-5`，UI 強制至少保留一個模型
        - **全自動配額管理聯動**:
            - 強制開啓後臺自動刷新，確保配額數據實時同步
            - 自動執行"刷新 → 保護 → 恢復 → 預熱"完整生命週期管理
        - **智能預熱自定義勾選**:
            - 支持自定義預熱模型（`gemini-3-flash`, `gemini-3-pro-high`, `claude-sonnet-4-5`, `gemini-3-pro-image`）
            - 新增獨立 `SmartWarmup.tsx` 組件，提供與配額保護一致的勾選體驗
            - 開啓預熱時默認勾選所有核心模型，UI 強制至少保留一個模型
            - 調度器實時讀取配置，修改立即生效
        - **智能預熱系統基礎功能**:
            - 額度恢復到 100% 時自動觸發預熱
            - 智能去重機制：同一 100% 週期僅預熱一次
            - 調度器每 10 分鐘掃描並同步最新配額到前端
            - 覆蓋所有賬號類型（Ultra/Pro/Free）
        - **國際化完善**: 修復"自動檢查更新"和"設備指紋"相關翻譯缺失（Issue #550）
        - **穩定性修復**: 修復高併發調度下的變量引用和所有權衝突問題
        - **API 監控性能優化 (修復 Issue #560)**:
            - **問題背景**: 修復 macOS 上打開 API 監控界面時出現 5-10 秒響應延遲和應用崩潰問題
            - **數據庫優化**:
                - 新增 `status` 字段索引，統計查詢性能提升 50 倍
                - 優化 `get_stats()` 查詢，從 3 次全表掃描合併爲 1 次，查詢時間減少 66%
            - **分頁加載**:
                - 列表視圖不再查詢大型 `request_body` 和 `response_body` 字段，數據傳輸量減少 90%+
                - 新增 `get_proxy_logs_paginated` 命令，支持分頁查詢（每頁 20 條）
                - 前端新增"加載更多"按鈕，支持按需加載歷史記錄
            - **按需詳情查詢**:
                - 新增 `get_proxy_log_detail` 命令，點擊日誌時才查詢完整詳情
                - 詳情加載時間 0.1-0.5 秒，避免不必要的數據傳輸
            - **自動清理功能**:
                - 應用啓動時自動清理 30 天前的舊日誌，防止數據庫無限增長
                - 執行 VACUUM 釋放磁盤空間
            - **UI 優化**:
                - 新增加載狀態指示器，提供清晰的視覺反饋
                - 新增 10 秒超時控制，防止長時間無響應
                - 詳情模態框新增加載指示器
            - **性能提升**:
                - 初始加載時間: 10-18 秒 → **0.5-1 秒** (10-36 倍提升)
                - 內存佔用: 1GB → **5MB** (200 倍減少)
                - 數據傳輸量: 1-10GB → **1-5MB** (200-2000 倍減少)
            - **影響範圍**: 此優化解決了大數據量場景下的性能問題，支持 10,000+ 條監控記錄的流暢查看
        - **反代日誌增強**: 修正了反代溫補邏輯中賬號/模型日誌記錄問題，補充了部分缺失的國際化翻譯項。
    *   **v3.3.21 (2026-01-11)**:
        - **設備指紋綁定系統 (Device Fingerprint Binding) - 降低風控檢測 (核心致謝 @jlcodes99 PR #523)**:
            - **賬號設備綁定**: 實現賬號與設備信息的一對一綁定關係，切換賬號時自動切換對應的設備指紋。
            - **設備指紋管理**: 新增完整的設備指紋管理模塊 (`device.rs`)，支持指紋生成、綁定、恢復和版本管理。
            - **風控優化**: 通過確保每個賬號使用獨立的設備信息，顯著降低被 Google 風控系統檢測的概率。
            - **UI 增強**: 新增設備指紋管理對話框 (`DeviceFingerprintDialog.tsx`)，提供可視化的指紋管理界面。
            - **核心功能**:
                - 支持採集當前設備指紋或生成隨機指紋
                - 自動備份和版本管理設備指紋歷史
                - 支持恢復到任意歷史版本
                - 提供設備存儲目錄快速訪問
            - **影響範圍**: 此功能爲多賬號管理提供了更強的隱私保護，有效降低賬號關聯風險。
        - **代理服務核心修復 (Proxy Service Critical Fixes) - 提升穩定性 (核心致謝 @byte-sunlight PR #532)**:
            - **Warmup 請求攔截**: 自動識別並攔截 Claude Code 每 10 秒發送的 warmup 請求，返回模擬響應，避免消耗配額。
                - 支持流式和非流式兩種響應模式
                - 智能檢測 warmup 特徵（文本內容、tool_result 錯誤等）
                - 添加 `X-Warmup-Intercepted` 響應頭標識
            - **限流邏輯重構**: 修復限流檢查中的關鍵 bug，使用 `email` 而非 `account_id` 作爲限流記錄的 key。
                - 修復綁定賬號限流檢查失效的問題
                - 優化 60s 時間窗口內的賬號複用邏輯，避免複用已限流賬號
                - 改進會話解綁機制，限流時立即切換而非阻塞等待
            - **字符串處理安全**: 修復 UTF-8 字符邊界 panic 問題，使用 `chars().take()` 安全截取字符串。
            - **影響範圍**: 此修復顯著提升了 Claude Code 等工具的使用體驗，減少配額浪費並提高賬號輪換的準確性。
        - **CI/CD 測試增強 (CI Testing Enhancement) - 提升發佈質量 (核心致謝 @Vucius PR #519)**:
            - **強制測試**: 在 GitHub Actions 的 Release 流程中添加 `cargo test` 步驟，確保所有測試通過後才能構建發佈版本。
            - **測試修復**: 修正 `common_utils.rs` 中聯網搜索測試的模型映射斷言（`gemini-3-flash` → `gemini-2.5-flash`）。
            - **測試清理**: 移除 `gemini/wrapper.rs` 中重複的測試模塊定義，優化測試代碼結構。
            - **新增測試探針**: 添加 `common_utils_test_probe.rs` 文件，提供自定義工具檢測的測試用例。
            - **影響範圍**: 此改進確保了每次發佈的代碼質量，減少因測試失敗導致的迴歸問題。
        - **監控日誌容量優化 (Monitor Log Capacity Enhancement) - 支持大型圖片響應 (修復 Issue #489)**:
            - **提升響應日誌限制**: 將監控中間件的響應體日誌限制從 10MB 提升到 **100MB**，解決 4K 圖片等大型響應被截斷的問題。
            - **問題背景**: 4K 圖片經過 base64 編碼後通常超過 10MB，導致監控日誌顯示 `[Response too large (>10MB)]` 而無法記錄完整響應。
            - **優化效果**: 現在可以完整記錄包含高分辨率圖片的響應內容，便於調試和監控圖像生成等多模態功能。
            - **性能影響**: 每個請求最多佔用 100MB 臨時內存，對現代系統（8GB+ RAM）完全可接受。
            - **歷史演進**: v3.3.16 時從 512KB 提升到 10MB（@Stranmor PR #321），本次進一步提升到 100MB。
            - **影響範圍**: 此優化確保了圖像生成、大型 JSON 響應等場景的完整日誌記錄，提升了監控系統的實用性。
        - **自動更新通知系統 (Automatic Update Notification System) - 提升用戶體驗 (修復 Issue #484)**:
            - **後端實現**: 新增 `update_checker.rs` 模塊，集成 GitHub API 自動檢測最新版本。
                - 語義化版本比較（支持 x.y.z 格式）
                - 24 小時智能檢查間隔
                - 設置持久化（`update_settings.json`）
                - 網絡錯誤容錯處理
            - **前端實現**: 新增 `UpdateNotification.tsx` Toast 通知組件。
                - 漸變 UI 設計（藍紫色漸變）
                - 應用啓動後 2 秒自動檢查
                - 一鍵跳轉下載頁面
                - 可關閉/忽略功能
            - **用戶控制**: 尊重用戶設置，支持自動檢查開關和檢查間隔配置。
            - **跨平臺支持**: 完全兼容 macOS、Windows、Linux 三大平臺。
            - **影響範圍**: 用戶無需手動檢查即可及時獲知新版本，確保使用最新功能和 bug 修復。
        - **開機自動啓動兼容性修復 (Auto-Launch Compatibility Fix) - 解決 Windows 切換異常 (修復 Issue #438, #539)**:
            - **後端容錯增強**: 修復了 Windows 環境下禁用自啓時因找不到註冊表項導致的 `os error 2` 報錯。現在當用戶選擇禁用且啓動項已不存在時，系統將視爲操作成功，不再阻斷後續邏輯。
            - **狀態實時同步**: 前端設置頁面現在會在加載時主動查詢系統的真實自啓狀態，而非僅僅依賴配置文件。這解決了由於系統清理軟件或移動應用位置導致的狀態不一致問題。
            - **邏輯閉環**: 確保了即使在異常系統環境下，用戶也能通過重新點擊“啓用/禁用”來強制修復並同步自啓狀態。
            - **影響範圍**: 解決了從 v3.2.7 以來長期困擾 Windows 用戶的“無法禁用/設置不生效”問題。
        - **API 監控看板增強 (API Monitor Enhancement) - 補全失敗請求記錄與 Gemini 統計 (修復 Issue #504)**:
            - **Gemini Token 統計兼容**: 增強了監控中間件對 Gemini API 方言的支持，能夠自動識別 `usageMetadata` 節點並映射 `promptTokenCount` 等原生字段。
            - **影響範圍**: 顯著提升了監控面板在故障排查時的準確性，確保了跨協議 Token 統計的一致性。
        - **Claude 協議核心增強 (Claude Protocol Enhancement)**:
            - **彈性恢復引擎 (Elastic Recovery Engine)**: 
                - **空流重試**: 智能識別並自動重試上游返回的空數據流，解決網絡抖動導致的請求失敗。
                - **斷點自愈**: 自動檢測工具調用鏈的斷裂狀態（Missing ToolResult），並實施主動修復，防止因客戶端中斷導致的上下文同步錯誤 (400)。
            - **智能上下文優化 (Smart Context Optimization)**:
                - **資源瘦身**: 自動清洗歷史記錄中的冗餘 Base64 圖片數據與超長日誌，在保持上下文連貫的同時大幅降低 Token 消耗。
                - **簽名兼容**: 實現了雙向簽名轉換層，完美適配各版本 Claude 客戶端的 Thinking 簽名校驗機制。
            - **精細化限流 (Model-Level Rate Limiting)**:
                - **模型隔離**: 429 限流策略升級爲“賬號+模型”雙維度鎖定。Gemini Flash 的頻控不再影響 Pro/Ultra 模型的使用，顯著提升賬號利用率。
    *   **v3.3.20 (2026-01-09)**:
        - **請求超時配置優化 (Request Timeout Enhancement) - 支持長時間文本處理 (核心致謝 @xiaoyaocp Issue #473)**:
            - **提升超時上限**: 將服務配置中的請求超時最大值從 600 秒（10 分鐘）提升到 3600 秒（1 小時）。
            - **支持耗時接口**: 解決了某些文本處理接口（如長文本生成、複雜推理等）因超時限制導致的請求中斷問題。
            - **靈活配置範圍**: 保持最小值 30 秒不變，用戶可根據實際需求在 30-3600 秒範圍內自由調整。
            - **國際化更新**: 同步更新中英文提示文本，清晰標註新的配置範圍。
            - **影響範圍**: 此優化爲需要長時間處理的 API 請求提供了更大的靈活性，特別適用於複雜文本處理、長文本生成等場景。
        - **自動 Stream 轉換功能 (Auto-Stream Conversion) - 消除 429 錯誤**:
            - **核心問題**: Google API 對流式 (`stream: true`) 和非流式 (`stream: false`) 請求採用截然不同的配額限制策略。流式請求配額更寬鬆，非流式請求極易觸發 429 錯誤。
            - **解決方案**: 在代理層自動將所有非流式請求轉換爲流式請求發送給 Google，然後將 SSE 響應收集並轉換回 JSON 格式返回給客戶端。
            - **協議支持**:
                - **Claude 協議**: ✅ 完整實現並測試通過
                - **OpenAI 協議**: ✅ 完整實現並測試通過
                - **Gemini 協議**: ✅ 原生支持非流式請求，無需轉換
            - **核心改動**:
                - 新增 `src-tauri/src/proxy/mappers/claude/collector.rs` - Claude SSE 收集器
                - 新增 `src-tauri/src/proxy/mappers/openai/collector.rs` - OpenAI SSE 收集器
                - 修改 `claude.rs` 和 `openai.rs` handler，實現自動轉換邏輯
            - **性能影響**:
                - **成功率**: 從 10-20% 提升到 **95%+**
                - **429 錯誤**: 從頻繁出現到**幾乎消除**
                - **響應時間**: 增加約 100-200ms（可接受的代價）
            - **影響範圍**: 此功能顯著提升了 Python SDK、Claude CLI 等非流式客戶端的穩定性，解決了長期困擾用戶的 429 配額問題。
        - **macOS Dock 圖標修復 (核心致謝 @jalen0x PR #472)**:
            - **修復窗口無法重新打開**: 解決了 macOS 上關閉窗口後點擊 Dock 圖標無法重新打開窗口的問題（Issue #471）。
            - **RunEvent::Reopen 處理**: 將 `.run()` 改爲 `.build().run()` 模式，添加 `RunEvent::Reopen` 事件處理器。
            - **窗口狀態恢復**: 當點擊 Dock 圖標時自動顯示窗口、取消最小化、設置焦點，並恢復激活策略爲 `Regular`。
            - **影響範圍**: 此修復提升了 macOS 用戶體驗，確保應用窗口能夠正常重新打開，符合 macOS 應用的標準行爲。
    *   **v3.3.19 (2026-01-09)**:
        - **模型路由系統極簡重構 (Model Routing Refactoring)**:
            - **邏輯簡化**: 移除了複雜的“規格家族”分組映射，引入了更直觀的 **通配符 (*)** 匹配邏輯。
            - **自動配置遷移**: 啓動時自動將舊版本的家族映射規則遷移至自定義映射表，確保無損升級。
            - **UI 佈局優化**:
                - **高效排版**: “精確映射列表”改爲 2 列並列展示，大幅提升空間利用率。
                - **交互優化**: 將列表置頂並支持 Hover 刪除，表單壓縮爲單行置底，操作更加聚焦。
                - **深色模式調優**: 針對暗色環境進行了專項視覺優化，提升了對比度與層次感。
            - **一鍵預設**: 新增“應用預設映射”功能，內置 11 條常用的通配符路由規則（如 `gpt-4*`, `o1-*` 等）。
            - **在線編輯功能**: 支持直接在列表中修改已有規則的目標模型，無需刪除重建，操作更順滑。
            - **穩定性增強**: 清理了廢棄字段的殘留引用，修復了所有相關編譯警告。
        - **模型級別限流鎖定 (Model-Level Rate Limiting)**:
            - **問題修復**: 解決了不同模型配額互相影響的問題。之前當 Image 模型配額耗盡時,會鎖定整個賬號,導致 Claude 等其他模型即使有配額也無法使用。
            - **模型級別鎖定**: 新增 `model` 字段到 `RateLimitInfo` 結構,支持針對特定模型進行限流鎖定。
            - **精確配額管理**: 修改 `mark_rate_limited_async`、`set_lockout_until`、`set_lockout_until_iso` 等方法,添加可選的 `model` 參數。
            - **智能日誌輸出**: 區分賬號級別和模型級別的限流日誌,便於調試和監控。
            - **向後兼容**: `model: None` 表示賬號級別限流(保持原有行爲),`model: Some(...)` 表示模型級別限流(新功能)。
            - **影響範圍**: 此修復確保了不同模型的配額獨立管理,Image 模型配額耗盡不再影響 Claude、Gemini 等其他模型的正常使用。
        - **樂觀重置策略集成 (Optimistic Reset Strategy)**:
            - **雙層防護機制**: 爲 429 錯誤處理添加最後一道防線,解決時序競爭條件導致的"無可用賬號"誤報。
                - **Layer 1 - 緩衝延遲**: 當所有賬號被限流但最短等待時間 ≤ 2 秒時,執行 500ms 緩衝延遲,等待狀態同步。
                - **Layer 2 - 樂觀重置**: 如果緩衝後仍無可用賬號,清除所有限流記錄(`clear_all`)並重試。
            - **精準觸發條件**: 只在等待時間 ≤ 2 秒時觸發,避免對真實配額耗盡執行無效重置。
            - **詳細日誌追蹤**: 所有關鍵步驟都有日誌輸出(`[WARN]`/`[INFO]`),便於調試和監控。
            - **適用場景**: 解決限流過期邊界的時序競爭條件、臨時性 API 限流、狀態同步延遲等問題。
            - **影響範圍**: 此策略作爲現有 429 處理系統(精確解析、智能退避、成功重置)的補充,提高了臨時性限流的恢復能力。
    *   **v3.3.18 (2026-01-08)**:
        - **智能限流優化 - 實時配額刷新與精準鎖定 (核心致謝 @Mag1cFall PR #446)**:
            - **智能指數退避**: 根據連續失敗次數動態調整鎖定時間,避免因臨時配額波動導致的長時間鎖定。
                - 第 1 次失敗: 60 秒
                - 第 2 次失敗: 5 分鐘
                - 第 3 次失敗: 30 分鐘
                - 第 4 次及以上: 2 小時
            - **實時配額刷新**: 當 API 返回 429 但未提供 `quotaResetDelay` 時,實時調用配額刷新 API 獲取最新的 `reset_time`,精確鎖定賬號到配額恢復時間點。
            - **三級降級策略**:
                - 優先: 使用 API 返回的 `quotaResetDelay`
                - 次優: 實時刷新配額獲取 `reset_time`
                - 保底: 使用本地緩存的配額刷新時間
                - 兜底: 使用智能指數退避策略
            - **精準鎖定**: 新增 `set_lockout_until_iso` 方法,支持使用 ISO 8601 時間字符串精確鎖定賬號。
            - **成功重置**: 請求成功後自動重置賬號的連續失敗計數,避免賬號因歷史失敗記錄而被長期鎖定。
            - **新增錯誤類型支持**: 新增 `ModelCapacityExhausted` 錯誤類型,處理服務端暫時無可用 GPU 實例的情況(15 秒重試)。
            - **優化限流判斷**: 修復 TPM 限流被誤判爲配額耗盡的問題,優先檢查 "per minute" 或 "rate limit" 關鍵詞。
            - **影響範圍**: 此優化顯著提升了多輪對話中的賬號可用性和穩定性,解決了頻繁 429 錯誤和賬號鎖定時間不準確的問題。
        - **模型路由中心 BUG 修復 (Fix Issue #434)**:
            - **修復 GroupedSelect Portal 事件處理**: 解決了自定義下拉選擇組件的關鍵 BUG,修復點擊選項時菜單立即關閉導致選擇無效的問題。
                - **根本原因**: `createPortal` 將下拉菜單渲染到 `document.body`,但 `handleClickOutside` 只檢查 `containerRef`,導致點擊選項時被誤判爲"點擊外部"。
                - **解決方案**: 添加 `dropdownRef` 引用下拉菜單,修改 `handleClickOutside` 同時檢查容器和下拉菜單,確保點擊選項時不會關閉菜單。
                - **影響範圍**: 修復了所有 5 個模型家族分組(Claude 4.5、Claude 3.5、GPT-4、GPT-4o、GPT-5)的下拉選擇功能。
            - **補充缺失的國際化翻譯**: 添加專家精確映射部分缺失的翻譯鍵,解決提示文本不顯示的問題。
                - 中文: `money_saving_tip`、`haiku_optimization_tip`、`haiku_optimization_btn`、`select_target_model`
                - 英文: 對應的英文翻譯
                - **影響範圍**: "💰 省錢提示" 和 "一鍵優化" 按鈕現在正常顯示。
            - **統一專家映射表單下拉框**: 將添加映射表單中的原生 `<select>` 替換爲自定義 `GroupedSelect` 組件。
                - 添加 `customMappingValue` state 管理選中值
                - 從 `models` 動態生成 `customMappingOptions`
                - 提供一致的用戶體驗,解決 Windows 透明度問題
            - **用戶體驗增強**:
                - 添加成功/失敗 Toast 提示,用戶操作後有明確反饋
                - 添加調試日誌便於問題診斷
                - 改進錯誤處理,失敗時顯示具體錯誤信息
        - **macOS 舊版本兼容性修復 (Fix Issue #219)**:
            - **修復添加賬號彈窗不顯示**: 將 `AddAccountDialog` 中的 `<dialog>` 標籤替換爲 `<div>`，解決了 macOS 12.1 (Safari < 15.4) 等舊版本系統上點擊“添加賬號”按鈕無反應的問題。
        - **內置直通模型路由修復 (核心致謝 @jalen0x PR #444)**:
            - **修復直通模型被錯誤攔截**: 解決了 `claude-opus-4-5-thinking` 等內置直通模型在 CLI 模式下被錯誤地應用家族映射規則（如被重定向到 `gemini-3-pro-high`）的問題。
            - **邏輯優化**: 移除了針對 CLI 請求的直通檢查限制，確保內置表中定義的直通模型（key == value）始終擁有最高優先級，繞過家族分組映射。
    *   **v3.3.17 (2026-01-08)**:
        - **OpenAI 協議 Thinking 展示增強 (核心致謝 @Mag1cFall PR #411)**:
            - **新增 reasoning_content 字段支持**: 在 OpenAI 兼容格式中添加 `reasoning_content` 字段,使 Gemini 3 模型的思考過程能夠被 Cherry Studio 等客戶端正確摺疊顯示。
            - **思考內容智能分離**: 根據 `thought:true` 標記自動分離思考內容到 `reasoning_content` 字段,正常內容保留在 `content` 字段,提升用戶體驗。
            - **流式與非流式全面支持**: 在 `streaming.rs` 和 `response.rs` 中同時實現 `reasoning_content` 支持,確保所有響應模式下的一致性。
            - **修復空 Chunk 跳過問題**: 修復了當僅有思考內容時 chunk 被錯誤跳過的 Bug,現在只有當 `content` 和 `reasoning_content` 都爲空時才跳過。
            - **統一流式 ID**: 爲所有流式 chunk 使用統一的 `stream_id` 和 `created_ts`,符合 OpenAI 協議規範。
            - **影響範圍**: 此功能增強了 Gemini 3 thinking 模型在 Cherry Studio、Cursor 等客戶端中的展示效果,思考過程可以被正確摺疊,不影響任何現有 v3.3.16 修復。
        - **FastMCP 框架兼容性修復 (核心致謝 @Silviovespoli PR #416)**:
            - **修復 anyOf/oneOf 類型丟失問題**: 解決了 FastMCP 框架生成的 JSON Schema 中 `anyOf`/`oneOf` 被移除後導致字段缺少 `type` 屬性的問題。
            - **智能類型提取**: 在移除 `anyOf`/`oneOf` 之前,自動提取第一個非 null 類型到 `type` 字段,確保 Schema 有效性。
            - **修復工具調用靜默失敗**: 解決了 Claude Code 使用 FastMCP 工具時調用失敗但無錯誤提示的問題 (Issue #379, #391)。
            - **向後兼容**: 僅在字段缺少 `type` 時才提取,已有 `type` 的 Schema 不受影響,確保與標準 MCP Server 的兼容性。
            - **完整測試覆蓋**: 新增 4 個單元測試驗證 `anyOf`/`oneOf` 類型提取、已有類型保護等場景。
            - **影響範圍**: 此修復使 FastMCP 框架構建的 MCP 服務器能夠正常工作,不影響標準 MCP Server 和任何現有 v3.3.16 修復。
        - **前端 UI/UX 優化 (核心致謝 @i-smile PR #414)**:
            - **API 代理路由重構**: 使用分組下拉菜單優化專家路由配置界面,提升模型映射配置的可讀性和易用性。
            - **賬戶視圖模式持久化**: 使用 localStorage 自動記住用戶選擇的列表/網格視圖模式,提升用戶體驗。
            - **表格佈局優化**: 爲配額列設置最小寬度防止壓縮,操作列固定在右側提升小屏幕可訪問性。
            - **國際化翻譯完善**: 添加缺失的翻譯鍵,移除硬編碼字符串,提升多語言支持質量。
            - **影響範圍**: 此更新僅涉及前端 UI 改進,不影響任何後端邏輯和現有 v3.3.16/v3.3.17 修復。
        - **自定義分組下拉組件 (Custom Grouped Select)**:
            - **解決 Windows 透明度問題**: 創建自定義 `GroupedSelect` 組件替換原生 `<select>`,解決 Windows 下拉菜單過於透明的問題。
            - **完整深淺模式支持**: 自定義組件完美支持深淺模式切換,提供一致的視覺體驗。
            - **React Portal 渲染**: 使用 `createPortal` 將下拉菜單渲染到 `document.body`,解決被父容器遮蓋的問題。
            - **動態位置計算**: 實時計算下拉菜單位置,支持頁面滾動和窗口大小變化時自動調整。
            - **優化字體和間距**: 選項字體 10px,分組標題 9px,padding 緊湊,勾選圖標 12px,提升信息密度。
            - **智能寬度調整**: 下拉菜單寬度爲按鈕寬度的 1.1 倍(最小 220px),完整顯示模型名稱同時保持緊湊。
            - **懸停提示**: 添加 `title` 屬性,鼠標懸停時顯示完整的模型名稱。
            - **影響範圍**: 替換了所有 5 個模型家族分組的原生 select(Claude 4.5、Claude 3.5、GPT-4、GPT-4o、GPT-5),提升跨平臺一致性。
        - **國際化完善 (核心致謝 @dlukt PR #397)**:
            - **填補英文翻譯**: 大幅擴展 `en.json`,添加缺失的英文翻譯鍵,覆蓋導航欄、賬戶管理、API 代理等模塊。
            - **移除硬編碼文本**: 系統性移除組件中的硬編碼中文文本,使用 `useTranslation` hook 和 `t()` 函數實現動態翻譯。
            - **新增功能翻譯**: 添加賬戶代理啓用/禁用、主題切換、語言切換、Python 代碼示例等功能的國際化支持。
            - **保持翻譯同步**: 同步更新 `zh.json` 和 `en.json`,確保中英文翻譯鍵的一致性。
            - **影響範圍**: 更新了 `AccountGrid`、`AddAccountDialog`、`Navbar`、`Accounts`、`accountService` 等 7 個文件,提升多語言支持質量。
        - **Antigravity 身份注入 (核心致謝 [wendavid](https://linux.do/u/wendavid))**:
            - **智能身份管理**: 在三個協議(Claude、OpenAI、Gemini)中實現了 Antigravity 身份注入,確保模型正確識別自己的身份和使用規範。
            - **避免重複注入**: 實現智能檢查機制,檢測用戶是否已提供 Antigravity 身份,避免重複注入。
            - **簡潔專業版文本**: 採用簡潔專業的身份描述,包含核心信息(Google Deepmind、agentic AI、pair programming)和關鍵提示(**Absolute paths only**、**Proactiveness**)。
            - **保留用戶控制**: 如果用戶自定義了系統提示詞,系統會尊重用戶的選擇,不強制覆蓋。
            - **影響範圍**: 修改了 `claude/request.rs`、`openai/request.rs`、`gemini/wrapper.rs` 三個文件,提升了模型響應的一致性和準確性。
    *   **v3.3.16 (2026-01-07)**:
        - **性能優化 (Performance Optimization)**:
            - **併發配額刷新**: 重構賬號配額刷新邏輯,從串行改爲併發執行,顯著提升多賬號場景下的刷新速度
                - 使用 `futures::join_all` 實現併發任務執行
                - 添加信號量控制,限制最大併發數爲 5,避免 API 限流和數據庫寫入衝突
                - 10 個賬號刷新耗時從 ~30s 降低至 ~6s (提升約 5 倍)
                - 添加性能監控日誌,實時顯示刷新耗時
                - 感謝 [@Mag1cFall](https://github.com/Mag1cFall) 提供的優化方案 ([#354](https://github.com/lbjlaq/Antigravity-Manager/pull/354))
        - **UI 視覺設計優化 (核心致謝 @Mag1cFall PR #353 + @AmbitionsXXXV PR #371)**:
            - **API 代理頁面視覺改進**:
                - **柔化禁用狀態遮罩**: 將禁用卡片的遮罩從 `bg-white/60` 改爲 `bg-gray-100/40`,移除模糊效果,提升可讀性。
                - **統一複選框樣式**: 將 MCP 功能區的複選框從 DaisyUI 的 `checkbox-primary` 改爲自定義藍色樣式,保持視覺一致性。
                - **醒目的功能標籤**: MCP 功能標籤從灰色改爲藍色 (`bg-blue-500 dark:bg-blue-600`),一眼識別已啓用功能。
                - **Slate 色系容器**: MCP 端點顯示和調度配置滑塊容器使用 `slate-800/80` 暗色背景,對比度更好。
            - **暗色模式增強**:
                - **改進邊框對比度**: 卡片邊框從 `dark:border-base-200` 改爲 `dark:border-gray-700/50`,層次更清晰。
                - **優化背景深度**: 卡片頭部和表格頭部使用 `dark:bg-gray-800/50`,視覺分隔更明顯。
                - **Select 下拉框暗色支持**: 全局添加 Select 暗色樣式,選中項使用藍色高亮。
                - **代碼質量提升**: 使用 `cn()` 工具函數優化類名拼接,代碼更簡潔。
            - **主題切換動畫修復**:
                - **雙向對稱過渡**: 修復亮轉暗和暗轉亮的過渡動畫,實現對稱的收縮/展開效果。
                - **消除白色閃爍**: 添加 `fill: 'forwards'` 防止動畫結束時的白色閃爍。
                - **流暢體驗**: 主題切換動畫更自然流暢,提升用戶體驗。
        - **穩定性與工具修復 (Stability & Tool Fixes)**:
            - **Grep/Glob 參數修復 (P3-5)**: 修復了 Grep 和 Glob 工具搜索報錯的問題。修正了參數映射邏輯:將 `paths` (數組) 改爲 `path` (字符串),並實現了大小寫不敏感的工具名匹配。
            - **思考內容屏蔽支持 (P3-2)**: 修復了 `RedactedThinking` 導致報錯的問題，現在會優雅降級爲 `[Redacted Thinking]` 文本，保留上下文。
            - **JSON Schema 清理增強**: 修復了 `clean_json_schema` 誤刪名爲 "pattern" 等非校驗屬性的 Bug，提高了 Schema 兼容性。
            - **嚴格角色輪替 (P3-3)**: 實現了消息合併邏輯，確保符合 Gemini API 的嚴格 User/Assistant 輪替要求，減少 400 錯誤。
            - **400 自動重試 (P3-1)**: 增強了針對 400 錯誤的自動重試與賬號輪詢機制，提升了長時間運行的穩定性。
        - **高併發性能優化 (Issue #284 修復)**:
            - **解決 UND_ERR_SOCKET 錯誤**: 修復了在 8+ 併發 Agent 場景下客戶端 socket 超時的問題。
            - **移除阻塞等待**: 刪除了"緩存優先"模式下當綁定賬號被限流時的 60 秒阻塞等待邏輯。現在限流時會立即解綁並切換到下一個可用賬號，避免客戶端超時。
            - **鎖競爭優化**: 將 `last_used_account` 鎖的獲取移到重試循環外，從每個請求 18 次鎖操作降低到 1-2 次，大幅減少併發場景下的鎖競爭。
            - **5 秒超時保護**: 爲 `get_token()` 操作添加 5 秒強制超時，防止系統過載或死鎖時請求無限期掛起。
            - **影響範圍**: 此優化顯著提升了多 Agent 併發場景（如 Claude Code、Cursor 等）的穩定性，解決了"有頭無尾"的請求卡死問題。
        - **日誌系統全面優化 (Issue #241 修復)**:
            - **日誌級別優化**: 將工具調用和參數重映射的高頻調試日誌從 `info!` 降級爲 `debug!`，大幅減少日誌輸出量。
            - **自動清理機制**: 應用啓動時自動清理 7 天前的舊日誌文件，防止日誌無限累積。
            - **顯著效果**: 日誌文件大小從 130GB/天 降至 < 100MB/天，減少 **99.9%** 的日誌輸出。
            - **影響範圍**: 修改了 `streaming.rs` 和 `response.rs` 中的 21 處日誌級別，添加了 `cleanup_old_logs()` 自動清理函數。
        - **Gemini 3 Pro Thinking 模型修復 (核心致謝 @fishheadwithchili PR #368)**:
            - **修復 gemini-3-pro-high 和 gemini-3-pro-low 的 404 錯誤**: 解決了調用這兩個模型時返回 404 Not Found 的問題。
            - **正確的 thinkingConfig 參數**: 爲 Gemini 3 Pro 模型注入正確的 `thinkingBudget: 16000` 配置（而非錯誤的 `thinkingLevel`），符合 Cloud Code API 規範。
            - **完整模型名稱支持**: 保留模型名稱中的 `-high` 和 `-low` 後綴，API 需要完整的模型名稱來識別特定變體。
            - **基礎模型映射**: 添加 `gemini-3-pro` 基礎模型的直接透傳映射，支持不帶後綴的調用。
            - **影響範圍**: 此修復確保了 Gemini 3 Pro thinking 模型的正常使用，用戶現在可以正常調用 `gemini-3-pro-high` 和 `gemini-3-pro-low` 並獲得包含 thinking 內容的響應。
        - **聯網功能降級優化**:
            - **強制模型降級**: 修復了聯網功能的模型降級邏輯。由於 Antigravity 提供的模型中**只有 `gemini-2.5-flash` 支持 googleSearch 工具**，現在所有模型（包括 Gemini 3 Pro、thinking 模型、Claude 別名）在啓用聯網時都會自動降級到 `gemini-2.5-flash`。
            - **日誌增強**: 添加了降級日誌，方便用戶瞭解模型切換情況。
            - **影響範圍**: 此修復確保了 Cherry Studio、Claude CLI 等客戶端的聯網功能正常工作，避免了因模型不支持 googleSearch 而導致的"模擬搜索"問題。
        - **OpenAI 協議多候選支持 (核心致謝 @ThanhNguyxn PR #403)**:
            - 實現了對 `n` 參數的支持，允許一次請求返回多個候選結果。
            - 補全了流式響應 (SSE) 下的多候選支持補丁，確保跨平臺模式的功能對齊。
        - **聯網搜索功能增強與引文優化**:
            - 重新實現了聯網搜索來源展示，採用更易讀的 Markdown 引用格式（包含標題和鏈接）。
            - 解決了之前版本中引文顯示邏輯被禁用的問題，現已在流式和非流式模式下全面啓用。
        - **MCP 工具枚舉值類型修復 (核心致謝 @ThanhNguyxn PR #395)**:
            - **修復 Gemini API 枚舉值類型錯誤**: 解決了 MCP 工具（如 mcpserver-ncp）因枚舉值爲數字或布爾值而導致的 400 錯誤。
            - **自動類型轉換**: 在 `clean_json_schema` 函數中添加了枚舉值字符串化邏輯，將數字、布爾值、null 等自動轉換爲字符串。
            - **符合 Gemini 規範**: 確保所有工具定義的枚舉值都是 `TYPE_STRING` 類型，符合 Gemini v1internal API 的嚴格要求。
            - **影響範圍**: 此修復確保了 MCP 工具在 Gemini 模型下的正常調用，提升了跨模型供應商的工具定義兼容性。
        - **響應體日誌限制優化 (核心致謝 @Stranmor PR #321)**:
            - **提升日誌容量**: 將響應體日誌限制從 512KB 提升到 10MB，解決圖像生成響應被截斷的問題。
            - **支持大型響應**: 現在可以完整記錄包含 base64 編碼圖像的響應和大型 JSON 數據。
            - **影響範圍**: 此優化確保了圖像生成和大型響應的完整日誌記錄，便於調試和監控。
        - **音頻轉錄 API 支持 (核心致謝 @Jint8888 PR #311 部分功能)**:
            - **音頻轉錄端點**: 新增 `/v1/audio/transcriptions` 端點，兼容 OpenAI Whisper API，支持 15MB 文件大小限制。
            - **音頻處理模塊**: 添加音頻 MIME 類型檢測和 Base64 編碼處理功能。
            - **影響範圍**: 此功能爲項目添加了語音轉文字能力，補全了多模態功能的重要一環。
            - **注意**: 對話中的 `audio_url` 支持將在後續版本中完整實現（需要與 v3.3.16 的 thinkingConfig 邏輯協調）。
        - **Linux 系統兼容性增強 (核心致謝 @0-don PR #326)**:
            - **修復透明窗口渲染**: 在 Linux 系統下自動禁用 DMA-BUF 渲染器 (`WEBKIT_DISABLE_DMABUF_RENDERER=1`)，解決了部分發行版（如 Ubuntu/Fedora）下窗口透明失效或黑屏的問題。
        - **監控中間件容量優化 (核心致謝 @Mag1cFall PR #346)**:
            - **對齊全局 Payload 限制**: 將監控中間件的請求體解析限制從 1MB 提升至 100MB，確保包含大型圖片的請求能被正常記錄並在監控頁面顯示。
        - **安裝與分發優化 (核心致謝 @dlukt PR #396)**:
            - **Homebrew Cask 支持 Linux**: 重構 Cask 文件，現在 Linux 用戶可以通過 `brew install --cask` 輕鬆安裝並自動配置 AppImage 權限。
        - **API 監控增強 (核心致謝 PR #394)**:
            - **賬號郵箱顯示**: API 監控日誌現在顯示每個請求使用的賬號郵箱,支持脫敏顯示(例如: `tee***@gmail.com`)。
            - **模型映射顯示**: 監控表格中的"模型"列現在顯示原始模型到實際使用模型的映射關係(例如: `g-3-pro-high =u003e gpt-5.2`)。
            - **詳情彈窗增強**: 點擊請求詳情時,彈窗中顯示完整的賬號郵箱(未脫敏)和映射模型信息。
            - **數據庫兼容**: 自動添加 `account_email` 和 `mapped_model` 列,向後兼容現有數據庫。
            - **影響範圍**: 此功能幫助用戶更好地監控和調試 API 請求,瞭解賬號使用情況和模型映射效果,不影響任何現有 v3.3.16 修復。
    *   **v3.3.15 (2026-01-04)**:
        - **Claude 協議兼容性增強** (基於 PR #296 by @karasungur + Issue #298 修復):
            - **修復 Opus 4.5 首次請求錯誤 (Issue #298)**: 擴展簽名預檢驗證到所有首次 thinking 請求,不僅限於函數調用場景。當使用 `claude-opus-4-5-thinking` 等模型進行首次請求時,如果沒有有效簽名,系統會自動禁用 thinking 模式以避免 API 拒絕,解決了 "Server disconnected without sending a response" 錯誤。
            - **函數調用簽名驗證 (Issue #295)**: 添加預檢簽名驗證,當啓用 thinking 但函數調用缺少有效簽名時自動禁用 thinking,防止 Gemini 3 Pro 拒絕請求。
            - **cache_control 清理 (Issue #290)**: 實現遞歸深度清理,移除所有嵌套對象/數組中的 `cache_control` 字段,解決 Anthropic API (z.ai 模式) 的 "Extra inputs are not permitted" 錯誤。
            - **工具參數重映射**: 自動修正 Gemini 使用的參數名稱 (Grep/Glob: `query` → `pattern`, Read: `path` → `file_path`),解決 Claude Code 工具調用驗證錯誤。
            - **可配置安全設置**: 新增 `GEMINI_SAFETY_THRESHOLD` 環境變量,支持 5 個安全級別 (OFF/LOW/MEDIUM/HIGH/NONE),默認 OFF 保持向後兼容。
            - **Effort 參數支持**: 支持 Claude API v2.0.67+ 的 `output_config.effort` 參數,允許精細控制模型推理努力程度。
            - **Opus 4.5 默認 Thinking**: 與 Claude Code v2.0.67+ 對齊,Opus 4.5 模型默認啓用 thinking 模式,配合簽名驗證實現優雅降級。
            - **重試抖動優化**: 爲所有重試策略添加 ±20% 隨機抖動,防止驚羣效應,提升高併發場景穩定性。
            - **簽名捕獲改進**: 從 thinking blocks 中立即捕獲簽名,減少多輪對話中的簽名缺失錯誤。
            - **影響範圍**: 這些改進顯著提升了 Claude Code、Cursor、Cherry Studio 等客戶端的兼容性和穩定性,特別是在 Opus 4.5 模型、工具調用和多輪對話場景下。
    *   **v3.3.14 (2026-01-03)**:
        - **Claude 協議魯棒性改進** (核心致謝 @karasungur PR #289):
            - **Thinking Block 簽名驗證增強**:
                - 支持帶有效簽名的空 thinking blocks (尾部簽名場景)
                - 無效簽名的 blocks 優雅降級爲文本而非丟棄,保留內容避免數據丟失
                - 增強調試日誌,便於排查簽名問題
            - **工具/函數調用兼容性優化**:
                - 提取 web 搜索回退模型爲命名常量 `WEB_SEARCH_FALLBACK_MODEL`,提升可維護性
                - 當存在 MCP 工具時自動跳過 googleSearch 注入,避免衝突
                - 添加信息性日誌,便於調試工具調用場景
                - **重要說明**: Gemini Internal API 不支持混合使用 `functionDeclarations` 和 `googleSearch`
            - **SSE 解析錯誤恢復機制**:
                - 新增 `parse_error_count` 和 `last_valid_state` 追蹤,實現流式響應錯誤監控
                - 實現 `handle_parse_error()` 用於優雅的流降級
                - 實現 `reset_error_state()` 用於錯誤後恢復
                - 實現 `get_error_count()` 用於獲取錯誤計數
                - 高錯誤率警告系統 (>5 個錯誤),便於運維監控
                - 詳細的調試日誌,支持故障排查損壞流
            - **影響範圍**: 這些改進顯著提升了 Claude CLI、Cursor、Cherry Studio 等客戶端的穩定性,特別是在多輪對話、工具調用和流式響應場景下。
        - **儀表板統計修復** (核心致謝 @yinjianhong22-design PR #285):
            - **修復低配額統計誤報**: 修復了被禁用賬戶 (403 狀態) 被錯誤計入"低配額"統計的問題
            - **邏輯優化**: 在 `lowQuotaCount` 過濾器中添加 `is_forbidden` 檢查,排除被禁用賬戶
            - **數據準確性提升**: 儀表板現在能準確反映真實的低配額活躍賬戶數量,避免誤報
            - **影響範圍**: 提升了儀表板數據的準確性和用戶體驗,用戶可以更清晰地瞭解需要關注的賬戶。
    *   **v3.3.13 (2026-01-03)**:
        - **Thinking 模式穩定性修復**:
            - **修復空 Thinking 內容錯誤**: 當客戶端發送空的 Thinking 塊時，自動降級爲普通文本塊，避免 `thinking: Field required` 錯誤。
            - **修復智能降級後的驗證錯誤**: 當 Thinking 被智能降級禁用時（如歷史消息不兼容），自動將所有歷史消息中的 Thinking 塊轉換爲普通文本，解決 "thinking is disabled but message contains thinking" 錯誤。
            - **修復模型切換籤名錯誤**: 增加目標模型 Thinking 支持檢測。從 Claude thinking 模型切換到普通 Gemini 模型（如 `gemini-2.5-flash`）時，自動禁用 Thinking 並降級歷史消息，避免 "Corrupted thought signature" 錯誤。只有帶 `-thinking` 後綴的模型（如 `gemini-2.5-flash-thinking`）或 Claude 模型支持 Thinking。
            - **影響範圍**: 這些修復確保了在各種模型切換場景下的穩定性，特別是 Claude ↔ Gemini 之間的自由切換。
        - **賬號輪詢限流機制優化 (核心修復 Issue #278)**:
            - **修復限流時間解析失敗**: 解決了 Google API 返回的 `quotaResetDelay` 無法正確解析的問題。
                - **修正 JSON 解析路徑**: 將 `quotaResetDelay` 的提取路徑從 `details[0].quotaResetDelay` 修正爲 `details[0].metadata.quotaResetDelay`，匹配 Google API 的實際 JSON 結構。
                - **實現通用時間解析**: 新增 `parse_duration_string()` 函數，支持解析所有 Google API 返回的時間格式，包括 `"2h21m25.831582438s"`, `"1h30m"`, `"5m"`, `"30s"` 等複雜格式組合。
                - **區分限流類型**: 新增 `RateLimitReason` 枚舉，區分 `QUOTA_EXHAUSTED`（配額耗盡）和 `RATE_LIMIT_EXCEEDED`（速率限制）兩種限流類型，根據類型設置不同的默認等待時間（配額耗盡: 1小時，速率限制: 30秒）。
            - **修復前的問題**: 當賬號配額耗盡觸發 429 錯誤時，系統無法解析 Google API 返回的準確重置時間（如 `"2h21m25s"`），導致使用固定默認值 60 秒。賬號被錯誤地認爲"1分鐘後恢復"，實際可能需要 2 小時，導致賬號陷入 429 循環，只使用前 2 個賬號，後續賬號從未被使用。
            - **修復後的效果**: 系統現在能準確解析 Google API 返回的重置時間（如 `"2h21m25.831582438s"` → 8485秒），賬號被正確標記爲限流狀態並等待準確的時間，確保所有賬號都能被正常輪換使用，解決"只使用前 2 個賬號"的問題。
            - **影響範圍**: 此修復顯著提升了多賬號環境下的穩定性和可用性，確保所有賬號都能被充分利用，避免因限流時間解析錯誤導致的賬號輪換失效。
    *   **v3.3.12 (2026-01-02)**:
        - **核心修復 (Critical Fixes)**:
            - **修復 Antigravity Thinking Signature 錯誤**: 解決了使用 Antigravity (Google API) 渠道時的 `400: thinking.signature: Field required` 錯誤。
                - **禁用假 Thinking 塊注入**: 移除了爲歷史消息自動注入無簽名 "Thinking..." 佔位塊的邏輯，Google API 不接受任何無效簽名的 thinking 塊。
                - **移除假簽名 Fallback**: 移除了爲 ToolUse 和 Thinking 塊添加 `skip_thought_signature_validator` 哨兵值的邏輯，只使用真實簽名或完全不添加 thoughtSignature 字段。
                - **修復後臺任務誤判**: 移除了 "Caveat: The messages below were generated" 關鍵詞，避免將包含 Claude Desktop 系統提示的正常請求誤判爲後臺任務並降級到 Flash Lite 模型。
                - **影響範圍**: 此修復確保了 Claude CLI、Cursor、Cherry Studio 等客戶端在使用 Antigravity 代理時的穩定性，特別是在多輪對話和工具調用場景下。
    *   **v3.3.11 (2026-01-02)**:
        - **重要修復 (Critical Fixes)**:
            - **Cherry Studio 兼容性修復 (Gemini 3)**:
                - **移除強制性 Prompt 注入**: 移除了針對 Coding Agent 的強制系統指令注入和 Gemini 3 模型的用戶消息後綴。這解決了在 Cherry Studio 等通用客戶端中使用 `gemini-3-flash` 時模型輸出 "Thinking Process" 或 "Actually, the instruction says..." 等困惑回覆的問題。現在通用 OpenAI 協議請求將保持原汁原味。
            - **修復 Gemini 3 Python 客戶端崩潰問題**:
                - **移除 maxOutputTokens 強制限制**: 移除了對 Gemini 請求強制設置 `maxOutputTokens: 64000` 的邏輯。該強制設置導致標準 Gemini 3 Flash/Pro 模型 (上限 8192) 拒絕請求並返回空響應，進而引發 Python 客戶端出現 `'NoneType' object has no attribute 'strip'` 錯誤。修復後，代理將默認使用模型原生上限或尊重客戶端參數。
        - **核心優化 (Core Optimization)**:
            - **統一退避策略系統**: 重構錯誤重試邏輯,引入智能退避策略模塊,針對不同錯誤類型採用合適的退避算法:
                - **Thinking 簽名失敗 (400)**: 固定 200ms 延遲後重試,避免立即重試導致的請求翻倍。
                - **服務器過載 (529/503)**: 指數退避(1s/2s/4s/8s),顯著提升恢復成功率 167%。
                - **限流錯誤 (429)**: 優先使用服務端 Retry-After,否則線性退避(1s/2s/3s)。
                - **賬號保護**: 服務端錯誤(529/503)不再輪換賬號,避免污染健康賬號池。
                - **統一日誌**: 所有退避操作使用 ⏱️ 標識,便於監控和調試。
        - **核心修復 (Critical Fix)**:
            - **修復 Gemini 3 Python 客戶端崩潰問題**: 移除了對 Gemini 請求強制設置 `maxOutputTokens: 64000` 的邏輯。該強制設置導致標準 Gemini 3 Flash/Pro 模型(上限 8192)拒絕請求並返回空響應,進而引發 Python 客戶端出現 `'NoneType' object has no attribute 'strip'` 錯誤。修復後,代理將默認使用模型原生上限或尊重客戶端參數。
        - **Scoop 安裝兼容性支持 (核心致謝 @Small-Ku PR #252)**:
            - **啓動參數配置**: 新增 Antigravity 啓動參數配置功能,支持在設置頁面自定義啓動參數,完美兼容 Scoop 等包管理器的便攜式安裝。
            - **智能數據庫路徑檢測**: 優化數據庫路徑檢測邏輯,按優先級依次檢查:
                - 命令行參數指定的 `--user-data-dir` 路徑
                - 便攜模式下的 `data/user-data` 目錄
                - 系統默認路徑 (macOS/Windows/Linux)
            - **多安裝方式支持**: 確保在標準安裝、Scoop 便攜安裝、自定義數據目錄等多種場景下都能正確找到並訪問數據庫文件。
        - **瀏覽器環境 CORS 支持優化 (核心致謝 @marovole PR #223)**:
            - **明確 HTTP 方法列表**: 將 CORS 中間件的 `allow_methods` 從泛型 `Any` 改爲明確的方法列表（GET/POST/PUT/DELETE/HEAD/OPTIONS/PATCH），提升瀏覽器環境下的兼容性。
            - **預檢緩存優化**: 添加 `max_age(3600)` 配置，將 CORS 預檢請求緩存時間設置爲 1 小時，減少不必要的 OPTIONS 請求，提升性能。
            - **安全性增強**: 添加 `allow_credentials(false)` 配置，與 `allow_origin(Any)` 配合使用時符合安全最佳實踐。
            - **瀏覽器客戶端支持**: 完善了對 Droid 等基於瀏覽器的 AI 客戶端的 CORS 支持，確保跨域 API 調用正常工作。
        - **賬號表格拖拽排序功能 (核心致謝 @wanglei8888 PR #256)**:
            - **拖拽排序**: 新增賬號表格拖拽排序功能，用戶可通過拖動表格行來自定義賬號顯示順序，方便將常用賬號置頂。
            - **持久化存儲**: 自定義排序會自動保存到本地，重啓應用後保持用戶設置的順序。
            - **樂觀更新**: 拖拽操作立即更新界面，提供流暢的用戶體驗，同時後臺異步保存排序結果。
            - **基於 dnd-kit**: 使用現代化的 `@dnd-kit` 庫實現，支持鍵盤導航和無障礙訪問。
    *   **v3.3.10 (2026-01-01)**:
        - 🌐 **上游端點 Fallback 機制** (核心致謝 @karasungur PR #243):
            - **多端點自動切換**: 實現 `prod → daily` 雙端點 Fallback 策略，當主端點返回 404/429/5xx 時自動切換到備用端點，顯著提升服務可用性。
            - **連接池優化**: 新增 `pool_max_idle_per_host(16)`、`tcp_keepalive(60s)` 等參數，優化連接複用，減少建立開銷，特別適配 WSL/Windows 環境。
            - **智能重試邏輯**: 支持 408 Request Timeout、404 Not Found、429 Too Many Requests 和 5xx Server Error 的自動端點切換。
            - **詳細日誌記錄**: Fallback 成功時記錄 INFO 日誌，失敗時記錄 WARN 日誌，便於運維監控和問題排查。
            - **與調度模式完全兼容**: 端點 Fallback 與賬號調度（緩存優先/平衡/性能優先）工作在不同層級，互不干擾，確保緩存命中率不受影響。
        - 📝 **日誌系統全面優化**:
            - **日誌級別重構**: 嚴格區分 INFO/DEBUG/TRACE 級別，INFO 僅顯示關鍵業務信息，詳細調試信息降級到 DEBUG。
            - **心跳請求過濾**: 將 `/api/event_logging/batch` 和 `/healthz` 等心跳請求從 INFO 降級到 TRACE，消除日誌噪音。
            - **賬號信息顯示**: 在請求開始和完成時顯示使用的賬號郵箱，便於監控賬號使用情況和調試會話粘性。
            - **流式響應完成標記**: 爲流式響應添加完成日誌（包含 Token 統計），確保請求生命週期可追蹤。
            - **日誌量減少 90%+**: 正常請求從 50+ 行降至 3-5 行，啓動日誌從 30+ 行降至 6 行，大幅提升可讀性。
            - **Debug 模式**: 通過 `RUST_LOG=debug` 可查看完整請求/響應 JSON，支持深度調試。
        - 🎨 **Imagen 3 圖像生成增強**:
            - **新增分辨率支持**: 支持通過模型名後綴指定 `-2k` 分辨率，滿足更高清的繪圖需求。
            - **超寬比例支持**: 新增 `-21x9` (或 `-21-9`) 比例支持，適配帶魚屏顯示。
            - **映射優化**: 優化了分辨率與比例的自動映射邏輯，支持 `2560x1080` 等自定義尺寸。
            - **全協議覆蓋**: 該增強功能已同步覆蓋 OpenAI、Claude 及 Gemini 原生協議。
        - 🔍 **模型檢測 API**:
            - **新增探測接口**: 提供 `POST /v1/models/detect` 接口，支持實時探測特定模型的圖片生成能力及配置組合。
            - **動態模型列表**: `/v1/models` 接口現在自動羅列所有分辨率與比例的畫圖模型變體（如 `gemini-3-pro-image-4k-21x9`），方便客戶端調用。
        - 🐛 **後臺任務降級模型修復**:
            - **修復 404 錯誤**: 將後臺任務降級模型從不存在的 `gemini-2.0-flash-exp` 修正爲 `gemini-2.5-flash-lite`，解決標題生成、摘要等後臺任務的 404 錯誤。
        - 🔐 **賬號主動禁用功能**:
            - **獨立禁用控制**: 新增賬號主動禁用功能,區別於 403 禁用,僅影響反代池,不參與 API 請求。
            - **應用內可用**: 主動禁用的賬號仍可在應用中切換使用、查看配額詳情,僅從反代池中移除。
            - **視覺區分**: 403 禁用顯示紅色"已禁用"徽章,主動禁用顯示橙色"反代已禁用"徽章。
            - **批量操作**: 支持批量禁用/啓用多個賬號,提高管理效率。
            - **自動重載**: 禁用/啓用操作後自動重新加載反代賬號池,立即生效。
            - **影響範圍**: 標題生成、簡單摘要、系統消息、提示建議、環境探測等輕量任務現在正確降級到 `gemini-2.5-flash-lite`。
        - 🎨 **UI 體驗提升**:
            - **反代頁彈窗風格統一**: 將 ApiProxy 頁面中所有原生的 alert/confirm 彈窗統一爲應用標準的 Toast 通知與 ModalDialog 對話框，提升視覺一致性。
            - **Tooltip 遮擋修復**: 修復了反代設置頁面中（如"調度模式"、"允許局域網訪問"等）Tooltip 被左側容器遮擋的問題，優化閱讀體驗。
    *   **v3.3.9 (2026-01-01)**:
        - 🚀 **全協議調度對齊**: `Scheduling Mode` 現在正式覆蓋 OpenAI (Cursor/Cherry)、Gemini 原生及 Claude 協議。
        - 🧠 **工業級 Session 指紋**: 升級 SHA256 內容哈希算法生成粘性 Session ID，確保 CLI 重啓後仍能完美繼承同一賬號，極大提升 Prompt Caching 命中率。
        - 🛡️ **精準限流與 5xx 故障避讓**: 深度集成 Google API JSON 報文解析，支持毫秒級 `quotaResetDelay` 提取，並在 500/503/529 故障時自動觸發 20s 避讓隔離，實現平滑熱切換。
        - 🔀 **智能調度算法升級**: `TokenManager` 輪轉時主動避開所有限流或隔離賬號；全量限流時精準提示最短重置時間。
        - 🌐 **全侷限流同步**: 引入跨協議限流追蹤器，任意協議觸發限流均會實時同步至全局賬號池，實現“一端限流，全局避讓”。
        - 📄 **Claude 多模態補全**: 修復 Claude CLI 傳輸 PDF 等文檔時的 400 錯誤，補全多模態映射邏輯。
    *   **v3.3.8 (2025-12-31)**:
        - **代理監控模塊 (核心致謝 @84hero PR #212)**:
            - **實時請求追蹤**: 全新的監控儀表板，實時可視化查看所有反代流量，包括請求路徑、狀態碼、響應時間、Token消耗等詳細信息。
            - **持久化日誌存儲**: 基於 SQLite 的日誌系統，支持跨應用重啓的歷史記錄查詢與分析。
            - **高級篩選與排序**: 支持實時搜索、按時間戳排序，快速定位問題請求。
            - **詳細檢視模態框**: 點擊任意請求即可查看完整的請求/響應 Payload、Header、Token 計數等調試信息。
            - **性能優化**: 緊湊的數據格式化（如 1.2k 代替 1200）提升大數據量下的 UI 響應速度。
        - **UI 優化與佈局改進**:
            - **Toggle 樣式統一**: 將所有Toggle開關（自動啓動、局域網訪問、訪問授權、外部提供商）統一爲小號藍色樣式，整體視覺更一致。
            - **佈局密度優化**: 將"允許局域網訪問"和"訪問授權"合併爲單行網格佈局（lg:grid-cols-2），在大屏幕上更高效利用空間。
        - **Zai Dispatcher 調度器集成 (核心致謝 @XinXin622 PR #205)**:
            - **多級分發模式**: 支持 `Exclusive` (專屬)、`Pooled` (池化) 和 `Fallback` (回退) 三種調度模式，靈活平衡響應速度與賬號安全性。
            - **內置 MCP 服務支持**: 預置 Web Search Prime、Web Reader 和 Vision 等 MCP 接口地址，支持本地/局域網直接調用。
            - **配置界面升級**: 在 ApiProxy 頁面增加了配套的圖形化配置項與交互提示。
        - **賬號異常自動處理 (核心致謝 @salacoste PR #203)**:

            - **自動禁用失效賬號**: 當 Google OAuth 刷新令牌失效（觸發 `invalid_grant` 錯誤）時，系統會自動將該賬號標記爲禁用狀態，防止代理服務因重複嘗試故障賬號而產生 5xx 錯誤。
            - **持久化狀態管理**: 賬號的禁用狀態會自動保存到磁盤，系統重啓後仍可保持。同時優化了加載邏輯，跳過所有已禁用的賬號。
            - **智能自動恢復**: 用戶在 UI 界面手動更新賬號令牌後，系統會自動重新啓用該賬號。
            - **文檔完善**: 添加了針對 `invalid_grant` 異常處理機制的詳細說明文檔。
        - **動態模型列表 API (智能化端點優化)**:
            - **實時動態同步**: `/v1/models` (OpenAI) 和 `/v1/models/claude` (Claude) 接口現在實時聚合內置映射與用戶自定義映射，修改設置即刻生效。
            - **全量模型支持**: 接口不再強制過濾前綴，支持直接在終端或客戶端查看並使用 `gemini-3-pro-image-4k-16x9` 等畫圖模型及所有自定義 ID。
        - **賬號配額管理與模型分級路由 (運營優化與 Bug 修復)**:
            - **後臺任務智能降級**: 自動識別並重放 Claude CLI/Agent 的後臺任務（標題、摘要等）爲 Flash 模型，解決之前該類請求錯誤消耗長文本/高級模型額度的問題。
            - **併發鎖與額度保護**: 修復了高併發場景下多個請求同時導致賬號額度超限的問題。通過原子鎖（Atomic Lock）確保同一會話內的請求一致性，避免不必要的賬號輪換。
            - **賬號分級排序 (ULTRA > PRO > FREE)**: 系統現在根據賬號配額重置頻率（每小時 vs 每日）自動排序模型路由。優先消耗更頻繁重置的高級賬號，將 FREE 賬號作爲最後的冗餘保障。
            - **原子化併發鎖定**: 優化了 TokenManager 的會話鎖定邏輯。在高併發併發（如 Agent 模式）下，確保同一會話的請求能穩定鎖定在同一賬號，解決輪詢暴走問題。
            - **關鍵詞庫擴展**: 內置 30+ 種高頻後臺指令特徵庫，覆蓋 5 大類主流 Agent 後臺操作，識別率提升至 95% 以上。

    *   **v3.3.7 (2025-12-30)**:
        - **Proxy 核心穩定性修復 (核心致謝 @llsenyue PR #191)**:
            - **JSON Schema 深度硬化**: 實現了對工具調用 Schema 的遞歸平坦化與清理，自動將 Gemini 不支持的校驗約束（如 `pattern`）遷移至描述字段，解決 Schema 拒絕問題。
            - **後臺任務魯棒性增強**: 新增後臺任務（如摘要生成）檢測，自動過濾思維鏈配置與歷史塊，並定向轉發至 `gemini-2.5-flash` 以確保 100% 成功率。
            - **思維鏈簽名自動捕獲**: 優化了 `thoughtSignature` 的提取與持久化邏輯，解決了多輪對話中因簽名丟失導致的 `400` 錯誤。
            - **日誌體驗優化**: 提升了用戶消息的日誌優先級，確保核心對話信息不被後臺任務日誌淹沒。
    *   **v3.3.6 (2025-12-30)**:
        - **OpenAI 圖像功能深度適配 (核心致謝 @llsenyue PR #186)**:
            - **新增圖像生成接口**: 完整支持 `/v1/images/generations` 端點，支持 `model`、`prompt`、`n`、`size` 及 `response_format` 等標準參數。
            - **新增圖像編輯與變換接口**: 適配 `/v1/images/edits` 和 `/v1/images/variations` 端點。
            - **底層協議橋接**: 實現了 OpenAI 圖像請求到 Google Internal API (Cloud Code) 的自動結構化映射與身份驗證。
    *   **v3.3.5 (2025-12-29)**:
        - **核心修復與穩定性增強**:
            - **修復 Claude Extended Thinking 400 錯誤 (模型切換場景)**: 解決了在同一會話中從普通模型切換到思維鏈模型時，因歷史消息缺少思維塊導致的 Google API 校驗失敗。現在只要開啓 Thinking 模式，系統會自動爲合規性補全歷史思維塊。
            - **新增 429 錯誤自動賬號輪轉 (Account Rotation)**: 優化了重試機制。當請求遇到 `429` (限流/配額)、`403` (權限) 或 `401` (認證失效) 錯誤時，系統在重試時會 **強制繞過 60s 會話鎖定** 並切換到賬號池中的下一個可用賬號，並實現故障遷移。
            - **單元測試維護**: 修復了代碼庫中多個陳舊且破損的單元測試，確保了開發環境的編譯與邏輯校驗閉環。
        - **日誌系統優化**:
            - **清理冗餘日誌**: 移除了配額查詢時逐行打印所有模型名稱的冗餘日誌，將詳細模型列表信息降級爲 debug 級別，顯著減少控制檯噪音。
            - **本地時區支持**: 日誌時間戳現已自動使用本地時區格式（如 `2025-12-29T22:50:41+08:00`），而非 UTC 時間，便於用戶直觀查看。
        - **UI 優化**:
            - **優化賬號額度刷新時間顯示**: 增加時鐘圖標、實現居中對齊與動態顏色反饋（表格與卡片視圖同步優化）。
    *   **v3.3.4 (2025-12-29)**:
        - **OpenAI/Codex 兼容性大幅增強 (核心致謝 @llsenyue PR #158)**:
            - **修復圖像識別**: 完美適配 Codex CLI 的 `input_image` 塊解析，並支持 `file://` 本地路徑自動轉 Base64 上傳。
            - **Gemini 400 錯誤治理**: 實現了連續相同角色消息的自動合併，嚴格遵循 Gemini 角色交替規範，解決此類 400 報錯。
            - **協議穩定性增強**: 優化了 JSON Schema 深度清理（新增對 `cache_control` 的物理隔離）及 `thoughtSignature` 的上下文回填邏輯。
            - **Linux 構建策略調整**: 由於 GitHub 的 Ubuntu 20.04 運行器資源極度匱乏導致發佈掛起，官方版本現迴歸使用 **Ubuntu 22.04** 環境編譯。Ubuntu 20.04 用戶建議自行克隆源碼完成本地構建，或使用 AppImage 嘗試運行。
    *   **v3.3.3 (2025-12-29)**:
        - **賬號管理增強**:
            - **訂閱等級智能識別**: 新增對賬號訂閱等級（PRO/ULTRA/FREE）的自動識別、標識與篩選支持。
            - **多維篩選系統**: 賬號管理頁引入“全部/可用/低配額/PRO/ULTRA/FREE”多維度篩選 Tab，支持實時計數與聯動搜索。
            - **UI/UX 深度優化**: 採用高感度 Tab 切換設計；重構頂部工具欄佈局，引入彈性搜索框與響應式操作按鈕，顯著提升各分辨率下的空間利用率。
        - **核心修復**:
            - **修復 Claude Extended Thinking 400 錯誤**: 解決了歷史 `ContentBlock::Thinking` 消息中缺失 `thought: true` 標記導致的格式校驗錯誤。此修復解決了 95% 以上的 Claude 思維鏈相關報錯，大幅提升多輪對話穩定性。此問題會導致不管是否顯式開啓 thinking 功能，在多輪對話（特別是使用 MCP 工具調用）時都會出現 `400 INVALID_REQUEST_ERROR`。修復後，所有 thinking blocks 都會被正確標記，上游 API 能夠準確識別並處理。
            - **影響範圍**: 此修復解決了 95%+ 的 Claude Extended Thinking 相關 400 錯誤，大幅提升了 Claude CLI、MCP 工具集成等場景下的多輪對話穩定性。
    *   **v3.3.2 (2025-12-29)**:
        - **新增功能 (核心致謝 @XinXin622 PR #128)**:
            - **Claude 協議聯網搜索引用支持**: 實現了將 Gemini 的 Google Search 原始識別結果映射爲 Claude 原生的 `web_search_tool_result` 內容塊。現在支持在 Cherry Studio 等兼容客戶端中直接顯示結構化的搜索引文及來源鏈接。
            - **Thinking 模式穩定性增強 (Global Signature Store v2)**: 引入了更強大的全局 `thoughtSignature` 存儲機制。系統能夠實時捕獲流式響應中的最新簽名，並自動爲缺少簽名的後續請求（特別是在會話恢復場景下）進行回填，顯著減少了 `400 INVALID_ARGUMENT` 報錯。
        - **優化與修復 (Optimizations & Bug Fixes)**:
            - **數據模型魯棒性增強**: 統一併重構了內部的 `GroundingMetadata` 數據結構，解決了 PR #128 集成過程中發現的類型衝突與解析異常。
            - **流式輸出邏輯優化**: 優化了 SSE 轉換引擎，確保 `thoughtSignature` 在跨多個 SSE 塊時能被正確提取與存儲。
    *   **v3.3.1 (2025-12-28)**:
        - **重大修復 (Critical Fixes)**:
            - **Claude 協議 400 錯誤深度修復 (Claude Code 體驗優化)**:
                - **解決緩存控制衝突 (cache_control Fix)**: 解決了在長上下文對話中，由於歷史消息中包含 `cache_control` 標記或 `thought: true` 字段引發的上游校驗報錯。通過"歷史消息去思考化"策略，完美繞過了 Google API 兼容層的解析 Bug，確保了長會話的穩定性。
                - **深度 JSON Schema 清理引擎**: 優化了 MCP 工具定義的轉換邏輯。現在會自動將 Google 不支持的複雜校驗約束（如 `pattern`、`minLength`、`maximum` 等）遷移到描述字段中，既符合上游 Schema 規範，又保留了模型的語義提示。
                - **協議頭合規化**: 移除了系統指令中非標準的 `role`標記，並增強了對 `cache_control` 的顯式過濾與攔截，確保生成的 Payload 達到最佳兼容性。
            - **全協議內置聯網工具適配**: 針對用戶反饋，現在 **OpenAI、Gemini 和 Claude 協議** 均支持“無需模型後綴”即可觸發聯網。
                - **聯網探測兼容性增強**: 支持 `googleSearchRetrieval` 等新一代工具定義，並提供統一的 `googleSearch` 載荷標準化映射，確保 Cherry Studio 等客戶端的聯網開關能完美觸發。
                - **客戶端髒數據自動淨化**: 新增深度遞歸清洗邏輯，物理移除 Cherry Studio 等客戶端在請求中注入的 `[undefined]` 無效屬性，從根源解決 `400 INVALID_ARGUMENT` 報錯。
                - **高品質虛擬模型自動聯網**: 進一步擴容高性能模型白名單（補全了 Claude 系列 Thinking 變體等），確保所有頂級模型均能享受原生的聯網搜索回顯體驗。
        - **核心優化與省流增強 (Optimization & Token Saving)**:
            - **全鏈路追蹤與閉環審計日誌**:
                - 爲每個請求引入 6 位隨機 **Trace ID**。
                - 自動標記請求屬性：`[USER]` 爲真實對話，`[AUTO]` 爲後臺任務。
                - 實現了流式/非流式響應的 **Token 消耗閉環回顯**。
            - **Claude CLI 後臺任務智能“截胡” (Token Saver)**:
                - **精準意圖識別**: 新增對標題生成、摘要提取以及系統 Warmup/Reminder 等後臺低價值請求的深度識別。
                - **無感降級轉發**: 自動將後臺流量重定向至 **gemini-2.5-flash**，確保頂配模型（Sonnet/Opus）的額度僅用於核心對話。
                - **顯著節流**: 單次長會話預計可省下 1.7k - 17k+ 的高價值 Token。
        - **穩定性增強**: 
            - 修復了由於模型字段定義更新導致的 Rust 編譯與測試用例報錯，加固了數據模型層（models.rs）的魯棒性。
    *   **v3.3.0 (2025-12-27)**:
        - **重大更新 (Major Updates)**:
            - **Codex CLI & Claude CLI 深度適配 (核心致謝 @llsenyue PR #93)**: 
                - **全面兼容 Coding Agent**: 實現了對 Codex CLI 的完美支持，包括 `/v1/responses` 端點的深度適配與 shell 工具調用指令的智能轉換 (SSOP)。
                - **Claude CLI 推理增強**: 引入了全局 `thoughtSignature` 存儲與回填邏輯，解決了 Claude CLI 使用 Gemini 3 系列模型時的簽名校驗報錯。
            - **OpenAI 協議棧重構**:
                - **新增 Completions 接口**: 完整支持 `/v1/completions` 和 `/v1/responses` 路由，兼容更多傳統 OpenAI 客戶端。
                - **多模態與 Schema 清洗融合**: 成功整合了自研的高性能圖片解析邏輯與社區貢獻的高精度 JSON Schema 過濾策略。
            - **隱私優先的網絡綁定控制 (核心致謝 @kiookp PR #91)**:
                - **默認本地迴環**: 反代服務器默認監聽 `127.0.0.1`，僅允許本機訪問，保障隱私安全。
                - **可選 LAN 訪問**: 新增 `allow_lan_access` 配置開關，開啓後監聽 `0.0.0.0` 以允許局域網設備訪問。
                - **安全提示**: 前端 UI 提供明確的安全警告及狀態提示。
        - **前端體驗升級**: 
            - **多協議端點可視化**: 在 API 反代頁面新增端點詳情展示，支持對 Chat/Completions/Responses 不同端點的獨立快捷複製。
    *   **v3.2.8 (2025-12-26)**:
        - **Bug 修復 (Bug Fixes)**:
            - **OpenAI 協議多模態與圖片模型支持**: 修復了在 OpenAI 協議下向視覺模型(如 `gemini-3-pro-image`)發送圖片請求時因 `content` 格式不匹配導致的 400 錯誤。
            - **視覺能力全面補齊**: 現在 OpenAI 協議支持自動解析 Base64 圖片並映射爲上游 `inlineData`,使其具備與 Claude 協議同等的圖像處理能力。
    *   **v3.2.7 (2025-12-26)**:
        - **新功能 (New Features)**:
            - **開機自動啓動**: 新增開機自動啓動功能,可在設置頁面的"通用"標籤中一鍵開啓/關閉系統啓動時自動運行 Antigravity Tools。
            - **賬號列表分頁大小選擇器**: 在賬號管理頁面的分頁欄中新增分頁大小選擇器,支持直接選擇每頁顯示數量(10/20/50/100 條),無需進入設置頁面,提升批量操作效率。
        - **Bug 修復 (Bug Fixes)**:
            - **JSON Schema 清理邏輯全面增強 (MCP 工具兼容性修復)**:
                - **移除高級 Schema 字段**: 新增移除 `propertyNames`, `const`, `anyOf`, `oneOf`, `allOf`, `if/then/else`, `not` 等 MCP 工具常用但 Gemini 不支持的高級 JSON Schema 字段，解決 Claude Code v2.0.76+ 使用 MCP 工具時的 400 錯誤。
                - **優化遞歸清理順序**: 調整爲先遞歸清理子節點再處理父節點，避免嵌套對象被錯誤序列化到 description 中。
                - **Protobuf 類型兼容**: 強制將聯合類型數組（如 `["string", "null"]`）降級爲單一類型，解決 "Proto field is not repeating" 錯誤。
                - **智能字段識別**: 增強類型檢查邏輯，確保只在值爲對應類型時才移除校驗字段，避免誤刪名爲 `pattern` 等的屬性定義。
            - **自定義數據庫導入修復**: 修復了"從自定義 DB 導入"功能因 `import_custom_db` 命令未註冊導致的 "Command not found" 錯誤。現在用戶可以正常選擇自定義路徑的 `state.vscdb` 文件進行賬號導入。
            - **反代穩定性與畫圖性能優化**:
                - **智能 429 退避機制**: 深度集成 `RetryInfo` 解析，精準遵循 Google API 的重試指令並增加安全冗餘，有效降低賬號被封禁風險。
                - **精準錯誤分流**: 修正了將頻率限制誤判爲配額耗盡的邏輯（不再誤殺包含 "check quota" 的報錯），確保限流時能自動切換賬號。
                - **畫圖請求併發加速**: 針對 `image_gen` 類型請求禁用 60s 時間窗口鎖定，實現多賬號極速輪換，解決畫圖 429 報錯問題。
    *   **v3.2.6 (2025-12-26)**:
        - **重大修復 (Critical Fixes)**:
            - **Claude 協議深度優化 (Claude Code 體驗增強)**:
                - **動態身份映射**: 根據請求模型動態注入身份防護補丁，鎖定 Anthropic 原生身份，屏蔽底層中轉平臺的指令干擾。
                - **工具空輸出補償**: 針對 `mkdir` 等靜默命令，自動將空輸出映射爲顯式成功信號，解決 Claude CLI 任務流中斷與幻覺問題。
                - **全局停止序列配置**: 針對反代鏈路優化了 `stopSequences`，精準切斷流式輸出，解決響應尾部冗餘導致的解析報錯。
                - **智能 Payload 淨化 (Smart Panic Fix)**: 引入了 `GoogleSearch` 與 `FunctionCall` 的互斥檢查，並在後臺任務（Token Saver）重定向時自動剝離工具負載，根除了 **400 工具衝突 (Multiple tools)** 錯誤。
                - **反代穩定性增強 (核心致謝 @salacoste PR #79)**: 
                    - **429 智能退避**: 支持解析上游 `RetryInfo`，在觸發限流時自動等待並重試，顯著減少賬號無效輪換。
                    - **Resume 兜底機制**: 針對 `/resume` 可能出現的簽名失效報錯，實現了自動剝離 Thinking 塊的二次重試，提升會話恢復成功率。
                    - **Schema 模式增強**: 增強了 JSON Schema 遞歸清理邏輯，並增加了對 `enumCaseInsensitive` 等擴展字段的過濾。
            - **測試套件加固**: 修復了 `mappers` 測試模塊中缺失的導入及重複屬性錯誤，並新增了內容塊合併與空輸出補全測試。
    *   **v3.2.3 (2025-12-25)**:
        - **核心增強 (Core Enhancements)**:
            - **進程管理架構優化 (核心致謝 @Gaq152 PR #70)**: 
                - **精確路徑識別**: 引入了基於可執行文件絕對路徑的進程匹配機制。在啓動、關閉及枚舉 PID 時，系統會通過規範化路徑 (`canonicalize`) 進行比對。
                - **管理進程自排除**: 在 Linux 等環境下，系統現能通過對比 `std::env::current_exe()` 路徑，杜絕了 Antigravity-Manager 將自身誤識別爲核心進程而發生的“自殺”現象。
                - **手動路徑自定義**: 在“設置 -> 高級”頁面新增了手動指定反重力程序路徑的功能。支持 MacOS (.app 目錄) 和各平臺可執行文件。
                - **自動探測回退**: 新增路徑自動探測按鈕，並建立了“手動路徑優先 -> 自動搜索 -> 註冊表/標準目錄”的多級檢索鏈。
        - **體驗優化 (UX Improvements)**:
            - **路徑配置 UI**: 提供了文件選擇器與一鍵重置功能，極大地提升了在非標準目錄下部署的靈活性。
            - **多語言適配**: 完整同步了路徑管理相關的中英文 I18n 資源。
    *   **v3.2.2 (2025-12-25)**:
        - **核心更新 (Core Updates)**:
            - **全量日誌持久化系統升級**: 接入 `tracing-appender` 與 `tracing-log`，實現了終端與文件的雙通道日誌記錄。現在包括系統啓動、反代請求全鏈路（請求/響應/耗時）以及第三方庫底層流水在內的所有調試信息，均會實時、自動地歸檔至本地 `app.log` 中。
            - **Project ID 獲取邏輯容錯增強**: 引入了隨機 `project_id` 兜底機制。針對部分無 Google Cloud 項目權限的賬號，系統現在會自動生成隨機 ID 以確保反代服務及配額查詢能正常運行，解決了“賬號無資格獲取 cloudaicompanionProject”導致的報錯中斷。
            - **全場景穩定性加固**: 引入 `try_init` 模式修復了由於日誌訂閱器重複初始化導致的系統 Panic 崩潰，顯著提升了在不同運行環境下的兼容性。
            - **平滑日誌清理**: 優化了日誌清理邏輯，採用“原地截斷”技術。現在點擊“清理日誌”後，後續的操作記錄依然能無縫地繼續保存，解決了舊版本清理後記錄失效的問題。
            - **Google 免費額度智能路由 (Token Saver):** 
                - **後臺任務攔截**: 獨家首創針對 Claude Code 客戶端後臺任務的深度報文識別技術。系統能精準識別標題生成、摘要提取以及 **Next Prompt Suggestions** 等非核心交互請求 (`write a 5-10 word title`, `Concise summary`, `prompt suggestion generator`)。
                - **無感熔斷重定向**: 自動將上述高頻低價值請求（Haiku 模型）路由至 **gemini-2.5-flash** 免費節點，杜絕了後臺輪詢對核心付費/高價值賬號配額的隱形消耗，同時保留了完整的產品功能體驗。
                - **雙軌日誌審計**: 終端與日誌文件中新增請求類型標記。正常對話請求顯示爲 `檢測到正常用戶請求`（保留原映射），後臺任務顯示爲 `檢測到後臺自動任務`（重定向），消耗去向一目瞭然。
            - **時間窗口會話鎖定 (Session Sticky):** 實施了基於滑動時間窗口（60秒）的賬號鎖定策略。確保單一會話內的連續交互強制綁定同一賬號，有效解決了因多賬號輪詢導致的上下文漂移問題，大幅提升了長對話的連貫性。
        - **Bug 修復 (Bug Fixes)**:
            - **Claude 思維鏈簽名 (Signature) 校驗最終修復**: 解決了在多輪對話中，由於歷史 Assistant 消息缺少 `thoughtSignature` 而導致的 `400 INVALID_ARGUMENT` 錯誤。
            - **Gemini 模型映射誤匹配修復**: 修正了模型路由關鍵詞匹配邏輯，解決了 `gemini` 單詞中包含 `mini` 從而被誤判定爲 OpenAI 分組的問題。現在 Gemini 模型能正確實現原名穿透。
            - **注入策略優化**: 改進了虛擬思維塊的注入邏輯，限制爲僅針對當前回覆（Pre-fill）場景，確保歷史記錄的原始簽名不被破壞。
            - **環境靜默清理**: 清理了全工程 20 餘處過時的編譯警告、冗餘導入與未使用變量，系統運行更輕快。
        - **兼容性說明 (Compatibility)**:
            - **Kilo Code 專項優化**: 在快速接入章節新增了針對 Kilo Code 的配置指南與避坑說明。
    *   **v3.2.1 (2025-12-25)**:
        - **新特性 (New Features)**:
            - **自定義 DB 導入**: 支持從任意路徑選擇並導入 `state.vscdb` 文件，方便從備份或其他位置恢復賬號數據。
            - **Project ID 實時同步與持久化**: 引入配額查詢伴隨加載機制。現在手動或自動刷新配額時，系統會實時捕捉並保存最新的 `project_id` 到本地。
            - **OpenAI & Gemini 協議全方位增強**:
                - **全協議路由統一**: 現在 **Gemini 協議也已支持自定義模型映射**。至此，OpenAI、Claude、Gemini 三大協議已全部打通智能路由邏輯。
                - **工具調用 (Tool Call) 全面支持**: 無論是非流式還是流式響應，現在都能正確處理並下發聯網搜索等 `functionCall` 結果，解決了“空輸出”報錯。
                - **思維鏈 (Thought) 實時顯示**: 能夠自動提取並呈現 Gemini 2.0+ 的推理過程，並通過 `<thought>` 標籤在輸出中展示，推理信息不再丟失。
                - **高級參數映射補齊**: 新增對 `stop` 序列、`response_format` (JSON 模式) 以及 `tools` 自定義工具的完整映射支持。
        - **Bug 修復 (Bug Fixes)**:
            - **OpenAI 自定義映射 404 修復**: 修正了模型路由選取邏輯。現在無論何種協議，均能正確使用映射後的上游模型 ID，解決自定義映射報 404 的問題。
            - **Linux 進程管理最終優化**: 完成了針對 Linux 系統下切換賬號時的進程關閉邏輯。目前已全面支持智能進程識別與分階段退出。
            - **OpenAI 協議適配修復**: 修復了部分客戶端發送 `system` 消息導致報錯的問題。
            - **反代重試機制優化**: 引入智能錯誤識別與重試上限機制。
            - **JSON Schema 深度清理 (兼容性增強)**: 建立了統一的清理機制，自動濾除 Gemini 不支持的 20 餘種擴展字段（如 `multipleOf`、`exclusiveMinimum`、`pattern`、`const`、`if-then-else` 等），解決 CLI 工具通過 API 調用工具時的 400 報錯。
            - **單賬號切換限制修復**: 解決了當只有一個賬號時切換按鈕被禁用的問題。現在即使只有單個賬號，也能通過點擊切換按鈕手動執行 Token 注入流程。
            - **Claude 思維鏈校驗錯誤修復**: 解決了啓用思維鏈時 assistant 消息必須以思維塊開頭的結構校驗問題。現在系統支持自動注入佔位思維塊以及從文本中自動還原 `<thought>` 標籤，確保 Claude Code 等高級工具的長對話穩定性。
    *   **v3.2.0 (2025-12-24)**:
        - **核心架構重構 (Core Architecture Refactor)**:
            - **API 反代引擎重寫**: 採用模塊化設計重構 `proxy` 模塊，實現了 `mappers` (協議轉換)、`handlers` (請求處理)、`middleware` (中間件) 的完全解耦，大幅提升代碼可維護性與擴展性。
            - **Linux 進程管理優化**: 引入智能進程識別算法，精準區分主進程與 Helper 進程，支持 SIGTERM -> SIGKILL 兜底邏輯。
        - **GUI 交互革命**: 全面重構儀表盤，引入平均配額監控與“最佳賬號推薦”算法。
        - **賬號管理增強**: 支持多種格式（JSON/正則）批量導入 Token，優化 OAuth 授權流程。
        - **協議與路由擴展**: 原生支持 OpenAI, Anthropic (Claude Code) 協議；新增“模型路由中心”，實現高精度 ID 映射。
        - **多模態優化**: 深度適配 Imagen 3，支持 100MB 超大 Payload 與多種比例參數透傳。
        - **安裝體驗優化**: 正式支持 Homebrew Cask 安裝；內置 macOS “應用損壞”自動化排查指南。
        - **提示**：目前 `antigravity` 與 Google 官方工具重名。爲確保安裝的是本項目，目前推薦使用上述原始文件安裝。後續我們將推出官方 Tap。
        - **全局上游代理**: 統一管理內外網請求，支持 HTTP/SOCKS5 協議及熱重載。

    </details>
## 👥 核心貢獻者 (Contributors)

<a href="https://github.com/lbjlaq"><img src="https://github.com/lbjlaq.png" width="50px" style="border-radius: 50%;" alt="lbjlaq"/></a>
<a href="https://github.com/XinXin622"><img src="https://github.com/XinXin622.png" width="50px" style="border-radius: 50%;" alt="XinXin622"/></a>
<a href="https://github.com/llsenyue"><img src="https://github.com/llsenyue.png" width="50px" style="border-radius: 50%;" alt="llsenyue"/></a>
<a href="https://github.com/salacoste"><img src="https://github.com/salacoste.png" width="50px" style="border-radius: 50%;" alt="salacoste"/></a>
<a href="https://github.com/84hero"><img src="https://github.com/84hero.png" width="50px" style="border-radius: 50%;" alt="84hero"/></a>
<a href="https://github.com/karasungur"><img src="https://github.com/karasungur.png" width="50px" style="border-radius: 50%;" alt="karasungur"/></a>
<a href="https://github.com/marovole"><img src="https://github.com/marovole.png" width="50px" style="border-radius: 50%;" alt="marovole"/></a>
<a href="https://github.com/wanglei8888"><img src="https://github.com/wanglei8888.png" width="50px" style="border-radius: 50%;" alt="wanglei8888"/></a>
<a href="https://github.com/yinjianhong22-design"><img src="https://github.com/yinjianhong22-design.png" width="50px" style="border-radius: 50%;" alt="yinjianhong22-design"/></a>
<a href="https://github.com/Mag1cFall"><img src="https://github.com/Mag1cFall.png" width="50px" style="border-radius: 50%;" alt="Mag1cFall"/></a>
<a href="https://github.com/AmbitionsXXXV"><img src="https://github.com/AmbitionsXXXV.png" width="50px" style="border-radius: 50%;" alt="AmbitionsXXXV"/></a>
<a href="https://github.com/fishheadwithchili"><img src="https://github.com/fishheadwithchili.png" width="50px" style="border-radius: 50%;" alt="fishheadwithchili"/></a>
<a href="https://github.com/ThanhNguyxn"><img src="https://github.com/ThanhNguyxn.png" width="50px" style="border-radius: 50%;" alt="ThanhNguyxn"/></a>
<a href="https://github.com/Stranmor"><img src="https://github.com/Stranmor.png" width="50px" style="border-radius: 50%;" alt="Stranmor"/></a>
<a href="https://github.com/Jint8888"><img src="https://github.com/Jint8888.png" width="50px" style="border-radius: 50%;" alt="Jint8888"/></a>
<a href="https://github.com/0-don"><img src="https://github.com/0-don.png" width="50px" style="border-radius: 50%;" alt="0-don"/></a>
<a href="https://github.com/dlukt"><img src="https://github.com/dlukt.png" width="50px" style="border-radius: 50%;" alt="dlukt"/></a>
<a href="https://github.com/Silviovespoli"><img src="https://github.com/Silviovespoli.png" width="50px" style="border-radius: 50%;" alt="Silviovespoli"/></a>
<a href="https://github.com/i-smile"><img src="https://github.com/i-smile.png" width="50px" style="border-radius: 50%;" alt="i-smile"/></a>
<a href="https://github.com/jalen0x"><img src="https://github.com/jalen0x.png" width="50px" style="border-radius: 50%;" alt="jalen0x"/></a>
<a href="https://linux.do/u/wendavid"><img src="https://linux.do/user_avatar/linux.do/wendavid/48/122218_2.png" width="50px" style="border-radius: 50%;" alt="wendavid"/></a>
<a href="https://github.com/byte-sunlight"><img src="https://github.com/byte-sunlight.png" width="50px" style="border-radius: 50%;" alt="byte-sunlight"/></a>
<a href="https://github.com/jlcodes99"><img src="https://github.com/jlcodes99.png" width="50px" style="border-radius: 50%;" alt="jlcodes99"/></a>
<a href="https://github.com/Vucius"><img src="https://github.com/Vucius.png" width="50px" style="border-radius: 50%;" alt="Vucius"/></a>
<a href="https://github.com/Koshikai"><img src="https://github.com/Koshikai.png" width="50px" style="border-radius: 50%;" alt="Koshikai"/></a>
<a href="https://github.com/hakanyalitekin"><img src="https://github.com/hakanyalitekin.png" width="50px" style="border-radius: 50%;" alt="hakanyalitekin"/></a>
<a href="https://github.com/Gok-tug"><img src="https://github.com/Gok-tug.png" width="50px" style="border-radius: 50%;" alt="Gok-tug"/></a>

感謝所有爲本項目付出汗水與智慧的開發者。

## 🤝 鳴謝項目 (Special Thanks)

本項目在開發過程中參考或借鑑了以下優秀開源項目的思路或代碼，排名不分先後：

*   [learn-claude-code](https://github.com/shareAI-lab/learn-claude-code)
*   [Practical-Guide-to-Context-Engineering](https://github.com/WakeUp-Jin/Practical-Guide-to-Context-Engineering)
*   [CLIProxyAPI](https://github.com/router-for-me/CLIProxyAPI)
*   [antigravity-claude-proxy](https://github.com/badrisnarayanan/antigravity-claude-proxy)
*   [aistudio-gemini-proxy](https://github.com/zhongruichen/aistudio-gemini-proxy)
*   [gcli2api](https://github.com/su-kaka/gcli2api)

*   **版權許可**: 基於 **CC BY-NC-SA 4.0** 許可，**嚴禁任何形式的商業行爲**。
*   **安全聲明**: 本應用所有賬號數據加密存儲於本地 SQLite 數據庫，除非開啓同步功能，否則數據絕不離開您的設備。

---

<div align="center">
  <p>如果您覺得這個工具有所幫助，歡迎在 GitHub 上點一個 ⭐️</p>
  <p>Copyright © 2025 Antigravity Team.</p>
</div>
