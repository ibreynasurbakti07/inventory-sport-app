# Sportstock — Sistem Persediaan Gudang

Aplikasi persediaan untuk usaha mikro. Fokus pada kuantitas barang, dokumen pembelian/penjualan/retur, stok opname, laporan, dan kartu gudang. Tidak ada produksi, pembayaran, nilai transaksi, atau HPP. Harga jual hanya informasi katalog.

## Menjalankan aplikasi

1. Buat proyek Supabase dan siapkan autentikasi email/kata sandi. Nonaktifkan pendaftaran publik sebelum aplikasi dipakai.
2. Jalankan `backend/schema.sql` melalui SQL Editor Supabase. Skrip dapat dijalankan ulang setelah kegagalan parsial; tabel dan data demo yang sudah ada tidak dihapus.
3. Isi URL proyek dan publishable/anon key pada `frontend/supabase-config.js`. Jangan pernah menaruh service-role key di frontend.
4. Sajikan folder `frontend` melalui server statis, misalnya Live Server di VS Code.
5. Untuk pemasangan pertama, buat **satu** akun pemilik melalui Supabase Auth Dashboard. Setelah skema membuat profil akun itu, jalankan SQL bootstrap di bawah. Aplikasi tidak menyediakan pendaftaran, undangan, atau pengelolaan akun.
6. Masuk dengan akun pemilik. Jika konfirmasi email aktif, konfirmasikan email terlebih dahulu.

### Bootstrap akun pemilik

Ganti `owner@example.com` dengan email akun pemilik yang sudah dibuat di Supabase Auth, lalu jalankan di SQL Editor:

```sql
do $$
declare
  owner_user_id uuid;
  matching_accounts integer;
begin
  select count(*) into matching_accounts
  from auth.users
  where lower(email) = lower('owner@example.com');

  if matching_accounts <> 1 then
    raise exception 'Pastikan tepat satu akun Supabase memiliki email tersebut.';
  end if;

  select id into owner_user_id
  from auth.users
  where lower(email) = lower('owner@example.com');

  if not exists (
    select 1 from public.user_profiles where user_id = owner_user_id
  ) then
    raise exception 'Profil pemilik belum tersedia. Jalankan skema dan periksa trigger profil.';
  end if;

  update public.user_profiles
  set role = 'owner',
      is_active = (user_id = owner_user_id),
      updated_at = now();
end
$$;
```

Pastikan hanya satu profil aktif:

```sql
select email, role, is_active
from public.user_profiles
where is_active;
```

Skema menolak pembuatan profil akun kedua, termasuk jika beberapa pendaftaran terjadi bersamaan. Profil lama selain pemilik dinonaktifkan oleh bootstrap; akun tersebut tidak dapat membaca atau mengubah data aplikasi. Pemulihan pemilik dilakukan melalui reset kata sandi Supabase, bukan membuat akun pengguna tambahan. Jangan aktifkan kembali profil lain.

## Model akses tunggal

Hanya satu akun aktif **Owner** yang dapat memakai aplikasi. Owner dapat melihat dan menjalankan seluruh alur gudang, termasuk mencatat lalu menyetujui atau menolak dokumennya sendiri. Tidak ada tingkatan Manager, SPV, atau karyawan, serta tidak ada segregation of duties, undangan, atau halaman manajemen pengguna. Profil lama dapat tersimpan untuk jejak akun, tetapi tidak aktif dan tidak mendapat akses ke data persediaan.

Pemeriksaan akses dilakukan di PostgreSQL melalui RLS dan RPC: akun harus merupakan satu-satunya profil aktif dengan tipe Owner. Menyembunyikan navigasi di frontend bukan mekanisme keamanan utama. Dokumen menunggu/ditolak tidak mengubah saldo; Owner memproses dokumen, lalu persetujuan memperbarui saldo dan kartu gudang secara atomik. Penolakan wajib disertai alasan.

## Fitur persediaan

- **Tambah stok** dan **Kurangi stok** pada barang membuat dokumen pembelian/penjualan; saldo hanya berubah setelah dokumen disetujui.
- Pembelian mencatat vendor, lokasi/kanal, penerima barang, serta akun yang menginput.
- Stok opname mencatat stok sistem, stok fisik, penghitung, penanggung jawab opname, pencatat akun, dan selisih (`fisik - sistem`).
- Laporan hanya menghitung dokumen disetujui, serta menampilkan saldo, jumlah masuk/keluar, vendor, penerima, pencatat, dan pemroses. Laporan dan kartu gudang dapat dicetak.
- Stok tidak dapat dikeluarkan melebihi saldo. Satu dokumen tidak dapat mencantumkan SKU yang sama lebih dari sekali.
- Seed SQL memuat katalog 63 barang dan riwayat demo pembelian, penjualan, retur, serta stok opname. Saldo demo bukan hasil penghitungan fisik; verifikasi sebelum dipakai operasional.

Skema, ERD, dan alur data tersedia di [docs/skema-sistem-persediaan.md](docs/skema-sistem-persediaan.md).
