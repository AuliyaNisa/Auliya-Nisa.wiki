Karakteristik data dalam konteks NumPy array adalah metadata struktural yang melekat pada objek array, yang mendefinisikan bagaimana data diorganisir dalam memori. Karakteristik utama adalah dimensi array, yang sangat menentukan bagaimana operasi matematika akan dilakukan.  

Contoh : 
1. Bentuk/dimensi array

Bentuk/dimensi merupakan atribut yang digunakan untuk mengembalikan tuple yang menunjukkan ukuran array di setiap dimensi.

Sintaks : `array_name.shape`

<pre>import numpy as np 
A = np.array([[1, 2, 3, 4],  
              [5, 6, 7, 8],  
              [9, 10, 11, 12]]) 
print("Shape:", A.shape)<pre>

***

2. Jumlah dimensi