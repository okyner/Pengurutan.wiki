`def bubble_sort(data):`
    `size = len(data)`
    `for i in range(size):`
        `for j in range(0, size - i - 1):`
            `if data[j] > data[j + 1]:`
                `data[j], data[j + 1] = data[j + 1], data[j]`

"""
Fungsi ini adalah algoritma pengurutan menggunakan metode bubble sort. 
Bubble sort bekerja dengan membandingkan setiap pasangan elemen secara berurutan 
dan menukar mereka jika mereka berada dalam urutan yang salah. Ini diulang sampai 
tidak ada lagi pertukaran yang diperlukan, yang menunjukkan bahwa data sudah terurut.
"""

`def write_file(filename, data):`
    `with open(filename, 'w') as f:`
        `for item in data:`
            `f.write("%s\n" % item)`

"""
Fungsi ini adalah untuk menulis data ke dalam sebuah file dengan nama tertentu. 
Fungsi write_file membuka file dengan mode menulis ('w'), lalu menuliskan setiap item 
dalam data ke dalam file tersebut, masing-masing dipisahkan dengan baris baru. 
Setelah selesai, file akan ditutup secara otomatis.
"""


`def read_file(filename):`
    `with open(filename, 'r') as f:`
        `return [int(line.strip()) for line in f.readlines()]`

"""
Fungsi ini adalah untuk membaca data dari sebuah file dengan nama tertentu. 
Fungsi read_file membuka file dengan mode membaca ('r'), lalu membaca setiap baris 
dari file tersebut dan mengubahnya menjadi bilangan bulat (integer). Kemudian, 
hasilnya dikembalikan dalam bentuk daftar (list) bilangan bulat.
"""

`def tampil_menu():`
    `print("Menu:")`
    `print("1. Input Angka")`
    `print("2. Tampil Hasil Pengurutan")`
    `print("3. Selesai")`

"""
Fungsi ini adalah untuk menampilkan menu ke layar. Fungsi tampil_menu mencetak 
pilihan-pilihan menu ke layar, seperti "Input Angka", "Tampil Hasil Pengurutan", 
dan "Selesai", sehingga pengguna dapat memilih opsi yang diinginkan.
"""


`while True:`
    `tampil_menu()`
    `pilihan = int(input("Masukkan pilihan [1/2/3]: "))`
    `if pilihan == 1:`
        `jumlah_angka = int(input("Masukkan jumlah angka yang akan diinput: "))`
        `data = []`
        `for i in range(jumlah_angka):`
            `data.append(int(input("Angka %d: " % (i + 1))))`
        `bubble_sort(data)`
        `write_file("data_angka.txt", data)`
    `elif pilihan == 2:`
        `data = read_file("data_angka.txt")`
        `print("Hasil pengurutan:")`
        `for i in range(len(data)):`
            `print("%d. %d" % (i + 1, data[i]))`
    `elif pilihan == 3:`
        `break`
    `else:`
        `print("Pilihan tidak valid, silakan coba lagi.")`