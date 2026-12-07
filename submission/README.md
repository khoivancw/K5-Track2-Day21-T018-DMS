# Day 21 DMS · T018

Gói nhóm `g01`, guideline `dms-lab-v1.1`, toolkit `dms_lab 1.1.0`. Bản gán độc lập được kiểm trên CVAT Community `2.74.1` ở máy Khởi.

## Chạy lại

Chạy từ gốc repo sau khi cài thư viện trong `requirements.txt`.

```powershell
python -m dms_lab normalize --manifest submission/manifest --input submission/exports/before --out work/before-replay
python -m dms_lab check --input work/before-replay --out reports/before-replay
python -m dms_lab normalize --manifest submission/manifest --input submission/exports/overlap --out work/overlap-replay
```

Bản `before` đọc đủ 1.440 frame và 600 điểm landmark. File [review_log.csv](qc/review_log.csv) ghi các cờ, bằng chứng và hướng xử lý. [Báo cáo QC](report.md) ghi rõ số liệu trước/sau, phân xử bất đồng `c1` vs `c1-r2`, hạn chế và quyết định QC.

Để kiểm lại sáu ZIP `after` và đo đồng thuận, chạy:

```powershell
python -m dms_lab normalize --manifest submission/manifest --input submission/exports/after --out work/after-replay
python -m dms_lab check --input work/after-replay --out reports/after-replay
python -m dms_lab compare --ref work/after-replay --pred work/overlap-replay --intersect --out work/agreement-replay.json
```

## Đóng góp

| Thành viên | Đóng góp |
| --- | --- |
| A · Hoàng Nam | Gán c1, xuất bản trước QC và sửa nhãn sau lượt review đầu. |
| B · Nguyễn Mạnh Dũng | Gán c2, xuất nhãn và chạy kiểm tra phần c2. |
| C · Tiến Vinh | Gán c3, xuất nhãn và xuất lại video c3 ở cấp Task để bộ kiểm tra định danh được clip. |
| D · Hoàng Quốc Mạnh | Phụ trách bản gán độc lập `c1-r2` |
| E · Lê Văn Khởi | Gom các bản xuất, phụ trách review và QC, điều phối việc sửa và xuất lại c1, c3, tổng hợp kết quả và viết báo cáo. |
