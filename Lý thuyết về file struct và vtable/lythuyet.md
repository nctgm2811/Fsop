# Lý thuyết về file struct và vtable
Mỗi chương trình được tạo ra sẽ có 3 kênh truyền dữ liệu mặc định là `stdin`, `stdout` và `stderr`. Kênh truyền dữ liệu thì nghe có vẻ khó hiểu chứ thật ra nó là 3 kênh phụ trách xử lý `luồng input/output`. `Stderr` sẽ là kênh đứng đầu sau đó tới `stdout` và `stdin`.

<img width="888" height="686" alt="image" src="https://github.com/user-attachments/assets/86f1b3e8-6621-4fd4-8b5c-e528d7b765e4" />


Trên libc tại vùng có quyền read write sẽ có một biến tên là `_IO_list_all` biến này sẽ chứa ptr trỏ đến `stderr`

<img width="1492" height="387" alt="image" src="https://github.com/user-attachments/assets/578cea37-9da3-4a91-8a66-08a595ecc122" />


Bên trong một kênh truyền sẽ được chia thành 2 thành phần. Phần 1 là `_IO_file` hay còn gọi là file struct có kích thước 0xd8 byte và phần 2 là vtable với kích thước 8 byte

<img width="1452" height="608" alt="image" src="https://github.com/user-attachments/assets/e15e668d-8405-44d2-bb14-e45844d38c42" />


Vtable bên trong một kênh truyền thực chất chỉ là một ptr `_IO_file_jumps` và nơi nó trỏ đến mới chính là vtable thật.Vtable là một bảng các con trỏ của các hàm phụ trách đọc, ghi và một số công dụng khác

<img width="1337" height="609" alt="image" src="https://github.com/user-attachments/assets/257391b5-05c5-4891-a85e-b51a8df8997e" />


File struct được chia gọn thành 2 phần chính. Phần một là phần dữ liệu gồm các con trỏ quản lý buffer cho biết dữ liệu đã được đọc hay ghi tới đâu rồi. Phần 2 là phần quản lý trạng thái gồm các ptr và giá trị thể hiện các trạng thái như flag để thể hiện trạng thái của các cờ, quyền đọc ghi của stream, đang ở mode nào byte thường hay widechar,....

<img width="1477" height="566" alt="image" src="https://github.com/user-attachments/assets/4bb4eeec-06e0-4091-b1dd-fe4c0cad03e5" />


2 phần này thường được gọp chung lại và gọi là `_IO_file_plus`. Nếu ta mở thêm 1 file thì không chỉ có 3 fd mặc định mà sẽ có thêm 1 fd nữa. Tuy nhiên sẽ có 2 trường hợp ở đây. Một là ta mở file bằng fopen() thì lúc này fd được tạo ra sẽ có `_IO_file_plus` và được chèn vào trước stderr

<img width="1636" height="791" alt="image" src="https://github.com/user-attachments/assets/45ba5d4e-b4a9-4b2a-be55-db11f173b256" />


Nếu ta không mở bằng fopen() mà mở bằng open() thì vẫn sẽ tạo ra fd mới tuy nhiên fd này lại không có `_IO_file_plus` và chương trình cũng không quăng nó lên nó lên đầu được vì nếu `_IO_list_all` trỏ vào nó mà nó không có `_IO_file_plus` thì lấy đâu ra trường chain để nhảy qua kênh phía sau
## Ưu và nhược điểm của 2 cách fopen() và open()
`fopen():`
- Ưu điểm: cực kì gọn và tiện khi dữ liệu sẽ được dồn hết vào buffer rồi mới xử lý nên chỉ tốn một lần syscall ngoài ra còn làm việc theo dòng, kí tự và định dạng
- Nhược điểm: có khả năng buffer sẽ bị kẹt nếu không nhận được tín hiệu, ngoài ra vì bên trong `_IO_file_plus` sẽ thao tác ngầm khá nhiều như malloc hay sử dụng vtable,... Nên sẽ thiếu tính kiểm soát 

`open():`
- Ưu điểm: ta tự control chương trình theo từng bước nên sẽ cực kì chặt chẽ không có thao tác thừa nào cả, cũng không có khả năng bị kẹt buffer vì dữ liệu sẽ đi thẳng xuống kernel ngay lập tức
- Nhược điểm: vì phải tự control từng bước nên mỗi thao tác sẽ phải syscall một lần nên cực kì chậm. Ngoài ra các hàm như read() hay write() sẽ làm việc theo raw byte chứ không hiểu được các kí hiệu và định dạng (%s,%p,\n,...) nên ta cần phải chủ động tách các kiểu dữ liệu khác nhau ra thành từng lần read hay write
