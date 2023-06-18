Như tiêu đề: Đây là "Hướng dẫn cài mods cho người mới bắt đầu :V"

## 1. Xác định Mod Loader và phiên bản hỗ trợ.
Mỗi một mod sẽ được viết để dùng cho một / nhiều mod loader. Là dĩ nhiên là mod viết cho Fabric sẽ không thể sử dụng cho Forge và ngược lại (việc một mod support nhiều mod loader có thể là 2 trường hợp: 1 là modder làm nhiều phiên bản cho các mod loader khác nhau; 2 là modder dùng *trick* để gộp nhiều phiên bản đó vào 1 file mod duy nhất để dùng cho nhiều mod loader).

Các modder sẽ luôn chỉ rõ mod của mình được viết cho những mod loader nào. Bạn chỉ việc nhìn là nhận là ngay.

Ngoài ra, mỗi mod cũng sẽ được viết cho 1 hoặc nhiều phiên bản game nhất định. Anh em cần để ý vì mod của 1.18 gần như chắc chắn không thể chạy ở 1.19 và ngược lại (trừ khi modder nói là *No Problem*). Các modder cũng đều ghi rõ các phiên bản hỗ trợ nên anh em khỏi cần lo.

## [2. Cài đặt Mod Loader](https://github.com/ItsukaHiro/SimpServer/wiki/Mod-Loaders)
Nên nhớ: Bạn không thể cài đặt nhiều mod loader trong cùng 1 instance. Điều đó có nghĩa là tất cả các mod bạn muốn dùng cho 1 instance đều phải được viết cho duy nhất 1 mod loader (hoặc là tất cả support Fabric, hoặc là tất cả dùng Forge).

## 3. Tải mods
Hiện này có rất nhiều trang bạn có thể tải mod, đây là những nơi bạn nên tải:

- [Github](https://github.com/) - Tất nhiên rồi, thánh địa của các project open-source, nơi mà thằng nào dám cho mã độc vào cái là sẽ bị phát hiện ngay. Ngoài Github, các trang cho phép chia sẽ mã nguồn khác điều có thể sử dụng. Nhưng vì chúng không chỉ có mods Minecraft mà còn có rất nhiều các thể loại project khác, nên đây không hẳn là lựa chọn tốt (nhưng vẫn đáng để ngó qua).
- [Modrinth](https://modrinth.com/) - Một trang web tổng hợp mod với đội ngũ kiểm duyệt từng mod một, chắc chắn không để lọt một cái mod chứa mã độc nào trên nền tảng (và sự thật là thời gian vừa rồi, Modrinth là tới duy nhất tôi dám tải mods).
- [Curseforge](https://www.curseforge.com/minecraft/) - Đây mới chính là thánh địa thực sự của mods Minecraft. Từ những mod cổ nhất tới những mod mới nhất đều có ở đây. Tuy vẫn sự kiểm duyệt ở đây không tốt lắm, và đã từng có vụ việc mods trên Curseforge dính mã độc. Nhưng phía quản lý Curseforge đã xử lý vấn đề này rất nhanh nên anh em cũng không cần quá lo lắng.
- [PlanetMinecraft](https://www.planetminecraft.com/) - Không chỉ có mods, bất kì một cái gì liên quan tới Minecraft bạn cũng đều có thể dễ dàng tìm thấy ở đây (Maps, Resource Packs, Skins,...).

Ngoài những nơi uy tín như trên, **ĐỪNG NÊN** tải mod ở bất cứ nơi nào khác. Tỉ lệ bạn dính phải mã độc khi tải từ những nguồn không chính thống là rất cao. Có thể là đánh cắp dữ liệu, có thể là chuyển tiếp mã độc tới nơi khác, cũng có thể là chiếm quyền điều khiển,... Tốt nhất là đừng, thật lòng đấy.

## 4. Cài mods
Những mod bạn tải về sẽ là những file.jar. Việc của bạn là truy cập vào thư mục cài đặt Minecraft:

![image](https://github.com/ItsukaHiro/SimpServer/assets/64533662/d398401c-36a3-41dc-9380-b3c3a54aefd8)

Tạo một thư mục tên `mods` (có rồi thì thôi) rồi ném tất cả mods bạn đã tải về vào trong đó. Việc còn lại là bật game lên (nhớ là đúng instance đã cài đặt mod loader đấy)

### NOTE: Prism Launcher / Những launcher tương tự
Một vài Launcher (trong đó có Prism) cho phép bạn tải và cài đặt mods trực tiếp ngay trong launcher. Và với việc tách riêng thư mục của từng instance, mỗi instance bạn có thể cài các mod khác nhau mà không sợ phải xoá mod này tải mod kia như những launcher thông thường.

Để tải / cài mod trong Prism, right-click vào instance đã cài mod loader và chọn `Edit`:

![image](https://github.com/ItsukaHiro/SimpServer/assets/64533662/054df1a7-93f9-403a-9cd3-36d72fffc219)

Tại mục `Mods`, bạn hoàn toàn có thể bấm vào nút `Download Mods`, khi này bạn có thể tải được mods từ Modrinth và Curseforge một cách dễ dàng.

Ngoài ra, bạn cũng có thể cài đặt các mods tải từ nơi khác chỉ bằng cách kéo-thả file.jar vào cửa sổ `Mods` là xong.

## 5. Recommended Mods

Những mod mà người viết recommend bạn nên cài được list tại [đây](https://github.com/ItsukaHiro/SimpServer/wiki/Recommended-Mods) (Vẫn đang update).