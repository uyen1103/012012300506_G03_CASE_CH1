# E20 - TrustedHosts sau hoàn tác, bảng nghiệm thu và checkpoint G03-CH1-READY

Trạng thái ngày 17/12/2026. Mục nào chưa đạt được ghi rõ việc còn thiếu.

## Phần 1. Bảng nghiệm thu A01–A15

| Mã | Yêu cầu đạt | Minh chứng | Đạt | Ghi chú |
|---|---|---|---|---|
| A01 | Hai VM đúng tên, tài nguyên, cùng LAB-G03 | E04_02, E05_04, E05_05 | ☑ | NIC cả hai VM là VMnet3 |
| A02 | Hai máy dùng đúng subnet và workgroup QTMG03 | E07_02, E11_06, Baseline_2 (CsWorkgroup QTMG03) | ☑ | 172.20.3.10 và .20 /24 |
| A03 | SRV01 đúng edition, time zone, baseline nhận dạng | E06, Baseline_2 (Nhận dạng, Múi giờ) | ☑ | Standard Evaluation, UTC+07 |
| A04 | Volume D nhãn DATA-G03, NTFS, Healthy | E08, E17_04, Baseline_2 (Volume) | ☑ | 40 GB |
| A05 | Firewall bật, profile Private, ICMP chỉ LocalSubnet | E10_01 đến E10_06, Baseline_2 (Rule ICMP) | ☐ | SRV01 đạt. ADM01 chưa kiểm tra lại sau khởi động (T13 còn ghi) |
| A06 | Tên SRV01 phân giải đúng IP nhóm | E12_03, E18_05 | ☑ | 172.20.3.10 sau khắc phục |
| A07 | OpsG03 Enabled và thuộc Administrators | E14, Baseline_2 (Tài khoản, Administrators) | ☑ | |
| A08 | WinRM Running, listener HTTP và TCP 5985 | E15_01, E18_06, Baseline_2 (WinRM listener) | ☑ | |
| A09 | TrustedHosts giới hạn, có giá trị gốc và hoàn tác đúng | E16_02 (trước/sau), 00-Original-TrustedHosts.txt | ☐ | Chưa hoàn tác (T27). Giá trị gốc không xác định, phải ghi rõ |
| A10 | Server Manager đọc được Services và Events | E17_01, E17_02 | ☑ | Refresh báo Access denied (E17_09) |
| A11 | PowerShell Remoting tạo Remote-Proof.txt và có transcript | E17_03, Remote_Transcript.txt, Baseline_2 (Remote proof) | ☑ | |
| A12 | WAC đọc Overview và hai công cụ khác | E17_05 đến E17_08 | ☑ | Overview, Services, Events |
| A13 | Sự cố được chẩn đoán, khắc phục, kiểm thử hồi quy | E18_01 đến E18_06, biên bản INC-G03-01 | ☐ | Chưa có file biên bản Word. Chưa có người xem lại |
| A14 | Baseline 1 và 2 có so sánh; checkpoint G03-CH1-READY tồn tại | E19, Baseline_1, Baseline_2 | ☐ | Baseline đạt. Checkpoint chưa tạo (T30) |
| A15 | Hồ sơ đủ E01–E20, ảnh đúng nhóm, không lộ bí mật | Repo | ☐ | Còn thiếu E20 hoàn chỉnh. Kiểm tra chéo chưa làm |

**Tổng: 11/15 đạt. Còn A05, A09, A13, A14, A15.**

## Phần 2. TrustedHosts sau hoàn tác (T27)

Chỉ làm sau khi bạn xác nhận không còn cần TrustedHosts cho chương sau. Trên **G03-ADM01**, PowerShell (Run as Administrator):

```powershell
Get-Item WSMan:\localhost\Client\TrustedHosts     # trước hoàn tác: G03-SRV01
Set-Item WSMan:\localhost\Client\TrustedHosts -Value "" -Force
Get-Item WSMan:\localhost\Client\TrustedHosts     # sau hoàn tác: rỗng
```

Ghi giá trị trước và sau vào nhật ký. Chụp hai ảnh (trước và sau) làm E20_01 và E20_02.

Không xóa dòng `172.20.3.10 G03-SRV01` trong hosts. Dòng này là phân giải tên bắt buộc (A06), không phải dòng tạm.

## Phần 3. Chữ ký kiểm tra chéo (T28)

Một thành viên không cấu hình (ví dụ Phúc hoặc Yến) kiểm tra từng mục A01–A15 bằng phương pháp ghi trong bảng, rồi ký và ghi ngày:

- Người kiểm tra: ...........................
- Ngày kiểm tra: ...........................
- Chữ ký: ...........................

## Phần 4. Checkpoint G03-CH1-READY (T30)

Chỉ tạo khi A01–A15 đều đạt, không còn lỗi chưa giải thích. Hiện chưa đủ điều kiện, nên **chưa tạo**. Khi đủ:

1. Tắt hai VM bằng Shut down.
2. VMware: VM > Snapshot > Take Snapshot, đặt tên **G03-CH1-READY** cho cả G03-SRV01 và G03-ADM01.
3. Chụp Snapshot Manager (E20_03).

## Việc cần làm để E20 hoàn chỉnh

1. Làm T27, chụp E20_01 và E20_02.
2. Nhờ một thành viên kiểm tra chéo bảng A01–A15, ký ở Phần 3.
3. Xử lý A05 (kiểm tra ADM01 sau khởi động lại), A13 (viết biên bản Word), A09 (sau T27).
4. Khi A01–A15 đạt, làm T30 và chụp E20_03.

Khi xong, đặt các ảnh vào thư mục `E20_TrustedHosts_Checkpoint` trong repo.
