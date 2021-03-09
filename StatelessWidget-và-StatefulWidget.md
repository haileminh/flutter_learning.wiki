Tiếp nối bài trước, ở bài này chúng ta sẽ đi tìm hiểu 2 loại widget mà thường hay sử dụng nhất đó là StatefulWidget và StatelessWidget,

Mở đầu chúng ta sẽ tìm hiểu về State

> State
* State là thông tin thể hiện trên Widget mà có thể thay đổi trong suốt thời gian sống sót trên đời của Widget

Ví dụ như khi bạn tạo widget là bóng đèn, bóng đèn có thông tin cơ bản là kích và màu sắc. 
* kích thước của bóng đèn là cố định
* màu sắc bóng đèn có thể thay đổi

Trong 2 thông tin bóng đèn thì kích thước không phải là state vì kích thước bóng đèn là cố định, không thay đổi. Còn với màu sắc thì là state vì màu sắc có thể thay đổi, mỗi khi màu sắc thay đổi thì widget cũng phải rebuild lại.

Các data có thể thay đổi được này, được quản lý trong một class có tên là State tách biệt với class Widget giống như thế này:

    class BulbWidget {
     final size = 10;//height này cố định ko thay đổi nên để final
    }

    // State được quản lý trong class riêng này
    class State {
     String currentLight = "Đỏ; // màu đèn sẽ thay đổi
    }

> StatefulWidget
* Khi đã hiểu khái niệm về State rồi thì StatefulWidget là chỉ đơn giản là một Widget mà có State tức là nó có data có thể thay đổi được. Khi state thay đổi, nó sẽ gọi lại hàm build để rebuild widget. Nhờ đó mà UI thay đổi.

Đây là cấu tạo của một StatefulWidget:

        class BulbWidget extends StatefulWidget {
         final size = 10;
         @override
         State<StatefulWidget> createState() {
         return BulbState();
        }
       }

       // khi object Widget gọi hàm createState thì object State ra đời
       class BulbState extends State<BulbWidget> {
       var currentLight = 'Đỏ';

       void _changeColor() {
       currentLight = currentLight == "Xanh" ? "Đỏ" : "Xanh";
      }

      @override
      Widget build(BuildContext context) {
       return Scaffold(
       appBar: AppBar(
        title: Text('Miichisoft'),
       ),
       body: Center(
        child: Text(
            'Kích thước bóng ${widget.size} và đèn đang có màu $currentLight'),
      ),
      floatingActionButton: FloatingActionButton(
        onPressed: () {
          setState(() {
            _changeColor();
          });
        },
        child: Icon(Icons.color_lens),
       ),
      );
     }
    }

* Lifecycle của StatefulWidget bao gồm
1. createState() - khi tạo ra 1 StatefulWidget thì createState() sẽ được gọi để tạo ra State cho widget và thêm widget vào widget tree.
2. initState() - đây là phương thức đầu tiên được gọi lúc ta khởi tạo widget. Nó được gọi 1 và chỉ 1 lần duy nhất và khi override lại thì cần phải gọi lại super.initState(). Chúng ta sử dụng phương thức này cho:
   Khởi tạo dữ liệu cho 1 BuildContext cụ thể
   Khởi tạo các thuộc tính cho parent widget
   Khi chúng ta đăng kí 1 Stream, khởi tạo dữ liệu hoặc thay đổi dữ liệu của widget
3. didChangeDependencies() - đây là phương thức tiếp theo sẽ được gọi sau khi initState() được khởi tạo. Override phương thức này có nghĩa là widget đã được liên kết với 1 InheritedWidget hoặc bạn muốn State lắng nghe sự thay đổi của widget được thừa kế . Một khi đã liên kết widget với InheritedWidget thì mỗi khi widget rebuild thì phương thức này sẽ được gọi.
4. build() - đây là phương thức sẽ được gọi mỗi khi State thay đổi hoặc là khi InheritedWidget cần thông báo cho các widget đã đăng kí.
5. didUpdateWidget() - phương thức được gọi nếu parent widget thay đổi hoặc có widget cần rebuild, nhưng nó cần phải cùng runtimeType. Flutter có cơ chế tái sử dụng State trong thời gian dài, do đó, trong trường hợp này ta cần khởi tạo lại dữ liệu.
6. setState() - đây là phương thức mà bạn sẽ phải "vọc" khá nhiều khi làm việc với Flutter. Nó thông báo cho framework biết dữ liệu đã thay đổi và widget nên rebuild lại. setState() nhận 1 callback đồng bộ.
7. deactivate() - hiếm khi ta phải đụng đến phương thức này, bởi vì nó được gọi khi 1 widget bị xóa khỏi widget tree nhưng có thể thêm vào lại nếu frame vẽ lên widget đó chưa kết thúc. Phương thức này được tạo để phục vụ việc di chuyển State từ điểm này đến điểm khác trên widget tree.
8. dispose() - gọi khi State đã được xóa hoàn toàn.

> StatelessWidget
* Đây là những widget không quan tâm đến việc thay đổi, tạo ra 1 lần duy nhất hoặc hiểu cách đơn giản hơn thì đây là widget chỉ nhận khởi tạo có sẵn rồi thực thi nó và không có thay đổi State. Ví dụ như widget Text, Center, MaterialApp, …
* Cấu trúc của một StatelessWidget như sau:

      class MyWidget extends StatelessWidget {
       MyWidget({Key key, this.param,}) : super(key: key);
       String param;
       @override
       Widget build(BuildContext context) {
        return Container(
        child: Text('Hello World),
        );
       }
      }
Bạn có thể thấy, chúng ta có thể thêm vài tham số vào constructor. Tuy nhiên, hãy nhớ rằng những tham số này sẽ không thay đổi (immutable) ở những lần build sau.
Lifecycle của StatelessWidget gồm:
* Khởi tạo
* Render widget thông qua build()

**Tổng kết lại thì: StatefulWidget là Widget có State, còn StatelessWidget là widget không có State. Vì StatefulWidget có State nên data trong StatefulWidget có thể thay đổi được và nó có thể chủ động update UI bằng hàm setState. Còn data trong StatelessWidget không thể thay đổi được nên nó muốn update được UI thì phải nhờ thằng cha (có thể là một StatefulWidget nào đó) có khả năng thay đổi data giúp nó rồi truyền data xuống lại cho nó thông qua constructor.**

Nếu chúng ta có Widget Tree rất là sâu thì khi ta muốn truyền data từ Widget cha(root) xuống widget con cuối cùng thì không lẽ chúng ta sẽ phải truyền qua từng widget con à? Có cách nào đơn giản hơn không? Câu trả lời là có đó, chúng ta sẽ sử dụng BuildContext kết hợp với InheritedWidget, 2 thằng này là gì thì các bạn đọc tiếp các phần sau nhé

Ok bài viết của mình xin được dừng tại đây.