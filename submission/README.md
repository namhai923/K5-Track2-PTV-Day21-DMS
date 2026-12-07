# Bài nộp Day 21 · DMS (Nhóm g01)

## Phiên bản

- CVAT: `2.75.0`
- Toolkit: `dms_lab 1.1.0`
- Guideline: `dms-lab-v1.1`

## Lệnh chạy lại

```powershell
python -m dms_lab normalize --input submission/exports/before --out work/before
python -m dms_lab check --in work/before --out reports/before
python -m dms_lab normalize --input submission/exports/after --out work/after
python -m dms_lab check --in work/after --out reports/after
```

## Đóng góp thành viên

| Thành viên | Đóng góp |
|---|---|
| A | Gán nhãn `c1`, rà soát và sửa cờ biên sự kiện. |
| B | Gán nhãn `c2`, kiểm tra export và chạy `normalize`/`check`. |
| C | Gán nhãn `c3`, rà soát ca khó và tổng hợp báo cáo. |
| D | Gán độc lập `c1-r2` và tham gia phân xử bất đồng. |
