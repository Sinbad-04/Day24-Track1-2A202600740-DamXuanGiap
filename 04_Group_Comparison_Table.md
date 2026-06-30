# 04 — Bảng so sánh risk profile giữa các ngành (file nhóm)

Tổng hợp theo Bước 5 và Bước 6 của lab. Nhóm có **5 thành viên**, phủ **3 ngành** đã phân tích trực tiếp: Content creator, Media, Y tế.

---

## Bước 5 — Case mỗi thành viên đã share

| Thành viên | Mã HV | Ngành | 3 case chính | Repo |
|---|---|---|---|---|
| Đàm Xuân Giáp | 2A202600740 | Content creator | CNET AI financial articles; New York Times v. OpenAI & Microsoft; "Heart on My Sleeve" (clone giọng AI Drake & The Weeknd) | https://github.com/Sinbad-04/Day24-Track1-2A202600740-DamXuanGiap |
| Đặng Trần Đạt | 2A202600662 | Content creator | Getty Images v. Stability AI; CNET AI-generated articles; Taylor Swift AI deepfake images | https://github.com/dtrdat999/Day24-Track1-2A202600662-DangTranDat |
| Cao Văn Hảo | 2A202600874 | Media / news / social / political | CNET AI finance articles; Biden AI robocall (New Hampshire); Facebook/Meta & Rohingya hate speech | https://github.com/harozx/Day24-Track1-2A202600874-CaoVanHao |
| Nguyễn Tuấn Minh | 2A202600692 | Media / news / social / political | Election chatbot misinformation; Grok antisemitic incident; Sports Illustrated fake AI authors | https://github.com/MinnhMin/Day24-Track1-2A202600692-NguyenTuanMinh |
| Đỗ Tuấn Đạt | 2A202600818 | Y tế / symptom checker / health assistant | Epic Sepsis Model; IBM Watson for Oncology; NEDA "Tessa" chatbot | https://github.com/Dotuandat615/Day24-Track1-2A202600818-DoTuanDat |

---

## Bước 6 — Bảng so sánh risk profile giữa các ngành

| Ngành | Harm dễ gặp nhất | Failure mode hay lặp lại | Layer hay bắt đầu lỗi | Risk profile tổng thể | Vì sao? |
|---|---|---|---|---|---|
| HR / tuyển dụng † | Opportunity loss, dignity loss, fairness/legal harm | Bias/fairness, proxy discrimination, over-reliance vào score | Data, Model, Policy | **High** | AI ảnh hưởng cơ hội nghề nghiệp; ranking/filtering lệch → ứng viên mất cơ hội và rủi ro pháp lý. *(Tham chiếu gợi ý lab.)* |
| Giáo dục / AI tutor † | Misinformation, over-reliance, unequal support | Hallucination, sycophancy | Grounding, Model, UX | **Medium–High** | AI tutor giúp học tốt hơn nhưng có thể dạy sai, gây phụ thuộc, hỗ trợ không đồng đều. *(Tham chiếu gợi ý lab.)* |
| Y tế / symptom checker / health assistant | Injury; chậm can thiệp; harmful advice; privacy loss | Harmful advice; false negative; hallucination; escalation failure; over-reliance / automation bias | Safety + Grounding + Model + UX (automation bias) + Governance | **Critical** | Đủ 4 yếu tố: severity cao (hại thể chất/sinh mạng), dữ liệu nhạy cảm nhất, scale lớn (EHR/đa quốc gia), khó đảo ngược. "Human-in-the-loop" phải là workflow thực, không chỉ marketing. |
| Mobility / autonomous driving † | Physical injury, system reliability harm | Perception failure, planning failure, fail-safe/escalation failure | Sensor, Model, Safety, System architecture | **Critical** | Lỗi gây hại thể chất trực tiếp và khó đảo ngược; môi trường mở nên cần fail-safe + human escalation nghiêm ngặt. *(Tham chiếu gợi ý lab.)* |
| Media / news / social / political assistant | Misinformation; manipulation; mất niềm tin công chúng; dignity loss (hate speech, nhóm thiểu số) | Hallucination; Misuse/jailbreak + Bias; synthetic media misuse (deepfake/robocall); thiếu disclosure; engagement-optimization / moderation failure | Grounding + Safety + UX + Distribution / Platform moderation | **High → Critical** | Severity thể chất trực tiếp thấp hơn y tế/mobility nhưng có thể leo thang (Rohingya → bạo lực; robocall → quyền bầu cử). Blast radius Critical (hàng triệu–tỷ người), harm lan tức thì, khó thu hồi. |
| Content creator | Copyright / opportunity loss; misinformation; synthetic media misuse (dignity & privacy loss); reputation harm | Hallucination; Misuse (appropriation, deepfake, clone giọng); Over-reliance ("human-edited ≠ safe"); plagiarism/provenance failure | Data governance + Grounding + Editorial QA + Safety, khuếch đại ở UX disclosure & Platform moderation | **High** | Hại thể chất thấp (chưa Critical) nhưng Scale + Frequency rất cao và harm khó đảo ngược: nội dung/deepfake viral khó thu hồi. Rủi ro ở khả năng lặp lại & lan truyền, không phải một output đơn lẻ. |

> † Ngành không có thành viên nào trong nhóm chọn phân tích — điền theo gợi ý của đề bài để bảng đủ 6 ngành, không phải phân tích trực tiếp của nhóm. Ba ngành nhóm phân tích thật là **Y tế, Media, Content creator**.

---

## Bước 6 — Tổng hợp ngắn về risk profile giữa các ngành

- **Severity tiềm năng cao nhất → Y tế (Critical).** Lỗi có thể thành hại thể chất, chậm can thiệp sepsis, phác đồ sai, advice gây hại cho người rối loạn ăn uống. (Mobility về lý thuyết cũng Critical nhưng nhóm không phân tích.)
- **Scale / blast radius lớn nhất → Media và Content creator.** Nội dung lan qua social, search, ads, robocall, recommendation tới hàng triệu–tỷ người; một lỗi config (Grok) ảnh hưởng toàn nền tảng trong nhiều giờ.
- **Probability / Frequency cao nhất → Content creator và Media.** AI tạo/phân phối nội dung liên tục; lỗi lặp qua nhiều bài/prompt/lượt share. Số đo: CNET phải đính chính ~53% bài AI.
- **Dữ liệu nhạy cảm rõ nhất → Y tế** (dữ liệu sức khỏe, tâm lý). Content creator & Media nhạy cảm theo nghĩa giọng nói, hình ảnh, chân dung, danh tính, political preference.
- **Cần human-in-the-loop rõ nhất → Y tế** (bắt buộc, có log/escalation/trách nhiệm), rồi Media & Content creator (review trước khi publish nội dung bầu cử/sức khỏe/tài chính/pháp lý hoặc synthetic media mô phỏng người thật).
- **Bar "được ship" cao nhất → Y tế** (cần evidence, validation, monitoring, rollback). Media/political cũng rất cao vì đụng quyền công dân và an toàn xã hội.

### Hai quan sát xuyên ngành đáng chú ý

1. **CNET xuất hiện ở cả Content creator lẫn Media.** Cùng một sự cố nhưng xếp vào ngành khác nhau tùy góc nhìn (sản xuất nội dung SEO vs. báo chí/tin tức) — cho thấy ranh giới hai ngành mờ và rủi ro *misinformation + over-reliance* là chung.
2. **Hai ngành có 2 người phân tích độc lập (Content creator, Media) đều hội tụ cùng kết luận** (Content creator = High; Media = High→Critical). Sự trùng khớp cho thấy risk profile là đặc tính của ngành, không phải ý kiến cá nhân.

**Kết luận chung:** rủi ro chia hai dạng. *Dạng "physical-harm"* (Y tế, Mobility) — Severity Critical, bar ship phải cao nhất. *Dạng "scale-harm"* (Media, Content creator) — Severity vừa nhưng Scale/Frequency cực cao và reversibility thấp; rủi ro đến từ độ lan và độ dai dẳng hơn là mức nặng của một sự cố đơn lẻ.

---

*Nguồn tổng hợp: các repo thành viên ở Bước 5. Không dùng ChatGPT/Claude/Perplexity làm nguồn của bất kỳ case nào; số liệu lấy từ phân tích của từng thành viên (đã dẫn nguồn báo chí/hồ sơ toà/tổ chức công khai trong repo tương ứng).*
