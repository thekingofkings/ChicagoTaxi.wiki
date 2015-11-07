#Chicago Taxi Trip Visualizations

##Data Format

The following information is available.

1. Payment type (Credit card / cash)
2. Trip time (second)
3. Fare (tips, tax, extras)
4. Meter on/off local time
5. Meter on/off Lag/Lng


##Data Process Flow

1. Extract important trip information. (meter on/off time/location, trip time)
2. Associate the Community Area information with each trip (meter on/off CA ID)
3. Push data into MongoDB


##Visualization task

1. Visualize each CA in the Google map
2. Visualize flow among CAs
3. Visualize flow by time stamp
4. Pickup/dropoff heatmap