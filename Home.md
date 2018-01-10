# About

Sensor Temperature Visualizer is python application for visualisation of dependencies between long term magnetic flux density (magnetic gradient data) and temperature.

![Sensor]( https://github.com/pavellu5/sensor-temp/blob/master/static/sensor.JPG)

Magnetic sensor provides following data:
* timestamp
* magnetic flux density
* magnetic gradient

When is SaveData POST request sent to python app/server (with data from sensor as parameters), app sends reguest to OpenWheatherMap to determine current temperature at sensor location. All data are then throught Google Sheets API saved to sheet.

User can use html interface of app with chart of measured data or send http GET request to receive all data in JSON format.

![App website screenshot.](https://github.com/pavellu5/sensor-temp/blob/master/static/screenshot.png)

# API
Application's API has two types of request:
* GetData - request return all data from table
* SaveData - load data from sensor, get current temperature and save all data to table

### GetData
To send http get request GetData use following addres:

`.../getdata`

You will receive all measured data in JSON format:

`
{

'time':['timestamp1','timestamp2',...],

'temp':['temperature1','temperature2',...],

'flux_density':['density1','density2',...],

'gradient'['gradient1','gradient2',...]

}
` 
### SaveData
To send http set request SaveData use following addres:

`.../save?time=value1&hz=value2&gzz=value3`

Data from sensor send as parameters:
* time ... timestamp value
* hz ... magnetic flux density value
* gzz ... magnetic gradient value