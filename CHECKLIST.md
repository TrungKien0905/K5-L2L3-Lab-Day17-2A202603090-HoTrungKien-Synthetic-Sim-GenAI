# Checklist

**Mở 08:00 ngày 01/12/2026 · Đóng 12:00 ngày 02/12/2026.**

## Chuẩn bị
- [x] Fork repo (public), clone, `pip install -r requirements.txt`
- [x] Đọc `SCENARIO.md`

## Phần 1 · CARLA (50 điểm)
- [x] Đủ 30 ảnh, mỗi ảnh có **Hiện trạng**, **Nhận xét nhãn** và **Cần cải thiện kịch bản**
- [x] Nhận xét riêng theo từng ảnh, có đối chiếu với kịch bản S-01
- [x] Tổng kết cả lô: 3 vấn đề lặp lại, tình huống còn thiếu, đề xuất lần chạy sau

## Phần 2 · Ảnh AI (50 điểm)
- [x] 20–30 ảnh trong `ai_images/`, đủ 5 nhóm, mỗi nhóm ít nhất 4 ảnh
- [x] Gán box `person`, `car`, `bus`; có `ai_images/boxes.xml`
- [x] `report/ai_images.md`: model, prompt, số ảnh sinh và giữ, lỗi thường gặp, so với CARLA

## Nộp
- [ ] Push bản rà soát cuối và kiểm tra lại trên GitHub. Bản `cb6f1a5` trên fork đã có 20 ảnh, XML và cả hai báo cáo.
- [ ] Repo **public**, không có token hay thông tin cá nhân. Fork đã xác nhận public và các tệp nộp đã qua rà soát. Commit `cb6f1a5` trên GitHub còn dùng email cá nhân.
- [ ] Dán link repo lên LMS trước hạn
