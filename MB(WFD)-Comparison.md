# Results 
![Screenshot from 2024-08-01 15-26-26](https://github.com/user-attachments/assets/0cc14c9c-c262-4f9d-82a9-5ac5a0c97097)
## Note
* Conducted experiments with MB(WFD), FFD, and BFD against hard28 instances. These instances vary from 160 to 200 items.
* I tested MB(WFD) with binary search as this proved to be significantly faster than MB(WFD) starting from <ins>m</ins> and adding one each time. 
* After thorough experimentation, we concluded that MB(WFD) is not suitable for one-dimensional bin packing. FFD and BFD both outperform MB(WFD) in terms of deviation from the optimal solution and time taken. 
* These results are also supported by the experiments conducted on the Faulkner binpack and Schwerin_1 benchmark instances, where single-stage MB(WFD) with binary search performs worse than FFD and BFD.
* **Testing has been done with triplet files, and it has shown some promise. However, more experimentation is needed.**
* We have not yet considered one-dimensional bin packing with conflicts for the the MB(WFD) algorithm.

All data instances can be found at this link https://site.unibo.it/operations-research/en/research/bpplib-a-bin-packing-problem-library