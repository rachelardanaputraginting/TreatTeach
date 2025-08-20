# 🐞 Template Bug Report

## 📋 Informasi Dasar Bug

| Field | Isi |
|-------|-----|
| **Bug ID** | BUG-[MODULE]-[NUMBER] |
| **Title** | [Judul singkat dan jelas tentang bug] |
| **Reported By** | [Nama QA] |
| **Date Reported** | [YYYY-MM-DD] |
| **Severity** | Critical/Major/Minor/Cosmetic |
| **Priority** | High/Medium/Low |
| **Status** | New/Assigned/In Progress/Fixed/Verified/Closed |
| **Assigned To** | [Nama Developer] |
| **Module** | [Nama modul/fitur] |
| **Version** | [Versi aplikasi] |

## 🎯 Detail Bug

### Summary
```
[Deskripsi singkat bug dalam 1-2 kalimat]
```

### Description
```
[Deskripsi detail tentang bug, termasuk konteks dan dampaknya]
```

### Steps to Reproduce
```
1. [Langkah pertama]
2. [Langkah kedua]
3. [Langkah ketiga]
4. [Langkah keempat]
5. [Dan seterusnya...]
```

### Expected Result
```
[Hasil yang seharusnya terjadi]
```

### Actual Result
```
[Hasil yang benar-benar terjadi]
```

### Environment
| Item | Detail |
|------|--------|
| **OS** | Windows 10/11, macOS, Linux |
| **Browser** | Chrome v120, Firefox v115, Safari v17 |
| **Device** | Desktop/Laptop/Mobile |
| **Screen Resolution** | 1920x1080, 1366x768, etc. |
| **Network** | WiFi, 4G, LAN |
| **User Role** | Admin, User, Guest |

### Test Data Used
```
[Data yang digunakan saat testing]
- Username: [username]
- Password: [password]
- Email: [email]
- Other data: [data lainnya]
```

## 📸 Evidence

### Screenshots
```
[Screenshot 1]: [Deskripsi screenshot]
[Screenshot 2]: [Deskripsi screenshot]
[Screenshot 3]: [Deskripsi screenshot]
```

### Videos
```
[Link video]: [Deskripsi video]
```

### Console Logs
```
[Paste console error logs jika ada]
```

### Network Logs
```
[Paste network request/response jika relevan]
```

## 🔍 Additional Information

### Frequency
- [ ] Always (100%)
- [ ] Often (80-99%)
- [ ] Sometimes (50-79%)
- [ ] Rarely (1-49%)
- [ ] Once (0%)

### Impact
```
[Dampak bug terhadap user dan bisnis]
```

### Workaround
```
[Cara sementara untuk menghindari bug, jika ada]
```

### Related Issues
```
[Link ke bug lain yang terkait]
```

---

## 📊 Contoh Bug Report Lengkap

| Field | Isi |
|-------|-----|
| **Bug ID** | BUG-LOGIN-001 |
| **Title** | Login button tidak berfungsi di halaman login |
| **Reported By** | Sarah Johnson |
| **Date Reported** | 2024-01-15 |
| **Severity** | Critical |
| **Priority** | High |
| **Status** | New |
| **Assigned To** | John Developer |
| **Module** | User Authentication |
| **Version** | 2.1.0 |

### Summary
Login button tidak merespons ketika diklik, menyebabkan user tidak dapat masuk ke aplikasi.

### Description
Pada halaman login, setelah user memasukkan email dan password yang valid, tombol "Login" tidak memberikan respons apapun ketika diklik. Ini mencegah user untuk mengakses aplikasi dan merupakan blocker untuk fitur utama aplikasi.

### Steps to Reproduce
1. Buka browser dan navigasi ke `https://app.example.com/login`
2. Masukkan email valid: `test@example.com`
3. Masukkan password valid: `password123`
4. Klik tombol "Login"
5. Observe bahwa tidak ada aksi yang terjadi

### Expected Result
- User berhasil login dan diarahkan ke dashboard
- Session token dibuat
- User dapat mengakses fitur aplikasi

### Actual Result
- Tombol "Login" tidak merespons
- Tidak ada redirect ke dashboard
- User tetap berada di halaman login
- Tidak ada error message yang muncul

### Environment
| Item | Detail |
|------|--------|
| **OS** | Windows 11 |
| **Browser** | Chrome v120.0.6099.109 |
| **Device** | Desktop |
| **Screen Resolution** | 1920x1080 |
| **Network** | WiFi |
| **User Role** | Regular User |

### Test Data Used
- Email: `test@example.com`
- Password: `password123`
- Account Type: Regular User

### Screenshots
```
[Screenshot 1]: Halaman login dengan form terisi
[Screenshot 2]: Console error setelah klik login button
[Screenshot 3]: Network tab menunjukkan tidak ada request yang dikirim
```

### Console Logs
```
Uncaught TypeError: Cannot read property 'addEventListener' of null
    at login.js:45:12
    at login.js:23:8
```

### Frequency
- [x] Always (100%)

### Impact
- User tidak dapat mengakses aplikasi
- Fitur utama aplikasi tidak dapat digunakan
- Dampak langsung pada user experience dan bisnis

### Workaround
Tidak ada workaround yang tersedia. User tidak dapat login sama sekali.

### Related Issues
- BUG-LOGIN-002: Similar issue on mobile app
- BUG-AUTH-005: Session management issue

---

## 🚨 Template untuk Bug Critical

### Critical Bug Report Template

| Field | Isi |
|-------|-----|
| **Bug ID** | CRIT-[MODULE]-[NUMBER] |
| **Title** | [CRITICAL] [Judul bug] |
| **Severity** | Critical |
| **Priority** | High |
| **Escalation** | Yes/No |

### Immediate Actions Required
- [ ] Notify Product Manager
- [ ] Notify Development Lead
- [ ] Create hotfix branch
- [ ] Schedule emergency release
- [ ] Update stakeholders

### Business Impact
```
[Dampak bisnis yang signifikan]
```

### Risk Assessment
```
[Penilaian risiko jika bug tidak segera diperbaiki]
```

---

## 📱 Template untuk Mobile Bug

### Mobile Bug Report Template

| Field | Isi |
|-------|-----|
| **Bug ID** | MOB-[MODULE]-[NUMBER] |
| **Device Type** | iOS/Android |
| **OS Version** | [iOS 17.0/Android 14] |
| **App Version** | [1.2.3] |
| **Device Model** | [iPhone 15/ Samsung Galaxy S24] |
| **Screen Size** | [6.1 inch] |
| **Orientation** | Portrait/Landscape |

### Mobile-Specific Information
- **Network Type**: WiFi/4G/5G
- **Battery Level**: [Percentage]
- **Storage Available**: [GB]
- **Background Apps**: [List apps running in background]

---

## 🌐 Template untuk API Bug

### API Bug Report Template

| Field | Isi |
|-------|-----|
| **Bug ID** | API-[ENDPOINT]-[NUMBER] |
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
    "email": "john@example.com"
  }
}
```

### Actual Response
```json
{
  "status": 500,
  "body": {
    "error": "Internal Server Error",
    "message": "Database connection failed"
  }
}
```

---

## 📋 Bug Report Checklist

### Pre-Submission Checklist
- [ ] Bug dapat direproduksi secara konsisten
- [ ] Steps to reproduce sudah jelas dan lengkap
- [ ] Screenshot/video sudah disertakan
- [ ] Environment details sudah lengkap
- [ ] Severity dan priority sudah sesuai
- [ ] Bug tidak duplikat dengan bug yang sudah ada
- [ ] Description sudah jelas dan informatif

### Post-Submission Checklist
- [ ] Bug sudah di-assign ke developer yang tepat
- [ ] Stakeholder sudah dinotifikasi (untuk critical bugs)
- [ ] Bug sudah ditrack di project management tool
- [ ] Follow-up sudah dijadwalkan

---

## 🔄 Bug Lifecycle

### Status Flow
```
New → Assigned → In Progress → Fixed → Verified → Closed
```

### Status Definitions
| Status | Description |
|--------|-------------|
| **New** | Bug baru dilaporkan, belum di-review |
| **Assigned** | Bug sudah di-assign ke developer |
| **In Progress** | Developer sedang memperbaiki bug |
| **Fixed** | Bug sudah diperbaiki, siap untuk testing |
| **Verified** | QA sudah verifikasi bug sudah diperbaiki |
| **Closed** | Bug sudah selesai dan ditutup |
| **Reopened** | Bug muncul kembali setelah diperbaiki |
| **Duplicate** | Bug duplikat dengan bug yang sudah ada |
| **Won't Fix** | Bug tidak akan diperbaiki (dengan alasan) |

---

## 📊 Bug Metrics Template

### Bug Summary Report
| Metric | Count |
|--------|-------|
| **Total Bugs** | 25 |
| **Critical** | 3 |
| **Major** | 8 |
| **Minor** | 12 |
| **Cosmetic** | 2 |
| **Fixed** | 18 |
| **Open** | 7 |
| **Reopened** | 2 |

### Bug Trend
- **Week 1**: 5 bugs reported, 3 fixed
- **Week 2**: 8 bugs reported, 6 fixed
- **Week 3**: 12 bugs reported, 9 fixed

---

*📝 **Catatan**: Template ini dapat disesuaikan dengan kebutuhan tim dan proyek. Pastikan untuk selalu mengikuti standar bug reporting yang telah disepakati tim.*
