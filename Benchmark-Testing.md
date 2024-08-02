Below are charts showing the time taken to execute the different one-stage algorithms we have created on instances of varying sizes. Each one was created by generating sets of random numbers in length from 100 to 6500 in increments of 100, the capacity for the bins in all of these instances was 100 and the numbers generated were all between 1 and 100. They have all followed their expected time complexities and have lines of best fit according to this. Note that the time taken was recorded in microseconds.
The numbers were generated at this website [here](https://numbergenerator.org/randomnumbergenerator#!numbers=100&low=1&high=100&unique=false&csv=nl&oddeven=&oddqty=0&sorted=false&addfilters=)
## FFD, BFD, WFD and MFFD
All of these have a time complexity of O(n^2) and thus have a polynomial line of best fit of order 2.
![image](https://github.com/user-attachments/assets/6136a6d0-4d37-4ec7-b023-6b0e3ce023c7)
![image](https://github.com/user-attachments/assets/a3373b45-6be8-45a4-b9e7-047bed4e2e5b)
![image](https://github.com/user-attachments/assets/8651ca92-e5ff-4a69-8d3b-3c41e97c96f9)
![image](https://github.com/user-attachments/assets/4f1586db-b910-4b86-b02d-4352ae6df643)

## B2F and MF_2
Both of these can be seen to roughly follow the shape of a polynomial line of best fit of order 3.
![image](https://github.com/user-attachments/assets/4f9d207e-ae28-4cad-a820-66dd90a34967)
![image](https://github.com/user-attachments/assets/43422ad3-fbee-4e68-ad8d-5d84d29d0f0b)
