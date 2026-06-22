
# Praktikum 9 Implementasi AJAX Pagination dan search
## NAMA: Albhani Fadillah Haryady
## NIM: 312410130


## Tujuan


Memahami konsep AJAX untuk pagination dan search.
Mengimplementasikan pagination dan search menggunakan AJAX dalam CodeIgniter 4.
Meningkatkan performa dan User Experience (UX) aplikasi web.


Langkah-langkah

1. Memodifikasi Controller admin_index()

Menambahkan pengecekan isAJAX() agar controller bisa mengembalikan JSON saat request dari AJAX, atau view HTML saat request biasa.

```php
if ($this->request->isAJAX()) {
    return $this->response->setJSON($data);
} else {
    $kategoriModel = new KategoriModel();
    $data['kategori'] = $kategoriModel->findAll();
    return view('artikel/admin_index', $data);
}
```
Juga menambahkan parameter $page untuk mendukung pagination via AJAX:
```
php$page = $this->request->getVar('page') ?? 1;
$artikel = $builder->paginate(10, 'default', $page);
```
2. Memodifikasi View admin_index.php

Menghapus render tabel statis dan menggantinya dengan container kosong yang diisi secara dinamis oleh JavaScript.

```html
<div id="article-container"></div>
<div id="pagination-container"></div>
```
3. Menambahkan Kode jQuery

Fungsi fetchData() memanggil endpoint admin dengan header X-Requested-With: XMLHttpRequest, lalu merender artikel dan pagination dari data JSON yang diterima.

Hasil


![1](gambar/1.png)
![1](gambar/2.png)
![1](gambar/3.png)