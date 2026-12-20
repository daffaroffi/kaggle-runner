# Taruh gambar uji untuk kernel `img3d-bench` di folder ini.

Satu gambar = satu objek, satu view (tiga perempat atau depan), latar polos,
minimal 1024 px sisi terpanjang. Format `.png`, `.jpg`, `.jpeg`, atau `.webp`.
Nama file dipakai sebagai nama folder hasil, jadi pakai nama pendek tanpa spasi
(`crate-01.png`, `character-02.png`).

Kalau file sudah ada di sini, unggah sebagai dataset Kaggle lewat
`jobs/current.txt` di repo ini:

```text
datasets create -p images --dir-mode zip
```

Untuk menambah/mengganti gambar setelah dataset ada:

```text
datasets version -p images -m "update ref images"
```

Dataset-nya `daffasventure/img3d-bench-ref` (`dataset-metadata.json` di folder
ini sudah mengaturnya), dan kernel `img3d-bench` sudah memasangnya sebagai
`dataset_sources`, jadi tidak perlu edit metadata kernel.
