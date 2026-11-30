# Day 16 · Đề B · Tìm tình huống hiếm từ mô tả

Biến mô tả tình huống thành tiêu chí để kiểm từng kết quả tìm kiếm. So sánh hai cách tìm trên cùng kho. Đây là bài làm theo nhóm.

## Nộp bài theo 4 bước

1. Sao chép cả thư mục mẫu của đề B. Giữ nguyên tên tệp và tiêu đề cột CSV.
2. Mở `submission.json`. Điền mã nhóm vào `group_id` và cấu hình thử nghiệm vào mục `protocol`. Giữ nguyên `schema` và `track`. Đổi `status` thành `completed` nếu đã hoàn thành, hoặc `partial` nếu nộp phần đã làm. Với bài chạy lỗi, ghi bước lỗi, log và hướng sửa trong báo cáo.
3. Điền `data_manifest.csv` và các bảng trong `evidence/` rồi lưu CSV dạng UTF-8. Hoàn thành phần **Khung báo cáo nộp bài** bên dưới.
4. Chuẩn bị một link repo hoặc notebook mà người chấm có quyền xem. Đặt README, JSON và CSV cùng bài nộp. Nếu dùng notebook, đính kèm hoặc liên kết tới các tệp minh chứng từ notebook. Xem thông báo của Lab Coach về kênh nộp, thời hạn và ai cần gửi link.

## Cách làm và ghi kết quả

- Viết tình huống trong `protocol.scenario` và cách xác nhận một kết quả đúng trong `protocol.verification_rule`. Chọn `image` hoặc `clip` cho `evaluation_unit`. Dùng clip nếu tiêu chí đòi bằng chứng theo thời gian.
- Điền `evidence/selected.csv` với `method=baseline` cho cách tìm đơn giản và `method=proposed` cho cách của nhóm. Dùng cùng kho và cùng `K` (số kết quả cần kiểm mỗi cách). Đánh `rank` từ 1 đến `K` cho mỗi cách.
- Kiểm thủ công từng kết quả. Điền `verified=true` nếu đúng tình huống và `false` nếu đã kiểm và kết quả sai. Một mẫu xuất hiện ở cả hai danh sách dùng cùng kết quả xác minh.
- Tính **precision@K = số kết quả đúng trong K kết quả đầu ÷ K**. Ghi tử số, mẫu số, số nhóm cảnh và một ví dụ sai. Nếu chưa xác minh đủ K, nộp các dòng đã kiểm và ghi rõ phần còn thiếu.

## Các cột dễ nhầm

| Trường | Cách điền |
| --- | --- |
| `group_id` | Trong `submission.json` là mã **nhóm học viên**. Trong `data_manifest.csv` là mã **cảnh, chuyến, phiên thu hoặc người tham gia** dùng để gom mẫu liên quan. Dùng `unknown` khi chưa xác định. |
| `sample_id`, `source_item_id` | `sample_id` là mã nhóm đặt để nối manifest với các bảng minh chứng. `source_item_id` là mã mẫu tại nguồn. |
| `role` | `train` = huấn luyện, `dev` = phát triển, `pool` = kho ứng viên hoặc nguồn đang phân tích, `test` = kiểm tra độc lập, `excluded` = loại khỏi thử nghiệm. Mẫu trong danh sách đã chọn phải thuộc `pool`. Tách các nhóm mẫu liên quan khi chúng thuộc những tập cần độc lập. |
| Quyền sử dụng | Ghi nguồn, URL, giấy phép hoặc điều khoản dùng, mục đích dùng, ngày và người kiểm quyền. `rights_status` dùng `allowed`, `review` hoặc `blocked`. `share_allowed` dùng `yes`, `no` hoặc `review`. Đưa mẫu chưa rõ quyền dùng vào `excluded`. Chỉ chia sẻ tư liệu gốc khi có quyền chia sẻ. |
| `seed`, `reference` | `seed` là số nguyên để có thể lặp lại lựa chọn ngẫu nhiên. Dùng `null` cho cách chạy tất định. `reference` ghi vị trí bằng chứng đã kiểm trong báo cáo hoặc tệp được phép chia sẻ. Các cờ trong CSV dùng `true` hoặc `false`. |

## Ví dụ điền mẫu

Các ID, số liệu và nguồn dưới đây là dữ liệu giả lập. Khi nộp, thay bằng dữ liệu của nhóm.

`submission.json`

```json
{
  "schema": "day16-codex-v1",
  "group_id": "NHOM-DEMO",
  "track": "B",
  "status": "completed",
  "protocol": {
    "pool": "kho-demo-v1",
    "evaluation_unit": "clip",
    "baseline": {
      "name": "Lọc theo metadata",
      "seed": null
    },
    "proposed": {
      "name": "Tìm theo mô tả",
      "seed": null
    },
    "split_rule": "Chốt kho clip trước khi tìm.",
    "verification_rule": "Xem từng clip và xác minh người đi bộ di chuyển từ bên này sang bên kia đường.",
    "k": 2,
    "scenario": "Một người đi bộ băng qua đường."
  }
}
```

`data_manifest.csv` minh họa một dòng. Thêm một dòng cho mỗi mẫu dùng trong các bảng minh chứng.

```csv
sample_id,source_name,source_url,source_version,source_item_id,access_date,license_ref,rights_status,approved_use,rights_checked_on,rights_checked_by,share_allowed,transformations,checksum,role,group_id
clip-01,DuLieuDemo,https://example.org/day16-demo,v1,goc-01,2026-11-29,Giay-phep-demo,allowed,lab,2026-11-29,Nguoi-kiem-demo,no,none,,pool,scene-01
```

`evidence/selected.csv`

```csv
method,rank,sample_id,verified,reference
baseline,1,clip-02,false,README.md
baseline,2,clip-03,true,README.md
proposed,1,clip-01,true,README.md
proposed,2,clip-03,true,README.md
```

Kết quả ví dụ: precision@2 của đối chứng là **1/2 (50%)** và của cách nhóm đề xuất là **2/2 (100%)**.

## Khung báo cáo nộp bài

Điền nội dung thật dưới từng mục sau.


### Vấn đề và nghiên cứu

Phạm vi bài toán: Tìm kiếm các bức ảnh ghi lại tình huống tương tác cụ thể: "Người đi dạo cùng chó hoặc ngồi/đứng sát cạnh chó" trong một kho gồm 500 bức ảnh đời thực (tập COCO 2017) mà không sử dụng nhãn phân loại có sẵn để xếp hạng.
Giả thuyết nghiên cứu: Cách tìm truyền thống chỉ dựa vào việc nhận diện từng vật thể rời rạc ("có người" và "có chó") sẽ dễ bỏ sót các ảnh chụp từ xa (khi chú chó nhỏ) và không hiểu được hai đối tượng này có đang tương tác với nhau hay không. Ngược lại, nếu dùng mô hình AI có khả năng đọc hiểu ngôn ngữ tự nhiên để tìm kiếm bằng cả một câu mô tả hành động, hệ thống sẽ nắm bắt được ngữ cảnh chung của bức ảnh và tìm ra nhiều kết quả chính xác hơn.
Tài liệu kỹ thuật tham khảo: Slide bài giảng
Lý do chọn phương pháp: Phương pháp tìm kiếm bằng ngôn ngữ (OpenCLIP) không đòi hỏi phải tốn công gán nhãn lại dữ liệu hay huấn luyện một mô hình nhận diện riêng cho từng hành động hiếm gặp; người dùng chỉ cần diễn đạt tình huống mong muốn bằng câu chữ là có thể truy xuất ngay trên kho ảnh lớn.

### Dữ liệu và quyền sử dụng 

Lý do chọn dữ liệu: Sử dụng bộ dữ liệu ảnh công cộng COCO 2017 vì đây là tập ảnh đời thực đa dạng bối cảnh đường phố, công viên và sinh hoạt hằng ngày, rất phù hợp để thử nghiệm tìm kiếm các tình huống tương tác giữa người và vật nuôi mà không cần tự đi chụp mới.
Cách chia tập và quy mô: Bốc ngẫu nhiên 500 bức ảnh độc lập bằng mã cố định `seed=16` để làm kho ứng viên duy nhất cho cả hai phương pháp tìm kiếm (mỗi ảnh tương ứng một cảnh riêng biệt, không trùng lặp).
Những giới hạn của dữ liệu: Vì 500 ảnh được chọn ngẫu nhiên từ hàng chục chủ đề đời sống khác nhau, số lượng bức ảnh thực sự có tình huống "người đi dạo hoặc ngồi cạnh chó" trong kho này khá ít (chỉ khoảng 12 ảnh). Ngoài ra, nhãn có sẵn của dữ liệu chỉ đánh dấu rời rạc từng đối tượng chứ không ghi nhận mối quan hệ hành động giữa người và chó.
Quyền sử dụng dữ liệu, nhãn và mô hình:
- Dữ liệu & nhãn: Toàn bộ 500 ảnh đều được kiểm tra đường dẫn giấy phép gốc (`license_ref`); 100% ảnh thuộc nhóm giấy phép mở Creative Commons(CC-BY / CC-BY-NC / CC-BY-SA), cho phép sử dụng và chia sẻ phục vụ mục đích học tập, thực hành (`rights_status=allowed`, `share_allowed=yes`). Không sử dụng dữ liệu tự thu thập hay dữ liệu mô phỏng.
- Mô hình: Sử dụng các mô hình AI mã nguồn mở miễn phí gồm `ssdlite320_mobilenet_v3_large` (giấy phép BSD-3-Clause) và `OpenCLIP ViT-B-32` (giấy phép MIT).

### Cài đặt và chạy lại

- **Môi trường và thư viện:** Chạy trực tiếp trên nền tảng đám mây **Google Colab** (Python 3.12, khuyến nghị bật GPU T4 để xử lý nhanh) với các thư viện chính: `fiftyone` (tải dữ liệu và kiểm tra bản quyền), `torch` và `torchvision` (chạy mô hình đối chứng), `open-clip-torch` (chạy mô hình tìm kiếm theo mô tả), `pandas` và `matplotlib` (xuất bảng kết quả và ghép ảnh minh chứng).
- **Lệnh cài đặt thư viện (Ô 1):**
  ```bash
  pip install -q fiftyone open-clip-torch torch torchvision pandas pillow matplotlib
  ```
- **Cấu hình cố định (Reproducibility):** Sử dụng hạt giống ngẫu nhiên `seed=16`, kích thước kho ứng viên `500` ảnh và số lượng kết quả kiểm tra `K=20` cho mỗi phương pháp (không sử dụng nhãn gốc của dữ liệu trong quá trình xếp hạng).
- Thứ tự chạy các ô trong notebook (`notebook_day16_B.ipynb`):
  1. Ô 1: Cài đặt thư viện, tải 500 ảnh từ COCO 2017 (`split="validation"`, `seed=16`) 
  2. Ô 2: Chạy đồng thời hai phương pháp tìm kiếm (Baseline tìm theo cặp nhãn `person` + `dog` và Proposed tìm bằng câu mô tả ngôn ngữ) để lấy ra 20 bức ảnh đứng đầu mỗi cách.
  3. Ô 3 & Ô 4: Vẽ khung nhận diện minh họa cho Baseline, xuất hai bức ảnh tổng hợp (`evidence/baseline_top20.png` và `evidence/clip_top20.png`), đồng thời tự động tạo các tệp `submission.json`, `data_manifest.csv` và `evidence/selected.csv`.
- Bước chạy lại nhanh khi Demo: Mở file `notebook_day16_B.ipynb` trên Google Colab và chọn `Runtime` -> `Run all`


### Đối chứng và kết quả

- Phương pháp đối chứng (Baseline): Sử dụng mô hình nhận diện vật thể có sẵn (`ssdlite320_mobilenet_v3_large`) để tìm các bức ảnh xuất hiện đồng thời hai nhãn rời rạc là người (`person`) và chó (`dog`), sau đó sắp xếp theo điểm kết hợp từ cao xuống thấp để lấy 20 ảnh đứng đầu.
- Điều kiện so sánh: Cả hai phương pháp đều chạy trên cùng một kho gồm 500 bức ảnh, cùng lấy ra số lượng kết quả kiểm tra là K = 20 ảnh và được chấm điểm thủ công theo cùng một quy tắc đã chốt trước: ảnh được tính là Đúng (`verified=true`) khi thấy rõ ít nhất 1 người và 1 chú chó đang đi dạo cùng nhau hoặc ngồi/đứng ngay sát cạnh nhau.
- Đơn vị đếm: `image` (từng bức ảnh tĩnh riêng biệt).
 
 Bảng tổng hợp kết quả:
| Phương pháp tìm kiếm | Đơn vị đếm | Số mẫu đúng (`verified=true`) | Tỷ lệ chính xác (Precision@20) | Đường dẫn bằng chứng |
| --- | :---: | :---: | :---: | --- |
| Baseline (Nhận diện cặp nhãn `person` + `dog`) | `image` | 7 | 7/20 (35.0%) | `evidence/baseline_top20.png`, `evidence/selected.csv` |
| Proposed(Tìm theo mô tả bằng OpenCLIP) | `image` | 9 | 9/20 (45.0%) | `evidence/clip_top20.png`, `evidence/selected.csv` |

- Nhận xét chính: Phương pháp đề xuất tìm bằng câu mô tả đạt tỷ lệ chính xác 9/20, cao hơn 10.0% so với phương pháp đối chứng 7/20. Cụ thể, phương pháp đề xuất đã tìm thêm được 5 tình huống hợp lệ mà cách tìm truyền thống bỏ sót 


### Phân tích lỗi và bước tiếp theo

- Các ca sai và giới hạn của phương pháp:
  - Lỗi nhầm lẫn do bối cảnh quen thuộc (Phương pháp OpenCLIP): Ở `img-158548` và `img-23937`, bức ảnh chỉ có một chú chó đang chạy chơi trên bãi cỏ công viên mà hoàn toàn không có người bên cạnh. Hệ thống vẫn xếp hạng cao vì khung cảnh "bãi cỏ công viên + chú chó" có ý nghĩa rất gần với cụm từ dắt chó đi dạo.
  - Giới hạn do cạn nguồn ảnh phù hợp ở nửa sau danh sách: Vì trong 500 bức ảnh ngẫu nhiên chỉ có khoảng 12 bức ảnh thực sự đạt yêu cầu, nên khi bắt buộc phải lấy đủ 20 kết quả đầu tiên, từ vị trí thứ 11 trở đi hệ thống phải lấy thêm các ảnh người đi bộ trên phố hoặc bãi biển dù thiếu đối tượng chó ( `img-119516`, `img-334719`).
  - Lỗi nhận diện giả ở phương pháp đối chứng (Baseline): Khi kho ảnh hết các cặp người–chó rõ nét, từ hạng #8 trở đi mô hình đối chứng buộc phải lấy cả những phán đoán có độ chắc chắn rất thấp, dẫn đến nhận nhầm cửa kính xe bán tải thành người (`img-474164`), áo khoác lông thành chó (`img-363188`), và con bò thành chó (`img-258911`).
- Cách xử lý và kiểm chứng tiếp theo:
  - Cách xử lý: Xây dựng quy trình kết hợp 2 bước: dùng OpenCLIP (tìm theo mô tả) ở bước 1 để gom rộng các ảnh có ngữ cảnh phù hợp, sau đó dùng bộ nhận diện vật thể ở bước 2 làm màng lọc kiểm tra xem trong ảnh có thực sự xuất hiện đồng thời cả "người" và "chó" hay không rồi mới đưa ra kết quả cuối cùng.
  - Cách kiểm chứng: Mở rộng kho dữ liệu thử nghiệm từ 500 ảnh lên toàn bộ 5.000 ảnh của tập COCO 2017 Validation để có đủ lượng tình huống hiếm, sau đó đo lại chỉ số `Precision@20` của quy trình kết hợp 2 bước này so với từng phương pháp đơn lẻ.


### Demo và đóng góp
Thành viên thực hiện (Nhóm 1 người): Vũ Việt Anh - 2A202603214 — Xây dựng quy tắc xác minh tình huống, lập trình quy trình tải dữ liệu và kiểm tra bản quyền tự động trên Google Colab, kiểm tra thủ công toàn bộ 40 kết quả Top 20 và hoàn thiện báo cáo.
- **Các bước đã Demo và giải thích ca sai: Chạy toàn bộ notebook trên Google Colab để xuất hai bảng lưới ảnh minh chứng (`evidence/baseline_top20.png`, `evidence/clip_top20.png`) cùng bảng dữ liệu `evidence/selected.csv`, đồng thời đối chiếu trực tiếp ca sai `img-158548` (ảnh chỉ có chó ngoài công viên) để minh họa hạn chế của việc tìm kiếm thuần túy theo ngữ cảnh.
