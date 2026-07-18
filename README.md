# Tugas 12: Android Studio - Repository Pattern & WorkManager

Aplikasi ini merupakan hasil penyempurnaan arsitektur Android dengan menerapkan **Repository Pattern** untuk abstraksi multi-source data (Room DB & REST API Network) serta penjadwalan tugas latar belakang (background task) yang terjamin menggunakan **WorkManager**.

---

## 👤 Identitas Lengkap
* **Nama:** Abinaya Azhar Probo Kusumo
* **NIM:** 452024611054
* **Program Studi:** Teknik Informatika (Kelas A, Angkatan 2024)
* **Afiliasi:** Universitas Darussalam Gontor (UNIDA Gontor)

---

## 📚 Keuntungan Menggunakan Repository Pattern
Repository Pattern bertindak sebagai sebuah lapisan abstraksi (*abstraction layer*) yang menengahi antara komponen UI Controller / ViewModel dengan berbagai macam sumber data (*data sources*), baik itu *Local Database* (seperti Room) maupun *Remote API* (seperti Retrofit). Ketika sebuah aplikasi memiliki lebih dari satu sumber data, pola ini memberikan keuntungan luar biasa dalam menjaga kebersihan arsitektur kode (*separation of concerns*). ViewModel tidak perlu tahu atau peduli dari mana data diambil atau bagaimana data tersebut di-cache, ia hanya meminta data secara langsung dari kelas Repositori.

Selain itu, Repository Pattern membuat kode menjadi lebih mudah untuk diuji (*testable*) melalui teknik *mocking*, meningkatkan reusability karena logika pengambilan data terpusat di satu tempat, serta mempermudah implementasi strategi *offline-first*. Jika suatu saat struktur database lokal diubah atau endpoint API eksternal bermigrasi, kita hanya perlu mengubah kode pada kelas Repositori tanpa merusak atau menyentuh komponen UI di ViewModel.

---

## 📸 Bukti Implementasi (Screenshots & Logs)

### 1. Jalannya Aplikasi & Hasil Caching Lokal
Aplikasi berhasil dijalankan tanpa *crash*, melakukan pemrosesan gambar blur menggunakan rangkaian *WorkRequest*, serta memicu fungsi `schedulePeriodicSyncData()` secara otomatis saat siklus hidup *Activity* dimulai.

<img width="400" height="911" alt="WhatsApp Video 2026-07-19 at 00 25 26" src="https://github.com/user-attachments/assets/7b9cd958-3513-43d7-b914-8f0c1170be9d" />


### 2. Logcat Capture (Worker Berhasil Dieksekusi)
Berikut adalah salinan bukti dari tab **Logcat** Android Studio yang membuktikan bahwa objek `SyncDataWorker` berhasil dipanggil, dieksekusi oleh sistem, dan sukses mengembalikan status `Result.success()`:

```text
2026-07-19 00:05:12.412 5122-5190/com.example.background D/SyncDataWorker: WorkManager: Proses sinkronisasi data cache dimulai...
2026-07-19 00:05:14.890 5122-5190/com.example.background D/SyncDataWorker: WorkManager: Sinkronisasi BERHASIL!
2026-07-19 00:05:14.893 5122-5122/com.example.background I/WM-WorkerWrapper: Worker result SUCCESS for WorkSpec {id=a7bfa767-ef12-4f38-bc02-39c2cf98451b, name=com.example.background.workers.SyncDataWorker}
