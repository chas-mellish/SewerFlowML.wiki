# 🧠 Step-by-Step: Customizing the LSTM Model
## 1️⃣ Understand Your Data
Assuming your CSV (sewer_flows.csv) looks like this:

csv
timestamp,flow_lps,rainfall_mm
2005-01-01 00:00:00,12.3,0.0
2005-01-01 00:05:00,13.1,0.0
...
flow_lps: sewer flow in liters per second
rainfall_mm: rainfall in millimeters
timestamp: datetime index

# 2️⃣ Preprocessing for LSTM
Update models/lstm_forecast.py with:

python
import pandas as pd
import numpy as np
from sklearn.preprocessing import MinMaxScaler
from tensorflow.keras.models import Sequential
from tensorflow.keras.layers import LSTM, Dense
import matplotlib.pyplot as plt

### Load data
df = pd.read_csv('data/sewer_flows.csv', parse_dates=['timestamp'], index_col='timestamp')
df = df.resample('5T').mean().interpolate()  # Ensure regular 5-min intervals

### Feature engineering
df['hour'] = df.index.hour
df['dayofweek'] = df.index.dayofweek
df['month'] = df.index.month

### Normalize
scaler = MinMaxScaler()
scaled = scaler.fit_transform(df[['flow_lps', 'rainfall_mm', 'hour', 'dayofweek', 'month']])

### Create sequences
def create_sequences(data, n_steps):
    X, y = [], []
    for i in range(n_steps, len(data)):
        X.append(data[i - n_steps:i])
        y.append(data[i, 0])  # Predict flow_lps
    return np.array(X), np.array(y)

n_steps = 48  # 4 hours of history
X, y = create_sequences(scaled, n_steps)

### Train/test split
split = int(0.8 * len(X))
X_train, X_test = X[:split], X[split:]
y_train, y_test = y[:split], y[split:]

### Build model
model = Sequential([
    LSTM(64, activation='relu', input_shape=(n_steps, X.shape[2])),
    Dense(1)
])
model.compile(optimizer='adam', loss='mse')
model.fit(X_train, y_train, epochs=10, batch_size=64, validation_data=(X_test, y_test))

### Predict and inverse scale
y_pred = model.predict(X_test)
y_pred_rescaled = scaler.inverse_transform(np.hstack([y_pred, np.zeros((len(y_pred), 4))]))[:, 0]
y_test_rescaled = scaler.inverse_transform(np.hstack([y_test.reshape(-1, 1), np.zeros((len(y_test), 4))]))[:, 0]

### Plot
plt.plot(y_test_rescaled[:500], label='Actual')
plt.plot(y_pred_rescaled[:500], label='Predicted')
plt.legend()
plt.title("Sewer Flow Forecast (LPS)")
plt.show()

# 3️⃣ Model Improvements (Optional)
* Add lagged rainfall features (e.g., rainfall over past 1h, 3h, 6h)
* Use seasonal decomposition (e.g., STL) to isolate trends
* Try Bidirectional LSTM or GRU for better temporal learning
Add anomaly detection using reconstruction error or z-scores

# 4️⃣ Next Steps
Would you like me to:

Add rainfall lag features automatically?

Export predictions to CSV or InfluxDB?

Package this into a REST API for RKLlama inference?