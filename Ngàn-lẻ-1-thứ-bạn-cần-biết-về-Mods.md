Mods - Thứ có thể nói là đã giữ cho Minecraft sống suốt 10 năm qua. Không thể phủ nhận rằng cộng đồng modder (những người làm ra mods) của Minecraft cực kì đông, số lượng các bản mod được tung ra mỗi tháng có thể lên tới hàng nghìn bản mods khác nhau. Có những mod sẽ biến Minecraft của anh em trở thành một tựa game hoàn toàn khác, hoặc đôi khi lại cực đơn giản: giúp game anh em mượt hơn.

Song, không phải ai cũng biết cách làm thế nào để cài mods. Vậy nên bài viết này được viết để hướng dẫn anh em cách cài đặt mods. Cùng như những mods anh em nên sử dụng.
***

# I. Mod Loader
Minecraft thông thường không hỗ trợ mods (uh thì chả mấy game cho phép player vọc vạch tới mức động vào code của game đâu), vậy nên để cài được mods, ta cần một thứ gọi là Mod Loader. Như cái tên, nó là công cụ để giúp game hiểu và chạy các đoạn mã của những file mods, từ đó thay đổi game của anh em.

Hiện nay có khá nhiều những mod loader khác nhau, nổi tiếng nhất là Forge và Fabric. Ngoài ra còn một cài mod loader khác như Quilt, LiteLoader, Raft,... tuy vậy số lượng mods hỗ trợ chúng không nhiều bằng Forge và Fabric.

## 1. [Forge](https://files.minecraftforge.net/)
Forge là một mod loader có tuổi đời cũng gần ngang với Minecraft luôn rồi. Nó được phát triển từ những ngày đầu khi mà cộng đồng Minecraft vẫn chỉ rơi đâu đó vài ngàn người. Có thể bạn không biết nhưng Forge được chính một nhân viên của Mojang phát triển, và cũng chính nhờ Forge mà Mod Minecraft trở nên bùng nổ, do nó đã giúp đơn giản hoá công việc cho các modder đi rất nhiều, tới mức hồi đó mọi người vẫn thường đùa là "Ai cũng có tạo một bản mod của riêng mình." - Thực ra giờ thì vẫn vậy thôi, thích và muốn thì tự tải phần mềm lập trình về code cũng được.
***

### 1.1. Cài đặt cho Official Launcher / Những Launcher không tự cài Mod Loader
Để cài đặt Forge, trước hết bạn cần cài đặt Java (xem tại [đây](https://github.com/ItsukaHiro/SimpServer/wiki/C%C3%A0i-%C4%91%E1%BA%B7t-Java))

*`Note_1`: GraalVM EE hiện chỉ nên được dùng cho việc chạy Minecraft. Để cài mods, hãy cài đặt 2 phiên bản Java còn lại.*

*`Note_2`: Kể cả khi bạn dùng Official Launcher, để có thể cài mods bạn vẫn phải cài đặt Java riêng.*

Sau đó truy cập link phía trên, download theo phiên bản Minecraft của anh em và chạy file.jar vừa tải về.

Một của sổ mới sẽ hiện ra. Nếu anh em cài đặt Minecraft ở một thư mục khác thì hãy thay đổi đường dẫn tới thư mục đó:

![image](https://github.com/ItsukaHiro/SimpServer/assets/64533662/9b7e337d-e217-45e7-b0d0-851c8c23e52e)

*Tôi dùng Prism Launcher, vừa cài chỗ khác vừa tự lo vụ cài Mod Loader rồi nên... Lấy tạm ảnh từ thằng 9minecraft vậy.*

Vậy là xong. Bạn đã cài đặt được Forge Loader. Khi mở Launcher lên hãy chọn vào instances có chữ Forge để khởi động game với mods (có biểu tượng cái đe hoặc không, có chữ Forge cùng đúng số phiên bản là được).

### 1.2. Đối với Prism Launcher (hoặc các fork của Multi Launcher)
Lý do tôi nói anh em đã mua game nên dùng Prism Launcher là đây, cực kì dễ để có thể cài được Forge Loader.

Nếu muốn tạo một Instance mới với Forge bấm vào Add Instances, cửa sổ sau sẽ hiện ra:

![image](https://github.com/ItsukaHiro/SimpServer/assets/64533662/99e6e863-5ea1-46ef-922e-b477847cb161)

Tại mục phía trên, chọn phiên bản bạn muốn chơi (VD: 1.19.4). Tại mục bên dưới, `Mod Loader`, chọn `Forge` cùng số phiên bản bạn muốn cài đặt (thường là cái trên cùng / cái có dấu sao). Bấm `OK` nữa là Xong. Bạn đã có một instance chạy Forge Loader.

Còn nếu muốn cài Forge vào instance đang có, Right-Click vào instances đó và chọn `Edit`.

![image](https://github.com/ItsukaHiro/SimpServer/assets/64533662/9621320a-1f88-4bfe-87a0-1d5ad8905033)

Tại sidebar bên phải, chọn `Install Forge` và chọn phiên bản. Xong!

### 1.3. Đối với Legacy Launcher (hoặc cái Launcher tương tự)
Legacy Launcher cũng hỗ trợ cài Mod Loader cực kì đơn giản. Tại phần chọn instances:

![image](https://github.com/ItsukaHiro/SimpServer/assets/64533662/a46df641-5f42-4913-a279-2a72b7263582)

Tìm kiếm từ `Forge` cùng số phiên bản bạn muốn chơi. Trường hợp bạn không tìm thấy (thường là vì Forge chưa update / Snapshot không hỗ trợ), bạn có thể cài đặt Forge Loader bằng tay (đọc tại [đây](https://github.com/ItsukaHiro/SimpServer/wiki/Ng%C3%A0n-l%E1%BA%BB-1-th%E1%BB%A9-b%E1%BA%A1n-c%E1%BA%A7n-bi%E1%BA%BFt-v%E1%BB%81-Mods#11-c%C3%A0i-%C4%91%E1%BA%B7t-cho-official-launcher--nh%E1%BB%AFng-launcher-kh%C3%B4ng-t%E1%BB%B1-c%C3%A0i-mod-loader))
***

## 2. [Fabric Loader](https://fabricmc.net/use/installer/)
Là một mod loader được sinh ra cho những phiên bản từ 1.14 đổ lên, Fabric có một lợi thế không thể chối cãi khi so sánh với Forge đó là nó nhẹ hơn khá nhiều (Forge thường load game lâu hơn so với Fabric). Ngoài cũng vì việc nó open-source nên càng ngày càng có nhiều mods được hỗ trợ (tôi sẽ nói thêm lý do vì sao nó được ưu thích ở đoạn Những mods bạn nên cài).

### 2.1. Cài đặt cho Official Launcher / Những Launcher không tự cài Mod Loader
Để cài được Fabric Launcher, bạn không cần phải cài Java riêng vì file của nó là file.exe, có thể chạy trực tiếp chỉ bằng cách double-click.

![image](https://github.com/ItsukaHiro/SimpServer/assets/64533662/4d4bbea1-9337-40c6-b05d-71c96a4090d4)

Bây giờ hãy chọn `Minecraft Version`, `Loader Version` (thường là cái số to nhất =)) và Location (thư mục cài đặt Minecraft). Cuối cùng bấm `Install` rồi đợi nó cài xong là được.

Sau khi cài đặt xong, hãy vào Launcher và tìm tới instance có tên Fabric (biểu tượng là cái bản vẽ banner trong Minecraft) rồi mở lên thôi.

### 2.2. Đối với Prism Launcher (hoặc các fork của Multi Launcher)
Cơ bản cách cài đặt Fabric Loader với Prism Launcher chả khác quái vì việc bạn cài Forge Loader cả. Cứ đọc tại [đây](https://github.com/ItsukaHiro/SimpServer/wiki/Ng%C3%A0n-l%E1%BA%BB-1-th%E1%BB%A9-b%E1%BA%A1n-c%E1%BA%A7n-bi%E1%BA%BFt-v%E1%BB%81-Mods#12-%C4%91%E1%BB%91i-v%E1%BB%9Bi-prism-launcher-ho%E1%BA%B7c-c%C3%A1c-fork-c%E1%BB%A7a-multi-launcher) và trong đầu thì hiểu rằng *cứ chỗ nào có chữ "Forge" thì thay bằng chữ "Fabric"*, vậy là xong!

### 2.3. Đối với Legacy Launcher (hoặc cái Launcher tương tự)
Vẫn là đọc tại [đây](https://github.com/ItsukaHiro/SimpServer/wiki/Ng%C3%A0n-l%E1%BA%BB-1-th%E1%BB%A9-b%E1%BA%A1n-c%E1%BA%A7n-bi%E1%BA%BFt-v%E1%BB%81-Mods#13-%C4%91%E1%BB%91i-v%E1%BB%9Bi-legacy-launcher-ho%E1%BA%B7c-c%C3%A1i-launcher-t%C6%B0%C6%A1ng-t%E1%BB%B1) và *cứ chỗ nào có chữ "Forge" thì thay bằng chữ "Fabric"*, vậy là xong.

Tất nhiên nếu bạn không tìm thấy phiên bản hỗ trợ thì bạn sẽ phải cài nó bằng tay, đọc tại [đây](https://github.com/ItsukaHiro/SimpServer/wiki/Ng%C3%A0n-l%E1%BA%BB-1-th%E1%BB%A9-b%E1%BA%A1n-c%E1%BA%A7n-bi%E1%BA%BFt-v%E1%BB%81-Mods#21-c%C3%A0i-%C4%91%E1%BA%B7t-cho-official-launcher--nh%E1%BB%AFng-launcher-kh%C3%B4ng-t%E1%BB%B1-c%C3%A0i-mod-loader).

## 3. Những Mod Loader khác
Các mod loader khác cơ bản sẽ có cách cài đặt tương tự Forge và Fabric. Bạn chỉ cần google là có.