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
---
## Algoritma Menghitung luas dan keliling lingkaran
### Algoritma Deskriptif
1. Mulai
2. Masukkan jari-jari lingkaran.
3. Apabila jari-jari modulus 7 hasilnya 0, maka nilai phi adalah 22/7 didalam rumus
4. Apabila tidak, maka nilai phi adalah 3,14 didalam rumus
4. Hitung luas lingkaran dengan rumus phi dikali jari-jari kuadrat.
6. Tampilkan hasil luas lingkaran
5. Hitung keliling lingkaran dengan rumus 2 dikali phi dikali jari-jari.
7. Tampilkan hasil keliling lingkaran
8. Selesai
### Algoritma Flowchart
