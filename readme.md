# Algoritma
## Cara Memindahkan Air di Dalam Gelas

1. Mulai
2. Siapkan gelas kosong
3. Tuangkan gelas yang berisi teh kedalam gelas kosong yang sudah disiapkan sebelumnya
4. Tuangkan gelas yang berisi kopi kedalam gelas kosong yang sebelumnya berisi teh
5. Tuangkan gelas yang berisi teh kedalam gelas kosong yang sebelumnya berisi kopi
6. Selesai

## Menentukan Bilangan Ganjil atau Genap

1. Mulai
2. Masukkan angka yang mau ditentukan
3. Bagi angka yang sudah dimasukkan dengan 2
4. Simpan hasil sisa pembagiannya
5. Jika hasil pembagiannya sama dengan 0, maka angka tersebut merupakan bilangan genap
6. Jika hasil pembagiannya tidak sama dengan 0, maka angka tersebut merupakan bilangan ganjil
7. Selesai

## Menghitung Luar dan Keliling Lingkaran

1. Mulai
2. Masukkan angka jari-jari lingkaran
3. Bagi jari-jari lingkaran dengan 7
4. Jika hasil pembagian jari-jari lingkaran dengan 7 sama dengan 0, maka gunakan 22/7 sebagai phi lingkaran
5. Jika hasil pembagian jari-jari lingkaran dengan 7 tidak sama dengan 0, maka gunakan 3,14 sebagai phi lingkaran
6. Angka phi lingkaran dikalikan dengan jari-jari lingkaran dua kali
7. Tampilkan hasil perkalian tersebut sebagai luas lingkaran
8. Angka phi lingkaran dikalikan dengan 2 dan dikalikan dengan jari-jari lingkaran
9. Tampilkan hasil perkalian tersebut sebagai keliling lingkaran
10. Selesai

---

### Flowchart Menentukan Bilangan Ganjil dan Genap

```mermaid

flowchart TD

start@{ shape: "sm-circ", label: "Start" }
bilangan@{ shape: "lean-r", label: "bilangan"}
process@{ shape: rect, label: "mod = bilangan % 2"}
decision@{ shape: diamond, label: "mod == 0" }
genap@{ shape: "lean-r", label: "genap"}
ganjil@{ shape: "lean-r", label: "ganjil"}
stop@{ shape: framed-circle, label: "Stop" }

start --> bilangan --> process --> decision
decision --> |ya| genap --> stop
decision --> |tidak| ganjil --> stop

```