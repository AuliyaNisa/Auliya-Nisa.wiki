Dalam penggunaan NumPy terdapat berbagai teknik yang disediakan untuk membuat objek array yang efisien, baik dengan mengonversi struktur data Python yang sudah ada atau dengan menginisialisasi array baru yang terstruktur dengan nilai awal yang spesifik (nol, satu, atau urutan angka). 

Ada beberapa teknik pembuatan array yang bisa dicoba dalam python, yaitu : 

1. Dari list python 

Sintaks : `np.array(list)`

<pre>
import numpy as np 
list_data = [10, 20, 30, 40] 
vector = np.array(list_data) 
list_bersarang = [[1.5, 2.5], [3.5, 4.5]] 
matrix = np.array(list_bersarang) 
print("Array Vektor:\n", vector) 
print("\nArray Matriks:\n", matrix) 
</pre>

Output : 

<pre>
Array Vektor:
 [10 20 30 40]

Array Matriks:
 [[1.5 2.5]
 [3.5 4.5]]
</pre>

2. Array dengan nilai konstan 

Sintaks : 
* `np.zeros(shape)`

> Membuat array dengan nilai 0 semua

<pre>
import numpy as np 
nol_array = np.zeros((4, 3)) 
print("Array Penuh Nol (4x3):\n", nol_array)
</pre>

Output : 

<pre>
Array Penuh Nol (4x3):
 [[0. 0. 0.]
 [0. 0. 0.]
 [0. 0. 0.]
 [0. 0. 0.]]
</pre>

* `np.ones(shape)`

> Membuat array dengan nilai 1 semua

<pre>
import numpy as np 
satu_array = np.ones(5, dtype=np.int32) 
print("\nArray Penuh Satu (int32):", satu_array) 
</pre>

Output : 
<pre>
Array Penuh Satu (int32): [1 1 1 1 1]
</pre>

* `np.empty(shape, dtype=float)`

> Akan membentuk array kosong yang akan diisi dengan angka acak yang tidak bisa diprediksi (sisa data dari memori)

<pre>
import numpy as np 
kosong_array = np.empty((2, 2)) 
print("\nArray Kosong (Nilai Acak):\n", kosong_array) 
</pre>

Output : 
<pre>
Array Kosong (Nilai Acak):
 [[1.5 2.5]
 [3.5 4.5]]
</pre>

3. Urutan berpola 

Sintaks : `np.arange(start, stop, step)`

Digunakan untuk membuat array dengan deret angka berurutan secara otomatis, tanpa harus mengetik satu per satu

> Tanpa ada jarak

<pre>
#array satu dimensi dengan nilai berurutan dari 0 sampai 9
import numpy as np 
array_range_1 = np.arange(10) 
print("Array Arange (0-9):", array_range_1) 
</pre>

Output : 
<pre>
Array Arange (0-9): [0 1 2 3 4 5 6 7 8 9]
</pre>

> Menggunakan jarak

<pre>
#array satu dimensi di mana dimulai dari 5 dan berhenti sebelum 20 dengan jarak 3
import numpy as np 
array_range_2 = np.arange(5, 20, 3) 
print("\nArray Arange (5 hingga <20, langkah 3):", array_range_2)
</pre>

Output : 
<pre>
Array Arange (5 hingga <20, langkah 3): [ 5  8 11 14 17]
</pre>

4. Urutan berjarak sama 

Sintaks : `np.linspace(start, stop, num)`

Digunakan untuk membuat deretan angka yang dibagi rata dari nilai awal (start) sampai nilai akhir (stop) dengan jumlah elemen tertentu (num). Berbeda dengan `np.arange()` yang berdasarkan jarak langkah (step), `np.linspace()` berdasarkan jumlah elemen yang diinginkan.

<pre>
import numpy as np 
array_linspace = np.linspace(0, 10, num=7) 
print("Array Linspace (7 titik antara 0 dan 10):", array_linspace) 
</pre>

Output : 
<pre>
Array Linspace (7 titik antara 0 dan 10): [ 0.          1.66666667  3.33333333  5.          6.66666667  8.33333333
 10.        ]
</pre> 

5. Matriks khusus

Sintaks : 

* `np.diag(v)`

> Digunakan untuk membuat atau mengambil elemen diagonal dari sebuah array

<pre>
import numpy as np 
diagonal_values = [10, 20, 30, 40] 
matriks_diagonal = np.diag(diagonal_values) 
print("\nMatriks Diagonal:\n", matriks_diagonal) 
</pre>

Output : 
<pre>
Matriks Diagonal:
 [[10  0  0  0]
 [ 0 20  0  0]
 [ 0  0 30  0]
 [ 0  0  0 40]]
</pre>

* np.identity(n)

> Digunakan untuk membuat matriks identitas berukuran n × n

<pre>
import numpy as np 
matriks_identitas = np.identity(3) 
print("Matriks Identitas 3x3:\n", matriks_identitas) 
</pre>

Output : 
<pre>
Matriks Identitas 3x3:
 [[1. 0. 0.]
 [0. 1. 0.]
 [0. 0. 1.]]
</pre>

