# Báo cáo khóa học AI

Dự án LaTeX này dùng để tổng hợp và xuất báo cáo cho nhiều khóa học AI, đồng thời tạo các file PDF riêng cho từng khóa học.

## Nội dung hiện có

### PDF tổng
- `main.pdf`: báo cáo tổng hợp 5 khóa học AI.

### PDF tách riêng cho 5 khóa học chính
1. `bao_cao_khoa_hoc_1_large_language_models.pdf`
2. `bao_cao_khoa_hoc_2_introduction_to_generative_ai.pdf`
3. `bao_cao_khoa_hoc_3_boost_productivity_with_gemini_in_bigquery.pdf`
4. `bao_cao_khoa_hoc_4_google_ai_essentials.pdf`
5. `bao_cao_khoa_hoc_5_introduction_to_responsible_ai.pdf`

### PDF tách riêng cho 2 khóa học bổ sung
- `bao_cao_khoa_hoc_unica_lam_chu_chatgpt_tu_a_z.pdf`
- `bao_cao_khoa_hoc_udemy_ung_dung_ai_ky_thuat_prompt_voi_chatgpt.pdf`

## Cấu trúc thư mục

### File chính
- `main.tex`: file LaTeX tổng, dùng để tạo `main.pdf`.
- `components/title.tex`: trang bìa dùng chung.

### Nội dung 5 khóa học chính
- `components/course1.tex`
- `components/course2.tex`
- `components/course3.tex`
- `components/course4.tex`
- `components/course5.tex`

### Nội dung 2 khóa học bổ sung
- `components/unica_course.tex`
- `components/udemy_course.tex`

### File `.tex` build riêng từng PDF
- `bao_cao_khoa_hoc_1_large_language_models.tex`
- `bao_cao_khoa_hoc_2_introduction_to_generative_ai.tex`
- `bao_cao_khoa_hoc_3_boost_productivity_with_gemini_in_bigquery.tex`
- `bao_cao_khoa_hoc_4_google_ai_essentials.tex`
- `bao_cao_khoa_hoc_5_introduction_to_responsible_ai.tex`
- `bao_cao_khoa_hoc_unica_lam_chu_chatgpt_tu_a_z.tex`
- `bao_cao_khoa_hoc_udemy_ung_dung_ai_ky_thuat_prompt_voi_chatgpt.tex`

### File nguồn tham khảo nội dung
- `baocao_unicode_da_sua.docx`
- `2.txt`
- `4.txt`
- `BÁO CÁO THU HOẠCH.docx`

### Thư mục ảnh
- `image/`: chứa ảnh nguồn đang được lưu lại trong repo.

## Cách build

### Build file tổng
```bash
xelatex -interaction=nonstopmode -halt-on-error main.tex
xelatex -interaction=nonstopmode -halt-on-error main.tex
```

### Build file riêng cho từng khóa học
Ví dụ:
```bash
xelatex -interaction=nonstopmode -halt-on-error bao_cao_khoa_hoc_1_large_language_models.tex
xelatex -interaction=nonstopmode -halt-on-error bao_cao_khoa_hoc_1_large_language_models.tex
```

Lặp lại tương tự cho các file `.tex` còn lại.

## Yêu cầu môi trường
- XeLaTeX
- Font `Arial`
- MiKTeX hoặc TeX Live có hỗ trợ `xelatex`

## Ghi chú
- File build tạm như `.aux`, `.log`, `.out`, `.toc`, `.thm` đã được đưa vào `.gitignore`.
- Repo hiện ưu tiên giữ lại:
  - file nguồn `.tex`
  - file PDF đầu ra
  - một số file `.docx` / `.txt` làm nguồn nội dung để đối chiếu và cập nhật sau này.

## Mục tiêu của repo
- Lưu trữ báo cáo tổng hợp nhiều khóa học AI.
- Xuất từng khóa học thành PDF riêng.
- Dễ bổ sung khóa học mới trong tương lai.
