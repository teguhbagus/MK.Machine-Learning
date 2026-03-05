**Dokumentasi Praktikum Machine Learning**

**Implementasi Dasar Computer Vision Menggunakan Webcam**


**1. Pendahuluan**

Pada praktikum ini dilakukan implementasi dasar **Computer Vision** menggunakan bahasa pemrograman Python. Computer Vision merupakan salah satu bidang dalam Machine Learning yang berfokus pada bagaimana komputer dapat memperoleh informasi dari gambar atau video.

Dalam praktikum ini digunakan library **OpenCV** untuk mengakses kamera dan menampilkan video secara real-time. Lingkungan pengembangan yang digunakan adalah **Anaconda Navigator** untuk mengelola environment Python serta **Jupyter Notebook** sebagai tempat menulis dan menjalankan kode program secara interaktif.

Tujuan dari praktikum ini adalah:

- Memahami konsep dasar Computer Vision.
- Menggunakan webcam sebagai sumber input gambar.
- Menjalankan program Python untuk menampilkan video secara real-time.
- Memahami struktur dasar program OpenCV.

**2. Persiapan Lingkungan Pengembangan**

**2.1 Instalasi Anaconda**

Langkah pertama adalah menginstall **Anaconda** yang berfungsi sebagai platform pengelolaan package dan environment Python. Anaconda menyediakan berbagai library yang umum digunakan dalam Data Science dan Machine Learning.

Setelah proses instalasi selesai, pengguna dapat membuka **Anaconda Navigator** melalui Start Menu untuk mengakses berbagai tools yang tersedia.




**2.2 Membuat Environment Baru**

Dalam praktikum ini dibuat sebuah environment baru agar library yang digunakan tidak bercampur dengan environment lain.

Langkah-langkahnya sebagai berikut:

1. Membuka **Anaconda Navigator**.
1. Memilih menu **Environments**.
1. Menekan tombol **Create**.
1. Memberikan nama environment: ENV\_tugasML
1. Tekan create

![](Aspose.Words.70cf32b1-999b-4405-ae55-9b3e360039ed.001.png)

Keuntungan menggunakan environment terpisah antara lain:

- Menghindari konflik antar library.
- Memudahkan pengelolaan dependensi proyek.
- Memungkinkan penggunaan versi library yang berbeda pada setiap proyek.



**2.3 Instalasi Library yang Dibutuhkan**

Beberapa library yang diperlukan dalam praktikum ini antara lain:

1. **OpenCV**\
   Digunakan untuk pengolahan citra dan video.

   ![](Aspose.Words.70cf32b1-999b-4405-ae55-9b3e360039ed.002.png)

1. **NumPy**\
   Digunakan untuk manipulasi array dan operasi numerik.

   ![](Aspose.Words.70cf32b1-999b-4405-ae55-9b3e360039ed.003.png)

1. **Matplotlib**\
   Digunakan untuk visualisasi data dan gambar.

   ![](Aspose.Words.70cf32b1-999b-4405-ae55-9b3e360039ed.004.png)

Library tersebut diinstall melalui menu **Environments** pada Anaconda Navigator dengan mencari nama library dan menekan tombol **Apply**.

**3.Menjalankan Jupyter Notebook**

Setelah semua library terinstall, langkah selanjutnya adalah menjalankan **Jupyter Notebook** melalui **Anaconda Navigator**.

Langkah-langkahnya:

1. Membuka menu **Home**.
1. Memilih environment: ENV\_TugasML
1. Menekan Tombol launch pada jupyter

![](Aspose.Words.70cf32b1-999b-4405-ae55-9b3e360039ed.005.png)


**4.Implementasi Program Computer Vision**

Setelah notebook berhasil dibuat, langkah berikutnya adalah menuliskan program Python untuk mengakses webcam.

Program yang digunakan adalah sebagai berikut:

import cv2

camera = cv2.VideoCapture(0)

while True:

`    `ret, frame = camera.read()

`    `cv2.imshow("Webcam", frame)

`    `if cv2.waitKey(1) & 0xFF == ord('q'):

`        `break

camera.release()

cv2.destroyAllWindows()

![](Aspose.Words.70cf32b1-999b-4405-ae55-9b3e360039ed.006.png)

**5. Penjelasan Kode Program**

Berikut adalah penjelasan setiap bagian dari kode program yang digunakan.

**Import Library**

import cv2

Kode ini digunakan untuk mengimpor library **OpenCV** ke dalam program Python. Library ini menyediakan berbagai fungsi yang digunakan untuk memproses gambar dan video.

**Membuka Kamera**

camera = cv2.VideoCapture(0)

Kode ini digunakan untuk mengakses webcam pada komputer.

Penjelasan:

- VideoCapture() adalah fungsi untuk membuka sumber video.
- Angka 0 menunjukkan kamera utama pada komputer.
- Jika menggunakan kamera eksternal biasanya menggunakan angka 1

**Looping Pengambilan Frame**

while True:

Perintah ini digunakan untuk membuat perulangan tanpa batas sehingga kamera dapat terus mengambil gambar secara real-time.

**Membaca Frame Kamera**

ret, frame = camera.read()

Kode ini digunakan untuk mengambil gambar dari kamera.

Penjelasan:

**ret**\
Menunjukkan apakah frame berhasil dibaca atau tidak.

**frame**\
Merupakan gambar yang diambil dari kamera dalam bentuk array.

**Menampilkan Video**

cv2.imshow("Webcam", frame)

Fungsi ini digunakan untuk menampilkan gambar yang diambil dari kamera.

Penjelasan:

- "Webcam" adalah nama window yang ditampilkan.
- frame adalah gambar yang akan ditampilkan.

**Menangani Tombol Keyboard**

if cv2.waitKey(1) & 0xFF == ord('q'):

Kode ini digunakan untuk membaca input keyboard.

Penjelasan:

waitKey(1)\
Menunggu input keyboard selama 1 milidetik.

ord('q')\
Mengubah huruf **q** menjadi kode ASCII.

Jika tombol **q** ditekan maka program akan berhenti.

**Menghentikan Program**

break

Perintah ini digunakan untuk keluar dari perulangan while.

**Menutup Kamera**

camera.release()

Fungsi ini digunakan untuk melepaskan atau menutup akses kamera setelah program selesai dijalankan.

**Menutup Semua Window**

cv2.destroyAllWindows()

Perintah ini digunakan untuk menutup semua jendela tampilan yang dibuat oleh OpenCV.


**6. Hasil Program**

Setelah program dijalankan, webcam pada komputer akan aktif dan menampilkan video secara real-time pada sebuah jendela bernama **Webcam**.

Program akan terus berjalan hingga pengguna menekan tombol **q** pada keyboard.

![](Aspose.Words.70cf32b1-999b-4405-ae55-9b3e360039ed.007.png)

**7. Kesimpulan**

Berdasarkan praktikum yang telah dilakukan dapat disimpulkan bahwa:

1. OpenCV dapat digunakan untuk mengakses dan memproses video dari webcam.
1. Penggunaan environment pada Anaconda memudahkan pengelolaan library.
1. Jupyter Notebook mempermudah proses penulisan dan pengujian kode secara interaktif.
1. Implementasi dasar Computer Vision dapat dilakukan dengan kode Python yang relatif sederhana.

Praktikum ini menjadi dasar untuk pengembangan sistem Computer Vision yang lebih kompleks seperti deteksi objek, pengenalan wajah, dan klasifikasi gambar.






