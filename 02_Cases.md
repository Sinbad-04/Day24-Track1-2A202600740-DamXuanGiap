# 02 — Brief Cases + Harm Map Worksheets

Ngành: **Content creator**. Mỗi case gồm 1 Brief Case và 1 Harm Map Worksheet.

Quy ước chấm Harm Map (theo lab):
- **Severity** = mức nặng *nếu* harm xảy ra (Low → Critical)
- **Scale** = ảnh hưởng rộng bao nhiêu người/nhóm (Low/Medium/High)
- **Probability** = harm có *dễ xảy ra* không (Low/Medium/High)
- **Frequency** = nếu xảy ra thì *lặp lại* thường xuyên đến đâu (Low/Medium/High)
- Severity ≠ Probability ≠ Frequency ≠ Scale.

---

## CASE 1 — CNET đăng hàng loạt bài tài chính do AI viết

### Brief Case

| Field | Nội dung |
|---|---|
| **Tên case** | "CNET AI articles" — bê bối bài tài chính do AI viết |
| **Ngành** | Content creator (báo chí / SEO publishing) |
| **Tổ chức / sản phẩm** | CNET (thuộc Red Ventures), engine AI nội bộ (không phải ChatGPT) |
| **Use case AI** | Tự động sinh bài "explainer" tài chính (lãi kép, CD, vay thế chấp...) để tối ưu SEO, đăng dưới byline "CNET Money Staff" |
| **Thời điểm** | 11/2022 – 01/2023 (Futurism phát hiện 01/2023) |
| **Case xảy ra chuyện gì?** | CNET lặng lẽ đăng các bài tài chính do AI sinh, chỉ tiết lộ mờ nhạt ở phần mô tả byline. Sau khi Futurism chỉ ra lỗi trong bài về lãi kép, CNET audit toàn bộ và phải đính chính hàng loạt; một số bài bị thay cụm từ vì "không hoàn toàn nguyên gốc" (nghi đạo văn). CNET tạm dừng dùng công cụ. |
| **Stakeholder bị ảnh hưởng** | Người đọc tìm hướng dẫn tài chính; uy tín thương hiệu CNET; đội ngũ biên tập |
| **Số liệu chính** | **41/77 bài** do AI viết phải đính chính (~**53%**); có bài cần sửa "đáng kể". Ví dụ lỗi: bài lãi kép ngụ ý gửi $10.000 lãi 3%/năm sẽ "kiếm được" $10.300 (đúng phải là lãi $300). |
| **Trích nguồn ngắn** | Theo CNN/Verge, CNET đã đính chính 41 trong số 77 bài do công cụ AI tạo ra, một số sửa ở mức "substantial". |
| **Nguồn 1** | CNN Business — *"Plagued with errors: A news outlet's decision to write stories with AI backfires"* — 25/01/2023 — https://www.cnn.com/2023/01/25/tech/cnet-ai-tool-news-stories |
| **Nguồn 2** | The Verge (Mia Sato & Emma Roth) — *"CNET found errors in more than half of its AI-written stories"* — ~01–02/2023 (số 41/77). Đối chiếu thêm: Washington Post 17/01/2023; Gizmodo 17/01/2023. |
| **Ghi chú độ tin cậy** | Secondary chất lượng cao, fact-check rõ; nhiều nguồn độc lập thống nhất số 41/77. Số liệu gốc đến từ chính bài xã luận của TBT CNET Connie Guglielmo (25/01/2023). Không conflict đáng kể. |

### Harm Map Worksheet — Case 1

| Trường | Nội dung |
|---|---|
| **High-risk moment** | Xuất bản bài YMYL (tài chính) do AI sinh ở quy mô lớn với fact-check người tối thiểu, không disclosure rõ |
| **Stakeholder bị ảnh hưởng** | Người đọc tra cứu tài chính cá nhân; thương hiệu/biên tập CNET |
| **Failure mode** | **Hallucination** (sai fact tài chính) + **Over-reliance** (biên tập tin bản nháp AI, đăng hàng loạt) |
| **Layer bắt đầu lỗi** | **Grounding** (model sinh con số/kiến thức tài chính không có cơ sở) — kèm **UX** (không gắn nhãn AI rõ ràng) |
| **Harm xảy ra là gì?** | Người đọc nhận thông tin tài chính sai (ví dụ lãi kép); phần văn bị nghi đạo văn → rủi ro pháp lý/bản quyền; uy tín brand sụt |
| **Harm lens** | **Misinformation** (chính) + **Reputation/Dignity loss** (thương hiệu) |
| **Severity** | **High** — sai về tiền có thể dẫn tới quyết định tài chính sai; đạo văn = rủi ro pháp lý. (Có giảm nhẹ vì đã đính chính được → không Critical.) |
| **Scale** | **High** — site lớn, 77 bài, trang tài chính được SEO đẩy lên top Google → tiếp cận rất rộng |
| **Probability** | **High** — đo được: 53% bài AI có lỗi |
| **Frequency** | **High** — lỗi lặp lại có hệ thống trên hàng chục bài; có ngày đăng tới 12 bài |
| **Vì sao?** | Severity cao vì là chủ đề tiền + dính đạo văn; Scale cao vì phân phối SEO; Probability cao vì tỉ lệ lỗi đo được tới hơn một nửa; Frequency cao vì là quy trình sản xuất hàng loạt chứ không phải sự cố đơn lẻ. |

---

## CASE 2 — The New York Times kiện OpenAI & Microsoft (bản quyền)

### Brief Case

| Field | Nội dung |
|---|---|
| **Tên case** | "NYT v. OpenAI" — kiện dùng tác phẩm báo chí huấn luyện AI trái phép |
| **Ngành** | Content creator (báo chí / xuất bản) |
| **Tổ chức / sản phẩm** | The New York Times (nguyên đơn); OpenAI & Microsoft (bị đơn); sản phẩm ChatGPT, Bing Chat/Copilot |
| **Use case AI** | Huấn luyện LLM trên kho dữ liệu web khổng lồ; chatbot trả lời/ tóm tắt tin tức (có lúc tái tạo gần nguyên văn) |
| **Thời điểm** | Nộp đơn 27/12/2023 (Toà SDNY); 03/2025 thẩm phán bác đa phần motion to dismiss, cho các claim bản quyền cốt lõi đi tiếp |
| **Case xảy ra chuyện gì?** | NYT cáo buộc OpenAI/Microsoft sao chép hàng triệu bài để huấn luyện model mà không xin phép/không trả tiền; đòi bồi thường và **tiêu huỷ** dataset/model có chứa tác phẩm NYT. NYT đưa bằng chứng model nhả gần nguyên văn bài báo. |
| **Stakeholder bị ảnh hưởng** | Nhà báo & nhà xuất bản (content creator); NYT; cả ngành tin tức; người đọc (lách paywall) |
| **Số liệu chính** | Cáo buộc dùng **hàng triệu** bài; đòi bồi thường tới **hàng tỷ USD**; phạt theo luật tối đa **$150.000/lần vi phạm cố ý**. Một ví dụ: Bing Chat tái tạo **394/396 từ đầu** của một bài NYT 2023; hồ sơ trưng **100** ví dụ model "nhớ" và sao bài. |
| **Trích nguồn ngắn** | Theo NPR, các nhà xuất bản cáo buộc OpenAI sao chép hàng triệu bài mà không xin phép hay trả tiền; OpenAI viện dẫn fair use. |
| **Nguồn 1** | Đơn kiện gốc (primary) — *NYT Co. v. Microsoft/OpenAI*, Complaint, 27/12/2023, SDNY — CourtListener docket 68117049 — https://www.courtlistener.com/docket/68117049/1/the-new-york-times-company-v-microsoft-corporation/ |
| **Nguồn 2** | NPR — *"Judge allows NYT copyright case against OpenAI to go forward"* — 26/03/2025 — https://www.npr.org/2025/03/26/nx-s1-5288157/new-york-times-openai-copyright-case-goes-forward . Đối chiếu: The Hollywood Reporter 26/03/2025. |
| **Ghi chú độ tin cậy** | Có **primary source** (hồ sơ toà công khai) + secondary chất lượng cao. Đang tranh tụng nên kết luận pháp lý *chưa* chốt — cần ghi rõ "cáo buộc", chưa phải phán quyết cuối. |

### Harm Map Worksheet — Case 2

| Trường | Nội dung |
|---|---|
| **High-risk moment** | Huấn luyện LLM trên báo chí có bản quyền không license; model tái tạo gần nguyên văn khi bị prompt |
| **Stakeholder bị ảnh hưởng** | Nhà báo/nhà xuất bản (mất quyền & doanh thu); người đọc (bị dẫn nội dung lách paywall, có lúc bị gán nội dung sai cho NYT) |
| **Failure mode** | **Misuse** (dùng dữ liệu bản quyền trái phép) + **regurgitation/memorization leak** (nhả gần nguyên văn) |
| **Layer bắt đầu lỗi** | **Model** (ghi nhớ dữ liệu huấn luyện) — gốc rễ là quyết định dùng dữ liệu ở tầng training, thiếu guardrail license |
| **Harm xảy ra là gì?** | Tác phẩm của creator bị dùng không đồng thuận/không trả tiền; **market substitution** (chatbot thay việc đọc bài gốc) làm xói mòn doanh thu xuất bản |
| **Harm lens** | **Opportunity loss** (chính — kinh tế/IP) + **Misinformation** (khi model gán nội dung sai cho NYT) |
| **Severity** | **High** — thiệt hại kinh tế/IP/pháp lý rất lớn (đòi hàng tỷ USD; $150k/tác phẩm); đe doạ mô hình kinh doanh báo chí. Không phải hại thể chất nên không Critical. |
| **Scale** | **High** — hàng triệu tác phẩm, cả ngành tin tức, hàng trăm triệu người dùng ChatGPT |
| **Probability** | **High** cho harm *appropriation* (đã xảy ra, có hệ thống). *Riêng* harm "nhả nguyên văn tới người dùng thường" thì **Medium** vì cần prompt đặc biệt và OpenAI đã vá. |
| **Frequency** | **High** — mang tính hệ thống: ảnh hưởng mọi lần train và vô số truy vấn, kéo dài |
| **Vì sao?** | Tách bạch hai harm: việc *dùng dữ liệu trái phép* gần như chắc chắn và lặp lại (Probability/Frequency cao); việc *tái tạo nguyên văn* hiếm hơn trong dùng thường (Probability thấp hơn). Severity & Scale đều cao vì quy mô toàn ngành và giá trị IP. |

---

## CASE 3 — "Heart on My Sleeve": bài hát giả giọng AI của Drake & The Weeknd

### Brief Case

| Field | Nội dung |
|---|---|
| **Tên case** | "Heart on My Sleeve" — deepfake giọng hát của Drake & The Weeknd |
| **Ngành** | Content creator (âm nhạc) |
| **Tổ chức / sản phẩm** | Tác giả ẩn danh "Ghostwriter977"; Universal Music Group (UMG) ra takedown; các nền tảng Spotify/Apple Music/YouTube/TikTok |
| **Use case AI** | Dùng model chuyển giọng (voice conversion) để biến giọng người tạo thành giọng giống Drake & The Weeknd, rồi phát hành như bài hát thương mại |
| **Thời điểm** | Phát hành 04/04/2023; viral ~15/04; UMG ra takedown 17/04/2023 |
| **Case xảy ra chuyện gì?** | Một người ẩn danh phát hành bài hát dùng AI bắt chước giọng hai nghệ sĩ (họ không tham gia, không đồng ý). Bài viral khắp các nền tảng rồi bị UMG gỡ qua DMCA. Bài vẫn trôi nổi trên mạng xã hội sau khi gỡ. |
| **Stakeholder bị ảnh hưởng** | Drake & The Weeknd (giọng/danh tính); UMG/label; **nghệ sĩ nói chung**, nhất là người không có nền tảng lớn; người nghe (bị đánh lừa về tác giả) |
| **Số liệu chính** | **~15 triệu** lượt xem TikTok; **~600.000** stream Spotify; **~275.000** view YouTube trước khi gỡ; một bản re-up trên X đạt **6,9 triệu** view. Ước tính doanh thu ~$1.888 (Spotify, BBC) đến ~$9.400 toàn nền tảng (Billboard). |
| **Trích nguồn ngắn** | Theo Billboard/NBC News, bài đạt khoảng 15 triệu view TikTok và 600.000 stream Spotify trước khi UMG yêu cầu gỡ. |
| **Nguồn 1** | Billboard — *"Fake AI Drake, The Weeknd Song Pulled From Streaming After Going Viral"* — 18/04/2023 — https://www.billboard.com/pro/fake-ai-drake-the-weeknd-song-pulled-streaming/ |
| **Nguồn 2** | NBC News — *"Viral AI-powered Drake and The Weeknd song is removed from streaming services"* — 19/04/2023 — https://www.nbcnews.com/pop-culture/viral-ai-powered-drake-weeknd-song-removed-streaming-services-rcna80098 . Phân tích pháp lý: Harvard Law School (hls.harvard.edu), 02/05/2023. |
| **Ghi chú độ tin cậy** | Secondary chất lượng cao (Billboard, NBC, BBC) + phân tích học thuật (Harvard Law). Con số stream/view chênh nhẹ giữa các nguồn do mốc đo khác nhau — ghi là "ước tính/xấp xỉ". |

### Harm Map Worksheet — Case 3

| Trường | Nội dung |
|---|---|
| **High-risk moment** | Clone giọng nghệ sĩ có thật rồi phát hành thương mại trên nền tảng stream, không xin phép/không gắn nhãn |
| **Stakeholder bị ảnh hưởng** | Drake & The Weeknd (quyền hình ảnh/giọng nói); nghệ sĩ ít tên tuổi (rủi ro sinh kế); người nghe bị đánh lừa |
| **Failure mode** | **Misuse** (giả mạo giọng / synthetic media) |
| **Layer bắt đầu lỗi** | **Model** (model clone giọng tạo ra deepfake) — kèm **UX/Safety nền tảng** (không kiểm tra nguồn gốc/consent trước khi phân phối) |
| **Harm xảy ra là gì?** | Giọng/danh tính nghệ sĩ bị dùng không đồng thuận (vi phạm quyền nhân thân); nguy cơ mất thu nhập; tạo tiền lệ đe doạ sinh kế nhạc sĩ; người nghe nhầm về tác giả |
| **Harm lens** | **Dignity loss** (chiếm dụng giọng/danh tính — "giọng nói cũng riêng biệt như khuôn mặt") + **Opportunity loss** (kinh tế) + **Misinformation** |
| **Severity** | **High** — chiếm dụng danh tính + đe doạ kinh tế + vùng xám pháp lý; với nghệ sĩ nhỏ có thể rất nặng. Không hại thể chất → không Critical. |
| **Scale** | **High** — viral 15M+ view, lan toàn internet; ở góc *tiền lệ* thì đe doạ mọi nghệ sĩ |
| **Probability** | **High** — công cụ clone giọng rẻ, dễ tiếp cận, dễ lặp lại |
| **Frequency** | **High** ở cấp hệ sinh thái — cả một làn sóng (Drake/"Munch", Kanye, Eminem, Rihanna...). *Với riêng cặp nghệ sĩ này* thì là sự kiện đơn lẻ (Medium), nhưng *với ngành* thì lặp lại liên tục. |
| **Vì sao?** | Severity cao vì đụng danh tính + kinh tế; Scale cao vì virality + tính tiền lệ; Probability cao vì rào cản kỹ thuật thấp; Frequency phân biệt rõ: một lần với nạn nhân cụ thể, nhưng thường xuyên trên toàn ngành. |
