# 🏏 IPL Score Prediction using Deep Learning

Cricket is not just a sport; it’s an emotion for millions of fans.  
One of the most exciting questions during an IPL match is:  
👉 *“How many runs will this team score?”*  

In this project, I used **Machine Learning and Deep Learning** to **predict the total runs** a batting team might score in an IPL innings based on live match situations.  

The goal is to demonstrate how **AI and sports analytics** can work together to deliver real-time insights, enhance fan experience, and even assist in strategic decision-making for teams.
## ⚙️ Tools & Libraries

The following tools were used in this project:
- **Python** 🐍 – Programming language
- **Pandas, NumPy** – Data preprocessing & manipulation
- **Scikit-learn** – Encoding, scaling, model evaluation
- **Keras (TensorFlow backend)** – Deep Learning model building
- **Matplotlib/Seaborn** – Data visualization
- **Ipywidgets** – Interactive prediction interface
## 📂 Dataset and Preprocessing

We used historical IPL match data (ball-by-ball and match summaries).  

**Steps followed:**
1. Encoding categorical features (teams, players, bowlers).
2. Scaling numerical features (overs, runs, wickets).
3. Splitting into training and testing sets.
4. Preparing target variable: **final total score**.
## 🎯 Training Features

The model takes the following **input features**:

- **bat_team** – The team currently batting.  
- **bowl_team** – The team currently bowling.  
- **batsman (striker)** – The batsman on strike.  
- **non-striker** – The batsman at the other end.  
- **bowler** – The bowler delivering the current over.  
- **overs** – Overs completed so far.  
- **wickets** – Total wickets fallen.  
- **runs_last_5** – Runs scored in the last 5 overs.  
- **wickets_last_5** – Wickets lost in the last 5 overs.  
- **striker index** – Encoded identity of the striker (numerical).  

🎯 **Target Variable**: **total runs** scored by the batting team.
## 🧠 Model Training

We trained a **Deep Neural Network** using Keras:  

- **Input layer** → Matches the 10 features.  
- **Hidden layers** → Dense layers with ReLU activation.  
- **Output layer** → Single neuron predicting total runs.  

The model was optimized with **Adam optimizer** and evaluated using **Mean Squared Error (MSE)**.

## 📊 Model Performance

The model was evaluated on the test dataset using:
- **RMSE (Root Mean Squared Error)**  
- **R² Score (Goodness of fit)**  
## 🕹️ Interactive Prediction

We created an **interactive widget interface** to simulate match conditions and get instant predictions.

👉 Example inputs:
- Batting Team: 
- Bowling Team: 
- Current Batsman:
- Bowler: 
- Wickets:  
- Overs: 
- Runs Last 5
- Wickets Last 5
- Striker Index  

✅ Predicted Total Runs: 
## 📌 Key Insights

- The model predictions are **close to real match totals**, showing the power of Deep Learning in sports analytics.  
- The most important features were:
  - Current overs and wickets.
  - Runs and wickets in the last 5 overs.
  - Batting team and bowler.  
- Adding **venue, toss decision, and pitch condition** could improve predictions further.
# 🏆 Conclusion

- Successfully built an IPL score predictor using **Deep Learning**.  
- Achieved realistic predictions on unseen match data.  
- Demonstrated how **AI can transform sports analytics** by providing real-time predictive insights.  

### 🚀 Future Work:
- Incorporate sequential modeling with **LSTMs/Transformers**.  
- Use more contextual match features like **venue, pitch reports, weather**.  
- Deploy as a **web app or mobile app** for fans and analysts.  


