# 2.1 Establishing Functions
<html xmlns:v="urn:schemas-microsoft-com:vml" xmlns:o="urn:schemas-microsoft-com:office:office" xmlns:x="urn:schemas-microsoft-com:office:excel" xmlns="http://www.w3.org/TR/REC-html40">
<head>

<meta name=Generator content="Microsoft Excel">
<!--[if !mso]>
v\:* {behavior:url(#default#VML);}
o\:* {behavior:url(#default#VML);}
x\:* {behavior:url(#default#VML);}
.shape {behavior:url(#default#VML);}
</style>
<![endif]-->

<!--.font0
	{color:#000000;
	font-size:10.0pt;
	font-family:Arial;
	font-weight:400;
	font-style:normal;
	text-decoration:none;}
.font1
	{color:#000000;
	font-size:10.0pt;
	font-family:Arial;
	font-weight:400;
	font-style:normal;
	text-decoration:none;}
.font2
	{color:#000000;
	font-size:10.0pt;
	font-family:Arial;
	font-weight:700;
	font-style:normal;
	text-decoration:none;}
br
	{mso-data-placement:same-cell;}
td
	{padding-top:1px;
	padding-left:1px;
	padding-right:1px;
	mso-ignore:padding;
	color:#000000;
	font-size:10.0pt;
	font-weight:400;
	font-style:normal;
	text-decoration:none;
	font-family:Arial;
	mso-generic-font-family:auto;
	mso-font-charset:134;
	mso-number-format:General;
	border:none;
	mso-background-source:auto;
	mso-pattern:auto;
	text-align:general;
	vertical-align:bottom;
	white-space:nowrap;
	mso-rotate:0;
	mso-protection:locked visible;}
.et2
	{color:#000000;
	font-weight:700;
	mso-generic-font-family:auto;
	mso-font-charset:134;
	border:.5pt solid #000000;
	background:#F4CCCC;
	mso-pattern:#F4CCCC none;
	text-align:center;
	white-space:normal;}
.et3
	{color:#000000;
	mso-generic-font-family:auto;
	mso-font-charset:134;
	border:.5pt solid #000000;
	background:#FFF2CC;
	mso-pattern:#FFF2CC none;}
.et4
	{mso-generic-font-family:auto;
	mso-font-charset:134;
	background:#FFF2CC;
	mso-pattern:#FFF2CC none;
	text-align:left;}
-->

</head>
<body>
<!--StartFragment-->


Functions from User Perspective | Functions from Designer perspective
-- | --
It should sense the coin | Senses the coin by IR sensor
It should dispense properly | Dispensing done by some mechanism
It should give indications | Indications on LED
It should store pens in a proper manner | Stores multiple pens in sequence
Can the machine be used for multiple time? | Machine can be used for a peroid of time
It should have some special features like ink refills | Want increase in budget
servicing should be good | Machine will be maintained
Design should be durable | Design will be portable


<!--EndFragment-->
</body>

</html>


## 2.2 Function Tree
![image](https://github.com/CEER-G/G3/assets/131332266/ed36704c-28c2-4959-9fe5-386b2a04ddcf)


## 2.3 Function Clustering
![image](https://user-images.githubusercontent.com/131332266/236850166-6eba8d30-897c-47ea-8978-12d1b0a681f3.png)
## 2.4 Sub Systems Identified
1. Storing Unit
2. Interfacing Unit
3. Sensing Unit
4. Dispensing Unit
## 2.5 Establishing Means- Morphological Chart
|Sno|Sub-Functions|Means 1|Means 2|Means 3|Means 4|
|---|-------------|-------|-------|-------|-------|
|1.|Sensing the coin|<img src="https://github.com/CEER-G/G3/blob/main/infrared.jpg" height=100px width=100px/>|<img src="https://github.com/CEER-G/G3/blob/main/proximity.jpg" height=100px width=100px/>|<img src="https://github.com/CEER-G/G3/blob/main/ultrasonic%20sensor.jpg" height=100px width=100px/>|<img src="https://github.com/CEER-G/G3/blob/main/photoelectric%20sensor.jpg" height=100px width=100px/>|
|   |               |Inrared Sensor|Proximity Sensor|Ultrasonic Sensor|Photoelectric Sensor
|2.|Pen movement|<img src="https://github.com/CEER-G/G3/blob/main/conveyoe%20belt.jpg" height=100px width=100px/>|<img src="https://github.com/CEER-G/G3/blob/main/roller%20belt.jpg" height=100px width=100px/>|<img src="https://github.com/CEER-G/G3/blob/main/pneumatic%20conveyor.jpg" height=100px width=100px/>|<img src="https://github.com/CEER-G/G3/blob/main/chute%20conveyor.jpg" height=100px width=100px/>|
|    |              |Conveyor Belt|Roller Belt|Pneumatic Conveyor|Chute Conveyor|
|3.|Dispenser|<img src="https://github.com/CEER-G/G3/blob/main/servo%20m.jpg" height=100px width=100px/>|<img src="https://github.com/CEER-G/G3/blob/main/dc.jpg" height=100px width =100px/>|<img src="https://github.com/CEER-G/G3/blob/main/stepper%20motor.jpg" height=100px width=100px/>|
|    |              |Servo|DC motor|Stepper motor|        |
|4.|Power Source|<img src="https://github.com/CEER-G/G3/blob/main/adaptor.jpg" height=100px width=100px/>|<img src="https://github.com/CEER-G/G3/blob/main/battery.jpg" height=100px width=100px/>|
|   |            |Adaptor |Battery|    |      |
|5.|Process Completion|<img src="https://github.com/CEER-G/G3/blob/main/lcd.jpg" height=100px width=100px/>|<img src="https://github.com/CEER-G/G3/blob/main/led.jpg" height=100px width=100px/>|<img srx="https://github.com/CEER-G/G3/blob/main/buzzer.jpg" height=100px width=100px/>|<img src="https://github.com/CEER-G/G3/blob/main/Speaker.jpg" height=100px width=100px/>|
|     |       |LCD Display|LED Display|Buzzer|Speaker|
|6.|Storing the pens|<img src="https://github.com/CEER-G/G3/blob/main/acrylic.jpg" height=100px width=100px/>|<img src="https://github.com/CEER-G/G3/blob/main/foam.jpg" height=100px width=100px/>|
|     |       |Acrylic|Foam|      |     |

## 2.6 Pugh Chart
|Design Objectives|Weights|Abhishek|Chandni|Swayam|Sachin|
|-----------------|-------|--------|-------|------|------|
|Safety|9|Datum|-|+|++|
|Ease of use|6|Datum|+|+|++|
|Portability|5|Datum|+|-|++|
Use of standard parts|7|Datum|--|+|-|
|cost|5|Datum|+|+|+|
|Score(+)|    |   |16|27|45|
|Score(-)|   |   |-23|-5|-7|
|Total|32|0|-7|22|38|

## 2.7 Subsystem List
|Sl.No|Subsystem List|
|-----|--------------|
|1|Storing Unit|
|2|Interface Unit|
|3|Sensing Unit|
|4|Dispensing Unit|

## 2.8 Interaction Details

