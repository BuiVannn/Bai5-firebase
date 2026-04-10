# Movie Ticket App (Kotlin + Firebase)

Ứng dụng đặt vé xem phim sử dụng Android Views + Firebase.

## Chức năng đã triển khai

- Firebase Authentication (Email/Password): đăng ký, đăng nhập, đăng xuất
- Danh sách phim từ Firestore (`movies`)
- Chi tiết phim + danh sách suất chiếu từ Firestore (`showtimes`)
- Đặt vé và lưu Firestore (`tickets`)
- Màn hình "Vé của tôi" theo user hiện tại
- Màn hình profile user từ Firestore (`users`)
- FCM client: lấy token, lưu token vào `users/{uid}`, nhận notification

## Cấu trúc Firebase

- `users/{uid}`
- `movies/{movieId}`
- `theaters/{theaterId}`
- `showtimes/{showtimeId}`
- `tickets/{ticketId}`

## Cài đặt Firebase

1. Tạo Firebase project trên Firebase Console.
2. Add Android app với package: `com.buivan.bai05_firebase`.
3. Tải file `google-services.json` và đặt vào:
   - `app/google-services.json`
4. Bật:
   - Authentication -> Email/Password
   - Firestore Database
   - Cloud Messaging
5. Sync Gradle và chạy app.

## Dữ liệu mẫu khởi tạo

### movies

```json
{
  "title": "Avengers",
  "genre": "Action",
  "duration": 120,
  "description": "Nội dung phim...",
  "posterUrl": "https://...",
  "status": "now_showing"
}
```

### theaters

```json
{
  "name": "CGV Vincom",
  "address": "Thu Duc, HCM",
  "city": "HCM"
}
```

### showtimes

```json
{
  "movieId": "movie01",
  "theaterId": "theater01",
  "roomName": "Room 2",
  "startTime": "Timestamp",
  "price": 90000
}
```

## Firestore rules mẫu

Xem file: `firebase/firestore.rules`

## Ảnh minh chứng cần thêm vào thư mục `screenshots/`

- `login.png`
- `register.png`
- `home.png`
- `movie_detail.png`
- `booking.png`
- `my_tickets.png`
- `profile.png`
- `firebase_auth_users.png`
- `firebase_firestore_collections.png`
- `notification.png`
# Bai5-firebase
