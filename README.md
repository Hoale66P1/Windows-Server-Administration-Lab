# Hệ thống Quản trị Doanh nghiệp Windows Server & Active Directory Lab

![Windows Server](https://img.shields.io/badge/Windows_Server-2022-0078D4?logo=windows&logoColor=white)
![Active Directory](https://img.shields.io/badge/Active_Directory-Domain_Services-0078D4)
![VMware](https://img.shields.io/badge/Virtualization-VMware_Workstation-607078?logo=vmware&logoColor=white)
![Security](https://img.shields.io/badge/Security-Hardened-green)

Mô phỏng môi trường mạng doanh nghiệp thực tế, thể hiện kỹ năng chuyên sâu về **Quản trị Hệ thống (System Admin)**, **Quản lý Định danh & Truy cập (IAM)**, và **Bảo mật Hạ tầng** trên nền tảng Windows Server 2022 và Active Directory Domain Services.

---

## Tổng quan Dự án

Dự án này tái hiện hạ tầng CNTT chuẩn doanh nghiệp, chứng minh năng lực thực tế trong các lĩnh vực:

* **Quản trị Domain Controller** - Triển khai và cấu hình Windows Server 2022 làm Domain Controller chính (DC01) cho miền `lab.local`.
* **Quản lý Active Directory** - Thiết kế cấu trúc Đơn vị Tổ chức (OU) phân cấp và quản lý vòng đời tài khoản người dùng.
* **Thực thi Group Policy (GPO)** - Áp dụng chính sách bảo mật tập trung và tự động hóa cấu hình hệ thống trên toàn miền.
* **Kiểm soát Truy cập & Gia cố Bảo mật** - Phân quyền chi tiết dựa trên vai trò (RBAC) với NTFS và thiết lập hệ thống giám sát an ninh.
* **Đảm bảo Hoạt động Liên tục (BCP)** - Xây dựng chiến lược sao lưu tự động và khả năng phục hồi sau thảm họa.

**Mục tiêu:** Môi trường Lab này mô phỏng hoạt động IT cho một tổ chức đa phòng ban, thể hiện các kỹ năng cốt lõi cho vị trí **Thực tập sinh Quản trị Hệ thống (System Administrator Intern)**.

---

## Sơ đồ Mạng (Topology)

```
┌─────────────────────────────────────────────────────────┐
│              VMware Workstation Pro (Host)              │
│                                                         │
│  ┌──────────────────────┐      ┌──────────────────┐   │
│  │   Windows Server 2022 │      │  Windows 10 Ent  │   │
│  │   ────────────────    │      │  ──────────────  │   │
│  │   Role: DC01          │◄────►│  Domain Member   │   │
│  │   Domain Controller   │      │  Hostname: PC01  │   │
│  │   IP: 192.168.X.10    │      │  IP: DHCP        │   │
│  │   DNS: Self           │      │  Domain: lab.local│  │
│  └──────────────────────┘      └──────────────────┘   │
│           │                              │              │
│           └──────────────────────────────┘              │
│                  NAT Network                            │
└─────────────────────────────────────────────────────────┘
```

---

## Các Hạng mục Triển khai Chính

### Hạ tầng & Ảo hóa (Infrastructure & Virtualization)

* **Triển khai VMware Workstation Pro** làm nền tảng ảo hóa cho môi trường Lab cô lập.
* **Cài đặt Windows Server 2022** và cấu hình vai trò Domain Controller.
* **Thiết lập Mạng NAT** với IP tĩnh cho máy chủ để đảm bảo ổn định dịch vụ và phân giải DNS.
* **Gia nhập Domain (Domain Join)** cho máy trạm Windows 10 Enterprise vào miền `lab.local`.

### Quản lý Định danh & Truy cập (IAM)

* **Cài đặt Active Directory Domain Services (AD DS)** và nâng cấp máy chủ lên Domain Controller.
* **Thiết kế Đơn vị Tổ chức (OUs):**
    * `IT-Department` - Dành cho nhân viên kỹ thuật với quyền hạn nâng cao.
    * `HR-Department` - Dành cho nhân sự với quyền truy cập hạn chế.
* **Tạo tài khoản người dùng miền** và gán vào các nhóm chức năng tương ứng (ví dụ: `hoa.le@lab.local`).
* **Phân quyền chi tiết** dựa trên vai trò nghiệp vụ và nguyên tắc đặc quyền tối thiểu (Least Privilege).

### Group Policy (GPO) & Quản lý Tập trung

* **Thực thi chính sách gia cố bảo mật (Security Hardening):**
    * Chặn truy cập ổ C: để ngăn chặn thay đổi hệ thống trái phép.
    * Hạn chế truy cập Control Panel và các công cụ quản trị.
* **Tự động hóa ánh xạ ổ đĩa (Drive Mapping):**
    * Tự động map ổ đĩa mạng Z: tới thư mục chia sẻ của phòng ban thông qua Logon Script.
* **Thiết lập yêu cầu độ phức tạp mật khẩu:**
    * Mật khẩu tối thiểu 8 ký tự, bắt buộc ký tự đặc biệt/số.
    * Chính sách khóa tài khoản (Account Lockout) sau nhiều lần đăng nhập sai.
* **Áp dụng kế thừa GPO** (Inheritance) xuyên suốt các cấp OU.

### Quản lý File Server & Lưu trữ

* **Cấu hình thư mục chia sẻ (Shared Folders)** cho dữ liệu phòng ban:
    * `\\DC01\IT-Share` - Tài nguyên phòng IT.
    * `\\DC01\HR-Share` - Tài liệu phòng HR.
* **Thực thi phân quyền NTFS** với kiểm soát truy cập dựa trên vai trò:
    * Phòng IT: Quyền Đọc/Ghi (Read/Write) trên IT-Share.
    * Phòng HR: Chỉ đọc (Read-only) trên HR-Share.
    * Cô lập dữ liệu giữa các phòng ban để ngăn chặn rò rỉ thông tin.

### Sao lưu & Khôi phục Thảm họa (Backup & Disaster Recovery)

* **Triển khai Windows Server Backup** để bảo vệ dữ liệu và duy trì hoạt động kinh doanh.
* **Lập lịch sao lưu tự động hàng ngày:**
    * Sao lưu toàn bộ trạng thái hệ thống (System State).
    * Sao lưu Bare Metal Recovery (BMR) để phục hồi hoàn toàn phần cứng.
* **Cấu hình chính sách lưu trữ (Retention Policy)** duy trì bản sao lưu trong 7 ngày.
* **Thử nghiệm quy trình khôi phục** để kiểm chứng tính toàn vẹn của bản sao lưu.

### Giám sát An ninh & Kiểm toán (Auditing)

* **Kích hoạt kiểm toán nâng cao (Advanced Auditing)** qua Group Policy:
    * Sự kiện đăng nhập/đăng xuất (Logon/Logoff).
    * Các lần xác thực thất bại.
    * Hoạt động của người dùng đặc quyền (Admin).
* **Giám sát Nhật ký An ninh (Security Logs)** trong Event Viewer để phát hiện hành vi đáng ngờ:
    * Event ID 4625 (Đăng nhập thất bại).
    * Event ID 4740 (Tài khoản bị khóa).

---

## Bảo mật & Gia cố Hệ thống (Security Hardening)

Môi trường Lab áp dụng chiến lược phòng thủ chiều sâu (Defense-in-Depth):

| Cơ chế Kiểm soát | Triển khai | Mục đích |
|---|---|---|
| **Domain Isolation** | Active Directory Domain | Phân đoạn mạng và kiểm soát truy cập biên. |
| **Least Privilege** | NTFS Permissions + AD Groups | Giảm thiểu rủi ro khi tài khoản bị xâm nhập. |
| **System Protection** | GPO chặn ổ đĩa C: | Ngăn chặn thực thi mã độc và thay đổi hệ thống. |
| **Password Policy** | GPO độ phức tạp mật khẩu | Giảm thiểu tấn công dò đoán mật khẩu (Brute-force). |
| **Audit Logging** | Giám sát sự kiện an ninh | Phát hiện và điều tra sự cố bảo mật. |
| **Backup Strategy** | Sao lưu tự động hàng ngày | Đảm bảo tính liên tục và khả năng phục hồi dữ liệu. |

---

## Hình ảnh & Bằng chứng Thực tế (Lab Evidence)

*Phần này dành để chèn ảnh chụp màn hình (Screenshots) minh họa*

### Cấu hình Active Directory
*(Hình ảnh cấu trúc OU với phòng IT và HR)*

### Triển khai Group Policy
*(Hình ảnh chính sách chặn ổ C: và yêu cầu mật khẩu)*

### Kiểm soát Truy cập Thư mục Chia sẻ
*(Hình ảnh phân quyền Role-based cho dữ liệu phòng ban)*

### Sao lưu & Khôi phục
*(Hình ảnh lịch trình Backup và trạng thái thành công)*

### Giám sát An ninh
*(Hình ảnh Event Viewer hiển thị log đăng nhập thất bại)*

---

## Kỹ năng Kỹ thuật Đạt được

* **Quản trị Windows Server** - Triển khai Domain Controller, cấu hình vai trò, quản lý hệ thống.
* **Dịch vụ Active Directory** - Thiết kế OU, quản lý User/Group, vận hành miền.
* **Quản lý Group Policy** - Gia cố bảo mật, tự động hóa, cấu hình tập trung.
* **Quản lý Định danh & Truy cập** - Triển khai RBAC, kiểm toán quyền hạn, nguyên tắc đặc quyền tối thiểu.
* **Dịch vụ Lưu trữ & File** - Cấu hình Share, phân quyền NTFS, Map ổ đĩa mạng.
* **Sao lưu & Khôi phục** - Lập kế hoạch DR, sao lưu tự động, kiểm thử BMR.
* **Vận hành An ninh** - Phân tích Event Log, cấu hình chính sách kiểm toán, phát hiện mối đe dọa.
* **Ảo hóa** - Quản lý VMware Workstation, cấu hình mạng ảo, phân bổ tài nguyên.

---

## Thông số Kỹ thuật Môi trường Lab

| Thành phần | Cấu hình |
|---|---|
| **Hypervisor** | VMware Workstation Pro 17.x |
| **Server OS** | Windows Server 2022 Standard |
| **Client OS** | Windows 10 Enterprise |
| **Domain** | lab.local |
| **Domain Controller** | DC01 (192.168.X.10) |
| **AD Functional Level** | Windows Server 2016 |
| **Network Mode** | NAT (Private Network) |
| **DNS** | Tích hợp trên DC01 |

---

## Kết quả Học tập

Dự án thực hành này đã cung cấp kinh nghiệm thực tế trong việc:

1. **Thiết kế Hạ tầng Doanh nghiệp** - Lên kế hoạch và triển khai kiến trúc Active Directory mở rộng.
2. **Vận hành Ưu tiên Bảo mật** - Áp dụng các tiêu chuẩn an ninh tốt nhất (Best Practices) vào kiểm soát truy cập.
3. **Tự động hóa & Hiệu quả** - Giảm thiểu thao tác thủ công thông qua Group Policy và Scripting.
4. **Xử lý Sự cố & Chẩn đoán** - Sử dụng Event Viewer và Log để xác định và giải quyết vấn đề.
5. **Lập kế hoạch Kinh doanh Liên tục** - Hiểu rõ tầm quan trọng của chiến lược sao lưu trong môi trường Production.

---

## Ghi chú

* Đây là **môi trường Lab** được thiết kế cho mục đích học tập và chứng minh kỹ năng.
* Các cấu hình bảo mật tuân theo khuyến nghị của Microsoft và CIS Benchmarks.
* Tất cả thông tin đăng nhập và cấu hình mạng được cô lập hoàn toàn trong mạng NAT của VMware.

---

## Tác giả

**Hoa Le**
* GitHub: https://github.com/Hoale66P1
* Mục tiêu: System Administrator Intern
* Trọng tâm: Windows Server | Active Directory | Infrastructure Security

---

## Giấy phép

Dự án này phục vụ mục đích giáo dục và demo.
