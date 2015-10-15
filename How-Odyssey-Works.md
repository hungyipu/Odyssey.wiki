### How Odyssey work
Using a mapping of one CUDA thread to one pixel, the method of parallel computation done by CUDA can be illustrated
in the following figure. Because the total pixel size is usually larger than the total number of working CUDA threads, the images are compute Grid by Grid by using a *for-loop*. 
![test](http://www.asiaa.sinica.edu.tw/~hypu/work.png)