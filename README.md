# Sunspots Forecasting Model

Sunspots are temporary phenomena on the Sun's photosphere that appear as spots darker than the surrounding areas. They are regions of reduced surface temperature caused by concentrations of magnetic field flux that inhibit convection. Sunspots usually appear in pairs of opposite magnetic polarity. Their number varies according to the approximately 11-year solar cycle.

https://www.kaggle.com/datasets/robervalt/sunspots

We have been given monthly data from year 1749 January to 2017 August, this is a time series data with seasonal cycle and long dependencies. We will test ARIMA model and a Deep Learning based Model which will use Convolutional layer to capture patterns across the fixed window, LSTM layers to learn long sequence based trends (we used Bidirectional layers because they provided better performance overall), and then we will apply Multi-Headed Self Attention for better learning overall. We then used feed forward layers to process the data further. 
