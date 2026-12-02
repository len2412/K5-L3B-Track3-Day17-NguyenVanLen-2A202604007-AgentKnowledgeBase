# Báo cáo Lab Day 17 — Agent Knowledge Base

**Nguyen Van Len · 2A202604007 · 02/12/2026** · `anthropic` · strong `claude-sonnet-5-5` · fast `claude-haiku-5-5`

## 0. Đọc repo

Sáu hệ thống dùng cùng 25 câu, model sinh và rubric chấm. Các hệ thống có retrieval dùng chung prompt sinh. Benchmark tách token của judge khỏi chi phí trả lời. `llm.usage()` đếm theo thread, rồi `imap()` cộng số liệu của worker vào bộ đếm thread gọi.

Mỗi trang có slug, URL, tiêu đề, section, `prev/next`, `links`, `symbols` và Markdown. Agentic dùng `links` và `next` để tìm trang liên quan. Graph dùng section, `next`, link và symbol để dựng cạnh. Bộ câu hỏi có 13 single-hop, 4 multi-hop, 3 cross-component, 2 aggregation, 1 conflict và 2 unanswerable. Giả thuyết ban đầu là flat khó gom đủ bằng chứng ở multi-hop và conflict.

## 1. Khám phá corpus

| Section | Trang | Section | Trang |
|---|---:|---|---:|
| `timeline-js` | 24 | `basics` | 8 |
| `timeline-react` | 21 | `best-practices` | 7 |
| `examples` | 13 | `integrations` | 6 |
| `features` | 12 | `about` | 5 |
| `installing` | 10 | `graph-nexus` | 3 |
| `site` | 1 | | |

Tổng **110 trang**. Ngắn nhất là `examples-teammessages` (105 ký tự), dài nhất là `graph-nexus-timeline-js-api` (41.246). Top symbol theo số trang là `Chart.load` (12), `Chart.layout` (10) và `Chart.foreground` (8). Có **16 cặp gần trùng khác section** với Jaccard shingle 5 từ ≥ 0,5, chủ yếu giữa Timeline JS và React. Các đoạn gần trùng có thể chiếm suất top-k, trong khi thông tin phụ thuộc PDF rải trên nhiều trang và có tuyên bố trái nhau.

## 2. Chunking, BM25, flat RAG

BM25 trên cùng corpus, đo số gold page duy nhất trong top-6 chunk.

| Câu | Fixed (499 chunk) | Heading (811 chunk) |
|---|---:|---:|
| q01 | 1/1 | 1/1 |
| q06 | 2/2 | 2/2 |
| q07 | 1/1 | 1/1 |
| q11 | 2/3 | 3/3 |
| q14 | 2/2 | 2/2 |

Breadcrumb giữ tên chủ đề cho đoạn ngắn. Tokenizer giữ tên API và tách camelCase để cả `GraphNexus.webGLSupport()` lẫn truy vấn “WebGL support” có tín hiệu khớp. Với q11, heading tìm đủ trang nhưng đoạn lấy từ PDF Export thuộc mục Introduction. Tuyên bố về thư viện nằm ở mục Dependencies.

## 3. Agentic loop

Các trace dưới đây được khôi phục từ cache và khớp kết quả đã lưu.

| Câu | Bước | Hành động và lý do dừng |
|---|---:|---|
| q01 | 1 | `answer`. Judge thấy đủ bằng chứng về WebGL. |
| q13 | 2 | `search` về lens thay closed groups, thêm 2 chunk, rồi `answer`. |
| q25 | 4 | `search → search → search → open_page`. Hết lượt, vẫn thiếu hướng dẫn Svelte, generator từ chối. |

22/25 câu dừng sau một phán quyết. q24 dừng khi lần tìm giá giấy phép thứ ba thêm 0 chunk. Cache của lần chạy ghi nhận 31 phán quyết, gồm `answer`, `search` và `open_page`, nên thiếu ví dụ `follow_links`. So với flat, agentic dùng thêm **1,24 lời gọi**, khoảng **1.477 token vào / 213 token ra** mỗi câu. Latency trung bình tăng từ 2,58 lên 4,72 giây. Chi phí ước tính thấp hơn ($0.0049 so với $0.0057) ở đơn giá hai tier đã ghi.

## 4. Compiled wiki

Bản đầy đủ có **22 topic, 16 trang gần trùng, 7 dòng cảnh báo**, với 132 lời gọi, 303.354 / 107.683 token vào / ra và chi phí ước tính **$0.747**. Dòng lint của topic `export` trong cache ghi lại hai phát biểu.

> CONFLICT: PDF export "has no dependency because the PDF writer is built into Nexus" [graph-nexus-features-pdf-export] vs. "PDF export in Nexus uses PDFKit and can also use SVG-to-PDFKit" [graph-nexus-integrations-third-party-libraries]

Mục Dependencies của PDF Export nói writer tích hợp sẵn. Trang Third-party Libraries ghi dùng PDFKit, còn Security nói cần import PDFKit và có thể dùng thêm SVG-to-PDFKit. [PDF Export](data/raw/graph-nexus-features-pdf-export.md) · [Third-party Libraries](data/raw/graph-nexus-integrations-third-party-libraries.md) · [Security](data/raw/graph-nexus-about-security.md)

**Phạm vi benchmark wiki.** Cache tái hiện đúng cả 25 câu trả lời và danh sách nguồn bằng wiki hiện có từ lần `--limit 10` (10 trang nguồn, 5 topic). Điểm wiki ở mục 7 đo phiên bản này. Chi phí index phía trên thuộc bản đầy đủ 110 trang.

## 5. Knowledge graph

| Hạng mục | Số liệu |
|---|---|
| 1.125 node | Symbol 266, Feature 206, Option 145, Page 110, Value 108, Method 71, Component 67, Library 54, Mode 47, Event 29, Section 11, Object 11 |
| 1.242 cạnh deterministic | MENTIONS 434, LINKS_TO 347, MEMBER_OF 256, IN_SECTION 110, NEXT 95 |
| 897 cạnh LLM | CONFIGURED_BY 232, REQUIRES 222, PART_OF 151, DEFAULT_IS 110, ALTERNATIVE_TO 69, IGNORES 45, INCOMPATIBLE_WITH 45, REPLACED_BY 23 |
| 1.880 cạnh derived | MENTIONED_IN 1.238, RELATED 642 |

Tổng **4.019 cạnh**. Chi phí index **$1.4537**, 110 lời gọi và 214.930 / 102.380 token. Kiểm lại đầu ra cache của cả 110 trang cho thấy 897/897 triple được giữ, 0% loại vì ontology/hình dạng, 0% vì evidence và một nhãn loại được quy về `Feature`.

Ba cạnh hữu ích là `map mode —REQUIRES→ Leaflet`, `map mode —INCOMPATIBLE_WITH→ 3D view` và `end of support —REQUIRES→ six months notice`. Cạnh `Nexus —IGNORES→ third-party dependencies` lọt vì trích dẫn có thật và quan hệ hợp lệ về hình thức. Nguồn chỉ nói thư viện lõi không có dependency, trong khi một số tính năng cần plugin. Bộ lọc trích dẫn chưa kiểm tra quan hệ có được phát biểu đúng phạm vi hay không. [Security](data/raw/graph-nexus-about-security.md) · [3D View](data/raw/graph-nexus-features-3d-view.md) · [Deprecation](data/raw/graph-nexus-about-deprecation-process.md)

## 6. GraphRAG

Với q11 trên graph đầy đủ, BFS hai hop và ngưỡng hub 40 đạt **232 node, 501 cạnh, 56 trang**. Cả ba gold page (PDF Export, Security, Third-party Libraries) có trong subgraph và có đoạn văn trong ngữ cảnh. Flat top-6 cũng có cả ba. Đoạn PDF Export được chọn vẫn là Introduction, nên ngữ cảnh graph thiếu câu “writer is built into Nexus”. Graph chỉ nêu phía cần PDFKit và được 0,5.

Bỏ ngưỡng hub cho **445 node, 1.165 cạnh, 91 trang**. Xếp hạng vẫn chọn đúng cùng ngữ cảnh đầu vào (khoảng 3.127 token theo bộ đếm xấp xỉ) và tái hiện cùng câu trả lời từ cache. Trong q11, hub cut-off giảm số node duyệt mà giữ nguyên bằng chứng đã chọn.

## 7. Benchmark

| System | Accuracy | Recall | Latency (s) | LLM calls | Token vào / ra | USD/câu | Lỗi |
|---|---:|---:|---:|---:|---:|---:|---:|
| closed_book | 10% | 0% | 4.86 | 1.0 | 80 / 468 | 0.0048 | 0 |
| flat | 94% | 93% | 2.58 | 1.0 | 1584 / 251 | 0.0057 | 0 |
| agentic | 94% | 92% | 4.72 | 2.2 | 3061 / 465 | 0.0049 | 0 |
| wiki (10 trang) | 8% | 0% | 1.26 | 1.0 | 2040 / 22 | 0.0043 | 0 |
| graph | 82% | 91% | 2.58 | 1.0 | 4424 / 231 | 0.0112 | 0 |
| hybrid | 92% | 98% | 2.70 | 1.0 | 4821 / 267 | 0.0123 | 0 |

**Theo loại câu.** Flat và agentic đạt 100% single-hop. Cả hai cùng hybrid dẫn ở multi-hop (87,5%) và cross-component (100%). Ở q14, graph thiếu cả hai trang migration và từ chối, hybrid tìm được hai trang và đạt 1,0. Bốn hệ thống flat, agentic, graph và hybrid cùng đạt 75% aggregation và 50% conflict. Năm hệ thống có retrieval đạt 100% unanswerable. Trong nhóm multi-hop + cross-component + conflict, hybrid và flat cùng đạt 87,5%, graph đạt 62,5%.

**Recall và accuracy.** q11 đạt recall 3/3 ở flat, graph và hybrid nhưng cả ba chỉ được 0,5 do thiếu claim phía writer tích hợp. Với q07, flat đạt recall 1/1 và điểm 0,5 vì bỏ sót betweenness. Recall theo trang đo khả năng đưa nguồn vào ngữ cảnh, còn điểm trả lời phụ thuộc đúng đoạn và đủ ý.

**Hòa vốn với flat.** Từ các hàng JSONL, flat tốn $0.0056816/câu, wiki tốn $0.0042988/câu. Lấy $0.747 chia chênh lệch $0.0013828 rồi làm tròn lên cho **541 câu**. Đây là phép tính minh họa dùng chi phí build bản đầy đủ và chi phí hỏi bản 10 trang. Graph ($0.011158/câu) và hybrid ($0.0123144/câu) tốn hơn flat trên mỗi câu, nên không hòa vốn theo giá đã ghi.

**Đối chiếu thủ công với đáp án tham chiếu.** Đồng ý với judge **5/5**.

| Câu / hệ thống | Tay = judge | Căn cứ |
|---|---:|---|
| q01 / flat | 1,0 | Gọi đúng `GraphNexus.webGLSupport()`. |
| q07 / flat | 0,5 | Đúng PageRank và EigenCentrality, thiếu betweenness. |
| q11 / flat | 0,5 | Nêu PDFKit, thiếu phía writer tích hợp. |
| q14 / graph | 0,0 | Từ chối dù tài liệu React xác nhận cùng thay đổi. |
| q25 / agentic | 1,0 | Từ chối đúng vì tài liệu thiếu hướng dẫn Svelte. |

**Giới hạn.** Một lần chạy với 25 câu, mỗi nhóm nhỏ có 1–4 câu. Judge dùng cùng model với generator, có thể ưu tiên lối diễn đạt quen thuộc hoặc câu trả lời dài. Chênh lệch hybrid − flat là −2 điểm phần trăm, KTC 95% bootstrap ghép cặp theo câu (1.000 mẫu, seed 17) **[−6, 0]** điểm phần trăm. Đơn giá strong 2/10 và fast 0,1/0,5 USD/triệu token trùng giá mặc định của lab. Bộ test offline trước benchmark đạt 20/20. [Bảng benchmark gốc](out/benchmark.md) · [Chi phí index](out/index_costs.json)

## 8. Khuyến nghị

Tôi chọn heading BM25 làm mặc định cho SDK tương tự vì flat đạt 94% ở 2,58 giây/câu và giữ chi phí thấp hơn graph/hybrid. Với câu cần nhiều nguồn, có thể thử thêm bước truy hồi nhắm đúng mục còn thiếu, chẳng hạn Dependencies ở q11, rồi đo trên nhóm câu riêng. Quyết định đầu tư wiki cần số liệu từ benchmark chạy với bản đủ 110 trang.
