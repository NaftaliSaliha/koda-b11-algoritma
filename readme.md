# Algoritma
## Deskriptif
### Cara Memindahkan Air di Dalam Gelas

1. Mulai
2. Siapkan gelas kosong
3. Tuangkan gelas yang berisi teh kedalam gelas kosong yang sudah disiapkan sebelumnya
4. Tuangkan gelas yang berisi kopi kedalam gelas kosong yang sebelumnya berisi teh
5. Tuangkan gelas yang berisi teh kedalam gelas kosong yang sebelumnya berisi kopi
6. Selesai

### Menentukan Bilangan Ganjil atau Genap

1. Mulai
2. Masukkan angka yang mau ditentukan
3. Hitung sisa hasil bagi angka yang dimasukkan dengan 2
4. Jika hasilnya sama dengan 0, maka tampilkan genap
6. Jika tidak, maka tampilkan ganjil
7. Selesai

### Menghitung Luar dan Keliling Lingkaran

1. Mulai
2. Masukkan angka jari-jari lingkaran
3. Hitung sisa hasil bagi jari-jari lingkaran dengan 7
4. Jika hasilnya sama dengan 0, maka gunakan 22/7 sebagai phi
5. Jika tidak, maka gunakan 3,14 sebagai phi
6. Untuk menghitung luas, phi dikalikan dengan jari-jari lingkaran yang dikuadratkan
7. Untuk menghitung keliling, phi dikalikan dengan 2 dan dikalikan dengan jari-jari lingkaran
8. Tampilkan hasil perhitungan luas lingkaran
9. Tampilkan hasil perhitungan keliling lingkaran
10. Selesai

## Flowchart
### Menentukan Bilangan Ganjil dan Genap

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

### Menghitung Luas dan Keliling Lingkaran

```mermaid

flowchart TD

start@{ shape: "sm-circ", label: "Start" }
r@{ shape: "lean-r", label: "r"}
process@{ shape: rect, label: "mod = r % 7"}
decision@{ shape: diamond, label: "mod == 0" }
phi1@{ shape: rect, label: "phi = 22/7"}
phi2@{ shape: rect, label: "phi = 3,14"}
luas@{ shape: rect, label: "luas = phi * r * r"}
keliling@{ shape: rect, label: "keliling = 2 * phi * r"}
oluas@{ shape: "lean-r", label: "luas"}
okeliling@{ shape: "lean-r", label: "keliling"}
stop@{ shape: framed-circle, label: "Stop" }

start --> r --> process --> decision
decision --> |ya| phi1 --> luas
decision --> |tidak| phi2 --> luas --> keliling --> oluas --> okeliling --> stop

```

## Pseudocode
### Menentukan Bilangan Ganjil dan Genap

```pseudo
DECLARE bilangan : INTEGER
DECLARE mod : INTEGER

INPUT bilangan

mod <- bilangan MOD 2

IF mod = 0 THEN
    OUTPUT "Genap"
ELSE
    OUTPUT "Ganjil"
ENDIF
```

### Menghitung Luas dan Keliling Lingkaran

```pseudo
DECLARE r : INTEGER
DECLARE mod : INTEGER
DECLARE phi : REAL
DECLARE luas : REAL
DECLARE keliling : REAL

INPUT r

mod <- r MOD 7

IF mod = 0 THEN
    phi <- 22/7
ELSE
    phi <- 3.14
ENDIF

luas <- phi * r * r
keliling <- 2 * phi * r

OUTPUT "Luas: ", luas
OUTPUT "Keliling: ", keliling
```