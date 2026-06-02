Welcome to the radar-monitoring-platform wik# Radar Monitoring Platform - Specifications

## Computer Status Unified Card

# 設計文件 — computer-status-unified-card

## 概述

目前「電腦即時狀況」頁面分別呼叫 `/api/v1/system/current` 與 `/api/v1/disk/current` 兩支 API，並渲染兩個獨立區塊。本功能將兩者合併為單一後端端點（`GET /api/v1/computers/current`），前端每台電腦只顯示一張統一卡片，同時呈現系統指標與所有磁碟資料。

變更涉及三個層次：

1. **服務層** — 在 `system_service.py` 新增 `get_combined_status()`，以 IP 為鍵合併系統與磁碟資料。
2. **路由層** — 新增 `backend/routers/computers.py`，並在 `main.py` 中註冊。
3. **前端** — `computers.html` 簡化為單一 `<section id="computers-container">`；`computers.js` 改寫為統一卡片渲染；`api.js` 新增 `fetchComputerStatus()`。

不需要變更資料庫結構；所有資料已存在於 SystemStatus 與 DiskStatus 資料庫中。

---

## 架構

```mermaid
sequenceDiagram
    participant 瀏覽器
    participant computers.js
    participant api.js
    participant FastAPI
    participant computers_router
    participant system_service
    participant SystemStatus資料庫
    participant DiskStatus資料庫

    瀏覽器->>computers.js: DOMContentLoaded
    computers.js->>api.js: fetchComputerStatus()
    api.js->>FastAPI: GET /api/v1/computers/current
    FastAPI->>computers_router: 路由處理器
    computers_router->>system_service: get_combined_status()
    system_service->>SystemStatus資料庫: SELECT cl.IP, Load_*, MemoryUSE, ServerTime, sl.EquipmentName, sl.Department
    SystemStatus資料庫-->>system_service: 系統資料列
    system_service->>DiskStatus資料庫: SELECT IP, FileSystem, Used
    DiskStatus資料庫-->>system_service: 磁碟資料列
    system_service-->>computers_router: CombinedStatusResponse
    computers_router-->>FastAPI: JSON 回應
    FastAPI-->>api.js: { items: [...], disk_error: false }
    api.js-->>computers.js: 解析後的資料
    computers.js->>瀏覽器: 依科別分組渲染統一卡片
```

---

## 元件與介面

### 後端

#### `get_combined_status()` — `backend/services/system_service.py`

```python
def get_combined_status() -> tuple[list[dict], bool]:
    """
    回傳 (items, disk_error)。
    items：每個唯一 IP 對應一筆資料，包含系統指標與磁碟清單。
    disk_error：若 DiskStatus 資料庫無法連線則為 True。
    若 SystemStatus 資料庫無法連線，則向上拋出 OperationalError（不在此捕捉）。
    """
```

回傳清單中每筆資料的結構：

```python
{
    "ip": str,
    "equipment_name": str,
    "department": str,
    "load_1": float | None,
    "load_5": float | None,
    "load_15": float | None,
    "memory_use": float | None,
    "server_time": str | None,   # 來自資料庫 ServerTime 欄位的 ISO-8601 字串
    "disks": [
        {"file_system": str, "used_pct": float | None},
        ...
    ]
}
```

#### `backend/routers/computers.py`

精簡路由，完全委派給服務層。

```python
router = APIRouter(tags=["computers"])

@router.get("/api/v1/computers/current", response_model=ComputerStatusResponse)
def current_computer_status():
    ...
```

當 `get_combined_status()` 因 SystemStatus 資料庫故障而拋出例外時，回傳 HTTP 503。

#### Pydantic 模型 — `backend/models.py`

```python
class DiskEntry(BaseModel):
    file_system: str
    used_pct: Optional[float]

class ComputerItem(BaseModel):
    ip: str
    equipment_name: str
    department: str
    load_1: Optional[float]
    load_5: Optional[float]
    load_15: Optional[float]
    memory_use: Optional[float]
    server_time: Optional[str]
    disks: list[DiskEntry]

class ComputerStatusResponse(BaseModel):
    items: list[ComputerItem]
    disk_error: bool
```

### 前端

#### `frontend/js/api.js` — 新增函式

```js
/** 取得每台電腦的合併系統與磁碟狀態 */
async function fetchComputerStatus() {
  return apiFetch('/computers/current');
}
```

#### `frontend/js/computers.js` — 改寫

主要公開函式：

| 函式 | 職責 |
|---|---|
| `_refreshData()` | 呼叫 `fetchComputerStatus()`，委派給 `_renderUnifiedGrid()` |
| `_renderUnifiedGrid(items, diskError)` | 依科別分組，渲染所有統一卡片 |
| `_renderUnifiedCard(item)` | 回傳單台電腦的 HTML 字串 |
| `_memLevel(pct)` | 回傳記憶體的警示等級 |
| `_diskLevel(usedPct)` | 回傳單一磁碟的警示等級 |
| `_cpuTimeoutLevel(serverTimeStr)` | 回傳 CPU 資料過期的警示等級 |
| `_worstLevel(...levels)` | 回傳最嚴重的等級 |

#### `frontend/computers.html` — 結構變更

將原本兩個 `<section>` 元素替換為：

```html
<section class="section">
  <h2>電腦即時狀況</h2>
  <div id="computers-container">
    <p class="loading">載入中…</p>
  </div>
</section>
```

---

## 資料模型

### SQL 查詢

**系統查詢**（沿用現有 `_SYSTEM_SQL`，新增 `ServerTime`）：

```sql
SELECT cl.IP, cl.Load_1, cl.Load_5, cl.LOAD_15, cl.MemoryUSE, cl.ServerTime,
       sl.EquipmentName, sl.Department
FROM CheckList cl
LEFT JOIN SystemIPList sl ON cl.IP = sl.IP
```

**磁碟查詢**（沿用現有 `_DISK_SQL`）：

```sql
SELECT IP, FileSystem, Used
FROM CheckList
```

### `get_combined_status()` 合併演算法

```
1. 查詢系統資料列 → 以 IP 為鍵建立有序字典
2. 查詢磁碟資料列 → 以 IP 為鍵分組成字典的清單
3. 對系統字典中的每個 IP：
     item["disks"] = disk_dict.get(ip, [])
4. 回傳 (list(system_dict.values()), disk_error)
```

系統查詢結果的順序會被保留（Python 3.7+ 的插入有序字典）。

### 警示燈號門檻（前端常數）

| 指標 | 黃色 | 橙色 | 紅色 |
|---|---|---|---|
| 記憶體（`memory_use`） | > 60% | > 70% | > 80% |
| 磁碟剩餘（`100 − used_pct`） | < 10% | < 5% | < 1% |
| CPU 逾時（距 `server_time` 的分鐘數） | > 3 分鐘 | > 10 分鐘 | > 30 分鐘 |

卡片邊框顏色 = `_worstLevel(memLevel, ...diskLevels, cpuLevel)`。

---

## 正確性屬性

*屬性是指在系統所有有效執行過程中都應成立的特性或行為——本質上是對系統應有行為的正式陳述。屬性是連接人類可讀規格與機器可驗證正確性保證的橋樑。*

### 屬性 1：每個唯一 IP 對應一筆資料

*對於任意* IP 分布的系統資料列清單，`get_combined_status()` 應回傳與唯一 IP 數量完全相同的資料筆數，且每筆資料應包含所有必要欄位（`ip`、`equipment_name`、`department`、`load_1`、`load_5`、`load_15`、`memory_use`、`server_time`、`disks`）。

**驗證：需求 1.2**

### 屬性 2：磁碟資料依 IP 正確分組

*對於任意* 系統資料列與磁碟資料列的組合，`get_combined_status()` 應將某 IP 的所有磁碟資料列放入該 IP 的 `disks` 陣列，且不得出現在其他 IP 下。當某 IP 沒有磁碟資料列時，`disks` 陣列應為空。

**驗證：需求 1.3、1.4**

### 屬性 3：記憶體警示等級與使用率單調遞增

*對於任意* 記憶體使用率百分比，`_memLevel()` 應在使用率 > 80 時回傳 `'red'`、70 < 使用率 ≤ 80 時回傳 `'orange'`、60 < 使用率 ≤ 70 時回傳 `'yellow'`，其餘回傳 `'ok'`。此對應關係應隨使用率增加而單調不遞減。

**驗證：需求 4.1、4.2、4.3**

### 屬性 4：磁碟警示等級與剩餘空間單調遞增

*對於任意* 磁碟 `used_pct`，`_diskLevel()` 應在剩餘空間 < 1% 時回傳 `'red'`、1% ≤ 剩餘 < 5% 時回傳 `'orange'`、5% ≤ 剩餘 < 10% 時回傳 `'yellow'`，其餘回傳 `'ok'`。此對應關係應隨剩餘空間減少而單調不遞減。

**驗證：需求 4.4、4.5、4.6**

### 屬性 5：CPU 逾時警示等級與過期時間單調遞增

*對於任意* `server_time` ISO 字串，`_cpuTimeoutLevel()` 應在經過時間 > 30 分鐘時回傳 `'red'`、10 < 經過 ≤ 30 分鐘時回傳 `'orange'`、3 < 經過 ≤ 10 分鐘時回傳 `'yellow'`，其餘回傳 `'ok'`。缺少或無法解析的 `server_time` 應回傳 `'red'`。

**驗證：需求 4.7、4.8、4.9**

### 屬性 6：最嚴重等級為最高嚴重度

*對於任意* 非空的警示等級集合，`_worstLevel()` 應回傳嚴重度排名最高的等級（`ok` < `yellow` < `orange` < `red`），且結果應大於或等於所有輸入等級。

**驗證：需求 4.10**

### 屬性 7：渲染的卡片包含所有必要資料

*對於任意* 欄位非空的電腦資料項目，`_renderUnifiedCard()` 產生的 HTML 字串應包含該項目的 `ip`、`equipment_name`、格式化的 `memory_use`（一位小數 + `%`）、格式化的 `load_1`、`load_5`、`load_15`（各兩位小數），以及每筆磁碟資料的 `file_system` 字串與格式化的 `used_pct`（一位小數 + `%`）。

**驗證：需求 2.2、2.3、2.4、2.5、2.6**

### 屬性 8：卡片數量等於電腦數量

*對於任意* 傳入 `_renderUnifiedGrid()` 的電腦資料清單，渲染後的 HTML 應包含與清單項目數量完全相同的 `instrument-card` class 元素。

**驗證：需求 2.1**

### 屬性 9：科別群組依指定順序排列

*對於任意* 科別分配任意的電腦資料清單，`_renderUnifiedGrid()` 渲染的群組標題應依 `wrs → mrs → sos → dqcs → rsa` 的順序排列，未知科別的群組附加在所有預定義群組之後。

**驗證：需求 3.1、3.2**

---

## 錯誤處理

| 故障情境 | 後端行為 | 前端行為 |
|---|---|---|
| SystemStatus 資料庫無法連線 | `get_combined_status()` 拋出例外；路由回傳 HTTP 503 | `apiFetch` 拋出 `{type: 'db_error'}`；狀態列顯示資料庫錯誤訊息；保留現有卡片 |
| DiskStatus 資料庫無法連線 | 回傳各電腦的 `disks: []` 並設 `disk_error: true` | 卡片渲染時無磁碟列；顯示磁碟資料不可用的提示橫幅 |
| 網路逾時（> 8 秒） | — | `apiFetch` 拋出 `{type: 'timeout'}`；狀態列顯示警告；保留現有卡片 |
| 指標值為 null | 服務回傳 `None`；序列化為 JSON `null` | `_renderUnifiedCard()` 對該指標顯示 `N/A` |
| 未知科別代碼 | — | 卡片放入「其他」群組，顯示在預定義群組之後 |

---

## 測試策略

### 單元測試（`tests/unit/`）

- 以模擬的 `get_session` 測試 `get_combined_status()` — 驗證合併邏輯、空磁碟清單、`disk_error` 旗標。
- 路由端點 — 驗證 HTTP 200 回應結構、SystemStatus 資料庫故障時的 HTTP 503、`disk_error` 傳遞。
- 警示等級函式（`_memLevel`、`_diskLevel`、`_cpuTimeoutLevel`、`_worstLevel`）— 各門檻的邊界值。

### 屬性測試（`tests/property/`）— Hypothesis，每個屬性最少 100 次迭代

每個屬性測試以下列格式標記：
```
# Feature: computer-status-unified-card, Property N: <屬性描述>
```

| 測試 | 屬性 | 函式庫 |
|---|---|---|
| `test_one_item_per_unique_ip` | 屬性 1 | hypothesis |
| `test_disk_grouping_by_ip` | 屬性 2 | hypothesis |
| `test_memory_level_monotone` | 屬性 3 | hypothesis |
| `test_disk_level_monotone` | 屬性 4 | hypothesis |
| `test_cpu_timeout_level_monotone` | 屬性 5 | hypothesis |
| `test_worst_level_is_maximum` | 屬性 6 | hypothesis |

屬性 7、8、9 涉及 DOM/HTML 渲染（純 JS），改以前端測試套件中的範例測試驗證，而非 Python 屬性測試。

### 整合測試（`tests/integration/`）

- 對真實（或測試夾具）資料庫呼叫 `GET /api/v1/computers/current` — 驗證回應結構與 HTTP 狀態碼。
- 驗證舊端點 `/api/v1/system/current` 與 `/api/v1/disk/current` 仍回傳 HTTP 200（向下相容）。

### 前端範例測試

- `computers.html` 包含且僅包含一個 `id="computers-container"` 的 `<section>`，且不含 `system-container` / `disk-container`。
- `computers.js` 不參照 `/system/current` 或 `/disk/current`。
- `_renderUnifiedCard()` 在欄位為 null 時渲染 `N/A`。
- 科別標籤對應正確的中文字串。

# 需求文件

## 簡介

「電腦即時狀況」頁面目前分為兩個獨立區塊：「系統負載與記憶體」和「磁碟使用狀況」，各自以科別分組顯示卡片。本功能將兩個區塊合併，每台電腦以單一統一卡片呈現，卡片內同時顯示 IP、儀器名稱、記憶體使用率、CPU 負載（1m / 5m / 15m）及該台電腦所有磁碟的使用率，讓操作人員一眼掌握每台電腦的完整狀態。

## 詞彙表

- **統一卡片頁面（UnifiedCard_Page）**：重新設計後的「電腦即時狀況」頁面（`computers.html` + `computers.js`）
- **統一卡片（Unified_Card）**：每台電腦對應的單一卡片，包含系統與磁碟所有指標
- **電腦狀態 API（Computer_Status_API）**：後端新增的合併端點 `GET /api/v1/computers/current`，回傳每台電腦的系統與磁碟合併資料
- **系統服務（System_Service）**：`backend/services/system_service.py` 中的系統狀態查詢邏輯
- **磁碟項目（Disk_Entry）**：單一磁碟掛載點的資料，包含 `file_system`（如 `/`、`/data`）與 `used_pct`
- **科別（Department）**：電腦所屬科別，取值為 `wrs`、`mrs`、`sos`、`dqcs`、`rsa`
- **警示等級（Alert_Level）**：燈號等級，依嚴重程度排序為 `ok` < `yellow` < `orange` < `red`
- **CPU 逾時（CPU_Timeout）**：距上次系統資料更新的時間差（分鐘）

---

## 需求

### 需求 1：合併後端資料端點

**使用者故事：** 身為前端開發者，我希望透過單一 API 端點取得每台電腦的系統與磁碟合併資料，以便減少前端請求次數並簡化資料整合邏輯。

#### 驗收條件

1. 電腦狀態 API 應提供 `GET /api/v1/computers/current` 端點，回傳包含 `items` 陣列的 JSON 物件。
2. 當端點被呼叫時，電腦狀態 API 應針對每個唯一 IP 位址回傳一筆資料，包含 `ip`、`equipment_name`、`department`、`load_1`、`load_5`、`load_15`、`memory_use`、`server_time` 及 `disks` 陣列。
3. 電腦狀態 API 應將所有符合相同 IP 的磁碟項目填入 `disks` 陣列，每筆包含 `file_system` 與 `used_pct`。
4. 當某台電腦沒有磁碟記錄時，電腦狀態 API 應回傳空的 `disks` 陣列。
5. 若 SystemStatus 資料庫無法連線，電腦狀態 API 應回傳 HTTP 503 並附上描述性錯誤訊息。
6. 若 DiskStatus 資料庫無法連線，電腦狀態 API 應為每台電腦回傳空的 `disks` 陣列，並在回應中將 `disk_error` 旗標設為 `true`。

---

### 需求 2：統一卡片版面

**使用者故事：** 身為操作人員，我希望每台電腦以單一卡片呈現所有指標，以便不需要在兩個區塊之間來回對照同一台電腦的資料。

#### 驗收條件

1. 統一卡片頁面應為每台電腦顯示且僅顯示一張統一卡片，取代原本的雙區塊版面。
2. 渲染統一卡片時，統一卡片頁面應將電腦的 IP 位址顯示為卡片標題。
3. 渲染統一卡片時，統一卡片頁面應在 IP 位址下方顯示儀器名稱。
4. 渲染統一卡片時，統一卡片頁面應以一位小數顯示記憶體使用率百分比（例如：`72.3%`）。
5. 渲染統一卡片時，統一卡片頁面應顯示 1m、5m、15m 的 CPU 負載值，各以兩位小數呈現。
6. 渲染統一卡片時，統一卡片頁面應顯示該電腦的所有磁碟項目，每筆顯示 `file_system` 與一位小數的 `used_pct`（例如：`/ 50.0%`、`/data 30.0%`）。
7. 當指標值不可用（null）時，統一卡片頁面應對該指標顯示 `N/A`。

---

### 需求 3：科別分組

**使用者故事：** 身為操作人員，我希望統一卡片依科別分組顯示，以便快速定位特定科別的電腦狀態。

#### 驗收條件

1. 統一卡片頁面應依科別將統一卡片分組，順序為：`wrs`（氣象雷達科）、`mrs`（海象雷達科）、`sos`（衛星作業科）、`dqcs`（品管科）、`rsa`（應用科）。
2. 當電腦所屬科別不在預定義順序中時，統一卡片頁面應將該群組顯示在所有預定義群組之後。
3. 統一卡片頁面應以中文科別名稱作為每個群組的標題。

---

### 需求 4：警示燈號

**使用者故事：** 身為操作人員，我希望統一卡片以顏色燈號標示異常指標，以便立即識別需要關注的電腦。

#### 驗收條件

1. 當記憶體使用率超過 80% 時，統一卡片頁面應對記憶體指標顯示套用警示等級 `red`。
2. 當記憶體使用率超過 70% 且不超過 80% 時，統一卡片頁面應對記憶體指標顯示套用警示等級 `orange`。
3. 當記憶體使用率超過 60% 且不超過 70% 時，統一卡片頁面應對記憶體指標顯示套用警示等級 `yellow`。
4. 當磁碟項目的 `used_pct` 使得剩餘空間（100 − used_pct）低於 1% 時，統一卡片頁面應對該磁碟項目顯示套用警示等級 `red`。
5. 當磁碟項目的剩餘空間低於 5% 且不低於 1% 時，統一卡片頁面應對該磁碟項目顯示套用警示等級 `orange`。
6. 當磁碟項目的剩餘空間低於 10% 且不低於 5% 時，統一卡片頁面應對該磁碟項目顯示套用警示等級 `yellow`。
7. 當 CPU 逾時超過 30 分鐘時，統一卡片頁面應對卡片邊框套用警示等級 `red`。
8. 當 CPU 逾時超過 10 分鐘且不超過 30 分鐘時，統一卡片頁面應對卡片邊框套用警示等級 `orange`。
9. 當 CPU 逾時超過 3 分鐘且不超過 10 分鐘時，統一卡片頁面應對卡片邊框套用警示等級 `yellow`。
10. 統一卡片頁面應將所有指標（記憶體、所有磁碟、CPU 逾時）中最嚴重的警示等級套用至整張卡片的邊框顏色。

---

### 需求 5：自動刷新與手動刷新

**使用者故事：** 身為操作人員，我希望頁面定期自動更新資料，並可手動觸發刷新，以便隨時掌握最新狀態。

#### 驗收條件

1. 統一卡片頁面應每 60 秒自動從電腦狀態 API 刷新資料。
2. 當刷新按鈕被點擊時，統一卡片頁面應立即從電腦狀態 API 取得最新資料，並重置 60 秒自動刷新計時器。
3. 當資料取得成功時，統一卡片頁面應將「上次更新」時間戳記更新為當前本地時間。
4. 若資料取得因網路錯誤或逾時而失敗，統一卡片頁面應顯示警告訊息，且不清除已渲染的卡片。
5. 若資料取得因伺服器錯誤（HTTP 5xx）而失敗，統一卡片頁面應顯示錯誤訊息，說明資料庫連線失敗。

---

### 需求 6：移除舊版雙區塊版面

**使用者故事：** 身為開發者，我希望移除舊版的「系統負載與記憶體」和「磁碟使用狀況」兩個獨立區塊，以便頁面結構保持簡潔一致。

#### 驗收條件

1. 統一卡片頁面應包含單一 `<section>` 元素（id 為 `computers-container`）以容納所有統一卡片，取代原本的 `system-container` 與 `disk-container` 元素。
2. 統一卡片頁面不得直接從電腦頁面呼叫舊版的 `/api/v1/system/current` 或 `/api/v1/disk/current` 端點。

# 實作計畫：computer-status-unified-card

## 概述

將「電腦即時狀況」的雙區塊版面合併為每台電腦一張統一卡片。工作順序由底層往上：後端服務 → Pydantic 模型 → 路由 → main.py 註冊 → 前端 api.js → computers.html → computers.js → 測試。

## 任務

- [x] 1. 在 `backend/services/system_service.py` 新增 `get_combined_status()`
  - 新增 `_COMBINED_SYSTEM_SQL` 查詢，從 `CheckList cl LEFT JOIN SystemIPList sl ON cl.IP = sl.IP` 選取 `cl.IP, cl.Load_1, cl.Load_5, cl.LOAD_15, cl.MemoryUSE, cl.ServerTime, sl.EquipmentName, sl.Department`
  - 以 IP 為鍵從系統資料列建立插入有序字典，每個值包含所有必要欄位及空的 `disks` 清單
  - 查詢 DiskStatus 資料庫取得 `IP, FileSystem, Used`；若發生 `OperationalError`/`SQLAlchemyError` 則設 `disk_error = True` 並跳過磁碟填充
  - 將符合各 IP 的磁碟資料列填入對應的 `disks` 清單；無磁碟資料的 IP 保持 `disks: []`
  - 回傳 `(list(system_dict.values()), disk_error)` — 當 SystemStatus 資料庫無法連線時向上拋出 `OperationalError`（不在此捕捉）
  - _需求：1.2、1.3、1.4、1.5、1.6_

  - [ ]* 1.1 為 `get_combined_status()` 合併邏輯撰寫單元測試
    - 模擬兩個資料庫的 `get_session`；測試情境：單一 IP 含多個磁碟、IP 無磁碟、磁碟資料庫無法連線時設 `disk_error=True`、系統資料庫錯誤向上傳遞
    - _需求：1.2、1.3、1.4、1.5、1.6_

- [x] 2. 在 `backend/models.py` 新增 Pydantic 模型
  - 新增 `DiskEntry(BaseModel)`，欄位為 `file_system: str` 與 `used_pct: Optional[float]`
  - 新增 `ComputerItem(BaseModel)`，欄位為 `ip`、`equipment_name`、`department`、`load_1`、`load_5`、`load_15`、`memory_use`、`server_time`（除 `ip` 外均為 `Optional`）及 `disks: list[DiskEntry]`
  - 新增 `ComputerStatusResponse(BaseModel)`，欄位為 `items: list[ComputerItem]` 與 `disk_error: bool`
  - _需求：1.1、1.2、1.3_

- [x] 3. 建立 `backend/routers/computers.py`
  - 定義 `router = APIRouter(tags=["computers"])`
  - 實作 `GET /api/v1/computers/current` 處理器，呼叫 `get_combined_status()`
  - 捕捉服務層拋出的 `OperationalError`/`SQLAlchemyError`，回傳附有描述性訊息的 `HTTPException(status_code=503)`
  - 成功時回傳 `ComputerStatusResponse(items=items, disk_error=disk_error)`
  - _需求：1.1、1.5、1.6_

  - [ ]* 3.1 為電腦路由撰寫單元測試
    - 測試 HTTP 200 回應結構（items 陣列、disk_error 欄位）；測試服務拋出例外時的 HTTP 503；測試 `disk_error=True` 正確傳遞
    - _需求：1.1、1.5、1.6_

- [x] 4. 在 `backend/main.py` 註冊電腦路由
  - 從 `backend.routers.computers` 匯入 `router as computers_router`
  - 在現有路由註冊旁新增 `app.include_router(computers_router)`
  - _需求：1.1_

- [x] 5. 檢查點 — 驗證後端端點端對端運作正常
  - 確認所有後端測試通過，如有疑問請詢問使用者。

- [x] 6. 在 `frontend/js/api.js` 新增 `fetchComputerStatus()`
  - 在現有 `fetchDiskStatus` 函式之後新增 `async function fetchComputerStatus() { return apiFetch('/computers/current'); }`
  - _需求：6.2_

- [x] 7. 替換 `frontend/computers.html` 的雙區塊版面
  - 移除含有 `<div id="system-container">` 的 `<section>` 與含有 `<div id="disk-container">` 的 `<section>`
  - 以單一 `<section class="section"><h2>電腦即時狀況</h2><div id="computers-container"><p class="loading">載入中…</p></div></section>` 取代兩者
  - _需求：2.1、6.1_

- [x] 8. 改寫 `frontend/js/computers.js` 為統一卡片渲染
  - [x] 8.1 實作警示等級輔助函式
    - 保留現有的 `_memLevel(pct)`、`_diskLevel(usedPct)`、`_cpuTimeoutLevel(serverTimeStr)`、`_worstLevel(...levels)` — 更新 `_cpuTimeoutLevel` 以使用統一資料項目的 `server_time` 欄位
    - _需求：4.1–4.10_

  - [x] 8.2 實作 `_renderUnifiedCard(item)`
    - 渲染卡片 HTML，包含：IP 為標題、`equipment_name` 在下方、記憶體使用率（一位小數 + `%`，或 `N/A`）、load_1/load_5/load_15（各兩位小數，或 `N/A`）、所有磁碟項目各顯示 `file_system` 與 `used_pct`（一位小數 + `%`，或 `N/A`）
    - 對記憶體值套用 `diff-alert-{level}` class；對每個磁碟列套用對應的警示 class
    - 從 `_worstLevel(memLevel, ...diskLevels, cpuLevel)` 計算卡片邊框 class
    - _需求：2.2–2.7、4.1–4.10_

  - [x] 8.3 實作 `_renderUnifiedGrid(items, diskError)`
    - 使用 `_groupByDept` 與 `_orderedKeys` 依科別分組（順序：`wrs → mrs → sos → dqcs → rsa`）
    - 為每個群組渲染中文科別標題，並對每個項目呼叫 `_renderUnifiedCard`
    - 將輸出寫入 `document.getElementById('computers-container')`
    - 若 `diskError` 為 true，顯示磁碟資料不可用的提示橫幅
    - _需求：2.1、3.1、3.2、3.3_

  - [x] 8.4 改寫 `_refreshData()` 以使用統一端點
    - 以 `fetchComputerStatus()` 取代 `fetchSystemStatus()` + `fetchDiskStatus()`
    - 將 `data.items` 與 `data.disk_error` 傳入 `_renderUnifiedGrid()`
    - 保留現有錯誤處理：`db_error` 類型 → 錯誤訊息、網路/逾時 → 警告訊息、失敗時保留現有卡片
    - 成功時更新「上次更新」時間戳記
    - _需求：5.1–5.5、6.2_

- [x] 9. 檢查點 — 驗證前端渲染正確
  - 確認所有測試通過且頁面依科別分組渲染統一卡片，如有疑問請詢問使用者。

- [ ] 10. 在 `tests/property/test_computer_status.py` 撰寫屬性測試
  - [ ]* 10.1 撰寫屬性 1 的屬性測試：每個唯一 IP 對應一筆資料
    - **屬性 1：每個唯一 IP 對應一筆資料**
    - 使用 `hypothesis` 產生 IP 分布任意的系統資料列清單；斷言 `len(result) == len({r["ip"] for r in system_rows})` 且每筆資料包含所有必要欄位
    - **驗證：需求 1.2**

  - [ ]* 10.2 撰寫屬性 2 的屬性測試：磁碟項目依 IP 正確分組
    - **屬性 2：磁碟項目依 IP 正確分組**
    - 產生任意系統資料列與磁碟資料列；斷言 IP X 的所有磁碟資料列出現在 `items[X]["disks"]` 且不出現在其他 IP 下；斷言無磁碟資料的 IP 其 `disks == []`
    - **驗證：需求 1.3、1.4**

  - [ ]* 10.3 撰寫屬性 3 的屬性測試：記憶體等級單調遞增
    - **屬性 3：記憶體警示等級與使用率單調遞增**
    - 產生 [0, 100] 範圍的浮點數；斷言 `_memLevel` 依門檻回傳正確等級，且等級排名隨使用率增加而單調不遞減
    - **驗證：需求 4.1、4.2、4.3**

  - [ ]* 10.4 撰寫屬性 4 的屬性測試：磁碟等級單調遞增
    - **屬性 4：磁碟警示等級與剩餘空間單調遞增**
    - 對 `used_pct` 產生 [0, 100] 範圍的浮點數；斷言 `_diskLevel` 依剩餘空間門檻回傳正確等級，且等級排名隨剩餘空間減少而單調不遞減
    - **驗證：需求 4.4、4.5、4.6**

  - [ ]* 10.5 撰寫屬性 5 的屬性測試：CPU 逾時等級單調遞增
    - **屬性 5：CPU 逾時警示等級與過期時間單調遞增**
    - 產生 ≥ 0 的經過分鐘數；建構偏移該分鐘數的 ISO 時間戳記；斷言 `_cpuTimeoutLevel` 回傳正確等級；斷言 `None` 或無法解析的輸入回傳 `'red'`
    - **驗證：需求 4.7、4.8、4.9**

  - [ ]* 10.6 撰寫屬性 6 的屬性測試：最嚴重等級為最高嚴重度
    - **屬性 6：最嚴重等級為最高嚴重度**
    - 從 `{'ok','yellow','orange','red'}` 產生非空等級清單；斷言 `_worstLevel(*levels)` 等於 `LEVEL_RANK` 值最高的元素，且大於或等於所有輸入等級
    - **驗證：需求 4.10**

- [x] 11. 在 `tests/unit/test_computer_status.py` 撰寫單元測試
  - 測試 `_renderUnifiedCard()` 在欄位為 null 時對每個指標渲染 `N/A`
  - 測試科別標籤對應為所有五個科別的正確中文字串
  - 測試 `computers.html` 包含且僅包含一個 `id="computers-container"` 的元素，且不含 `system-container` / `disk-container`
  - 測試 `computers.js` 原始碼不參照 `/system/current` 或 `/disk/current`
  - _需求：2.7、3.3、6.1、6.2_

- [x] 12. 在 `tests/integration/test_computers_api.py` 撰寫整合測試
  - 測試 `GET /api/v1/computers/current` 回傳 HTTP 200，包含 `items` 陣列與 `disk_error` 布林值
  - 測試回應結構：每筆資料包含 `ip`、`equipment_name`、`department`、`load_1`、`load_5`、`load_15`、`memory_use`、`server_time`、`disks`
  - 測試舊端點 `GET /api/v1/system/current` 與 `GET /api/v1/disk/current` 仍回傳 HTTP 200（向下相容）
  - _需求：1.1、1.2_

- [x] 13. 最終檢查點 — 所有測試通過
  - 確認所有單元、屬性與整合測試通過，如有疑問請詢問使用者。

## 備註

- 標有 `*` 的任務為選填，可視需求跳過以加快 MVP 進度
- 屬性測試（10.1–10.6）測試 Python 後端邏輯；設計文件中的 JS 渲染屬性（7、8、9）由任務 11 的範例單元測試涵蓋
- 現有的 `/api/v1/system/current` 與 `/api/v1/disk/current` 端點不予移除，保持向下相容
- `get_combined_status()` 不得捕捉來自 SystemStatus 資料庫的 `OperationalError`；由路由層捕捉並回傳 503

## Radar Monitoring Platform

# 技術設計文件：雷達監控整合平台

## 概覽

雷達監控整合平台是一套前後端分離的網頁應用系統，部署於 Linux Rocky 9 環境。後端以 Python（FastAPI）提供 REST API，前端以純 HTML/CSS/JavaScript 實作 Dashboard，資料來源為 MySQL 資料庫。系統核心功能為即時顯示各儀器資料時間差（以顏色區分嚴重程度）與電腦系統狀態。資料異常的主動推播通知由外部系統負責，本平台僅負責視覺化呈現。

---

## 架構

### 整體架構圖

```mermaid
graph TB
    subgraph 瀏覽器
        UI[Dashboard 前端<br/>HTML / CSS / JS]
    end

    subgraph 應用伺服器 Rocky 9
        API[FastAPI 後端<br/>Python 3.11]
        CFG[設定檔<br/>config.yaml / thresholds.yaml]
    end

    subgraph 資料庫伺服器
        DB[(MySQL)]
    end

    UI -- HTTP REST / JSON --> API
    API -- SQLAlchemy 連線池 --> DB
    API -- 讀取/寫入 --> CFG
```

### 部署架構

- 作業系統：Linux Rocky 9
- Python 版本：3.11+
- 後端框架：FastAPI + Uvicorn（ASGI）
- 前端：靜態檔案，由 Nginx 或 FastAPI StaticFiles 提供服務
- 資料庫：MySQL 8.0+（外部既有資料庫，唯讀存取）
- 程序管理：systemd service

---

## 專案目錄結構

```
radar-monitoring-platform/
├── backend/
│   ├── main.py                  # FastAPI 應用程式進入點
│   ├── config.py                # 設定檔載入模組
│   ├── database.py              # SQLAlchemy 連線池管理
│   ├── models.py                # Pydantic 資料模型
│   ├── routers/
│   │   ├── completeness.py      # GET /api/v1/completeness/current
│   │   ├── instruments.py       # GET/PUT /api/v1/instruments/*
│   │   └── system.py            # GET /api/v1/system/current, /api/v1/disk/current
│   ├── services/
│   │   ├── alert_service.py     # 儀器時間差查詢與閾值管理
│   │   └── system_service.py    # 系統負載與磁碟狀態查詢
│   └── requirements.txt
├── frontend/
│   ├── index.html               # 首頁（導覽）
│   ├── instruments.html         # 儀器即時狀況
│   ├── computers.html           # 電腦即時狀況
│   ├── settings.html            # 儀器閾值設定
│   ├── css/
│   │   └── style.css
│   └── js/
│       ├── api.js               # 後端 API 呼叫封裝
│       ├── clock.js             # 共用時鐘
│       ├── dashboard.js         # 儀器即時狀況控制器
│       ├── computers.js         # 電腦即時狀況控制器
│       └── settings.js          # 閾值設定控制器
├── config/
│   ├── config.yaml              # 資料庫連線參數與系統設定
│   └── thresholds.yaml          # 各儀器閾值設定（持久化）
├── logs/
└── deploy/
    └── radar-monitor.service    # systemd 服務設定檔
```

---

## 元件與介面

### 後端元件

Backend 是前端與資料庫之間的橋樑，負責查詢並以 REST API 回傳結果。

- **資料存取層**：`database.py` 管理 SQLAlchemy 連線池，統一對三個 MySQL 資料庫（FileStatus、SystemStatus、DiskStatus）的唯讀存取。
- **業務邏輯層**：`services/` 封裝查詢邏輯，與路由層解耦。
- **API 層**：`routers/` 提供 `/api/v1` 前綴的 REST 端點，路由保持精簡。
- **設定層**：`config.py` 從 `config.yaml` 載入 DB 連線參數；閾值從 `thresholds.yaml` 讀寫。

#### alert_service.py

查詢所有 FileCheck 資料表，計算各儀器的 `diff_time_minutes`，並與 `thresholds.yaml` 的閾值比較。

```python
def get_all_instrument_statuses() -> list[InstrumentStatus]
def get_instrument_thresholds(file_type: str) -> tuple[float, float, float]
def set_instrument_thresholds(file_type: str, yellow: float, orange: float, red: float) -> None
def list_instruments() -> list[dict]
```

#### system_service.py

查詢 SystemStatus 和 DiskStatus 資料庫，回傳各電腦的負載、記憶體與磁碟使用率。

```python
def get_system_status() -> list[dict]
def get_disk_status() -> list[dict]
```

### 前端元件

| 頁面 | 檔案 | 說明 |
|------|------|------|
| 首頁 | `index.html` + `clock.js` | 導覽頁，三個入口 |
| 儀器即時狀況 | `instruments.html` + `dashboard.js` | 依科別分組，異常儀器直接顯示，正常儀器折疊為綠色摘要方框，點擊展開；頁面頂部有科別篩選列 |
| 儀器歷史資料 | `history.html` + `history.js` | 點擊儀器卡片後在新分頁開啟，顯示 DiffTime 時序圖（含閾值線）及同 IP 電腦的 CPU/記憶體/磁碟時序圖，支援 6h/1d/1w/1m/3m 時間範圍切換 |
| 電腦即時狀況 | `computers.html` + `computers.js` | 依科別分組，負載/記憶體/磁碟 |
| 儀器閾值設定 | `settings.html` + `settings.js` | 三段閾值設定，寫回 thresholds.yaml |

---

## API 設計

### 基礎路徑：`/api/v1`

#### GET `/api/v1/completeness/current`

取得所有儀器的即時狀態。

**回應（200 OK）：**
```json
{
  "instruments": [
    {
      "file_type": "RCMD_rb5_CS",
      "equipment_name": "radar",
      "ip": "192.168.1.10",
      "department": "wrs",
      "latest_file_time": "2026-04-02T10:00:00Z",
      "diff_time_minutes": 5.2,
      "threshold_yellow": 10.0,
      "threshold_orange": 15.0,
      "threshold_red": 20.0,
      "is_alert": false
    }
  ],
  "calculated_at": "2026-04-02T10:00:05Z",
  "status": "ok"
}
```

**回應（503）：** DB 連線失敗。

---

#### GET `/api/v1/instruments`

取得所有儀器清單與目前閾值。

#### PUT `/api/v1/instruments/{file_type}/threshold`

更新特定儀器的三段閾值。

**請求本體：**
```json
{
  "threshold_yellow": 10.0,
  "threshold_orange": 15.0,
  "threshold_red": 20.0
}
```

---

#### GET `/api/v1/history/{file_type}`

取得特定儀器在指定時間範圍內的 DiffTime 歷史記錄。

**Query 參數：**
- `ip`：儀器 IP（必填）
- `range`：時間範圍，可選值 `6h`、`1d`、`1w`、`1m`、`3m`（預設 `1d`）

**回應（200 OK）：**
```json
{
  "file_type": "RCMD_rb5_CS",
  "ip": "192.168.1.10",
  "range": "1d",
  "threshold_yellow": 12.0,
  "threshold_orange": 17.0,
  "threshold_red": 27.0,
  "data": [
    { "time": "2026-04-14T10:00:00Z", "diff_time_minutes": 8.5 }
  ]
}
```

#### GET `/api/v1/history/system`

取得特定 IP 電腦在指定時間範圍內的 CPU、記憶體、磁碟歷史記錄。

**Query 參數：**
- `ip`：電腦 IP（必填）
- `range`：時間範圍，可選值同上

**回應（200 OK）：**
```json
{
  "ip": "192.168.1.10",
  "range": "1d",
  "cpu": [{ "time": "2026-04-14T10:00:00Z", "load_1": 12.3 }],
  "memory": [{ "time": "2026-04-14T10:00:00Z", "memory_use": 55.2 }],
  "disk": [{ "time": "2026-04-14T10:00:00Z", "used": 42.1 }]
}
```

---

取得各電腦的系統負載與記憶體使用率。

#### GET `/api/v1/disk/current`

取得各電腦的磁碟使用率（%）。

---

## 資料模型

### 現有資料庫結構（唯讀存取）

**FileStatus 資料庫**
```sql
-- 各儀器類型的即時快照（最新一筆）
radarFileCheck        (IP, FileName, FileType, FileTime float, DiffTime float)
HFradarFileCheck      (IP, FileName, FileType, FileTime float, DiffTime float)
satelliteFileCheck    (IP, FileName, FileType, FileTime float, DiffTime float)
windprofilerFileCheck (IP, FileName, FileType, FileTime float, DiffTime float)
DSFileCheck           (IP, FileName, FileType, FileTime float, DiffTime float)
-- DS 前綴代表東沙島資料，FileType 以 DS_ 開頭

-- 各儀器類型的歷史記錄
radarStatus / HFradarStatus / satelliteStatus / windprofilerStatus / DSStatus
-- (ID, IP, FileName, FileType, FileTime float, DiffTime float)

-- 檔案類型對應設備名稱
FileTypeList (ID, FileType, EquipmentName)
```

**SystemStatus 資料庫**
```sql
CheckList   (IP PK, ServerTime datetime, Load_1, Load_5, LOAD_15, MemoryUSE float)
SystemIPList (IP PK, EquipmentName, Department)
```

> **Department 代碼對照表**
>
> | Department | 中文名稱 |
> |-----------|---------|
> | `sos`  | 衛星作業科 |
> | `dqcs` | 品管科 |
> | `rsa`  | 應用科 |
> | `wrs`  | 氣象雷達科 |
> | `mrs`  | 海象雷達科 |

**DiskStatus 資料庫**
```sql
CheckList (IP, ServerTime datetime, FileSystem, Used float)
-- Used: 磁碟使用率（%）
```

### 閾值設定（thresholds.yaml）

操作人員只需設定每個儀器的資料週期 $T$（分鐘），系統自動計算三段門檻：
- 黃色 = $T$ + 5 分鐘
- 橙色 = $T$ + 10 分鐘
- 紅色 = $T$ + 20 分鐘

```yaml
defaults:
  interval_minutes: 7  # 預設資料週期 T（分鐘）

instruments:
  RCMD_rb5_CS:
    interval_minutes: 10  # 此儀器的資料週期 T
  RCKT_rb5_CDD:
    interval_minutes: 7
```

啟動時從檔案載入，透過 API 修改後立即寫回，重啟後保留。

### 儀器狀態顏色規則

以資料週期 $T$ 為基準，系統自動計算三段門檻：

| 條件 | 顏色 | 狀態 |
|------|------|------|
| diff ≤ $T$ + 5 分鐘 | 🟢 綠色 | 正常（Normal） |
| diff > $T$ + 5 分鐘 | 🟡 黃色 | 延遲（Delayed） |
| diff > $T$ + 10 分鐘 | 🟠 橙色 | 嚴重延遲（Critical Delay） |
| diff > $T$ + 20 分鐘 | 🔴 紅色 | 遺失（Missing） |
| diff > 14400 分鐘或 NULL | ⬜ 灰色 | 斷線 |

各科別分組顯示邏輯：
- **正常儀器**：不單獨顯示，以一個綠色摘要方框呈現「共 N 台，正常 M 台」，點擊後展開顯示各別正常儀器卡片。
- **異常儀器**（黃/橙/紅/灰）：直接顯示在分組內，不需點擊展開。

科別篩選列：
- 儀器狀態頁面頂部顯示一排圓角篩選按鈕：**全部 / 氣象雷達科 / 海象雷達科 / 衛星作業科 / 品管科 / 應用科**
- 點擊科別按鈕後，僅顯示該科別的分組，其餘隱藏；點擊「全部」恢復顯示所有分組
- 篩選為純前端操作，不重新打 API，直接從已快取資料重新渲染
- 自動刷新後保持目前選取的篩選狀態

### Pydantic 模型

```python
class InstrumentStatus(BaseModel):
    file_type: str
    equipment_name: str
    ip: Optional[str]
    department: Optional[str]
    latest_file_time: Optional[datetime]
    diff_time_minutes: Optional[float]
    interval_minutes: float   # 資料週期 T
    threshold_yellow: float   # T + 5（自動計算）
    threshold_orange: float   # T + 10（自動計算）
    threshold_red: float      # T + 20（自動計算）
    is_alert: bool

class InstrumentIntervalSetting(BaseModel):
    interval_minutes: float = Field(gt=0.0)  # 資料週期 T，必須大於 0
```

#### 電腦狀態三段燈號

| 指標 | 黃燈 | 橙燈 | 紅燈 |
|------|------|------|------|
| CPU 使用率 | 連續 1 分鐘 > 80% | 連續 5 分鐘 > 80% | 連續 15 分鐘 > 80% |
| CPU 更新逾時 | > 3 分鐘未更新 | > 10 分鐘未更新 | > 30 分鐘未更新 |
| 記憶體負載 | > 60% | > 70% | > 80% |
| 磁碟剩餘空間 | < 10% | < 5% | < 1% |

| 錯誤類型 | 後端行為 | 前端顯示 |
|----------|----------|----------|
| DB 連線失敗 | 回傳 503 | 顯示「資料庫連線失敗」 |
| 查詢逾時（>5秒） | 回傳 504，記錄日誌 | 顯示「資料更新失敗，正在重試」 |
| 網路錯誤 | N/A | 顯示「資料更新失敗，正在重試」 |
| 閾值輸入負數 | 回傳 422 | 顯示驗證錯誤訊息 |
| 儀器不存在 | 回傳 404 | 顯示「找不到指定儀器」 |
| 3 次重連失敗 | 記錄 ERROR 日誌 | 顯示持續性連線失敗警示 |

---

## 測試策略

- 單元測試：`pytest` + `pytest-mock`，測試 DB 連線重試邏輯、閾值驗證
- 整合測試：`pytest` + `httpx`，測試 API 端點正常回應與錯誤情境
- 屬性測試：`hypothesis`，驗證閾值判斷邏輯的正確性

---

## 異常判定標準與告警機制

### 檔案到位判定標準

以資料週期結束時間 $T$ 為基準：

| 狀態 | 條件 | 說明 |
|------|------|------|
| 正常（Normal） | diff ≤ $T$ + 5 分鐘 | 檔案於週期結束後 5 分鐘內抵達 |
| 延遲（Delayed） | $T$ + 5 < diff ≤ $T$ + 10 分鐘 | 檔案超過 5 分鐘未抵達 |
| 嚴重延遲（Critical Delay） | $T$ + 10 < diff ≤ $T$ + 20 分鐘 | 檔案超過 10 分鐘未抵達 |
| 遺失（Missing） | diff > $T$ + 20 分鐘 | 檔案超過 20 分鐘未抵達 |

### 硬體警戒門檻

| 指標 | 警告條件 |
|------|---------|
| CPU 使用率 | 超過 80% |
| 記憶體負載 | 超過 60% |
| 磁碟空間 | 剩餘空間低於 10% |
| CPU 更新逾時 | 超過 3 分鐘未更新（表示電腦關機或網路不通） |

### 異常分級與燈號

依影響程度分為三個等級：

#### 🟡 黃燈（Warning）
- 檔案延遲（Delayed）
- CPU 使用率連續 **1 分鐘**超過 80%
- 記憶體負載超過 60%
- 磁碟剩餘空間低於 10%
- CPU 使用率超過 **3 分鐘**未更新

#### 🟠 橙燈（Critical）
- 檔案嚴重延遲（Critical Delay）
- CPU 使用率連續 **5 分鐘**超過 80%
- 記憶體負載超過 70%
- 磁碟剩餘空間低於 5%
- CPU 使用率超過 **10 分鐘**未更新

#### 🔴 紅燈（Emergency）
- 檔案遺失（Missing）
- CPU 使用率連續 **15 分鐘**超過 80%
- 記憶體負載超過 80%
- 磁碟剩餘空間低於 1%
- CPU 使用率超過 **30 分鐘**未更新

#### 電腦狀態三段燈號

| 指標 | 黃燈 | 橙燈 | 紅燈 |
|------|------|------|------|
| CPU 使用率 | 連續 1 分鐘 > 80% | 連續 5 分鐘 > 80% | 連續 15 分鐘 > 80% |
| CPU 更新逾時 | > 3 分鐘未更新 | > 10 分鐘未更新 | > 30 分鐘未更新 |
| 記憶體負載 | > 60% | > 70% | > 80% |
| 磁碟剩餘空間 | < 10% | < 5% | < 1% |

# 需求文件

## 簡介

雷達監控整合平台是一套網頁應用系統，部署於 Linux（Rocky 9）環境，以 MySQL 作為資料來源，提供操作人員即時監控各儀器資料時間差與電腦系統狀態的能力。系統透過 Dashboard 集中呈現關鍵指標，並以自動刷新機制確保資訊即時性。資料異常的主動推播通知由外部系統負責，本平台僅負責視覺化呈現。

---

## 詞彙表

- **平台（Platform）**：本雷達監控整合平台網頁應用系統的總稱。
- **Dashboard**：平台的主要監控畫面，集中顯示所有即時指標。
- **儀器（Instrument）**：對應 FileType，代表一種雷達資料類型或設備，每個儀器有各自獨立的閾值設定。
- **資料庫（Database）**：儲存雷達資料的 MySQL 資料庫。
- **刷新週期（Refresh_Interval）**：Dashboard 自動向後端重新取得最新資料的時間間隔，固定為 60 秒。
- **本地時間（Local_Time）**：伺服器或瀏覽器所在時區的當前時間。
- **UTC 時間（UTC_Time）**：協調世界時（Coordinated Universal Time）的當前時間。
- **$T$**：資料週期結束時間，用於計算檔案到位時間差，通常指的是兩筆資料的時間間隔。

---

## 需求

### 需求 1：即時時間顯示

**使用者故事：** 身為操作人員，我希望在 Dashboard 上同時看到本地時間與 UTC 時間，以便在跨時區協作時能快速對齊時間基準。

#### 驗收標準

1. THE Dashboard SHALL 在頁面頂部同時顯示 Local_Time 與 UTC_Time。
2. WHEN 頁面載入完成，THE Dashboard SHALL 立即顯示當前的 Local_Time 與 UTC_Time。
3. THE Dashboard SHALL 以每秒一次的頻率更新 Local_Time 與 UTC_Time 的顯示值。
4. THE Dashboard SHALL 以 `YYYY-MM-DD HH:mm:ss` 格式顯示 Local_Time 與 UTC_Time。

---

### 需求 2：儀器資料時間差視覺顯示

**使用者故事：** 身為操作人員，我希望在 Dashboard 上看到每個儀器的最新資料時間差，並以顏色區分嚴重程度，以便快速判斷哪些儀器需要關注。

> **注意：** 主動推播通知（email、SMS、webhook 等）由另一個專案負責，本平台僅負責視覺化呈現。

#### 檔案到位判定標準

以資料週期結束時間 $T$ 為基準：

| 狀態 | 條件 | 燈號 |
|------|------|------|
| 正常（Normal） | diff ≤ $T$ + 5 分鐘 | 🟢 綠色 |
| 延遲（Delayed） | $T$ + 5 < diff ≤ $T$ + 10 分鐘 | 🟡 黃色 |
| 嚴重延遲（Critical Delay） | $T$ + 10 < diff ≤ $T$ + 20 分鐘 | 🟠 橙色 |
| 遺失（Missing） | diff > $T$ + 20 分鐘 | 🔴 紅色 |
| 斷線 | diff > 14400 分鐘或無資料 | ⬜ 灰色 |

#### 驗收標準

1. WHEN 某 Instrument 的 DiffTime 在 $T$ + 5 分鐘以內，THE Dashboard SHALL 以綠色顯示。
2. WHEN 某 Instrument 的 DiffTime 超過 $T$ + 5 分鐘（延遲），THE Dashboard SHALL 以黃色顯示。
3. WHEN 某 Instrument 的 DiffTime 超過 $T$ + 10 分鐘（嚴重延遲），THE Dashboard SHALL 以橙色顯示。
4. WHEN 某 Instrument 的 DiffTime 超過 $T$ + 20 分鐘（遺失），THE Dashboard SHALL 以紅色顯示。
5. WHEN 某 Instrument 的 DiffTime 超過 14400 分鐘或無資料，THE Dashboard SHALL 以灰色顯示「斷線」。
6. THE Dashboard SHALL 為每個 Instrument 各自顯示獨立的狀態區塊，包含 IP、FileType、EquipmentName 與時間差數值。
7. THE Platform SHALL 從各 FileCheck 資料表取得每個 Instrument 的最新一筆快照，以判斷即時狀態。
8. THE Dashboard SHALL 依科別（Department）分組顯示儀器狀態，所有正常的就不單獨顯示出來，用一個綠色方框顯示總共有多少個機器，正常的有多少，滑鼠點一下才會展開來各別顯示。
9. THE Dashboard SHALL 在儀器狀態頁面頂部提供科別篩選列，包含「全部」及各科別按鈕（氣象雷達科、海象雷達科、衛星作業科、品管科、應用科），WHEN 操作人員點擊某科別按鈕，THE Dashboard SHALL 僅顯示該科別的儀器分組，其餘科別隱藏。
10. WHEN 操作人員點擊「全部」按鈕，THE Dashboard SHALL 顯示所有科別的儀器分組。
11. WHEN 資料自動刷新後，THE Dashboard SHALL 保持目前選取的科別篩選狀態不變。

---

### 需求 3：自動刷新機制

**使用者故事：** 身為操作人員，我希望 Dashboard 能自動定期刷新資料，以便在不手動操作的情況下持續掌握最新狀態。

#### 驗收標準

1. THE Dashboard SHALL 以 Refresh_Interval（60 秒）為週期，自動向後端重新取得最新資料並更新所有顯示元件。
2. WHEN 自動刷新觸發，THE Dashboard SHALL 在不重新載入整個頁面的情況下更新儀器狀態與電腦系統狀態。
3. THE Dashboard SHALL 顯示上一次成功刷新的時間戳記。
4. IF 自動刷新期間發生網路錯誤，THEN THE Platform SHALL 在 Dashboard 上顯示「資料更新失敗，正在重試」的提示，並於下一個 Refresh_Interval 重新嘗試。
5. THE Dashboard SHALL 提供手動刷新按鈕，WHEN 操作人員點擊手動刷新按鈕，THE Dashboard SHALL 立即執行一次資料更新並重置自動刷新計時器。

---

### 需求 4：資料庫資料存取

**使用者故事：** 身為系統，我希望能穩定地從 MySQL 資料庫取得資料，以便提供給 Dashboard 顯示。

#### 驗收標準

1. THE Platform SHALL 透過設定檔管理 Database 的連線參數（主機、埠號、資料庫名稱、帳號、密碼），不得將連線參數硬編碼於程式碼中。
2. THE Platform SHALL 維護 Database 連線池，以支援 Dashboard 的並發查詢需求。
3. THE Platform SHALL 在 5 秒內回傳查詢結果。
4. THE Platform SHALL 使用 60 秒記憶體快取，DB 連線失敗時回傳上次快取結果。
5. IF Database 連線中斷，THEN THE Platform SHALL 自動嘗試重新連線，重試間隔為 10 秒，最多重試 3 次。
6. IF 連續 3 次重連均失敗，THEN THE Platform SHALL 記錄錯誤日誌並在 Dashboard 顯示持續性的連線失敗警示。

---

### 需求 5：儀器時間差閾值管理

**使用者故事：** 身為操作人員，我希望只需設定每個儀器的資料週期 $T$，系統自動計算三段警示門檻，以便根據各儀器的資料特性調整警示靈敏度。

#### 閾值計算規則

操作人員只需設定每個儀器的資料週期 $T$（分鐘），系統自動計算：

| 閾值 | 計算方式 | 對應狀態 |
|------|---------|---------|
| 黃色閾值 | $T$ + 5 分鐘 | 延遲（Delayed） |
| 橙色閾值 | $T$ + 10 分鐘 | 嚴重延遲（Critical Delay） |
| 紅色閾值 | $T$ + 20 分鐘 | 遺失（Missing） |

預設 $T$ = 7 分鐘，預設門檻為黃色 12 分鐘、橙色 17 分鐘、紅色 27 分鐘。

#### 驗收標準

1. THE Platform SHALL 從 FileTypeList 資料表取得所有 Instrument 清單，作為閾值設定的儀器來源。
2. THE Dashboard SHALL 提供設定介面，讓操作人員查看所有 Instrument 及其目前的 $T$ 值（單位：分鐘）。
3. WHEN 操作人員修改 $T$ 值，THE Platform SHALL 儲存該設定至 thresholds.yaml 並立即套用至後續的狀態判斷。
4. THE Platform SHALL 允許操作人員為每個 Instrument 個別設定 $T$ 值，不同 Instrument 的設定互相獨立。
5. IF 操作人員輸入的 $T$ 值為負數或零，THEN THE Platform SHALL 拒絕該輸入並顯示驗證錯誤訊息。

---

### 需求 6：電腦系統狀態顯示

**使用者故事：** 身為操作人員，我希望在 Dashboard 上看到各電腦的系統負載、記憶體與磁碟使用率，並以三段燈號顯示嚴重程度。

#### 硬體警戒門檻

| 指標 | 黃燈 | 橙燈 | 紅燈 |
|------|------|------|------|
| CPU 使用率 | 連續 1 分鐘 > 80% | 連續 5 分鐘 > 80% | 連續 15 分鐘 > 80% |
| CPU 更新逾時 | > 3 分鐘未更新 | > 10 分鐘未更新 | > 30 分鐘未更新 |
| 記憶體負載 | > 60% | > 70% | > 80% |
| 磁碟剩餘空間 | < 10% | < 5% | < 1% |

#### 驗收標準

1. THE Dashboard SHALL 顯示各電腦的 CPU 負載（1 分鐘）、記憶體使用率（%）與磁碟使用率（%）。
2. THE Dashboard SHALL 依科別（Department）分組顯示電腦狀態。
3. THE Dashboard SHALL 依硬體警戒門檻以黃/橙/紅三段燈號顯示各電腦的警示狀態。
4. WHEN CPU 使用率超過 3 分鐘未更新，THE Dashboard SHALL 以黃燈顯示（表示電腦可能關機或網路不通）。
5. WHEN CPU 使用率超過 30 分鐘未更新，THE Dashboard SHALL 以紅燈顯示。

---

### 需求 7：儀器歷史資料時序圖

**使用者故事：** 身為操作人員，我希望點擊某個儀器卡片後，能在新分頁看到該儀器的資料時間差歷史趨勢圖，以及同一台電腦的 CPU、記憶體、磁碟使用率時序圖，以便判斷異常是偶發還是持續性問題。

#### 驗收標準

1. WHEN 操作人員點擊儀器狀態頁面上的某個儀器卡片，THE Platform SHALL 在新分頁開啟該儀器的歷史資料頁面。
2. THE 歷史資料頁面 SHALL 顯示該儀器（FileType + IP）的資料時間差（DiffTime，單位：分鐘）時序折線圖。
3. THE 歷史資料頁面 SHALL 提供時間範圍選擇器，選項為：過去 6 小時、1 天、1 週、1 個月、3 個月。
4. WHEN 操作人員切換時間範圍，THE 歷史資料頁面 SHALL 重新向後端取得對應區間的資料並更新圖表。
5. THE 時序圖 SHALL 在 Y 軸疊加顯示黃色、橙色、紅色三條閾值水平線，對應該儀器目前的 threshold_yellow、threshold_orange、threshold_red 設定值。
6. THE 歷史資料頁面 SHALL 在同一頁面另外顯示與該儀器同一 IP 電腦的 CPU 負載（Load_1）、記憶體使用率（MemoryUSE）、磁碟使用率（Used）三張時序折線圖，時間範圍與儀器圖表同步。
7. THE Platform SHALL 從 `radarStatus`、`HFradarStatus`、`satelliteStatus`、`windprofilerStatus`、`DSStatus` 等歷史資料表取得儀器 DiffTime 歷史記錄。
8. THE Platform SHALL 從 `SystemStatus.CheckList` 取得 CPU 與記憶體歷史記錄，從 `DiskStatus.CheckList` 取得磁碟使用率歷史記錄。
9. IF 指定時間範圍內無歷史資料，THE 歷史資料頁面 SHALL 顯示「此時間範圍內無資料」提示。

# 實作計畫：雷達監控整合平台

## 概覽

依照設計文件，以 Python（FastAPI）後端 + 純 HTML/CSS/JS 前端的前後端分離架構實作。

---

## Tasks

- [x] 1. 專案基礎建設
  - 建立目錄結構、requirements.txt、config.yaml、systemd service 檔案
  - 建立 `config/thresholds.yaml`（儀器閾值持久化檔案）
  - _需求：4.1、5.3_

- [x] 2. 設定管理與資料庫連線池
  - `config.py`：從 config.yaml 載入 DB 連線參數與系統設定
  - `database.py`：SQLAlchemy 連線池，支援三個資料庫，自動重試最多 3 次
  - _需求：4.1、4.2、4.5、4.6_

- [x] 3. Pydantic 資料模型（models.py）
  - `InstrumentStatus`（含 `interval_minutes`、`threshold_yellow/orange/red` 自動計算欄位）
  - `InstrumentIntervalSetting`（`interval_minutes: float = Field(gt=0.0)`，取代舊的單一閾值模型）
  - `CurrentStatusResponse` 等
  - _需求：2、5_

- [x] 4. 儀器狀態服務（alert_service.py）
  - 查詢所有 FileCheck 資料表（radar/HFradar/satellite/windprofiler/DS）
  - 計算 diff_time_minutes，依 IP 查詢 SystemIPList 取得 Department
  - 無 Department 的儀器不回傳
  - 閾值從 thresholds.yaml 讀取 `interval_minutes`，自動計算三段閾值（yellow = T+5, orange = T+10, red = T+20）
  - `set_instrument_thresholds(file_type, interval_minutes)` 接受 `interval_minutes`，計算後寫回 thresholds.yaml
  - 60 秒記憶體快取，DB 失敗時回傳上次快取
  - _需求：2.1–2.8、4.4、5.1–5.5_

- [x] 5. 電腦系統狀態服務（system_service.py）
  - 查詢 SystemStatus.CheckList JOIN SystemIPList 取得負載/記憶體/Department
  - 查詢 DiskStatus.CheckList，透過 SystemIPList 取得 Department
  - CPU 使用率三段燈號：Load_1 > 80% → 黃、Load_5 > 80% → 橙、Load_15 > 80% → 紅
  - CPU 更新逾時三段燈號：ServerTime > 3 分鐘未更新 → 黃、> 10 分鐘 → 橙、> 30 分鐘 → 紅
  - _需求：6.1–6.5_

- [x] 6. API 路由
  - `completeness.py`：GET /api/v1/completeness/current
  - `instruments.py`：GET /api/v1/instruments、PUT /api/v1/instruments/{file_type}/threshold
  - `system.py`：GET /api/v1/system/current、GET /api/v1/disk/current
  - _需求：2、4.3、5、6_

- [x] 7. FastAPI 主程式（main.py）
  - 掛載三個 router，設定 logging，提供前端靜態檔案
  - _需求：4.1、4.6_

- [x] 8. 閾值持久化（thresholds.yaml）
  - 啟動時載入，修改後寫回，重啟後保留
  - 預設 `interval_minutes: 7`（對應 design.md defaults），三段閾值自動計算為 yellow=12, orange=17, red=27
  - _需求：5.3_

- [x] 9. 前端基礎架構
  - `index.html`：首頁，三個導覽入口
  - `style.css`：深色主題，儀器卡片顏色樣式（綠/黃/橙/紅/灰）
  - `api.js`：封裝所有 fetch 呼叫，統一錯誤處理
  - `clock.js`：共用時鐘，每秒更新
  - _需求：1、3.4、3.5_

- [x] 10. 儀器即時狀況頁面（instruments.html + dashboard.js）
  - 依 Department 分組顯示儀器卡片
  - 卡片顯示 IP、FileType、EquipmentName、時間差、顏色狀態
  - 超過 14400 分鐘顯示「斷線」（灰色）
  - 缺資料警示時顯示最新資料時間
  - 每 60 秒自動刷新，手動刷新按鈕
  - _需求：1、2、3_

- [x] 10.1 各科別分組改為折疊/展開互動邏輯（需求 2.8 更新）
  - 正常儀器（綠色）不單獨顯示，以一個綠色摘要方框呈現「共 N 台，正常 M 台」
  - 點擊綠色摘要方框後展開，顯示各別正常儀器卡片
  - 異常儀器（黃/橙/紅/灰）直接顯示在分組內，不需點擊展開
  - 移除舊的「總數 / 正常數」純文字統計摘要，改為可互動的折疊元件
  - _需求：2.8_

- [x] 10.2 儀器狀態頁面科別篩選列（需求 2.9–2.11）
  - `instruments.html`：在 status-bar 下方新增 `.dept-filter-bar`，包含「全部」及五個科別按鈕
  - `dashboard.js`：維護 `_activeDept` 狀態，點擊按鈕時更新 active 樣式並重新渲染
  - 篩選為純前端操作，不重新打 API，直接從 `_lastInstruments` 快取重新渲染
  - 自動刷新後保持目前選取的篩選狀態
  - `style.css`：新增 `.dept-filter-bar`、`.dept-btn`、`.dept-btn.active` 樣式
  - _需求：2.9、2.10、2.11_

- [x] 11. 電腦即時狀況頁面（computers.html + computers.js）— 需更新警示門檻
  - 依 Department 分組顯示系統負載/記憶體卡片
  - 依 Department 分組顯示磁碟使用率（%）卡片
  - 依硬體警戒門檻顯示三段燈號（黃/橙/紅）：
    - 記憶體：>60% 黃、>70% 橙、>80% 紅
    - 磁碟剩餘：<10% 黃、<5% 橙、<1% 紅
    - CPU 更新逾時：>3分鐘 黃、>10分鐘 橙、>30分鐘 紅
  - 每 60 秒自動刷新
  - _需求：3、6_

- [x] 12. 儀器閾值設定頁面（settings.html + settings.js）
  - 列出所有儀器，顯示三段閾值（黃/橙/紅）
  - 修改後呼叫 API 寫回 thresholds.yaml
  - 負數輸入顯示驗證錯誤
  - _需求：5_

- [x] 13. 確認 thresholds.yaml 預設值符合檔案到位判定標準
  - 驗證 `defaults.interval_minutes: 7` 已正確寫入，自動計算結果為 yellow=12, orange=17, red=27
  - 確認各儀器若無個別設定則 fallback 至 defaults
  - _需求：5_

- [x] 14. 整合測試
  - API 端點正常回應測試
  - DB 連線失敗時回傳快取結果
  - PUT 負數 interval_minutes 回傳 422
  - PUT 不存在 file_type 回傳 404
  - _需求：4.4、4.5、5.5_

- [x] 15. Nginx 設定
  - 確認 `/api/` proxy_pass 到 backend:8000，支援 POST/PUT 方法
  - 前端靜態檔案正確提供
  - _需求：4.1_

- [x] 16. 儀器歷史資料 API（history router）
  - `backend/routers/history.py`：GET /api/v1/history/{file_type}（query: ip, range）
  - `backend/services/history_service.py`：查詢 radarStatus/HFradarStatus/satelliteStatus/windprofilerStatus/DSStatus，依 range 參數過濾時間範圍（6h/1d/1w/1m/3m）
  - GET /api/v1/history/system（query: ip, range）：查詢 SystemStatus.CheckList（CPU/記憶體）與 DiskStatus.CheckList（磁碟）
  - 回傳含 threshold_yellow/orange/red 的 JSON，供前端畫閾值線
  - _需求：7.1–7.9_

- [x] 17. 儀器歷史資料頁面（history.html + history.js）
  - `frontend/history.html`：歷史資料頁面，從 URL query string 取得 file_type、ip、equipment_name
  - `frontend/js/history.js`：使用 Chart.js 繪製 DiffTime 時序折線圖，Y 軸疊加三條閾值水平線（黃/橙/紅）
  - 時間範圍選擇器：6h / 1d / 1w / 1m / 3m 按鈕，切換後重新打 API 更新圖表
  - 同頁面另繪 CPU（Load_1）、記憶體（MemoryUSE）、磁碟（Used）三張時序圖，時間範圍與主圖同步
  - 無資料時顯示「此時間範圍內無資料」提示
  - `frontend/js/api.js`：新增 `fetchInstrumentHistory(fileType, ip, range)` 與 `fetchSystemHistory(ip, range)`
  - _需求：7.1–7.9_

- [x] 18. 儀器卡片點擊開啟歷史頁面（dashboard.js 更新）
  - `_makeCard` 加上 `data-file-type`、`data-ip`、`data-equipment-name` 屬性
  - 點擊卡片時以 `window.open('/history.html?file_type=...&ip=...&name=...', '_blank')` 開啟新分頁
  - _需求：7.1_

- **任務 11**：電腦頁面的警示門檻需依新的硬體警戒門檻更新（目前使用舊的固定值）
- **任務 13**：確認 thresholds.yaml 預設 interval_minutes=7，fallback 邏輯正確
- **任務 14**：整合測試需更新以反映最新 API 結構（PUT 方法、interval_minutes 參數）
- **任務 15**：Nginx proxy 設定需在部署環境手動確認

i!
