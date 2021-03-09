> Lời mở đầu
Mỗi khi chúng ta tạo ra 1 widget extend từ Stateless hay Stateful thì chúng ta luôn có 1 hàm build với argument là BuildContext

     class CatalogWidget extends StatelessWidget {
      @override
      Widget build(BuildContext context) { // BuildContext là gì?
      // return something
      }
     }
StatelessWidget và StatefulWidget thì đã được làm sáng tỏ trong phần 2 rồi. Bây giờ, chúng ta sẽ tiếp tục tìm hiểu về BuildContext nhé.
> Tình huống
Giả sử chúng ta đang đối mặt với 1 yêu cầu thế này: Làm cái app có 1 màn hình, ở giữa màn hình có cái button. Click vào button đó sẽ show snackbar nội dung: "Không thể truy cập bài viết này". Okay, app khá đơn giản. Trước khi bắt tay vào làm, chúng ta cần biết cách show 1 snackbar trong Flutter. Google phát ra cái doc hướng dẫn ngay:

     final snackBar = SnackBar(content: Text('Tui là SnackBar'));
     Scaffold.of(context).showSnackBar(snackBar); // một hàm static để show widget SnackBar trên

     import 'package:flutter/material.dart';
     void main() => runApp(MyApp());

     class MyApp extends StatelessWidget {
       @override
       Widget build(BuildContext context) {
       return MaterialApp(
         home: MyHomePage(),
       );
     }
    }

    class MyHomePage extends StatelessWidget {
      @override
      Widget build(BuildContext context) {
      return Scaffold(
        body: Center(
          child: FlatButton(
            child: Text('show snackbar'),
            color: Colors.pink,
             onPressed: () {
               // xử lý show snackbar khi click
               final snackBar = SnackBar(content: Text('Không thể truy cập bài viết này vì thấy hay mà không vote'));
               Scaffold.of(context).showSnackBar(snackBar);
             },
           ),
         ),
       );
     }
    }

Khi click vào button “show snackbar” bar kia chúng ta sẽ thấy một lỗi được ném ra đó là:

     Scaffold.of() called with a context that does not contain a Scaffold.

Tạm dịch: Context không chứa Scaffold
Để điều tra nguyên nhân gây ra lỗi. Chúng ta hãy click vào bên trong hàm Scaffold.of(context) xem. Bên trong nó có nói công dụng của hàm này là: "Từ context truyền vào, nó sẽ tìm tất cả parent widget có kiểu là Scaffold gần nhất".

> BuildContext là gì
* BuildContext chứa thông tin về vị trí của widget trên widget tree. Nói cách khác, một BuildContext như là một tham chiếu (reference) đến cái vị trí của widget (widget's location) trong widget tree.
* Tương tác với parent widget như lấy hoặc chia sẻ dữ liệu.

Quay trở lại bài toán bên trên thì nguyên nhân là do ta truyền sai context (tức là ta truyền sai vị trí để hàm Scaffold.of() bắt đầu tìm kiếm). Do ta truyền vào context của MyHomePage, nên hàm Scaffold.of sẽ đi tìm từ vị trí MyHomePage tìm lên trên các widget cha để xem có widget nào là Scaffold không? Khi không tìm thấy Scaffold thì nó sẽ ném ra lỗi.

>Fix bug

Ở đây mình sẽ đưa ra 2 cách để giải quyết bài toán trên.

Cách 1: Tách Widget ra class riêng

Rất đơn giản, chỉ cần extract thằng FlatButton ra class riêng đặt tên là MyButtonWidget để sử dụng cái context của MyButtonWidget trong chính hàm build của nó. Vậy cái context của MyButtonWidget chính là cái ta cần, vì từ context đó, Scaffold.of sẽ tìm thấy được widget cha Scaffold gần nhất.

Cách 2: Sử dụng Builder

     import 'package:flutter/material.dart';

     void main() => runApp(MyApp());

     class MyApp extends StatelessWidget {
       @override
       Widget build(BuildContext context) {
       return MaterialApp(
         home: MyHomePage(),
       );
      }
     }

     class MyHomePage extends StatelessWidget {
      @override
      Widget build(BuildContext context) {
      return Scaffold(
          body: Center(
             child: Builder( // widget Builder wrap widget FlatButton
             // sử dụng thuộc tính builder
             // truyền vào 1 biến hàm có type: Widget Function(BuildContext context)
            builder: (context) => FlatButton(
              child: Text('show snackbar'),
              color: Colors.pink,
              onPressed: () {
                final snackBar = SnackBar(content: Text('Lỗi không thể truy cập bài viết này vì thấy hay mà không vote'));
                Scaffold.of(context).showSnackBar(snackBar);
              },
            ),
          ),
         ),
        );
       }
      }

Như đoạn code trên thì chúng ta sẽ wrap widget FlatButton bên trong Builder và sử dụng context của Build để show snackbar.

Giải thích 1 chút về Builder này thì bản chất nó cũng là widget nhưng nó hỗ trợ việc lấy BuildContext của chính nó.

> Tổng kết

Chúng ta đã tìm hiểu xong về BuildContext, hy vọng bài vết này sẽ giúp các bạn giải thích tại sao mỗi khi tạo 1 widget trong hàm build đều có 1 argument là BuildContext, có thể mới bắt đầu các bạn sẽ ít sử dụng context này, nhưng khi các bạn làm sâu về Flutter thì nó thực sự rất quan trọng nên vì vậy mong mọi người sẽ tìm hiểu thật kỹ về nó.

Bài viết xin được kết thúc tại đây, Hẹn các bạn trong các bài viết tiếp theo nhé.

Bài tiếp theo: InheritedWidget