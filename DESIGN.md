# DESIGN.md - Pustaka Banua (C030325011)

Aturan desain yang dipakai kode front-end. Disusun dari design system proyek Stitch "Pustaka-Banua-C030325011" dan token pada `assets/css/custom.css`.
Jika kamu mengekstrak DESIGN.md lewat Stitch MCP di Antigravity, gunakan hasil ekstraksi itu sebagai versi resmi dan bandingkan dengan berkas ini.

## Warna
| Token | Nilai | Pemakaian | Kontras |
|---|---|---|---|
| forest | #064E3B | navbar aktif, tombol utama, footer, judul | 9,72:1 vs putih |
| amber | #F59E0B | tombol Cari, penanda menu aktif | 4,53:1 teks #064E3B di atasnya |
| amberdark | #B45309 | tautan aksen di latar putih | 5,02:1 vs putih |
| mint | #F0FDF4 | latar bagian, kartu layanan | 9,28:1 dengan forest |
| ink | #1F2937 | teks isi | 14,02:1 vs mint |
| muted | #6B7280 | teks sekunder | 4,83:1 vs putih |
| badge Tersedia | #065F46 pada #D1FAE5 | status koleksi | 6,78:1 |
| badge Dipinjam | #92400E pada #FEF3C7 | status koleksi | 6,37:1 |

Amber (#F59E0B) tidak dipakai sebagai warna teks di latar putih (hanya 2,15:1).

## Tipografi
- Judul: Poppins 600/700. H1 48px (mobile 36px), H2 24px, H3 16px.
- Isi: Open Sans 400/600, dasar 16px, teks keterangan minimal 12-14px.

## Spacing, bentuk, dan gerak
- Radius kartu/panel 16px, tombol/field 12px. Bayangan: `0 4px 16px rgba(6,78,59,.10)`.
- Area sentuh minimal 44px. Lebar konten maksimal 72rem (max-w-6xl), gutter 16px.
- Transisi hover/fokus 150-180 ms; hormati `prefers-reduced-motion`.
- Fokus keyboard: outline 3px amber, offset 2px.

## Komponen
- Top utility bar (SIAKAD, E-Learning, Jurnal Online, ID/EN) - hijau tua, teks putih 12px.
- Sticky navbar: logo, 4 menu (Beranda, Katalog, Layanan, Berita), tombol Daftar Anggota; hamburger di bawah 768px dengan aria-expanded.
- Hero: judul, sub-judul, kolom pencarian besar + tombol amber, dua chip tautan cepat.
- Kartu koleksi: sampul, label prodi, badge status, judul, penulis, jenis/tahun/rak, aksi.
- Filter katalog: prodi (checkbox), jenis (checkbox), status (radio), Reset.
- Formulir: label di atas kolom, hint di bawah, pesan galat merah #B91C1C, pesan sukses hijau.
