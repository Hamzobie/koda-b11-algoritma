# Algoritma
## Algoritma Memindahkan Teh dan Kopi dari Masing Masing Gelas ke Gelas Lain

1. Mulai
2. Siapkan 2 gelas satu berisi teh dan satu berisi kopi.
3. Siapkan 1 gelas kosong.
4. Tuangkan teh dari gelas pertama ke gelas kosong.
5. Tuangkan kopi dari gelas kedua ke gelas bekas teh.
6. Tuangkan teh dari gelas kosong ke gelas bekas kopi.
7. Selesai
---
## Algoritma menentukan bilangan ganjil atau genap
### Algoritma Deskriptif
1. Mulai
2. Tentukan bilangan yang akan diperiksa.
3. Hitung modulus bilangan tersebut dengan 2.
4. Jika hasil modulus adalah 0, maka bilangan tersebut adalah genap.
5. Jika bukan, maka bilangan tersebut adalah ganjil.
6. Selesai
### Algoritma Flowchart
```mermaid
flowchart LR
A@{shape: sm-circ, label : Start}
B@{shape: lean-r, label: X}
C@{shape: diamond, label: X%2==0}
D@{shape: lean-r, label:  genap}
E@{shape: lean-r, label:  ganjil}
F@{shape: framed-circle, label stop}

A--->B--->C
C-- yes -->D
C-- no -->E
D--->F
E--->F
```
### Algoritma Pseudocode
```
DECLARE bilangan : INTEGER
INPUT bilangan

IF bilangan MOD 2 = 0 THEN
    OUTPUT "Bilangan Genap"
ELSE
    OUTPUT "Bilangan Ganjil"
ENDIF

```
---
## Algoritma Menghitung luas dan keliling lingkaran
### Algoritma Deskriptif
1. Mulai
2. Masukkan jari-jari lingkaran.
3. Apabila jari-jari modulus 7 hasilnya 0, maka nilai phi di dalam rumus adalah 22/7 
4. Apabila tidak, maka nilai phi didalam rumus adalah 3,14 
4. Hitung luas lingkaran dengan rumus phi dikali jari-jari kuadrat.
5. Hitung keliling lingkaran dengan rumus 2 dikali phi dikali jari-jari.
6. Tampilkan hasil luas lingkaran
7. Tampilkan hasil keliling lingkaran
8. Selesai
### Algoritma Flowchart
```mermaid
flowchart TB
s@{shape: sm-circ, label: Start}
r@{shape: lean-r, label: r}
j@{shape: diamond, label: r % 7 == 0}
t@{shape: rectangle, label : phi = 22/7 }
f@{shape: rectangle, label: phi = 3.14}
hl@{shape: rectangle, label: luas = phi * r * r}
hk@{shape: rectangle, label: keliling = 2 * phi * r}
l@{shape: lean-r, label: luas}
k@{shape: lean-r, label: keliling}
st@{shape: framed-circle, label: Stop}

s--->r--->j
j-- yes -->t
j-- no -->f
t--->hl 
f--->hl
hl--->hk
hk--->l--->k--->st

```
### Algoritma Pseudocode
```
DECLARE r : INTEGER
DECLARE phi : REAL
DECLARE luas : REAL
DECLARE keliling : REAL
INPUT r

IF r MOD 7 = 0 THEN
    phi <- 22/7
ELSE
    phi <- 3.14
ENDIF

luas <- phi*r*r
keliling <- 2*phi*r

OUTPUT luas 
OUTPUT keliling
```