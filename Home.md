# About

Sensor Temperature Visualizer is python application for visualisation of dependencies between long term magnetic flux density (magnetic gradient data) and temperature.

![Sensor]( https://github.com/pavellu5/sensor-temp/blob/master/static/sensor.JPG)

Magnetic sensor provides following data:
* timestamp
* magnetic flux density
* magnetic gradient


# API
Application's API has two types of request:
* GetData - request return all data from table
* SaveData - load data from sensor, get current temperature and save all data to table