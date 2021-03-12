Welcome to the LAB8 wiki!

---Adding additional dense layer does improve the accuracy of the model. Since the layer is deeply connected and receiving the input from the previous layer thus improving the results. 
---Normalization of the dataset does improve the accuracy. The values between column to column can vary and therefore great difference in scale of the numbers can occur and normalization prevents the huge deviation that could happen. 
 
a. Description about the ICP
- Creating a deep learning model using Keras for diabetes dataset and breast cancer dataset. 

b. Objective 
- The objective of the first question was to add additional dense layers to figure out how it changes the accuracy. For question 2 and 3 breast cancer dataset used used to determine the accuracy after normalizing the dataset values. 

c. Design/ implementation(include screenshots with explanations)
1. The required packages are loaded. The diabetes dataset is loaded and trained. 
![](https://github.com/irfancheemaa/LAB8/blob/main/screenshots/1.PNG)

2. Sequential model is created and the X_train and y_train is passed in. No additional dense layers are added. The model is compiled accuracy calculated. 
![](https://github.com/irfancheemaa/LAB8/blob/main/screenshots/2.PNG)

3. Additional dense layers are added and compared with the previous accuracy to determine if it changes. 
![](https://github.com/irfancheemaa/LAB8/blob/main/screenshots/3.1.PNG)

4/5. Looking at the keys after the model is fitted and plotted. 
![](https://github.com/irfancheemaa/LAB8/blob/main/screenshots/4.PNG)
![](https://github.com/irfancheemaa/LAB8/blob/main/screenshots/5.PNG)

Images for question 2 and 3

6. The dataset is loaded and categorial column is factorized. 
![](https://github.com/irfancheemaa/LAB8/blob/main/screenshots/6.PNG)

7. Checking for null values and plotting bar graph. 
![](https://github.com/irfancheemaa/LAB8/blob/main/screenshots/7.PNG)

8. Looking at a specific range of columns
![](https://github.com/irfancheemaa/LAB8/blob/main/screenshots/8.PNG)

9. Train the data. Sequential model is created and compiled. 
![](https://github.com/irfancheemaa/LAB8/blob/main/screenshots/9.PNG)

10. The data is scaled and trained. 
![](https://github.com/irfancheemaa/LAB8/blob/main/screenshots/10.PNG)

11. Sequential model is created and accuracy compared with non scaled dataset. 
![](https://github.com/irfancheemaa/LAB8/blob/main/screenshots/11.PNG)


d. Video link 

- https://umkc.hosted.panopto.com/Panopto/Pages/Viewer.aspx?id=2e9234f2-e631-42e4-8a40-ace9015389be

e. Conclusion 

-i. What you have learned from the 
--- Few things I took away from this ICP was how to create a sequential model and why sometimes additional dense layers can help improve the overall accuracy. Also, why normalizing the data can be key for some models to get the best results. 


-ii. What the challenge you have faced
--- Still bit confused on how layers work. I think I am having trouble understanding the how to properly input data into different models. 