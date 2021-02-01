## 1. Project structure
*  Thư mục bin: đây là nơi chứa các file public tools để chạy Dart scripts.
* Thư mục lib: đây là nơi chứa các file public libraries để import vào trong các file ở thư mục bin.
* pubspec.yaml: nơi import dependency, quản lí phiên bản của Dart, etc.. nó tương tự gradle/ pod trong Android/ IOS và được viết bằng YAML language.* 
## 2. Important concepts
* Bất kì thứ gì có thể đặt vào 1 biến đều là object và mọi object đều là thể hiện của 1 class. Số, hàm, null đều là object. Mọi object thì đều xuất phát từ Object class.
* Tuy Dart là strong typed nhưng Dart vẫn hỗ trợ loose typed. Có nghĩa là nếu bạn chưa chắc chắn về kiểu dữ liệu cho biến thì vẫn có thể khai báo với kiểu dynamic.
* Dart hỗ trợ generic type, ví dụ List<int> và List<dynamic>.
* Dart hỗ trợ top-level function (như hàm main()). Bạn có thể tạo ra 1 hàm bên trong hàm khác (nested hoặc local function).
* Dart cũng hỗ trợ top-level variables.
* Không như Java, Dart không có các từ khóa để set access modifier. Nếu 1 identifier bắt đầu với ( _ ) thì nó là private trong library của nó.
* Identifier có thể bắt đầu bằng một chữ cái hoặc dấu gạch dưới ( _ ).
* Dart vừa hỗ trợ expressions (Các biểu thức +, -, *, / ,==...), vừa hỗ trợ statements(Các câu lệnh gồm gán, gọi function, khởi tạo object...). Bạn có thể sử dụng biểu thức ? exp1 : exp2 và cũng có thể sử dụng câu lệnh if else.
* Dart tools có thể báo cho bạn 2 loại vấn đề: warnings và errors. Warnings là những dấu hiểu chỉ ra rằng code của bạn có thể không hoạt động, nhưng chương trình của bạn vẫn có thể chạy. Errors có thể là error lúc compile-time hoặc run-time. Error lúc compile-time hiển nhiên sẽ khiến code bạn không chạy được, còn kết quả của error run-time sẽ là những exceptions được throw ra khi chạy.
## 3. Variables
* String - để thao tác với chuỗi và ký tự
* num - thao tác với số
> num number = 17;
> num number1 = 17.03;

* int: Lưu trữ kiểu số nguyên
* double: Lưu trữ kiểu số thập phân
* bool - để khai báo biến boolean
> bool isCheck = true;

* const - để khai báo biến hằng
> const double pi = 3.14;

* dynamic - kiểu dữ liệu động có thể khai báo tất cả các kiểu
> dynamic name = “Jery
> dynamic birthday = 15
> dynamic isHandsome = true

* var - dùng để khai báo biến khi chưa biết kiểu giá trị, không thể dùng để khai báo kiểu trả về của hàm.
> var text = “Hello world”

* Runes - sử dụng với các emoji
> Runes clap = Runes(‘\n{1f44f}’)

* Toán tử
 * +, -, *, %
 * ~/: chia lấy phần nguyên (5~/2 = 2)
 * / : chia lấy đúng giá trị (5/2 = 2.5)
 * is, is! kiểm tra type của biến

Chú ý: Tất cả các biến trong Dart đều không phải là kiểu dữ liệu nguyên thuỷ mà là kiểu đối tượng, vì vậy chúng có thể null.
