# 📋 Template Test Case

## 📝 Informasi Dasar

| Field | Isi |
|-------|-----|
| **Test Case ID** | TC-[MODULE]-[NUMBER] |
| **Test Case Name** | [Nama deskriptif test case] |
| **Module** | [Nama modul/fitur] |
| **Tester** | [Nama QA] |
| **Date Created** | [Tanggal dibuat] |
| **Last Updated** | [Tanggal terakhir diupdate] |
| **Priority** | High/Medium/Low |
| **Test Type** | Functional/UI/Performance/Security |

## 🎯 Detail Test Case

### Precondition
```
[Kondisi yang harus dipenuhi sebelum menjalankan test]
- Kondisi 1
- Kondisi 2
- Kondisi 3
```

### Test Data
```
[Data yang digunakan untuk testing]
- Input 1: [nilai]
- Input 2: [nilai]
- Expected Output: [nilai]
```

### Test Steps
| Step | Action | Expected Result |
|------|--------|-----------------|
| 1 | [Langkah 1] | [Hasil yang diharapkan] |
| 2 | [Langkah 2] | [Hasil yang diharapkan] |
| 3 | [Langkah 3] | [Hasil yang diharapkan] |
| 4 | [Langkah 4] | [Hasil yang diharapkan] |

### Expected Result
```
[Deskripsi detail hasil yang diharapkan]
```

### Actual Result
```
[Hasil aktual saat testing - diisi setelah test dijalankan]
```

### Status
- [ ] Pass
- [ ] Fail
- [ ] Blocked
- [ ] Not Executed

### Notes
```
[Catatan tambahan, screenshot, atau informasi penting]
```

---

## 📊 Contoh Test Case: User Registration

| Field | Isi |
|-------|-----|
| **Test Case ID** | TC-REG-001 |
| **Test Case Name** | Valid User Registration with Complete Data |
| **Module** | User Registration |
| **Tester** | John Doe |
| **Date Created** | 2024-01-15 |
| **Last Updated** | 2024-01-15 |
| **Priority** | High |
| **Test Type** | Functional |

### Precondition
- Aplikasi web registration form dapat diakses
- Database user kosong atau user belum terdaftar
- Koneksi internet stabil

### Test Data
- Full Name: "John Smith"
- Email: "john.smith@example.com"
- Password: "SecurePass123!"
- Confirm Password: "SecurePass123!"
- Phone: "+6281234567890"
- Date of Birth: "1990-01-01"

### Test Steps
| Step | Action | Expected Result |
|------|--------|-----------------|
| 1 | Buka browser dan navigasi ke halaman registration | Halaman registration form ditampilkan |
| 2 | Isi field "Full Name" dengan "John Smith" | Field terisi dengan benar |
| 3 | Isi field "Email" dengan "john.smith@example.com" | Field terisi dengan benar |
| 4 | Isi field "Password" dengan "SecurePass123!" | Field terisi dengan benar (password tersembunyi) |
| 5 | Isi field "Confirm Password" dengan "SecurePass123!" | Field terisi dengan benar (password tersembunyi) |
| 6 | Isi field "Phone" dengan "+6281234567890" | Field terisi dengan benar |
| 7 | Isi field "Date of Birth" dengan "1990-01-01" | Field terisi dengan benar |
| 8 | Klik tombol "Register" | Form ter-submit dan user berhasil terdaftar |

### Expected Result
- User berhasil terdaftar
- Redirect ke halaman login atau dashboard
- Email konfirmasi dikirim ke alamat email yang didaftarkan
- Data user tersimpan di database
- Tidak ada error message yang muncul

### Actual Result
```
[Diisi setelah test dijalankan]
```

### Status
- [x] Pass
- [ ] Fail
- [ ] Blocked
- [ ] Not Executed

### Notes
- Test berhasil dijalankan pada Chrome v120
- Waktu loading setelah submit: 2.3 detik
- Email konfirmasi diterima dalam 30 detik

---

## 🔄 Template untuk Test Case Batch

### Test Suite: [Nama Test Suite]

| No | Test Case ID | Test Case Name | Priority | Status | Tester | Date |
|----|-------------|----------------|----------|--------|--------|------|
| 1 | TC-REG-001 | Valid User Registration | High | Pass | John | 2024-01-15 |
| 2 | TC-REG-002 | Registration with Invalid Email | Medium | Fail | John | 2024-01-15 |
| 3 | TC-REG-003 | Registration with Weak Password | Medium | Pass | John | 2024-01-15 |
| 4 | TC-REG-004 | Registration with Existing Email | High | Pass | John | 2024-01-15 |
| 5 | TC-REG-005 | Registration with Empty Fields | High | Pass | John | 2024-01-15 |

### Summary
- **Total Test Cases**: 5
- **Passed**: 4
- **Failed**: 1
- **Blocked**: 0
- **Pass Rate**: 80%

---

## 📱 Template untuk Mobile Testing

### Mobile Test Case Template

| Field | Isi |
|-------|-----|
| **Test Case ID** | TC-MOB-[MODULE]-[NUMBER] |
| **Device** | [iOS/Android] |
| **OS Version** | [iOS 17.0/Android 14] |
| **App Version** | [1.2.3] |
| **Screen Size** | [6.1 inch] |
| **Orientation** | Portrait/Landscape |

### Mobile-Specific Test Steps
| Step | Action | Expected Result |
|------|--------|-----------------|
| 1 | Buka aplikasi mobile | Splash screen muncul |
| 2 | Tunggu loading selesai | Halaman utama ditampilkan |
| 3 | Tap tombol menu | Menu drawer terbuka |
| 4 | Swipe ke kiri/kanan | Navigasi berfungsi |
| 5 | Rotate device | Layout menyesuaikan orientasi |

---

## 🌐 Template untuk API Testing

### API Test Case Template

| Field | Isi |
|-------|-----|
| **Test Case ID** | TC-API-[ENDPOINT]-[NUMBER] |
| **Endpoint** | [URL endpoint] |
| **Method** | GET/POST/PUT/DELETE |
| **Content-Type** | application/json |

### Request Details
```json
{
  "method": "POST",
  "url": "https://api.example.com/users",
  "headers": {
    "Content-Type": "application/json",
    "Authorization": "Bearer [token]"
  },
  "body": {
    "name": "John Doe",
    "email": "john@example.com"
  }
}
```

### Expected Response
```json
{
  "status": 201,
  "body": {
    "id": 123,
    "name": "John Doe",
    "email": "john@example.com",
    "created_at": "2024-01-15T10:30:00Z"
  }
}
```

### Test Steps
| Step | Action | Expected Result |
|------|--------|-----------------|
| 1 | Send POST request | Status code 201 |
| 2 | Verify response body | Data user sesuai input |
| 3 | Check database | User tersimpan di database |
| 4 | Verify email sent | Email konfirmasi terkirim |

---

## 📋 Checklist Template

### Pre-Test Checklist
- [ ] Test environment sudah siap
- [ ] Test data sudah disiapkan
- [ ] Browser/device sudah dibersihkan
- [ ] Koneksi internet stabil
- [ ] Screenshot tools siap
- [ ] Bug tracking system siap

### Post-Test Checklist
- [ ] Semua test case sudah dijalankan
- [ ] Bug report sudah dibuat
- [ ] Screenshot sudah disimpan
- [ ] Test result sudah didokumentasikan
- [ ] Environment sudah dibersihkan
- [ ] Report sudah dikirim ke tim

---

*📝 **Catatan**: Template ini dapat disesuaikan dengan kebutuhan proyek dan tim. Pastikan untuk selalu mengupdate template sesuai dengan best practices terbaru.*
