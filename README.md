# Đua Xe

Game đua xe 2 người: TV làm màn hình (góc nhìn 3D phía sau xe, có âm thanh), điện thoại làm vô lăng (nghiêng để lái).

- `index.html`: trang chọn TV / tay lái
- `tv.html`: mở trên TV, hiện mã phòng và mã QR
- `phone.html`: mở trên điện thoại, nhập mã phòng rồi chọn xe

Trang chỉ chứa code game, không có dữ liệu cá nhân. Điện thoại kết nối trực tiếp tới TV (WebRTC qua PeerJS); mã phòng đổi mỗi lần mở TV, mỗi phòng tối đa 2 người.
