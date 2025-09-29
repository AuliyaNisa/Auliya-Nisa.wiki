Karakteristik data dalam konteks NumPy array adalah metadata struktural yang melekat pada objek array, yang mendefinisikan bagaimana data diorganisir dalam memori. Karakteristik utama adalah dimensi array, yang sangat menentukan bagaimana operasi matematika akan dilakukan.  

Contoh dari karakteristik data adalah sebagai berikut: 
1. Bentuk/dimensi array

Bentuk/dimensi merupakan atribut yang digunakan untuk mengembalikan tuple yang menunjukkan ukuran array di setiap dimensi.

Sintaks : `array_name.shape`

<pre>
import numpy as np 
A = np.array([[1, 2, 3, 4],  
              [5, 6, 7, 8],  
              [9, 10, 11, 12]]) 
print("Shape:", A.shape)
</pre>

Output : 
<pre>
Shape: (3,4)
</pre>

2. Jumlah dimensi

Jumlah dimensi merupakan atribut yang mengembalikan integer yang menunjukkan berapa banyak sumbu array tersebut.

Sintaks : `array_name.ndim `

<pre>
import numpy as np 
A = np.array([[1, 2, 3, 4],  
              [5, 6, 7, 8],  
              [9, 10, 11, 12]]) 
print("Ndim:", A.ndim)    
</pre>

Output : 

<pre>
Ndim: 2
</pre>

3. Jumlah total elemen 

Jumlah total elemen merupakan atribut yang mengembalikan total elemen dalam array.

Sintaks : `array_name.size`

<pre>
import numpy as np 
A = np.array([[1, 2, 3, 4],  
              [5, 6, 7, 8],  
              [9, 10, 11, 12]]) 
print("Size:", A.size)
</pre>

Output: 

<pre>
Size: 12
</pre>