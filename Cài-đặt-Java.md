Bài này được lên cho những ai đang sử dụng những launcher không phải Official Launcher. Nói cách khác, nếu bạn đang dùng Official Launcher, bỏ qua bài này luôn đi.
Đối với những launcher bên thứ 3 thì thường bạn sẽ phải cài Java bằng tay, vậy nên đôi khi bạn sẽ cài nhầm phiên bản Java hoặc là sử dụng những bản Java không có hiệu năng tốt.
***

## **1. Xác định phiên bản**

Mỗi phiên bản Minecraft yêu cầu 1 phiên bản Java khác nhau. Tất nhiên nếu bạn đang cài các phiên bản cao hơn thì cũng có thể tắt tính năng kiểm tra độ tương thích và bắt nó chạy, cơ mà đó là tính năng nâng cao dành cho những người có kiến thức, nên tôi sẽ không để cập tới ở đây.

Phiên bản đúng của Java cho các phiên bản Minecraft:

- Minecraft 1.17 trở lên: Java 17.
- Minecraft 1.16.5 trở xuống: Java 8.

**You may ask:** "Tôi thấy có những phiên bản như Java 18, Java 20. Liệu tôi có thể sử dụng những phiên bản đó được không?"

**Answer:** Yes. Nhưng theo cách Java được phát triển, Java 17 và Java 8 (cả Java 11 nữa thì phải) là những phiên bản LTS (được support lâu dài, cập nhật bảo mật và hiệu năng nhưng không thêm tính năng mới), còn những phiên bản khác thì chỉ khoảng nửa năm tới 1 năm là dừng cập nhật (chưa kể update tính năng của chúng cũng chả có nghĩa lý gì với việc chơi Minecraft cả). Vậy nên tôi recommend anh em sử dụng các bản Java LTS được đề cập bên trên.
***

## **2. Lựa chọn Distribute phù hợp**

Tuy cùng là Java, song mỗi bên tham gia phát triển Java đều có những phiên bản riêng, với những sự tối ưu riêng cho từng mục đích. Vậy nên anh em hoàn toàn có thể... tải nhiều bản rồi về thử nghiệm =))

Sau đây là những distribute mà tôi thường sử dụng.
***

### **2.1. [Adoptium Eclipse Temurin](https://adoptium.net/temurin/releases/)**

Nếu bạn để ý, khá nhiều những launcher bên thứ ba recommend sử dụng Adoptium Eclipse Temurin (gọi tắt là Temurin) do tính ổn định và sự tối ưu của nó.
Để cài đặt Temurin, truy cập link phía trên, sẽ có rất nhiều option cho bạn, nhưng tôi sẽ hướng dẫn cách chọn phiên bản đúng:

![image](https://github.com/ItsukaHiro/Simping-Resource-Pack/assets/64533662/5e50e69f-d284-4622-8d9f-59964a3cab8f)

- Operating System: Hệ điều hành - Nếu dùng Windows, hãy chọn Windows (tất nhiên rồi), tương tự với Linux, macOS và các hệ điều hành khác.
- Architecture: Dựa theo kiến trúc CPU của bạn. Thường thì anh em Linux và macOS sẽ biết phải chọn gì luôn nên tôi chỉ nói về Windows. Nếu anh em dùng Windows 32bit thì hãy chọn x86, 64bit thì chọn x64 (Google cách kiểm tra, lười viết =)). Những trường hợp đặc biệt khác thì tôi nghĩ anh em nên tìm hiểu riêng, vì lúc đó máy anh em thuộc loại dị rồi nên tôi chịu =))
- Package Type: Chọn JRE
- Version: Chọn Java 17 hoặc Java 8 tuỳ theo phiên bản Minecraft mà anh em muốn chơi.
Lúc này sẽ có 2 tuỳ chọn cho anh em: file.msi hoặc file.zip. Nếu anh em gà mờ máy tính thì có thể chọn .msi để khi tải về chỉ việc cài đặt thôi. Còn anh em nào thích tự chủ và biết cách dùng file nén thì có thể chọn .zip

Việc còn lại là mở launcher lên, trong phần lớn trường hợp thì nó sẽ tự nhận diện (khi bạn cài đặt bằng .msi). Trường hợp không tự nhận hoặc bạn tải file.zip thì hãy nhảy xuống mục [Cài đặt Java bằng file.zip](https://github.com/ItsukaHiro/SimpServer/wiki/C%C3%A0i-%C4%91%E1%BA%B7t-Java#3-c%C3%A0i-%C4%91%E1%BA%B7t-java-t%E1%BB%AB-filezip).
***

### **2.2. [Azul Zulu](https://www.azul.com/downloads/)**

Đây cũng là một phiên bản được tối ưu khá tốt và khuyên dùng cho Minecraft. Truy cập link trên rồi tải và cài đặt như đối với Temurin.

![image](https://github.com/ItsukaHiro/Simping-Resource-Pack/assets/64533662/567c8883-7e01-405a-9eb9-ee4f8025f511)

Nhìn quen không? Uh, các mục và cách chọn y hệt với [Temurin](https://github.com/ItsukaHiro/SimpServer/wiki/C%C3%A0i-%C4%91%E1%BA%B7t-Java#21-adoptium-eclipse-temurin) thôi.
***

*Thực ra tính viết về Open JDK, nhưng tải nó lằng nhắng quá nên skip*

### **2.3. [GraalVM Enterprise Edition](https://www.oracle.com/downloads/graalvm-downloads.html)**

Đây là phiên bản được đánh giá là có hiệu năng tốt nhất, nhưng vì khá rắc rối để cài đặt nên thường không được recommend dùng cho Minecraft (thực ra là có, chỉ là nó được list vào mục "Có thể ngó qua")

Để tải cần phải có một tài khoản Oracle. Daijoubuu, trừ cái việc recommend bạn mua game ra thì tôi cũng chả muốn mất thêm xu nào để chơi game đâu nên cứ yên tâm là nó free đi.

Để tải GraalVM EE, hãy truy cập link trên. Sau đó cứ nhìn cái thanh này:

![image](https://github.com/ItsukaHiro/Simping-Resource-Pack/assets/64533662/918e9e25-0ffd-4760-a1a7-f48d406f90df)

Bạn cứ thấy cái nào có chữ GraalVM Enterprise + Long-Term-Support Release (chính là cái LTS tôi nói bên trên ấy) thì tải, recommend số càng to càng tốt (nhớ là LTS, chứ MTS - Mid-Term-Support thì đừng, vì support không lâu bằng LTS).

Sau đó nhìn xuống bên dưới, chọn phiên bản anh em cần (Hệ điều hành hiện chỉ có Windows, Linux và MacOS, cơ mà có lẽ thế là đủ rồi :V)

![image](https://github.com/ItsukaHiro/Simping-Resource-Pack/assets/64533662/7f58027e-1f6d-41de-b33a-15afcdb60181)

Sau đó hãy chọn dòng đầu tiên như sau:

![image](https://github.com/ItsukaHiro/Simping-Resource-Pack/assets/64533662/fba0e0e6-a67d-45d8-b98a-04ab0742d8ec)

Lúc này, nó sẽ yêu cầu bạn đăng nhập tài khoản Oracle. Hãy đăng nhập (hoặc tạo cái mới rồi đăng nhập vào). Lúc này bạn đã download được GraalVM EE rồi.

**You may ask:** "Wait, sao mấy cái trên là JRE, mà sao GraalVM lại là JDK, lại còn nặng vcl nữa chứ? Gần 300MB lận?"

**Answer:** Rất đơn giản - GraalVM không có JRE, chỉ có JDK. Song cả JDK và JRE đều có thể dùng để chạy Minecraft nên anh em chả có gì phải lo lắng cả. Lý do JDK nặng hơn JRE là vì nó bao gồm cả những file dùng cho việc phát triển apps trên nền Java. Biết sao được, dùng ké hàng cao cấp thì chấp nhận thôi, cũng đừng xoá file linh tinh, tin tôi đi, bạn sẽ không muốn phải lọ mọ đi tải lại file mới đâu.
***

## **3. Cài đặt Java từ file.zip**

Trong trường hợp của GraalVM (hoặc là bạn tải file.zip của Azul Zulu hoặc Temurin), hãy làm theo các bước sau:
- Giải nén cái file.zip đó ra. Hãy giải nén nó ở nơi dễ dàng truy cập, ví dụ như tạo 1 thư mục mở ở ổ C: rồi giải nén vào nó (Like: **C:\Java**).
- Mở launcher lên, tìm vào mục Java path (Cái này thường nằm trong setting của Launcher).
- Click vào nó (hoặc là dấu "..." bên cạnh) để mở cửa sổ chọn file.
- Tìm tới file [**javaw.exe**] thuộc thư mục [**bin**] trong cái thư mục bạn vừa giải nén.
- Chọn cái file đó. Vậy là xong việc cài đặt Java rồi. Phần còn lại điều chỉnh RAM theo dung lượng RAM mà máy bạn có là được (Recommend 4GB đổ lên).

### Nâng cao cho file.zip
Nếu mà bạn không chỉ muốn cài đặt Java để chơi Minecraft, mà còn muốn cài đặt mods, hoặc chạy file.jar cho các mục đích khác nhau, hãy tham khảo tại đây.

*NOTE_1: Nếu bạn muốn cài mods, chỉ cần thực hiện những việc sau khi launcher bạn sử dụng không tự động cài mod loader mà phải cài bằng tay. Nếu launcher của bạn hỗ trợ cài đặt mod loader tự động, bạn có thể bỏ qua phần này.*

*NOTE_1: Để tiện lơi nhất, bạn có thể cài đặt thêm [Temurin](https://github.com/ItsukaHiro/SimpServer/wiki/C%C3%A0i-%C4%91%E1%BA%B7t-Java#21-adoptium-eclipse-temurin) hoặc [Azul Zulu](https://github.com/ItsukaHiro/SimpServer/wiki/C%C3%A0i-%C4%91%E1%BA%B7t-Java#22-azul-zulu) bản JDK (khi muốn phát triển apps) hoặc JRE (khi chỉ cần chạy file.jar). Khi đó bạn cũng có thể skip qua toàn bộ phần bên dưới.*

- Mở Windows Start, tìm kiếm từ khoá `Edit the system environment variables`

![image](https://github.com/ItsukaHiro/SimpServer/assets/64533662/c5057e89-367c-4c95-aff6-cc59839d4e20)

- Mở nó lên, một cửa số mới hiện ra, hãy chọn `Environment Variables`:

![image](https://github.com/ItsukaHiro/SimpServer/assets/64533662/c2ad5326-e55f-4084-a6bb-7712d4b301d2)

- Lúc này, một cửa số lớn với 2 mục lớn `User Variables` [bên trên] và `System Variables` [bên dưới] sẽ mở ra.

![image](https://github.com/ItsukaHiro/SimpServer/assets/64533662/96cf71e6-328e-41dd-824a-6ee8fcd86e55)

Nhìn xuống `System Variables` và tìm dòng `JAVA_HOME`. Nếu thấy hãy click vào nó vào chọn `Edit`. Nếu không thấy, chọn `New`.

![image](https://github.com/ItsukaHiro/SimpServer/assets/64533662/110cf81e-ceb7-4527-8992-a2766776a4b0)

- Cửa số phía trên sẽ mở ra: Tại phần `Variable Name`, nhập `JAVA_HOME` (nếu bước phía trên bạn chọn `Edit` thì cứ để nguyên là `JAVA_HOME`). Phần `Variable Value`, hãy viết đường dẫn tới thưc mục bạn đã giải nén file.zip ở trên [Tips: Bạn có thể dùng nút `Browse Directory...`] - Trên là ví dụ của tôi. Để dễ hình dung, đây là những gì bên trong thư mục mẫu của tôi:

![image](https://github.com/ItsukaHiro/SimpServer/assets/64533662/366ed784-2765-4fc7-ac10-0a98a234cc22)

- Làm tương tự 2 bước vừa rồi với mục `PATH` (cũng nằm trong `System Variables`). Lần này mục `Variable Value`, hãy chỉ vào thư mục `bin` trong thư mục Java bạn đã giải nén.

![image](https://github.com/ItsukaHiro/SimpServer/assets/64533662/6fbe46ae-9e83-4ff6-bde3-784e0ccd824d)

- Bây giờ hãy lưu lại mọi thay đổi bằng việc bấm nào nút `OK`.

- Bước cuối để chạy bất kì một file.jar nào: mở Command Prompt với quyền admin (`Run as administrator`).

- Nhập đoạn mã sau và enter (**LƯU Ý**: Thay <path> bằng đường dẫn tới thư muc Java của bạn):

``assoc .jar=jarfile
ftype jarfile="<path>\bin\javaw.exe" "%1"``