Tipe data adalah aturan yang mendefinisikan bagaimana bit dan byte yang membentuk sebuah array harus diinterpretasikan sebagai sebuah nilai (bilangan bulat, bilangan floating point, atau bilangan kompleks). Tetapi Karena NumPy didesain untuk komputasi berkinerja tinggi maka array-nya harus homogen, yang berarti semua elemen dalam satu array wajib memiliki tipe data yang sama.  

NumPy memiliki berbagai macam tipe data, yaitu : 
1. int (integer atau bilangan bulat) 

> integer bertanda yang memiliki presisi int8, int16, int32, int64  

> integer tak bertanda yang memiliki presisi uint8, uint16, uint32, uint64 

2. float (floating point atau bilangan pecahan) yang memiliki presisi float16, float32, float64, float128 

3. complex (bilangan kompleks) yang memiliki presisi complex64, complex128 

4. bool (boolean: true or false) yang berisi dua tipe yaitu benar atau salah 

4. string memiliki sifat panjang dan tetap 

5. unicode memiliki sifat panjang dan tetap 

6. object merupakan tipe data yang tidak memiliki presisi 

Ada beberapa sintaks yang berlaku, yaitu : 

1. Menentukan tipe data 

Untuk memastikan semua elemen array memiliki tipe yang sama.

Sintaks : `array_name.dtype`

<prep>
import numpy as np 
A = np.array([100, 200, 300], dtype=np.int16) 
</prep>

Bagian `dtype=np.int16` digunakan untuk menetapkan setiap elemen pada array A merupakan integer 16-bit. 

2. Mengecek tipe data

Untuk melihat jenis data yang disimpan di array. 

Sintaks : `np.array(data,dtype=np.type)`

<prep>
import numpy as np 
A = np.array([100, 200, 300], dtype=np.int16) 
print("Array A:", A) 
print("Tipe data A:", A.dtype)  
B = np.array([1.5, 2.5]) 
print("Tipe data B:", B.dtype) 
</prep>

Output : 
<prep>
Array A: [100 200 300]
Tipe data A: int16
Tipe data B: float64
</prep>
