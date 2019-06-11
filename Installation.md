## Prerequisites
Install Node if it is not already installed:
- [Node](https://nodejs.org/en/download/) - Any version, preferably the latest.

## Installation
1. Clone the repository of download as zip.
```console
git clone https://github.com/IanEscober/WasteMan-Client.git
```
2. From the root of the directory, create a `.env` file, copy the fields below and supply with your values. These values are based on your execution of [WasteMan](https://github.com/IanEscober/WasteMan).
```javascript
NODE_PATH=./src
REACT_APP_GOOGLE_MAPS_API_URL = 'Your Google Maps API URL' //e.g. https://maps.googleapis.com/maps/api/js?key=xdddddd
REACT_APP_GARBAGEBIN_HUB_URL = 'https://{host}:{port}/garbageBinHub'  //e.g. https://localhost:5000/garbageBinHub
REACT_APP_GARBAGEBIN_API_URL = 'https://{host}:{port}/api/garbagebin/' //e.g. https://localhost:5000/api/garbagebin/
REACT_APP_RESULT_API_URL = 'https://{host}:{port}/api/result/' //e.g. https://localhost:5000/api/result/
```
3. Still on the root, install the packages by running:
```console
npm install
```
4. Lastly, run the client by running:
```console
npm start
```
5. The client should be running on the localhost and on a specific port e.g. `https://localhost:3000/`