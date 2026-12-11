
# Applied AI Solutions for Business and Technology

**Name: Raghavender Reddy Sripathi**<br>
**University: Southwest Baptist University**<br>
**Course: CIS 5523 - Applied AI Solutions for Business and Technology**<br>
**Portfolio: Applied AI for Business – Hands-On Projects**<br>

## Portfolio Overview

This portfolio contains seven projects covering different areas of machine learning and artificial intelligence. The purpose of this portfolio is to demonstrate the knowledge and practical skills I gained throughout the Applied AI Solutions for Business and Technology course.<br>

Each assignment gave me an opportunity to work with different datasets, experiment with machine learning algorithms, understand model behaviour, and evaluate prediction results. These projects helped me move beyond theoretical concepts and understand how artificial intelligence can be used to address practical business and technology challenges.<br>

## Reflection

At the beginning of this course, I had an understanding of basic machine learning concepts, but working through the assignments helped me understand the entire process of developing a machine learning solution. I learned that preparing the data, selecting an appropriate algorithm, and evaluating the predictions are equally important parts of the process.<br>

The Machine Learning Review project introduced me to the different stages of an end-to-end machine learning project. Using the California housing dataset, I explored data preparation, regression models, feature engineering, cross-validation, and hyperparameter selection. This project helped me understand how predictive models can be developed to estimate housing prices based on available information.<br>

One of the most valuable lessons I learned during the Classification project was that accuracy can sometimes give a misleading impression of model performance. The DummyClassifier achieved approximately 90.97% accuracy even though it did not correctly identify positive samples. The SGDClassifier produced better results, but its recall was approximately 65.12%. Examining precision, recall, F1-score, and the confusion matrix helped me understand the different types of mistakes a classification model can make.<br>

In the Support Vector Machines project, I worked with the wine dataset and compared linear and kernel-based classification models. I learned why feature scaling is necessary when input features have different measurement ranges. After experimenting with different values of C and gamma, the tuned SVM correctly classified 44 out of 45 test samples, achieving approximately 97.78% test accuracy. This experience helped me understand the importance of hyperparameter tuning and evaluating a model on unseen data.<br>

The Decision Trees project was particularly interesting because it demonstrated how combining multiple models can improve predictions. My initial Decision Tree achieved an accuracy of 85.95%. I then trained 1,000 smaller Decision Trees, which individually achieved an average accuracy of approximately 80.57%. When their predictions were combined through majority voting, the accuracy increased to 87.3%. This experiment helped me understand ensemble learning and how combining predictions can reduce the effect of individual model errors.<br>

During the Dimensionality Reduction project, I learned how datasets with hundreds of features can be simplified using techniques such as PCA and t-SNE. I compared several visualization methods, including PCA, LLE, MDS, and LDA. Although some techniques completed their calculations more quickly, t-SNE provided clearer visual separation of handwritten digit groups. I also learned that reducing dimensionality does not guarantee better accuracy or shorter training times for every algorithm.<br>

The Artificial Neural Networks project introduced me to developing neural networks with TensorFlow and Keras. I explored perceptrons, dense layers, activation functions, learning rates, and model training. I found early stopping useful because it helped prevent unnecessary training when validation performance stopped improving. The best saved model achieved a test accuracy of 97.81%. Using TensorBoard also helped me recognize differences between training and validation performance and understand the effects of overfitting.<br>

The Natural Language Processing project demonstrated how machine learning can be used to solve an everyday problem such as identifying unwanted SMS messages. I learned how to clean text, remove unnecessary characters, tokenize messages, and convert words into numerical features using Bag-of-Words. I also developed an interactive tool that allows users to enter a new SMS message and receive a prediction indicating whether the message is legitimate or spam.<br>

Overall, these assignments helped me become more comfortable working with machine learning models and understanding their results. I learned to investigate unexpected outcomes, compare different approaches, and make decisions based on model performance rather than assumptions.<br>

## Skills Developed

Through the practical assignments completed during this course, I developed the following technical and analytical skills:<br>

- Python programming and notebook development using Google Colab.<br>
- Data preparation, cleaning, transformation, and feature scaling.<br>
- Exploratory data analysis and graphical representation of datasets.<br>
- Regression analysis and predictive modelling.<br>
- Binary classification and identification of class imbalance.<br>
- Evaluation of models using confusion matrices, precision, recall, and F1-score.<br>
- Cross-validation and hyperparameter optimization.<br>
- Implementation of LinearSVC and kernel-based SVM classifiers.<br>
- Decision Tree development and visualization.<br>
- Ensemble learning through majority voting.<br>
- Dimensionality reduction and visualization of high-dimensional datasets.<br>
- Artificial neural network development using TensorFlow and Keras.<br>
- Monitoring training performance through TensorBoard.<br>
- Understanding overfitting, early stopping, and model generalization.<br>
- Text preprocessing, tokenization, and Bag-of-Words representation.<br>
- Developing an interactive SMS spam classification tool.<br>
- Debugging Python code and interpreting experimental results.<br>

## Application to Real-World Machine Learning Problems

Completing these projects helped me understand how machine learning can support businesses in making better decisions using available data. Different algorithms can be selected depending on the type of problem, the available information, and the expected outcome.<br>

For example, Decision Trees can help online businesses predict whether a customer is likely to purchase a product based on browsing activity and previous purchases. They can also be used in manufacturing to identify possible equipment failures using temperature, pressure, and vibration measurements.<br>

Support Vector Machines can be applied to customer review classification and handwritten digit recognition. Artificial Neural Networks can help businesses forecast customer demand, identify unusual financial transactions, and detect defective products. Natural Language Processing can support applications such as automated customer service, spam filtering, and language processing.<br>

Another important lesson from this course was understanding that a model should not be selected simply because it produces a high accuracy score. Training time, data quality, interpretability, and performance on unseen data should also be considered. This knowledge will help me approach future machine learning projects more carefully and select techniques that are appropriate for specific business requirements.<br>

These projects have improved my confidence in working with data and strengthened my ability to investigate technical problems. I believe the experience gained throughout this course will be valuable when working on future academic projects and professional assignments involving artificial intelligence.<br>

## AI Statement

During this course, I used Generative AI, particularly Gemini in Google Colab, whenever I needed additional support with programming or understanding machine learning concepts. In the Classification project, I used AI to generate code for a specific exercise and understand the differences between the evaluation metrics. While working with Support Vector Machines, Gemini helped me investigate an indexing error and understand the differences between Pandas and NumPy indexing. I also used it to understand Decision Tree hyperparameters, generate visualization code, and learn how majority voting combines predictions from multiple models. During the Dimensionality Reduction project, Gemini helped explain the differences between PCA and t-SNE and why certain calculations required more execution time. In the Artificial Neural Networks project, I used Gemini to troubleshoot TensorBoard issues and understand model training and validation results. For Natural Language Processing, I received explanations about text cleaning, dropout, activation functions, and classification metrics. I tested suggested code and referred to the notebook outputs when evaluating AI-generated explanations. This experience showed me how Generative AI can support learning, debugging, and problem-solving while also highlighting the importance of verifying the information it provides.<br>

## Projects Completed in This Course

### Project 1 Chapter 1: Machine Learning Review

Explored the stages of an end-to-end machine learning project using the California housing dataset. Worked with data preparation, regression models, feature transformation, cross-validation, and model optimization.<br>

### Project 2 Chapter 3: Classification

Developed handwritten digit classifiers using the MNIST dataset. Compared classifier performance and examined how class imbalance, confusion matrices, precision, recall, and F1-score influence the interpretation of classification results.<br>

### Project 3 Chapter 5: Support Vector Machines

Implemented linear and kernelized SVM classifiers using wine measurements. Applied feature scaling, optimized model hyperparameters, and compared predicted classes with actual test results.<br>

### Project 4 Chapter 6: Decision Trees

Trained Decision Tree classifiers using the moons dataset, selected suitable hyperparameters, and explored overfitting. Combined predictions from 1,000 individual Decision Trees through majority voting to improve classification accuracy.<br>

### Project 5 Chapter 8: Dimensionality Reduction

Investigated dimensionality reduction using PCA and compared visualization techniques such as t-SNE, LLE, MDS, and LDA. Examined differences in computational time, classification performance, and visual separation of handwritten digits.<br>

### Project 6 Chapter 10: Artificial Neural Networks

Developed neural networks using TensorFlow and Keras for handwritten digit recognition. Explored activation functions, learning rates, early stopping, model checkpoints, and TensorBoard visualization to understand and evaluate neural network performance.<br>

### Project 7 Chapter 16: Natural Language Processing

Created an SMS spam detection model using text preprocessing, tokenization, and Bag-of-Words representation with 2,000 features. Developed a neural network classifier and an interactive interface for testing new SMS messages.<br>

## Link to the Project Notebooks

The project files and Google Colab notebooks are available in the following Google Drive portfolio folder.<br>

[View All Completed Projects on Google Drive](https://drive.google.com/drive/folders/1Rf-6E-niagwVbnjPXG_hRXO9l0hcu0_l?usp=sharing)<br>

## Conclusion

This portfolio demonstrates the progress I made throughout the Applied AI Solutions for Business and Technology course. Working on seven different projects helped me understand the strengths and limitations of various machine learning techniques. I gained practical experience in developing models, solving programming problems, interpreting predictions, and evaluating results. Moving forward, I would like to continue developing my knowledge of artificial intelligence and apply these skills to practical projects that improve business processes and support informed decision-making.<br>
