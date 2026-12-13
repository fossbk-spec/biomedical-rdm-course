# Đóng góp

Cảm ơn bạn đã đóng góp cho khóa học. Vui lòng mở issue để mô tả lỗi nội dung,
nguồn hoặc bản dịch; với thay đổi lớn, hãy thảo luận trước khi mở pull request.

Mọi thay đổi nội dung phải dựa trên nguồn đã có trong repo nguồn, không thêm
khẳng định hoặc tài liệu tham khảo chưa được kiểm chứng. Trước khi gửi pull
request, chạy `quarto render` và các kiểm tra đếm câu quiz.

## Generating book pages

```text
python scripts/sync_from_book.py --export <filtered-export> --book <book-root> --rules <export-rules.json> --out build/course
```

Use `--self-test` for synthetic parser and safety checks. Generated files are disposable; edit the book source, not `course/`.
