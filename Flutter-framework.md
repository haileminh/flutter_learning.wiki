Flutter là 1 mobile SDK do Google phát triển, nó giúp người dùng có thể tạo ra được 1 ứng dụng chạy trên cả iOS và Android. Là một Cross-Platform framework nhưng khác với các Cross-Platform hiện tai, Flutter không thông qua bridge, mà nó sẽ chạy engine render riêng (viết bằng C++) và dùng Flutter framework (viết bằng Dart) để giao tiếp với các service. Cả 2 bộ này sẽ được đóng gói cùng ứng dụng và thông qua SDK nó có thể chạy trên đa nền tảng. Kỳ vọng mà team phát triển Flutter nhắm đến là có thể chạy trên đa nền tảng, Flutter ngoài chạy trên mobile thì còn có thể chạy trên nền web thông qua dự án mang tên Hummingbird, chạy trên các thiết bị IoT và cả desktop. Tuy vậy, Flutter cũng còn rất "non trẻ", nó cần thêm thời gian để có thể phát triển hơn nữa và việc chọn Flutter để học cũng là 1 cách để đầu tư cho tương lai.

# Cấu trúc dự án
Để bắt đầu hiểu về Flutter thì đầu tiên chúng ta sẽ đi tìm hiểu về cấu trúc dự án Flutter bằng hình ảnh bên dưới.


1. Folder quan trọng nhất là folder lib, trong đó Flutter có tạo sẵn cho chúng ta 1 file source code là main.dart. Đây cũng chính là nơi chúng ta tạo các file .dart và viết code.
2. Hai folder là android và ios. Đây là thư mục source của từng platform android và ios. Đa số là bạn không cần dùng đến, tuy nhiên cũng sẽ có những tính năng mà flutter không support được mà buộc bạn phải vào đây viết native code, android thì sử dụng Java hoặc Kotlin còn ios sử dụng Objective-C hoặc Swift. Nếu các bạn chưa biết native code thì cũng đừng lo lắng vì Flutter hỗ trợ sẵn rồi, nếu Flutter không hỗ trợ sẵn thì đã có cộng đồng viết cả đống thư viện hỗ trợ rồi nên hầu như ít phải vào đây để code :)
3. Folder test là nơi viết Unit Test cho dự án
4. file pubspec.yaml đây là nơi khai báo tên dự án, mô tả dự án, các thư viện sử dụng trong dự án, các asset như icon, ảnh hoặc font được sử dụng trong dự án
5. Hai file .gitignore và README.md thì quá quen thuộc với những bạn sài git, github rồi. Nó ko liên quan gì đến source dự án nên ko cần quan tâm cũng được.
6. Hai file .metadata và .packages là những file config. Bạn sẽ không cần đến chúng nhưng Flutter cần chúng.
7. Còn file analysis_options.yaml là file không tự động được tạo khi tạo mới project, mà file này là mình tự tạo để đưa ra các rule khi code, tránh code mà không có chuẩn nào.



Tiếp theo chúng ta sẽ đi vào file đầu tiên được gọi khi run app, đó là main.dart. Mình sẽ sửa lại file này 1 chút để chúng ta sẽ hiểu hơn về nó.

import 'package:flutter/material.dart';
Bước 1: khai báo hàm main, đây là nơi mà code sẽ thực thi đầu tiên

     void main() {
     // gọi runApp và truyền vào 1 widget bất kỳ, ở đây là MyApp()
     runApp(MyApp());
     }

Bước 2: Tạo 1 class MyApp, hiểu nôm na thì đây sẽ là 1 màn hình bao gồm 1 toolbar, 2 text và 1 button.

     class MyApp extends StatelessWidget {
      @override
      Widget build(BuildContext context) {
        return MaterialApp(
         title: 'Widget Demo',
         home: MyHomePage(),
      );
     }
    }

      class MyHomePage extends StatelessWidget {
        @override
       Widget build(BuildContext context) {
      return Scaffold(
       appBar: AppBar(
       title: Text('Miichisoft'),
     ),
     body: Center(
       child: Column(
         children: <Widget>[
           Text('Hey you'),
           Text('Welcome to my article'),
         ],
       ),
     ),
     floatingActionButton: FloatingActionButton(
       onPressed: () {
         //click here
       },
       child: Icon(Icons.add),
      ),
     );
     }
    }

Bên trên là cách mà chúng ta sẽ thiết kế các màn hình trong Flutter, đây chỉ là một màn hình đơn giản, không hề có xml như trong Android hay storyboard (xib) như IOS, code logic và giao diện chung cùng nhau luôn, khá lạ nếu bạn chuyển từ native sang. Khi bạn mới bắt đầu sẽ cảm thấy hơi rối, nhưng đừng lo, chỉ mất 1 chút thời gian là sẽ quen thôi =)).

Ở bài này mình chỉ muốn các bạn nhớ thật kỹ là:

* Trong Flutter, mọi thứ đều là Widget. Widget là thứ mà bạn có thể nhìn thấy, có thể tương tác với ứng dụng của bạn như Button, Text, Image… chúng đều là widget
* Widget được tổ chức thành dạng cây, gồm có parent Widget và children Widgets.

