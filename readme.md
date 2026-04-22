Hibernate bắt buộc phải có `@Id` vì mỗi entity cần một khóa chính để định danh duy nhất cho từng bản ghi trong cơ sở dữ liệu. Hibernate hoạt động theo cơ chế ánh xạ đối tượng - quan hệ (ORM), nên nó cần biết thuộc tính nào đóng vai trò là identifier để quản lý vòng đời của entity (lưu, cập nhật, xóa, tìm kiếm). Nếu không có `@Id`, Hibernate không thể phân biệt được các bản ghi với nhau, dẫn đến việc không thể thực hiện các thao tác persistence một cách chính xác và sẽ báo lỗi khi khởi động.

Để cấu hình tên bảng trong database khác với tên class trong Java, sử dụng annotation `@Table` trên entity. Ví dụ:
```java
@Entity
@Table(name = "medicines")
public class Medicine {
    @Id
    private Long id;
}