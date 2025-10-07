# Lab3Web


Nama : Bagus Sanjaya

Nim : 312410505

Kelas : TI.24.A.5

## Pertanyaan

1. Buatlah form yang menampilkan dropdown menu dan listbox dengan multiple selection.

## jawaban

1. Buat file baru (nama_file).html seperti berikut

```
<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Bagus Sanjaya Project</title>
</head>
<body>
    <header>
        <h1> Membuat Form Dropdown dan Listbox</h1>
    </header>
</body>
</html>
```

![gambar](foto/1.png)

- Kemudian selanjutnya tambahkan kode untuk membuat tabel sederhana sert form yang menampilkan dropdown menu dan listbox dengan multiple selection seperti berikut:

```
<form action="proses.php" method="post">
    <fieldset>
        <legend>Data Pemilihan Matakuliah Mahasiswa</legend>
        <p>
            <label for="nama">Nama</label>
            <input type="text" id="nama" name="nama" required placeholder="Masukkan Nama">
        </p>
        <p>
            <label for="nim">NIM</label>
            <input type="number" id="nim" name="nim" required placeholder="Masukkan NIM">
        </p>
        <p>
            <label for="prodi">Pilih Prodi:</label>
            <select id="prodi" name="prodi">
                <option value="ti">Teknik Informatika</option>
                <option value="si">Sistem Informasi</option>
                <option value="rpl">Rekayasa Perangkat Lunak</option>
                <option value="ik">Ilmu Komputer</option>
            </select>
        </p>
        <p>
            <label for="minat">Matakuliah Pemilihan:</label><br>
            <select id="minat" name="minat[]" multiple size="4">
                <option value="web">Pemrograman Web</option>
                <option value="mobile">Pemrograman Mobile</option>
                <option value="si">Proyek Sistem Informasi</option>
                <option value="jaringan">Jaringan Komputer</option>
                <option value="database">Basis Data</option>
                <option value="data">Data Science</option>
                <option value="cyber">Cyber Security</option>
            </select>
        </p>
        <p>
            <input type="submit" value="Kirim">
        </p>
    </fieldset>
</form>
```

![gambar](foto/3.png)

![gambar](foto/3.png)

![gambar](foto/4.png)


- Tambahkan Style CSS agar tampilan lebih menarik:

```
<style>
form p > label {
    display: inline-block;
    width: 120px;
}
form input[type="submit"] {
    border: 1px solid #197a43;
    background-color: #197a43;
    color: #fff;
    padding: 5px 15px;
    font-weight: bold;
}
form select, textarea {
    border: 1px solid #197a43;
}
input::-webkit-outer-spin-button,
input::-webkit-inner-spin-button {
  -webkit-appearance: none;
  margin: 0;
}
input[type=number] {
  -moz-appearance: textfield;
}
</style>
```

![gambar](foto/5.png)
