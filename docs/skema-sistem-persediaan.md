# Skema Sistem Persediaan Sportstock

## Ruang lingkup dan akses

Sportstock adalah sistem persediaan gudang untuk usaha mikro. Sistem mencatat katalog barang, saldo kuantitas, dokumen pergerakan barang, stok opname, laporan, dan kartu gudang. Harga jual hanya referensi katalog; tidak ada produksi, pembayaran, nilai transaksi, atau HPP.

Sistem menggunakan **satu akun Owner aktif** sebagai satu-satunya jenis akses. Tidak ada tingkatan Manager, SPV, atau karyawan. Owner mencatat dan memproses seluruh dokumen, termasuk dokumen yang dibuatnya sendiri. Tidak ada pemisahan tugas, akun operasional lain, undangan, atau UI untuk mengelola pengguna. Profil akun lama yang nonaktif tidak memperoleh akses ke data operasional.

`current_app_role()` hanya mengembalikan Owner saat akun login adalah satu-satunya profil aktif. Database membatasi kolom tipe akses ke nilai `owner`; trigger profil menolak pembuatan akun tambahan dan memakai advisory transaction lock agar dua pendaftaran bersamaan tidak dapat melewati pemeriksaan. Bootstrap awal di README menetapkan satu pemilik aktif dan menonaktifkan profil lainnya.

## Alur persediaan

| Dokumen | Dampak ke stok |
| --- | --- |
| Pembelian | Menambah stok |
| Penjualan | Mengurangi stok |
| Retur pembelian | Mengurangi stok |
| Retur penjualan | Menambah stok |
| Saldo awal | Mengisi saldo barang baru yang belum memiliki saldo/kartu |
| Stok opname | Menyesuaikan saldo ke hasil hitung fisik; selisih disimpan |

`record_stock_document` membuat dokumen berstatus pending beserta detail dan identitas pencatat. Pemilik meninjau lalu menyetujui atau menolak dokumen tersebut. Saat disetujui, saldo produk dan entri kartu gudang dibuat dalam transaksi database yang sama. Penolakan tidak mengubah saldo dan wajib disertai alasan.

## ERD

```mermaid
erDiagram
    CATEGORIES ||--o{ PRODUCTS : mengelompokkan
    SUPPLIERS o|--o{ PRODUCTS : memasok
    AUTH_USERS ||--o| USER_PROFILES : memiliki_profil
    AUTH_USERS o|--o{ STOCK_DOCUMENTS : mencatat
    AUTH_USERS o|--o{ STOCK_DOCUMENTS : memproses
    STOCK_DOCUMENTS ||--|{ STOCK_DOCUMENT_LINES : memiliki
    PRODUCTS ||--o{ STOCK_DOCUMENT_LINES : dirinci
    STOCK_DOCUMENTS ||--o{ WAREHOUSE_CARD_ENTRIES : menghasilkan
    STOCK_DOCUMENT_LINES ||--o| WAREHOUSE_CARD_ENTRIES : perubahan_saldo
    PRODUCTS ||--o{ WAREHOUSE_CARD_ENTRIES : memiliki_kartu
    AUTH_USERS o|--o{ WAREHOUSE_CARD_ENTRIES : mencatat_perubahan

    CATEGORIES {
        uuid id PK
        text name UK
    }
    SUPPLIERS {
        uuid id PK
        text name UK
        text phone
        text email
    }
    PRODUCTS {
        uuid id PK
        uuid category_id FK
        uuid supplier_id FK "nullable"
        text name
        text brand
        text sku UK
        text unit
        bigint selling_price "referensi katalog; nullable"
        integer stock "saldo sistem"
        integer min_stock
    }
    AUTH_USERS {
        uuid id PK
        text email
    }
    USER_PROFILES {
        uuid user_id PK_FK
        text display_name
        text role "owner; satu-satunya jenis akses"
        boolean is_active
    }
    STOCK_DOCUMENTS {
        uuid id PK
        text document_no UK
        text document_type
        date document_date
        text partner_name "vendor atau mitra"
        text purchase_location "lokasi/kanal pembelian"
        text received_by "penerima pembelian"
        text handled_by "pelaksana opname/petugas gudang"
        uuid recorded_by FK "auth.users"
        text recorded_by_email
        uuid approved_by FK "auth.users nullable"
        text approved_by_email
        uuid rejected_by FK "auth.users nullable"
        text rejected_by_email
        timestamptz approved_at
        timestamptz rejected_at
        text status "pending, approved, rejected"
        text rejection_reason
        text note
    }
    STOCK_DOCUMENT_LINES {
        uuid id PK
        uuid document_id FK
        uuid product_id FK
        integer quantity
        integer system_stock
        integer physical_stock "nullable"
        integer difference "nullable"
        text counted_by "nullable"
    }
    WAREHOUSE_CARD_ENTRIES {
        uuid id PK
        uuid document_id FK
        uuid document_line_id FK_UK
        uuid product_id FK
        text movement_type
        integer quantity
        integer stock_before
        integer stock_after
        uuid created_by FK
    }
```

`AUTH_USERS` adalah `auth.users` milik Supabase. Hubungan `USER_PROFILES` tetap satu profil per user; aturan satu profil aktif diterapkan melalui fungsi akses dan bootstrap, bukan oleh bentuk ERD. Profil nonaktif lama dapat tetap tersimpan. Perubahan saldo opname tanpa selisih disimpan sebagai dokumen, tetapi tidak membuat entri kartu karena saldonya tidak berubah.

## Aturan data dan audit

- `products.stock` adalah kuantitas, bukan nilai rupiah. `brand` dan `selling_price` menjadi informasi katalog; harga tidak dipakai dalam nilai transaksi, nilai persediaan, atau HPP.
- Katalog seed memuat 63 barang dari enam kategori. Jumlah contoh bersifat demo, bukan hasil hitung fisik. `on conflict (sku) do nothing` mencegah seed menimpa katalog yang sudah ada.
- Jenis dokumen terbatas pada `purchase`, `sale`, `purchase_return`, `sales_return`, `stocktake`, dan `opening`. Saldo awal hanya bisa dibuat untuk barang yang belum memiliki saldo/kartu.
- Pembelian wajib mencatat vendor, lokasi/kanal, dan penerima. Laporan pergerakan menampilkan data tersebut bersama pencatat akun dan pemroses dokumen.
- Pada stok opname, `system_stock` adalah saldo ketika dokumen dicatat; `physical_stock` adalah hasil hitung; selisihnya `physical_stock - system_stock`. `counted_by` menyimpan nama penghitung dan `handled_by` menyimpan penanggung jawab opname.
- `recorded_by` dan email-nya diambil otomatis dari sesi. `approved_by` atau `rejected_by` mengidentifikasi pemilik yang memproses dokumen. Satu akun dapat menjadi pencatat dan pemroses.
- Dokumen pending/ditolak tidak mengubah saldo. Persetujuan memeriksa stok terbaru lalu memperbarui saldo dan kartu gudang atomik. Pengeluaran/retur pembelian yang melebihi stok ditolak.
- Setiap produk hanya boleh muncul sekali dalam satu dokumen. Data katalog dan dokumen yang dirujuk tidak dapat dihapus agar jejak stok terjaga.
- `SALDO-AWAL-SKEMA-V1` memasukkan saldo produk yang ada saat skema diterapkan sebagai entri awal kartu. Tabel `stock_movements` lama tidak lagi digunakan aplikasi; mutasi legacy tidak dicampurkan ke kartu baru.

## Alur pengguna tunggal

1. Pemilik membuat barang, kategori, pemasok, dan batas minimum melalui aplikasi.
2. Pemilik mencatat pembelian, penjualan, retur, atau hasil stok opname. **Tambah stok** membuka dokumen pembelian; **Kurangi stok** membuka dokumen penjualan. Identitas akun pencatat tercatat otomatis.
3. Untuk pembelian, pemilik mengisi vendor, lokasi/kanal, dan nama penerima. Untuk stok opname, pemilik mengisi stok fisik, penghitung, serta penanggung jawab opname.
4. Pemilik meninjau dokumen pending dan dapat menyetujui atau menolak. Jika saldo berubah sejak stok opname dicatat, persetujuan gagal dan hitung ulang diperlukan.
5. Dokumen disetujui mengubah saldo dan kartu gudang. Laporan hanya memasukkan dokumen disetujui; kartu dan laporan dapat dicetak.

## Penerapan Supabase

1. Jalankan `backend/schema.sql` pada proyek Supabase untuk menyiapkan tabel, katalog demo, RLS, trigger, dan RPC.
2. Buat satu akun pemilik melalui Supabase Auth Dashboard. Tidak ada formulir signup di aplikasi.
3. Ikuti bagian **Bootstrap akun pemilik** di README untuk menetapkan akun tersebut sebagai Owner dan menonaktifkan semua profil lain.
4. Isi URL proyek dan publishable key di `frontend/supabase-config.js`, lalu sajikan folder `frontend`.

Jangan masukkan service-role key ke frontend atau repository. Untuk instalasi produksi, pastikan bootstrap dijalankan dan verifikasi bahwa tepat satu profil aktif sebelum pemilik login.
