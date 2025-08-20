# 🧪 Contoh Test Case Praktis

## 📋 Test Case untuk E-Commerce Website

### 🛒 Modul: Shopping Cart

#### Test Case 1: Menambahkan Produk ke Cart

| Field | Isi |
|-------|-----|
| **Test Case ID** | TC-CART-001 |
| **Test Case Name** | Add Single Product to Shopping Cart |
| **Module** | Shopping Cart |
| **Priority** | High |
| **Test Type** | Functional |

**Precondition:**
- User sudah login
- Produk tersedia di catalog
- Shopping cart kosong

**Test Steps:**
| Step | Action | Expected Result |
|------|--------|-----------------|
| 1 | Buka halaman product catalog | Product catalog ditampilkan |
| 2 | Klik pada product "Laptop Gaming" | Product detail page terbuka |
| 3 | Klik tombol "Add to Cart" | Product ditambahkan ke cart |
| 4 | Klik icon shopping cart | Cart page terbuka dengan 1 item |

**Test Data:**
- Product: "Laptop Gaming Pro"
- Price: $1,299
- Quantity: 1

**Expected Result:**
- Product berhasil ditambahkan ke cart
- Cart counter menunjukkan angka 1
- Total price sesuai dengan harga product
- "Add to Cart" button berubah menjadi "Added to Cart"

---

#### Test Case 2: Update Quantity di Cart

| Field | Isi |
|-------|-----|
| **Test Case ID** | TC-CART-002 |
| **Test Case Name** | Update Product Quantity in Cart |
| **Module** | Shopping Cart |
| **Priority** | Medium |
| **Test Type** | Functional |

**Precondition:**
- User sudah login
- Cart berisi 1 product

**Test Steps:**
| Step | Action | Expected Result |
|------|--------|-----------------|
| 1 | Buka shopping cart page | Cart page ditampilkan |
| 2 | Klik tombol "+" pada quantity | Quantity bertambah menjadi 2 |
| 3 | Klik tombol "+" lagi | Quantity bertambah menjadi 3 |
| 4 | Klik tombol "-" | Quantity berkurang menjadi 2 |
| 5 | Input manual quantity "5" | Quantity berubah menjadi 5 |

**Expected Result:**
- Quantity dapat diupdate dengan benar
- Total price terupdate sesuai quantity
- Stock validation berfungsi (tidak bisa melebihi stock)

---

#### Test Case 3: Remove Product dari Cart

| Field | Isi |
|-------|-----|
| **Test Case ID** | TC-CART-003 |
| **Test Case Name** | Remove Product from Shopping Cart |
| **Module** | Shopping Cart |
| **Priority** | High |
| **Test Type** | Functional |

**Precondition:**
- Cart berisi minimal 1 product

**Test Steps:**
| Step | Action | Expected Result |
|------|--------|-----------------|
| 1 | Buka shopping cart page | Cart page ditampilkan |
| 2 | Klik tombol "Remove" pada product | Confirmation dialog muncul |
| 3 | Klik "Yes" pada dialog | Product dihapus dari cart |
| 4 | Verify cart content | Cart kosong atau product berkurang |

**Expected Result:**
- Product berhasil dihapus dari cart
- Cart counter terupdate
- Total price terupdate
- Empty cart message muncul jika cart kosong

---

## 🔐 Modul: User Authentication

#### Test Case 4: Login dengan Valid Credentials

| Field | Isi |
|-------|-----|
| **Test Case ID** | TC-AUTH-001 |
| **Test Case Name** | Login with Valid Email and Password |
| **Module** | User Authentication |
| **Priority** | Critical |
| **Test Type** | Functional |

**Precondition:**
- User sudah terdaftar
- User tidak sedang login

**Test Steps:**
| Step | Action | Expected Result |
|------|--------|-----------------|
| 1 | Buka halaman login | Login form ditampilkan |
| 2 | Input email: "user@example.com" | Email field terisi |
| 3 | Input password: "password123" | Password field terisi (tersembunyi) |
| 4 | Klik tombol "Login" | User berhasil login |
| 5 | Verify redirect | User diarahkan ke dashboard |

**Test Data:**
- Email: user@example.com
- Password: password123

**Expected Result:**
- Login berhasil
- User diarahkan ke dashboard
- Session token dibuat
- User menu menampilkan nama user

---

#### Test Case 5: Login dengan Invalid Password

| Field | Isi |
|-------|-----|
| **Test Case ID** | TC-AUTH-002 |
| **Test Case Name** | Login with Invalid Password |
| **Module** | User Authentication |
| **Priority** | High |
| **Test Type** | Functional |

**Precondition:**
- User sudah terdaftar dengan email valid

**Test Steps:**
| Step | Action | Expected Result |
|------|--------|-----------------|
| 1 | Buka halaman login | Login form ditampilkan |
| 2 | Input email: "user@example.com" | Email field terisi |
| 3 | Input password: "wrongpassword" | Password field terisi |
| 4 | Klik tombol "Login" | Error message muncul |

**Expected Result:**
- Error message: "Invalid email or password"
- User tetap di halaman login
- Password field dikosongkan
- Email field tetap terisi

---

## 📱 Modul: Mobile Responsiveness

#### Test Case 6: Mobile Menu Navigation

| Field | Isi |
|-------|-----|
| **Test Case ID** | TC-MOB-001 |
| **Test Case Name** | Mobile Menu Navigation |
| **Module** | Mobile Responsiveness |
| **Priority** | Medium |
| **Test Type** | UI/UX |

**Precondition:**
- Website diakses dari mobile device
- Screen width < 768px

**Test Steps:**
| Step | Action | Expected Result |
|------|--------|-----------------|
| 1 | Buka website di mobile browser | Website responsive |
| 2 | Tap hamburger menu icon | Mobile menu terbuka |
| 3 | Tap menu item "Products" | Submenu products terbuka |
| 4 | Tap submenu "Electronics" | Halaman electronics terbuka |
| 5 | Tap hamburger menu lagi | Mobile menu tertutup |

**Expected Result:**
- Mobile menu berfungsi dengan baik
- Touch target cukup besar (min 44px)
- Smooth animation saat buka/tutup
- Menu tidak menghalangi konten

---

## 🌐 Modul: API Testing

#### Test Case 7: Get User Profile API

| Field | Isi |
|-------|-----|
| **Test Case ID** | TC-API-001 |
| **Test Case Name** | Get User Profile with Valid Token |
| **Module** | User API |
| **Priority** | High |
| **Test Type** | API |

**Precondition:**
- User sudah login
- Valid access token tersedia

**Test Steps:**
| Step | Action | Expected Result |
|------|--------|-----------------|
| 1 | Send GET request ke `/api/user/profile` | Request berhasil |
| 2 | Include Authorization header | Token terkirim |
| 3 | Verify response status | Status 200 OK |
| 4 | Verify response body | User data sesuai |

**Request Details:**
```json
{
  "method": "GET",
  "url": "https://api.example.com/user/profile",
  "headers": {
    "Authorization": "Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
    "Content-Type": "application/json"
  }
}
```

**Expected Response:**
```json
{
  "status": 200,
  "body": {
    "id": 123,
    "name": "John Doe",
    "email": "john@example.com",
    "phone": "+6281234567890",
    "created_at": "2024-01-15T10:30:00Z"
  }
}
```

---

## 🔍 Modul: Search Functionality

#### Test Case 8: Product Search

| Field | Isi |
|-------|-----|
| **Test Case ID** | TC-SEARCH-001 |
| **Test Case Name** | Search Product by Keyword |
| **Module** | Search |
| **Priority** | High |
| **Test Type** | Functional |

**Precondition:**
- Product catalog tersedia
- Search functionality aktif

**Test Steps:**
| Step | Action | Expected Result |
|------|--------|-----------------|
| 1 | Buka halaman product catalog | Catalog ditampilkan |
| 2 | Input keyword "laptop" di search box | Keyword terisi |
| 3 | Tekan Enter atau klik search button | Search result ditampilkan |
| 4 | Verify search result | Hanya product laptop yang muncul |
| 5 | Klik filter "Price: Low to High" | Result terurut sesuai filter |

**Test Data:**
- Search keyword: "laptop"
- Filter: Price Low to High
- Expected result count: 15 products

**Expected Result:**
- Search result relevan dengan keyword
- Result count ditampilkan
- Filter berfungsi dengan baik
- Pagination berfungsi jika result > 10

---

## 💳 Modul: Payment Processing

#### Test Case 9: Credit Card Payment

| Field | Isi |
|-------|-----|
| **Test Case ID** | TC-PAY-001 |
| **Test Case Name** | Process Payment with Valid Credit Card |
| **Module** | Payment |
| **Priority** | Critical |
| **Test Type** | Functional |

**Precondition:**
- User sudah login
- Cart berisi product
- Payment gateway aktif

**Test Steps:**
| Step | Action | Expected Result |
|------|--------|-----------------|
| 1 | Proceed to checkout | Checkout page terbuka |
| 2 | Pilih payment method "Credit Card" | Credit card form muncul |
| 3 | Input card number: "4111111111111111" | Card number terisi |
| 4 | Input expiry: "12/25" | Expiry terisi |
| 5 | Input CVV: "123" | CVV terisi |
| 6 | Input cardholder name: "John Doe" | Name terisi |
| 7 | Klik "Pay Now" | Payment diproses |

**Test Data:**
- Card Number: 4111111111111111 (Visa test card)
- Expiry: 12/25
- CVV: 123
- Amount: $1,299

**Expected Result:**
- Payment berhasil diproses
- Order confirmation page ditampilkan
- Order ID generated
- Email confirmation terkirim

---

## 📊 Test Case Summary

### Test Suite: E-Commerce Website

| No | Test Case ID | Test Case Name | Module | Priority | Status |
|----|-------------|----------------|--------|----------|--------|
| 1 | TC-CART-001 | Add Single Product to Cart | Shopping Cart | High | Pass |
| 2 | TC-CART-002 | Update Product Quantity | Shopping Cart | Medium | Pass |
| 3 | TC-CART-003 | Remove Product from Cart | Shopping Cart | High | Pass |
| 4 | TC-AUTH-001 | Login with Valid Credentials | Authentication | Critical | Pass |
| 5 | TC-AUTH-002 | Login with Invalid Password | Authentication | High | Pass |
| 6 | TC-MOB-001 | Mobile Menu Navigation | Mobile | Medium | Pass |
| 7 | TC-API-001 | Get User Profile API | API | High | Pass |
| 8 | TC-SEARCH-001 | Search Product by Keyword | Search | High | Pass |
| 9 | TC-PAY-001 | Credit Card Payment | Payment | Critical | Pass |

### Summary Statistics
- **Total Test Cases**: 9
- **Critical Priority**: 2
- **High Priority**: 5
- **Medium Priority**: 2
- **Pass Rate**: 100%

---

## 🎯 Tips untuk Membuat Test Case

### ✅ Best Practices
1. **Gunakan nama yang deskriptif**: "Login with Valid Credentials" bukan "Test Login"
2. **Sertakan precondition yang jelas**: Pastikan kondisi awal terpenuhi
3. **Buat steps yang detail**: Setiap langkah harus spesifik dan dapat diikuti
4. **Definisikan expected result yang jelas**: Hasil yang diharapkan harus measurable
5. **Gunakan test data yang realistis**: Data yang mendekati kondisi real

### ❌ Common Mistakes
1. **Steps terlalu umum**: "Test the form" bukan langkah yang jelas
2. **Expected result tidak spesifik**: "Should work" tidak memberikan informasi yang cukup
3. **Precondition tidak lengkap**: Kondisi awal yang tidak jelas
4. **Test data tidak konsisten**: Data yang berbeda-beda antar test case
5. **Tidak ada negative test case**: Hanya test happy path

---

*📝 **Catatan**: Contoh test case ini dapat digunakan sebagai referensi dan template untuk membuat test case yang lebih spesifik sesuai kebutuhan proyek.*
