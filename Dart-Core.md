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
## 4. Collection
* Enumerated types - còn được gọi là enum, một kiểu class đặc biệt sử dụng để biểu diễn một tập hợp giá trị không đổi

    > enum color{
    >   red, blue, green
    > }
*  List - một collection thông dụng, dùng để tập hợp các phần tử vào 1 mảng, trong Dart chỉ có duy nhất object List và nó làm hết công việc của ArrayList như add, remove, insert.
   >  List<int> numbers = [1,2,3,4]
   >  List mix = [69, ‘kimochi’, true, object] // List<dynamic>
*  Map - 1 object thông dụng chứa các cặp key - value. Dart hỗ trợ map literals và kiểu dữ liệu Map.

       Map roles = {'N': 'dev', 'H': 'tester', 'T': 'designer'};
       Map<String, int> languages = Map();
       languages.putIfAbsent('java', () => 1890);
       languages.putIfAbsent('dart', () => 2011);
       languages.putIfAbsent('java', () => 1995);

*  Set - tập hợp các giá trị không theo thứ tự và không trùng lặp

        Set<int> numbers = new Set<int>();
        numbers.add(3);
        numbers.add(2);
        numbers.add(2);
        numbers.add(7);

        var age = {1, 'a', true};

* Queue - collection có thể thao tác cả 2 đầu vào của mình. 1 đầu để đưa dữ liệu và 1 đầu xóa dữ liệu. Hữu dụng khi xây dựng collection theo kiểu first in, fist out. 
       
       Queue numbers = new Queue();

## 5. Flow control
* assert - ngắt 1 thực thi thông thường khi điều kiện trả về sai và throw exception

      assert(name == “hai”)
* if else - như mọi ngôn ngữ khác, sử dụng để điều hướng.

      if(condition) {
       // do something
      } else {
       // do another
      }
* switch case - như mọi ngôn ngữ khác, cũng sử dụng để điều hướng.

      var condition;
      switch(condition) {
      case decision:
       // do something;
       break;
      case decison1:
       // do another thing;
       break;
      default:
       // do default result;
       break;
* while

      while(condition) {
       // do something
      }
* do while

       do {
        // do something
       } while(condition);
* for loop

      List alphabets = ['alpha', 'beta', 'gamma', 'delta', 'epsilon', 'zeta'];

      // for with index
      for(int i = 0; i < alphabets.length; i++) {
       // do something
      }

      // for each item
      for(var word in alphabets) {
      // do something
      }

      alphabets.forEach((String item) {
      // do something
      });
## 6. Function
* Basic function - Dart là ngôn ngữ hướng đối tượng, hàm trong Dart cũng là một object và có một kiểu dữ liệu cho nó. Điều đó có nghĩa là có thể gán 1 function cho 1 biến hoặc dùng nó làm đối số cho 1 function khác.

       bool isYourName(String name) {
       return name == 'hailm';
       }
* Nếu không khai báo kiểu dữ liệu thì sẽ mặc định là void hoặc tuỳ vào kết quả trả về của hàm

       isYourName(String name) {
       return name == 'hailm';
       }
* Để rút gọn thì ta nên dùng cú pháp => đối với hàm không có block code
       
       isYourName(String name) => name == 'hailm;
* Optional named parameter function - khi gọi hàm bạn có thể chỉ định tên tham số đã khai báo tổng hàm và gọi tham số tuỳ ý không cần quan tâm đến thứ tự của nó (sử dụng {})

        void declareUser(bool isName, {int age, int gender}){
        //do something
        }
        declareUser(‘Hailm’, gender: 1, age: 10)
* Optional unnamed parameter function -  bạn có thể tạo ra 1 tham số tuỳ chọn khi khởi tạo hàm, lúc gọi hàm bạn có thể truyền hoặc không truyền đối số vào cho nó và phải gọi đúng thứ tự như lúc khởi tạo (Sử dụng []).
 
        void declareUser(bool isName, [int age, int gender = 1]){
        //do something
        }
        declareUser(‘Hailm’, 10, 2)
* Anonymous function - hầu hết mọi hàm đều có 1 cái tên để thể hiện hàm đó làm gì nhưng chúng ta vẫn có thể khởi tạo 1 hàm không tên và gọi nó là anonymous function hoặc có thể là lambda hoặc closure. Anonymous function được khởi tạo lúc runtime, nó có thể gán cho 1 biến, gọi 1 hàm khác.

        var alphabets = ['alpha', 'beta', 'gamma', 'delta', 'epsilon', 'zeta'];

         alphabets.forEach((String item) {
         print('${alphabets.indexOf(i)item);
         });

         var sayHello = () => print('Hello world);

         sayHello();
##7. Null aware operator

* ?: (Ternary Operator) - đa số các ngôn ngữ đều hỗ trợ, thay thế cho if else.

         height < 175 ? ‘Short’ : ‘Tall’;
* ?? - toán tử kiểm tra null, nếu biến trả về null thì sẽ gán cho 1 giá trị mặc định

         String name = user.company ?? “ABC”
* ??= - kiểm tra biến có null không, nếu biến null thì gán giá trị mặc định nếu không thì không thực thi.
         
         Alphabet alphabet;
         alphabet ??= Alphabet('alpha');
* ?. - truy cập vào 1 method hoặc 1 object nếu nó không null, ngược lại thì trả về null.

         Alphabet alphabet;
         // nếu aphabet có giá trị character thì gán cho biến character ngược lại sẽ trả ra null
         String character = alphabet?.character;

         // tốt hơn thì nên gán giá trị mặc định nếu giá trị trả về là null
         String character = alphabet?.character ?? 'alpha';
## 8. Classes
Dart là ngôn ngữ hướng đối tượng với các class và thừa kế dựa trên mixin(mixin - based inheritance). Mỗi object đều là thể hiện của 1 class và tất cả class đều xuất phát từ Object class (trừ bản thân nó). Thừa kế dựa trên mixin có nghĩa là mỗi class đều có 1 super class (trừ Object class), phần bên trong của mỗi class đều có thể được tái sử trong nhiều class con.
* Create a class

         class User {
          String name;
          int age;
         }
* Constructor: Dart cho phép chúng ta đặt tên cho constructor

         class User {
          String name;
          int age;
         }
         c1: User(this.name, this.age)
         c2: User.fromAge(int age){}
* Super constructor
      
        class User {
        String name;
        int age;
        User(this.name, this.age)
        User.fromAge(int age):this(‘’, age)
       }
* Access modifier - Trong Dart không có public, private, internal, protected, mặc định là default hêt. Nếu muốn biến, hàm là private thì thêm _ phía trước tên.
* getter/ setter: Nếu đã có private thì cần phải có get/ set để truy cập và gán giá trị.

        int get getAge => _age;
        set setAge(int age){
        _age = age
        }
* Extension

        extension <tên extension> on <Type>{
        //body function
        }
       Ví dụ
       extension StringEx on String {
       void removeSpace() {
       this.replaceAll(" ", "");
         }
       }
* 10. Object oriented programming
* Encapsulation - tính bao đóng là đối tượng được bảo vệ không cho các truy cập từ code bên ngoài như thay đổi trạng thái hay nhìn trực tiếp. Tính bao đóng của Dart được thể hiện bằng cách khai báo ( _ )trước biến hoặc hàm, phạm vi hoạt động của nó là trong library chứa nó và kể cả khi import thì bạn cũng không thể gọi trực tiếp được.

       int _x;

       void _init() {
       // do something
       }

* Inheritance - tính kế thừa là khả năng cho ta xây dựng class dựa trên tính chất của class đã có. Đó là class Cha, các class Con phát sinh từ class Cha và đương nhiên nó cũng sẽ được thừa kế tính chất của Cha. Class Con có thể sử dụng các tính chất như định nghĩa ở class Cha thông qua super hoặc có thể định nghĩa lại.

        class Vehicle {
        void countNumberOfWheels(int wheel) {
        print('This vehicle has $wheel wheels');
         }
        }

       class Bike extends Vehicle {
       @override
       void countNumberOfWheels(int wheel) {
       super.countNumberOfWheels(wheels);
        }
      }

* Polymorphism - tính đa hình là các object trong cùng 1 họ tuân thủ theo 1 thể hiện nhưng có thể thực thi theo nhiều cách khác nhau.
1. Override - khi cùng 1 phương thức nhưng cách bên trong phương thức đó thực hiện ở từng nơi lại khác nhau. Ví dụ phương thức countNumberOfWheels ở ví dụ trên, xe máy sẽ trả về 2 nhưng xe ô tô lại trả về 4.
2. Overload - không được support trong Dart nhưng bạn có thể sử dụng optional parameter để thay thế, cùng 1 phương thức nhưng có tham số khai báo trong nó có thể được xài hay không được xài.
* Abstraction - tính trừu tượng là sự tập trung vào các tính chất cối lõi nhất của 1 object, loại bỏ đi những tính chất rườm rà xung quanh.
* Interface/ Protocol - Dart không hỗ trợ interface để khai báo nhưng mỗi class đều định nghĩa một interface.
* Mixins và mixin - đây là khái niệm khiến nhiều người khi tiếp xúc với Dart khá lúng túng. Vậy mixin là gì? Mixins là gì? và liệu một chiếc xe máy có thể chạy trên nước?
  Mixins - cách để trừu tượng hóa và tái sử dụng code trong các class khác nhau.