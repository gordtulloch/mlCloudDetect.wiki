The mlCloudDetect.ini file supports the following parameters:

| Parameter | Default | Description |
|-----------|--------------------------------------------------------|---------------------------------------------------------------------|
| LATITUDE | 49.8954 | Latitude of observer |
| LONGITUDE | -97.1385 | Longitude of observer (negative if West) |
| ALLSKYCAM | INDI-ALLSKY | What kind of allskycam - choice are NONE,INDI-ALLSKY or something else (e.g. TJ) |
| ALLSKYCAMNO | 1 | Determines what camera to pull the latest image from in indi-allsky |
| ALLSKYFILE | /var/www/html/allsky/images/latest.jpg | What the latest file is called (in non-indi-allsky) |
| PENDING | 10 | How long you want to wait to transition between open and closed (in minutes) |
| TRAINFOLDER | /home/stellarmate/allskycam | Folder where training files are |
| CLEARMSG | Roof Open | Message to output when no clouds |
| CLOUDMSG | Roof Closed | Message to output when cloudy |
| CLOUDPENDINGMSG | Close Pending | Message to output when cloud detected but roof open |
| CLEARPENDINGMSG | Open Pending | Message to output when clear sky detected but roof closed |
| KERASMODEL | mlCloudDetect.keras | Model file to use (download from Teachable Machine) |
| KERASLABEL | labels.txt | Labels file for the model (download from Teachable Machine) |
| DAYTIME| -12 | Altitude that the sun has to be at to be full night |
| STATUSFILE | roofStatus.txt | File to output |
| ALLSKYSAMPLING |True | Whether to save occasional allsky camera frames|
| ALLSKYSAMPLEDIR | home/gtulloch/allskyimages | Where to save the sampled images |
| ALLSKYSAMPLERATE | 10 | How often to save images (every n frames) |