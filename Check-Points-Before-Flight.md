## DJI Assistant Setup
![](http://drive.google.com/uc?export=view&id=0B-0CTsFowMRVRzhVNG5saFB4eFE)
Add description here

## Publishing command pose via rqt
![](http://drive.google.com/uc?export=view&id=0B-0CTsFowMRVeTJNZ2JpWGViYlU)
Add description here

## MSF scale initialization via rqt_copter
![](http://drive.google.com/uc?export=view&id=0B-0CTsFowMRVNXdYN1JWaWprTTg)
Add description here. Note that rqt_copter is within our private repo and I will add a repo for auto-initialization of MSF.

## Cautions for using Virtual RC command
The manufacturer provides [guidelines](http://docs.ros.org/indigo/api/dji_sdk_lib/html/classDJI_1_1onboardSDK_1_1VirtualRC.html) for sending Virtual RC commands (i.e., VirtualRC:setControl) since it can cause serious malfunctions when it is improperly used. The figure below explains this.

![](http://drive.google.com/uc?export=view&id=0B-0CTsFowMRVQndfa2NMb3BpR3c)

