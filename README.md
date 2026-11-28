# Griductive Solver

Hệ thống giải trò chơi suy luận lưới (grid-deduction game **Griductive**) bằng Logic Mệnh đề, mã hóa CNF và thuật toán **DPLL SAT Solver**. Agent chỉ đưa ra những verdict **được suy ra logic chắc chắn** (no-guess), phát hiện trạng thái mơ hồ hoặc mâu thuẫn, và đi kèm một GUI trên trình duyệt để chơi tay hoặc xem agent tự giải.

Đồ án **Project 2** môn **CSC14003 - Nhập môn Trí tuệ Nhân tạo**, Khoa Công nghệ Thông tin, Trường Đại học Khoa học Tự nhiên, ĐHQG-HCM.

---

## 👥 Phân công nhiệm vụ nhóm

| Thành viên | Nhiệm vụ chính | Module |
|---|---|---|
| **A: Logic core - Hải Nam** | Mô hình clue, resolver vùng, evaluator ngữ nghĩa, CNF encoder, extensions (mục 4.2) | `src/logic/` |
| **B: SAT + Agent - Đức Tâm** | DPLL, kiểm tra entailment, uniqueness check, vòng lặp agent, trace (mục 4.3 + 4.4) | `src/sat/`, `src/agent/` |
| **C: Engine + GUI - Trâm Anh** | Game engine, kết nối GUI với logic, highlight clue, Hint / Auto Solve / Load / Restart (mục 4.1) | `src/engine/`, `gui/` |
| **D: Puzzle + Thực nghiệm - Tuấn Lâm** | Bộ puzzle, generator, verify, benchmark, tổng hợp số liệu báo cáo (mục 4.5) | `puzzles/`, `tools/`, `experiments/` |

---

## 🧱 Kiến trúc tổng quan

Đề yêu cầu tách hai vai trò. Hệ thống tuân theo:

```text
 Trình duyệt (gui/)  ──HTTP/JSON──▶  src/engine/gui_server.py
                                          │
                                          ▼
              ┌─────────── Game Engine (LocalGameEngine) ───────────┐
              │ giữ lời giải ẩn + clue chưa lật; chỉ phát ra        │
              │ PublicState (clue đã lật + verdict đã chứng minh)   │
              └───────────────────────┬─────────────────────────────┘
                                      │ chỉ PublicState
                                      ▼
   Logic Agent (src/agent) ─▶ KB_t (CNF, src/logic) ─▶ DPLL (src/sat)
```

- **Game Engine** sở hữu toàn bộ puzzle, lời giải ẩn và clue chưa lật.
- **Logic Agent** chỉ nhận trạng thái công khai, **không** đọc được lời giải ẩn hay clue chưa lật.
- Mọi verdict (người chơi gọi, Hint, Auto Solve) đều được kiểm bằng entailment:
  `KB_t ⊨ C_i ⇔ KB_t ∧ ¬C_i UNSAT`. Kết quả: `ACCEPTED`, `NOT_PROVABLE` (chưa đủ căn cứ) hoặc `CONTRADICTED` (suy ra điều ngược lại).
- Trình duyệt **không** nhận được trạng thái ẩn hay clue chưa lật.

---

## 📁 Cấu trúc thư mục

```text
Griductive-Solver/
├── README.md
├── THIRD_PARTY_LICENSES.md         # Giấy phép của thư viện/icon/font bên thứ ba
├── requirements.txt
├── .gitignore
├── docs/
│   ├── part_a_report.md            # Báo cáo kỹ thuật Phần A (Logic core)
│   ├── part_b_sat_agent.md         # Báo cáo kỹ thuật Phần B (DPLL + Agent)
│   └── part_d_experiments.md       # Báo cáo thực nghiệm Phần D (benchmark, biểu đồ)
├── gui/                            # === PHẦN C: giao diện web ===
│   ├── index.html
│   ├── README.md
│   ├── avatar-build/               # Nguồn avatar (BeanHead), build ra static/avatar.js
│   │   ├── package.json
│   │   ├── build.mjs
│   │   └── src/avatar-bean.mjs
│   └── static/                     # avatar.js (file BUILD, không sửa tay), engine-bridge.js (gọi API), fonts/, icons/
├── print_report_tables.py          # In bảng số liệu báo cáo ra terminal (để chụp màn hình)
├── puzzles/                        # 31 puzzle: 24 bộ chuẩn + 7 puzzle "daily" mẫu theo thứ
│   ├── {3x3,4x4,5x5}_{easy,medium,hard}_NN.json
│   └── 00_daily_*.json             # 7 puzzle theo thứ trong tuần, độ khó tăng dần T2 → CN
├── experiments/
│   ├── results/                    # Kết quả benchmark (benchmark_*.{csv,json,md,tex})
│   ├── charts/                     # Biểu đồ thực nghiệm (fig1..fig4, .png)
│   └── stress_puzzles/             # Puzzle stress-test (3x3, 4x4, 5x5 hard)
├── tools/                          # === PHẦN D ===
│   ├── README_D.md                 # Schema JSON + quy ước chung (đọc file này trước)
│   ├── adapter.py                  # Cầu nối tới code của nhóm (run_team, team_evaluate, team_encode)
│   ├── generate_puzzles.py         # Sinh bộ puzzle chuẩn (seed cố định)
│   ├── generate_weekly.py          # Sinh 7 puzzle daily
│   ├── verify_puzzles.py           # Kiểm tra hợp lệ + nghiệm duy nhất (brute-force)
│   ├── cross_check.py              # Kiểm tra chéo CNF encoder vs evaluator vs brute-force
│   ├── benchmark.py                # Đo thực nghiệm (timeout, repeats, xuất csv/md/tex)
│   ├── plot_experiments.py         # Vẽ biểu đồ từ kết quả benchmark vào experiments/charts/
│   ├── reference.py, clues_ref.py, schema.py   # Bản tham chiếu độc lập và schema
├── src/
│   ├── logic/                      # === PHẦN A ===
│   │   ├── types.py                # Status, ClueType, RegionType, CompareOp
│   │   ├── model.py                # CellCoord, Character, Clue, RegionSpec, Puzzle
│   │   ├── regions.py              # RegionResolver (row, col, neighbors, corners, boundary, between...)
│   │   ├── evaluator.py            # Evaluator ngữ nghĩa trực tiếp, không qua CNF
│   │   ├── encoder.py              # VarManager, CNFEncoder, KnowledgeBase (KB_t)
│   │   └── extensions.py           # PARITY, COMPARE, ALL_SAME, vùng nâng cao
│   ├── sat/                        # === PHẦN B ===
│   │   ├── dpll.py                 # DPLL: unit propagation, conflict, branching, backtrack, thống kê
│   │   └── entailment.py           # EntailmentChecker: CRIMINAL/INNOCENT/UNKNOWN/INCONSISTENT
│   ├── agent/                      # === PHẦN B ===
│   │   ├── interface.py            # PublicState, SubmitResult, GameEngineProtocol
│   │   ├── knowledge.py            # build_kb(state) -> KB_t
│   │   ├── agent.py                # LogicAgent (run/step/hint), judge_verdict, explain, trace
│   │   ├── uniqueness.py           # Kiểm tra nghiệm duy nhất của toàn bộ clue set
│   │   ├── local_engine.py         # LocalGameEngine
│   │   └── __main__.py             # CLI: python -m src.agent ...
│   ├── engine/                     # === PHẦN C ===
│   │   ├── gui_server.py           # Server HTTP: phục vụ gui/ và API nối với engine + agent
│   │   └── daily.py                # Sinh, lưu cache và dọn puzzle theo ngày (cửa sổ 183 ngày)
│   └── puzzles/sample_puzzles.py   # Puzzle 3x3 mẫu cho dev/test
└── tests/                          # 50 unit tests
    ├── run_tests.py
    ├── test_logic_core.py
    ├── test_cross_check.py
    ├── test_daily.py
    └── test_sat_agent.py
```

---

## 🚀 Cài đặt & chạy

Yêu cầu **Python 3.9+** và thư viện **`numpy`**. Chạy mọi lệnh từ **thư mục gốc của repo**.

> **Vì sao cần `numpy`:** GUI tự tạo một puzzle mới cho mỗi ngày bằng bộ sinh puzzle trong `tools/`, mà bộ này dùng `numpy`. Thiếu `numpy` thì server vẫn mở được trang nhưng không tạo được puzzle: terminal báo `[daily] warm-up failed: No module named 'numpy'` và web hiện *"Chưa kết nối engine"*. Lõi logic, DPLL và agent chỉ dùng thư viện chuẩn. **Node.js không bắt buộc**, chỉ cần khi muốn sửa avatar (xem mục "Tùy chỉnh avatar").

Nên cài vào một **môi trường ảo (`.venv`) riêng cho project**: mỗi máy tự tạo `.venv` của mình (thư mục này không commit lên git), rồi cài thư viện theo `requirements.txt`. Chọn **một** trong hai cách sau.

**Cách A: dùng `pip` (Python cài từ python.org, Microsoft Store...)**

```powershell
python -m venv .venv                 # tạo môi trường ảo (làm 1 lần)
.venv\Scripts\activate               # Windows; macOS/Linux: source .venv/bin/activate
pip install -r requirements.txt      # cài numpy, pytest
python main.py                       # chạy game
```

Lần sau chỉ cần `.venv\Scripts\activate` rồi `python main.py`.

**Cách B: dùng [`uv`](https://docs.astral.sh/uv/) (nếu Python của bạn cài qua uv)**

Python do uv quản lý **không cho cài thư viện trực tiếp** (`pip install` / `uv pip install --system` báo lỗi *externally managed*), nên phải dùng môi trường ảo:

```powershell
uv venv                              # tạo .venv (làm 1 lần)
uv pip install -r requirements.txt   # cài thư viện vào .venv
uv run main.py                       # chạy game bằng Python trong .venv
```

**Dùng nút Run của VS Code:** nhấn `Ctrl+Shift+P` → *Python: Select Interpreter* → chọn `.venv\Scripts\python.exe` (không thấy thì chọn *Enter interpreter path…* và dán đường dẫn này). Nút Run sẽ dùng đúng `.venv` đã có `numpy`.

**Kiểm tra nhanh** Python đang chạy game đã có `numpy` chưa (dùng đúng lệnh Python mà bạn chạy `main.py`):

```powershell
python -c "import numpy; print(numpy.__version__)"
```

> Lỗi hay gặp: đã `pip install numpy` nhưng vẫn báo thiếu. Nguyên nhân là máy có nhiều bản Python và `numpy` được cài vào bản khác với bản đang chạy `main.py` (xem dòng lệnh đầu tiên VS Code in ra trong terminal). Cách chắc chắn nhất là dùng `.venv` như trên.

### 1. Chạy GUI (chơi và demo)

```bash
python main.py                       # chạy server và tự mở trình duyệt (khuyên dùng)
python main.py --port 9000           # chọn cổng khác; cổng bận thì tự chuyển cổng kế tiếp
python main.py --no-browser          # chỉ chạy server

# hoặc chạy trực tiếp server
python -m src.engine.gui_server      # mặc định cổng 8001
```

Mở địa chỉ in ra trên terminal (mặc định <http://127.0.0.1:8001>). Cần mở GUI **qua đúng địa chỉ này** (đừng mở thẳng file `index.html`), vì giao diện gọi API của server. Dừng server bằng `Ctrl+C`.

**Puzzle theo ngày:** có hai loại khác nhau. 7 file `puzzles/00_daily_*.json` là puzzle mẫu theo thứ trong tuần, nằm trong 31 puzzle của repo. Còn puzzle theo từng ngày lịch mà GUI hiển thị được sinh tự động vào `puzzles/daily/` (không commit, không tính vào 31 puzzle). Lần đầu chạy, server tạo puzzle hôm nay trước rồi tạo ngầm các ngày còn lại (khoảng vài phút cho đủ 183 ngày ≈ 6 tháng), lưu ở `puzzles/daily/` (không commit). Các lần sau chỉ tạo thêm 1 puzzle mỗi ngày. Muốn tạo sẵn hết trước khi demo:

```bash
python -m src.engine.daily           # dùng tất cả nhân CPU; --jobs N để giới hạn
```

Chức năng chính:
- **Chơi tay:** chọn ô, gọi *Tội phạm / Vô tội*. Verdict đúng thì lật thẻ và lộ clue; sai thì báo `NOT_PROVABLE` hoặc `CONTRADICTED`, không lộ clue.
- **Chọn một clue đã lật** để highlight các ô mà clue nhắc tới.
- **Hint** (chỉ ra một ô ép được và clue liên quan), **Từng bước**, **Tự giải** (agent chạy từng bước), **Chơi lại**, **Tải puzzle**.
- **Lịch theo ngày:** mỗi ngày có một puzzle riêng, độ khó tăng từ Thứ Hai (3×3 dễ) đến Chủ Nhật (5×5 khó). Bấm **icon lịch** để chọn ngày khác trong 183 ngày gần nhất; ngày chưa tới hoặc quá 6 tháng bị khoá. Cùng một ngày luôn ra cùng một puzzle. Có đồng hồ, cài đặt và thông báo tạm dừng khi chuyển tab.
- **Avatar nhân vật:** mỗi nhân vật có avatar riêng (BeanHead), sinh cố định theo tên và id. Thẻ tội phạm đeo kính đen và khẩu trang, vẻ mặt khác với thẻ vô tội.

API của server (chi tiết trong `src/engine/gui_server.py`): `GET /api/puzzles`, `GET /api/daily`, `GET /api/state`, `POST /api/start`, `/api/upload` (Tải puzzle), `/api/call`, `/api/hint`, `/api/step`, `/api/reset`.

### 1b. Tùy chỉnh avatar (chỉ khi muốn sửa)

Avatar dùng thư viện [BeanHead](https://www.npmjs.com/package/beanheads) (gói `beanheads`, là component React). Để GUI vẫn là JavaScript thuần, nguồn avatar được gói bằng esbuild thành một file duy nhất `gui/static/avatar.js` (vẫn giữ hàm `window.avatar(id, name, look, status)`, nên `index.html` và `engine-bridge.js` không phải sửa).

File `gui/static/avatar.js` **đã được build sẵn và commit cùng repo**, nên chạy game không cần cài gì thêm. Chỉ khi sửa `gui/avatar-build/src/avatar-bean.mjs` (đổi kiểu tóc, biểu cảm, độ phóng to...) thì mới cần Node.js (bản LTS) và build lại:

```bash
cd gui/avatar-build
npm install
npm run build        # ghi đè gui/static/avatar.js
```

Sau đó tải lại trang bằng **Ctrl + F5** để xóa cache trình duyệt.

Một số điểm cần biết:
- **Đừng sửa tay** `gui/static/avatar.js` (file đã nén), mọi chỉnh sửa làm trong `avatar-bean.mjs` rồi build lại.
- Các hằng số hay chỉnh nằm đầu file `avatar-bean.mjs`: `ZOOM` và `ZOOM_TOP_BIAS` (phóng vào đầu để thấy rõ kính và khẩu trang), các danh sách kiểu tóc, màu da, màu môi, biểu cảm theo phe.
- Tên giá trị của BeanHead có thể khác giữa các phiên bản. Khi trang tải, code tự thử và **bỏ qua giá trị không hợp lệ**, đồng thời in cảnh báo vàng `[avatar] giá trị "..." không hợp lệ` trong Console (F12). Thấy cảnh báo thì xóa giá trị đó khỏi danh sách tương ứng rồi build lại.
- Nếu một tổ hợp vẫn lỗi, avatar chuyển sang bản dự phòng đơn giản thay vì làm sập game (Console in `BeanHead lỗi với props này`).
- Bản build có kèm React nên file `avatar.js` khá nặng (vài trăm KB), đây là điều bình thường.
- BeanHead dùng giấy phép MIT, xem mục "Giấy phép bên thứ ba" bên dưới.

### 2. Chạy agent trên dòng lệnh (xem trace suy diễn)

```bash
python -m src.agent puzzles/3x3_easy_01.json --queries     # trace chi tiết + từng SAT query
python -m src.agent "puzzles/*.json" --summary             # bảng tóm tắt mọi puzzle
python -m src.agent puzzles/4x4_hard_01.json --strategy naive --heuristic jw --json out.json
```

Tùy chọn: `--heuristic {first,jw}`, `--strategy {pruned,naive}`, `--queries`, `--summary`, `--json FILE`.

### 3. Chạy kiểm thử

```bash
python tests/run_tests.py                                   # 50 tests
python -m unittest discover -s tests -p "test_*.py"         # hoặc dùng unittest
```

### 4. Kiểm tra puzzle và kiểm tra chéo (Thành viên D)

```bash
python tools/verify_puzzles.py     # kiểm tra mọi puzzle hợp lệ + đúng 1 nghiệm (kết quả: 31/31 valid)
python tools/cross_check.py        # CNF encoder và evaluator của A so với brute-force độc lập
```

Kết quả `cross_check.py` gần nhất:

```text
N=3: 159 clues x 512 assignments checked
N=4: 268 clues x 400 assignments checked
N=5: 235 clues x 400 assignments checked

282608 checks, 0 failures
```

### 5. Chạy thực nghiệm (benchmark)

```bash
python tools/benchmark.py --backend team --timeout 60 --repeats 3
```

Mỗi puzzle chạy trong một tiến trình riêng có timeout, **fail hoặc timeout được ghi lại chứ không bị bỏ**. Kết quả nằm trong `experiments/results/` (mỗi lần chạy xuất 4 định dạng `.csv`, `.json`, `.md`, `.tex`), với các chỉ số: biến chính/phụ, số clause, số SAT call, decisions/propagations/backtracks, số bước, số wave, thời gian.

Tham số `--backend` có hai giá trị: **`team`** là code thật của nhóm (`LogicAgent` + DPLL + CNF encoder, nối qua `tools/adapter.py`), còn **`reference`** là bản brute-force độc lập (`tools/reference.py`) dùng để đối chiếu. Các bộ kết quả có sẵn trong `experiments/results/`:

| File (tiền tố `benchmark_`) | Nội dung |
|---|---|
| `team` | Backend `team`, cấu hình mặc định: chiến lược `pruned` + heuristic `first` |
| `team_naive_first` | Backend `team`, chiến lược `naive` + heuristic `first` (baseline không cắt tỉa) |
| `team_pruned_jw` | Backend `team`, chiến lược `pruned` + heuristic `jw` |
| `reference` | Backend `reference` (brute-force): chỉ có số bước, số wave và thời gian, không có số liệu SAT |
| `stress_and_edge` / `stress_timeout_test` | Puzzle stress-test, trường hợp biên và kiểm tra cơ chế timeout |

Vẽ lại biểu đồ (ghi vào `experiments/charts/`) và in bảng cho báo cáo:

```bash
python tools/plot_experiments.py
python print_report_tables.py summary
```

Chi tiết phân tích xem [`docs/part_d_experiments.md`](docs/part_d_experiments.md).

Sinh lại puzzle (seed cố định, cho kết quả lặp lại được):

```bash
python tools/generate_puzzles.py --preset      # bộ puzzle chuẩn
python tools/generate_weekly.py                # 7 puzzle daily (thêm --check để chỉ kiểm tra)
```

---

## 🧩 Định dạng puzzle

Mỗi file trong `puzzles/` có dạng (mô tả đầy đủ ở `tools/README_D.md`):

```json
{
  "id": "3x3_easy_01", "size": 3, "difficulty": "easy",
  "cells": [{"id": "A1", "row": 1, "col": "A", "name": "Abel", "profession": "Clerk"}],
  "solution": {"A1": "CRIMINAL"},
  "initial_revealed": ["B2"],
  "clues": {"A1": {"type": "EXACTLY", "region": {"kind": "row", "row": 1}, "k": 2}}
}
```

- Ô gọi theo **cột chữ + hàng số** (`C2` = cột C, hàng 2). Biến SAT của ô thứ `i` (row-major, từ 0) là `i + 1`; biến phụ đánh số lớn hơn `N*N`.
- 6 clue lõi: `FACT`, `SAME`, `DIFFERENT`, `EXACTLY`, `AT_LEAST`, `AT_MOST`. Extension: `PARITY`, `COMPARE` (và vùng nâng cao trong `src/logic/extensions.py`).
- Vùng: `row`, `column`, `neighbors`, `cells`.
- `solution` chỉ dành cho Game Engine; Logic Agent không bao giờ nhìn thấy.
- Avatar mặc định sinh tự động từ tên và id. Nếu muốn tự chọn ngoại hình cho một nhân vật, thêm trường tùy chọn `look` (ví dụ `gender`, `skin`, `hair`, `hairColor`, `outfit`, `outfitColor`) vào nhân vật đó, giá trị phải thuộc danh sách mà BeanHead hỗ trợ.

---

## 💡 Hướng dẫn dùng các module trong code

### Nạp puzzle và dựng Knowledge Base

```python
from src.logic.model import Puzzle
from src.agent.local_engine import LocalGameEngine
from src.agent.knowledge import build_kb

puzzle = Puzzle.load("puzzles/3x3_easy_01.json")
engine = LocalGameEngine.load("puzzles/3x3_easy_01.json")
kb = build_kb(engine.public_state())      # KB_t = CNF(clue đã lộ) ∧ unit clause verdict đã chứng minh
clauses = kb.get_clauses()                # danh sách mệnh đề DIMACS
```

### Dùng agent

```python
from src.agent import LogicAgent, judge_verdict

judge_verdict(engine.public_state(), "B2", "CRIMINAL")   # ACCEPTED / NOT_PROVABLE / CONTRADICTED
hint = LogicAgent(engine).hint()                         # hint.cell, hint.verdict, hint.supporting_clues
result = LogicAgent(engine).run()                        # Auto Solve; result.trace là deduction trace
```

### Đánh giá ngữ nghĩa trực tiếp (không qua CNF)

```python
from src.logic.evaluator import evaluate_clue

assignment = {"A1": False, "B1": True, "C1": True, "A2": True, ...}
evaluate_clue(puzzle.clues["B1"], assignment, n=3)
```

Chi tiết kỹ thuật: [`docs/part_a_report.md`](docs/part_a_report.md) (Logic core) và [`docs/part_b_sat_agent.md`](docs/part_b_sat_agent.md) (DPLL, entailment, uniqueness, vòng lặp agent).

---

## 🎯 Bộ 6 test case chính thức (Official Benchmark Set)

Theo giải đáp của giảng viên (tối thiểu 6 test case, mỗi kích thước 2 test case có **nghiệm duy nhất**, dùng cho Load, Demo Agent và báo cáo):

| Kích thước | Test case 1 | Test case 2 | Đặc điểm |
| :---: | :--- | :--- | :--- |
| **3×3** | `puzzles/3x3_easy_01.json` | `puzzles/3x3_medium_01.json` | 9 ô, 1 clue ban đầu, nghiệm duy nhất |
| **4×4** | `puzzles/4x4_easy_01.json` | `puzzles/4x4_medium_01.json` | 16 ô, nghiệm duy nhất, phù hợp demo animate |
| **5×5** | `puzzles/5x5_medium_01.json` | `puzzles/5x5_hard_01.json` | 25 ô, quy mô lớn, thử thách khả năng suy luận |

Ngoài 6 test case trên, thư mục `puzzles/` còn 18 puzzle mở rộng (đủ độ khó Easy đến Hard) và 7 puzzle daily, tổng cộng 31 puzzle. Cả 31 puzzle đều đã được kiểm chứng có đúng một nghiệm và agent giải được toàn bộ.

---

## 📄 Giấy phép bên thứ ba

Dự án dùng các thành phần sau. Đây là đồ án học tập, **không dùng cho mục đích kinh doanh**. Nội dung giấy phép đầy đủ nằm trong [`THIRD_PARTY_LICENSES.md`](THIRD_PARTY_LICENSES.md).

| Thành phần | Vị trí | Giấy phép | Ghi chú |
|---|---|---|---|
| **BeanHead** (avatar nhân vật), tác giả Robert Broersma | `gui/avatar-build/`, đã gói vào `gui/static/avatar.js` | [MIT](https://opensource.org/license/mit) | Giữ nguyên thông báo bản quyền và nội dung giấy phép khi phân phối lại |
| **Streamline Stickies** (bộ icon giao diện) | `gui/static/icons/` | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) | Phải ghi công tác giả, dẫn link giấy phép, và nêu rõ nếu có chỉnh sửa icon |
| **Font** Kermel, Nokio, iCielBC Old Style | `gui/static/fonts/` | Tác giả cho phép sử dụng với mục đích **phi thương mại** | Chỉ dùng trong phạm vi học tập, không dùng để kinh doanh |

---

## 📚 Tài liệu tham khảo

1. **Trò chơi gốc:** Griductive trên Knotwise (<https://knotwise.games/games/griductive>) và tựa game suy luận **Clues By Sam** (<https://cluesbysam.com/>), nguồn tham khảo luật chơi, ý tưởng thẻ nhân vật và clue.
2. **Tài liệu môn học:** Đề và hướng dẫn đồ án *CSC14003 - Nhập môn Trí tuệ Nhân tạo*, Khoa Công nghệ Thông tin, ĐH Khoa học Tự nhiên, ĐHQG-HCM.
3. **Mã hóa cardinality constraints:** Sinz, C. (2005). *Towards an Optimal CNF Encoding of Boolean Cardinality Constraints*. CP 2005.
4. **Giao diện:** font (Kermel, Nokio, iCielBC Old Style, tác giả cho phép dùng phi thương mại) và bộ icon Streamline Stickies (CC BY 4.0, <https://creativecommons.org/licenses/by/4.0/>).
5. **Avatar nhân vật:** thư viện BeanHead của Robert Broersma (gói npm `beanheads`, <https://www.npmjs.com/package/beanheads>), giấy phép MIT.
