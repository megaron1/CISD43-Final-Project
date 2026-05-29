CISD43 Final Project: California Housing Price Prediction

Using Data Analysis and Linear Regression Model

By Ranny Khano, Spring 2026

This project was completed for the CISD43 Big Data and Modeling Analysis course. The objective of this project was to analyze California housing data and identify the major factors that influence median home values. The dataset used for this project was obtained from the California Housing Dataset on Kaggle and contains demographic, geographic, and housing related information collected from California census blocks.
The project was completed using Jupyter Notebook, Pandas, NumPy, Matplotlib, Scikit-Learn, and MongoDB. Python was used for data cleaning, visualization, feature engineering, and predictive modeling, while MongoDB was used to house the information and directly access it in the Jupyter notebook
The dataset originally contained features such as longitude, latitude, total rooms, total bedrooms, population, median income, median house value, and ocean proximity. During the data cleaning and preprocessing stage, missing values were handled and several engineered features were created to normalize the data. These included:
•	rooms per household 
•	bedrooms per household 
•	bedroom ratio 
•	average household size	 	

Additionally, ocean proximity categories were converted into dummy variables to prepare the data for machine learning model consumption.

For exploration data analysis (EDA), scatter plots, bar charts, and correlation analysis were used to identify trends and relationships within the dataset. The visualizations showed that median income had the strongest positive relationship with home values, while inland homes generally had lower property values compared to homes located near the ocean.

For predictive modeling, a Linear Regression model was trained using housing and demographic features to estimate median house values. The dataset was divided into 90% training data and 10% testing data. The model was evaluated using Mean Absolute Error (MAE), Mean Squared Error (MSE), and Root Mean Squared Error (RMSE).

The model evaluation showed that the predictions were off by approximately $46,564 on average (MAE), while the RMSE showed prediction differences of approximately $63,003, indicating that some larger prediction errors existed within the dataset.

In conclusion, this project demonstrated how data cleaning, feature engineering, visualization, and machine learning techniques can be combined to analyze real-world housing data and predict home values. The analysis revealed that income level, ocean proximity, and housing density were among the most influential factors affecting California housing prices.
