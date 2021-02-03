1. Check comment tên biến, function
2. Đặt tên biến và function phải có ý nghĩa và đúng nghĩa, không đặt tên có 1 ký tự
3. Biến và hàm khai báo phải được sử dụng (không sử dụng thì phải bỏ đi tránh dư thừa code).
4. Có chỗ nào còn hardcode không?
5. Có chỗ nào đang sử dụng trực tiếp giá trị mà sẽ được sử dụng lại không?
6. Không xử lý tính toán logic ở bên View, phải xử lý ở tần trung gian (ViewMode, Model...).
7. Check null trước khi sử dụng biến
8. Khi thao tác với collection, tận dụng tối đa các hàm có sẵn như isEmpty(), first(), last()...
9. Không lấy lại các giá trị đã lấy. Thay vào đó khai báo 1 biến rồi sử dụng lại biến này.
10. Khi gọi hàm thì không được xử lý logic thẳng trong param.
11. Không truyền quá nhiều param trong 1 function, method.
12. Không lồng quá nhiều if - else vào nhau. Thay thế sử dụng bằng switch (java/ swift sử dụng switch, kotlin sử dụng when)
13. Khi sử dụng try/catch, không nên bỏ qua các ngoại lệ.
14. Không được bắt ngoại lệ chung khi sử dụng nhiều try/catch.
15. Đã format lại code sau khi code hoàn thành chưa?
