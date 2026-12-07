# HCM-KS26-CNTT1_IT103_Session06_Ex010
[XEM BÀI LÀM Ở ĐÂY](https://www.figma.com/design/zoH6cwVO0mKfInhY8Lu8fH/Untitled?node-id=11-49&t=b4q2GZsw24nKxndT-1)

### Ảnh bước 3
<img width="1237" height="674" alt="image" src="https://github.com/user-attachments/assets/cabbefca-af94-4068-959e-19a9cf0d778c" />

|Cách	Cấu hình|Hiện tại|Thêm bộ môn thứ 7|Thêm cả Loading|
|---|---|---|---|
|A|Biểu tượng, nhãn, trạng thái, kích thước đều là Variant|72|84|112|
|B|Biểu tượng là Variant; nhãn là Boolean; trạng thái, kích thước là Variant|36|42|56|
|C|Biểu tượng là Instance Swap; nhãn là Boolean; trạng thái, kích thước là Variant|6|6|8|

- Tôi chọn cách C vì dùng Instance Swap và Boolean giúp tách các thuộc tính độc lập, tránh bùng nổ biến thể khi mở rộng.
- Bằng chứng là khi thêm cả bộ môn thứ 7 và trạng thái Loading, Cách C chỉ cần 8 biến thể thay vì 112 như Cách A.
