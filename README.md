# Reflection
## Experiment 1.2
![Experiment 1.2](docs/img/experiment_1_2.png)
Explanation: \
Urutan output yang dicetak adalah:
1. Haikal's Computer: hey hey!
2. Haikal's Computer: howdy!
3. Haikal's Computer: done! 

Urutan ini terjadi karena eksekusi asynchronous pada Rust berjalan bertahap: ada bagian yang dijalankan langsung di thread utama, lalu ada bagian yang menunggu giliran dari executor.

```Rust
Haikal's Computer: hey hey!
```
Pesan ini muncul paling awal karena `spawner.spawn` hanya mendaftarkan future ke antrean. Kode di dalam blok `async` belum langsung dijalankan saat itu. Setelah itu, program tetap melanjutkan baris berikutnya dan mengeksekusi `println!("Haikal's Computer: hey hey");` secara sinkron di thread utama.

```Rust
Haikal's Computer: howdy!
```
Pesan ini muncul kedua karena setelah itu program memanggil `executor.run()`. Executor mengambil task yang sudah mengantri lalu mulai menjalankannya melalui `poll()` pada future tersebut. Pada pemanggilan `poll()` pertama, isi blok `async` baru mulai dieksekusi, sehingga pesan `Haikal's Computer: howdy!` tercetak.

```Rust
Haikal's Computer: done!
```
Pesan ini muncul terakhir karena baris `TimerFuture::new(Duration::new(2,0)).await;` membuat task berhenti sementara. Ekspresi `await` menghasilkan `Poll::Pending`, sehingga executor memberi kesempatan ke task lain sambil menunggu timer selesai di thread terpisah. Setelah 2 detik, waker mengirim sinyal agar executor memeriksa future itu lagi. Saat dipoll kembali, eksekusi dilanjutkan dari titik terakhir dan bagian akhir blok `async` mencetak `Haikal's Computer: done!`.

## Experiment 1.3
### Experiment 1.3.1
![Experiment 1.3_1](docs/img/experiment_1_3_1.png)
### Experiment 1.3.2
![Experiment 1.3_2](docs/img/experiment_1_3_2.png)
### Explanation:
Kedua gambar menjalankan tiga task (tiga kali `spawner.spawn`), sehingga `howdy!` dan `done!` tercetak masing-masing tiga kali. Perbedaan penting terletak pada apakah `spawner` dibuang (`drop`) sebelum `executor.run()` dipanggil.

- Gambar Pertama 1.3.1 (dengan `drop`): Baris `drop(spawner);` aktif dan dieksekusi sebelum `executor.run()`. Ini menutup sisi pengirim channel (sender). Setelah executor memproses ketiga task, pemanggilan `recv()` akan mendeteksi bahwa sender telah terputus, sehingga loop executor berhenti dan program selesai.

- Gambar Kedua 1.3.2 (tanpa `drop`): Baris `drop(spawner);` dikomentari. Karena masih ada referensi ke sender, `self.ready_queue.recv()` di `executor.run()` akan terus mem-block thread, menunggu pesan baru yang tidak akan datang. Akibatnya program menggantung (hang) meskipun semua task telah selesai.