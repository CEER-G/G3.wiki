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
![image](https://github.com/CEER-G/G3/assets/131332266/732fc207-4ea9-43ec-b924-8417913452d8)

## 2.4 Sub Systems Identified
1. Storing Unit
2. Interfacing Unit
3. Sensing Unit
4. Dispensing Unit
# 2.5 Generated Concepts

##  Design concept1: Abhishek

<img src="https://github.com/CEER-G/G3/blob/main/Abhishek%20d.jpg" height=500px width=500px/>

##  Design2: Chandni
<img src="https://github.com/CEER-G/G3/blob/main/chde.jpg" height=500px width=500px/>

##  Design3: Swayam
<img src="https://github.com/719ABHI/sample/blob/main/swayamdesign.jpg" height=500px width=500px/>

## Design4: Sachin



## 2.6 Establishing Means- Morphological Chart
|Sno|Sub-Functions|Means 1|Means 2|Means 3|Means 4|
|---|-------------|-------|-------|-------|-------|
|1.|Sensing the coin|<img src="https://github.com/CEER-G/G3/blob/main/infrared.jpg" height=100px width=100px/>|<img src="https://github.com/CEER-G/G3/blob/main/proximity.jpg" height=100px width=100px/>|<img src="https://github.com/CEER-G/G3/blob/main/ultrasonic%20sensor.jpg" height=100px width=100px/>|<img src="https://github.com/CEER-G/G3/blob/main/photoelectric%20sensor.jpg" height=100px width=100px/>|
|   |               |Infrared Sensor|Proximity Sensor|Ultrasonic Sensor|Photoelectric Sensor
|2.|Pen movement|<img src="https://github.com/CEER-G/G3/blob/main/conveyoe%20belt.jpg" height=100px width=100px/>|<img src="https://github.com/CEER-G/G3/blob/main/roller%20belt.jpg" height=100px width=100px/>|<img src="https://github.com/CEER-G/G3/blob/main/pneumatic%20conveyor.jpg" height=100px width=100px/>|<img src="https://github.com/CEER-G/G3/blob/main/chute%20conveyor.jpg" height=100px width=100px/>|
|    |              |Conveyor Belt|Roller Belt|Pneumatic Conveyor|Chute Conveyor|
|3.|Dispenser|<img src="https://github.com/CEER-G/G3/blob/main/servo%20m.jpg" height=100px width=100px/>|<img src="https://github.com/CEER-G/G3/blob/main/dc.jpg" height=100px width =100px/>|<img src="https://github.com/CEER-G/G3/blob/main/stepper%20motor.jpg" height=100px width=100px/>|
|    |              |Servo|DC motor|Stepper motor|        |
|4.|Power Source|<img src="https://github.com/CEER-G/G3/blob/main/adaptor.jpg" height=100px width=100px/>|<img src="https://github.com/CEER-G/G3/blob/main/battery.jpg" height=100px width=100px/>|
|   |            |Adaptor |Battery|    |      |
|5.|Process Completion|<img src="https://github.com/CEER-G/G3/blob/main/lcd.jpg" height=100px width=100px/>|<img src="https://github.com/CEER-G/G3/blob/main/led.jpg" height=100px width=100px/>|<img src="https://rukminim1.flixcart.com/image/416/416/kzu6efk0/electronic-hobby-kit/e/j/z/buzzer-big-vgs-marketings-original-imagbrkqtgkg6ysb.jpeg" height=100px width=100px/>|<img src="https://github.com/CEER-G/G3/blob/main/Speaker.jpg" height=100px width=100px/>|
|     |       |LCD Display|LED Display|Buzzer|Speaker|
|6.|Storing the pens|<img src="https://github.com/CEER-G/G3/blob/main/acrylic.jpg" height=100px width=100px/>|<img src="https://github.com/CEER-G/G3/blob/main/foam.jpg" height=100px width=100px/>|
|     |       |Acrylic|Foam|      |     |

<html xmlns:v="urn:schemas-microsoft-com:vml"
xmlns:o="urn:schemas-microsoft-com:office:office"
xmlns:x="urn:schemas-microsoft-com:office:excel"
xmlns="http://www.w3.org/TR/REC-html40">

<head>

<meta name=ProgId content=Excel.Sheet>
<meta name=Generator content="Microsoft Excel 15">
<link id=Main-File rel=Main-File
href="file:///C:/Users/abhis/AppData/Local/Temp/msohtmlclip1/01/clip.htm">
<link rel=File-List
href="file:///C:/Users/abhis/AppData/Local/Temp/msohtmlclip1/01/clip_filelist.xml">
<!--table
	{mso-displayed-decimal-separator:"\.";
	mso-displayed-thousand-separator:"\,";}
@page
	{margin:.75in .7in .75in .7in;
	mso-header-margin:.3in;
	mso-footer-margin:.3in;}
tr
	{mso-height-source:auto;}
col
	{mso-width-source:auto;}
br
	{mso-data-placement:same-cell;}
td
	{padding-top:1px;
	padding-right:1px;
	padding-left:1px;
	mso-ignore:padding;
	color:black;
	font-size:10.0pt;
	font-weight:400;
	font-style:normal;
	text-decoration:none;
	font-family:Arial;
	mso-generic-font-family:auto;
	mso-font-charset:134;
	mso-number-format:General;
	text-align:general;
	vertical-align:bottom;
	border:none;
	mso-background-source:auto;
	mso-pattern:auto;
	mso-protection:locked visible;
	white-space:nowrap;
	mso-rotate:0;}
.xl63
	{color:black;
	font-size:12.0pt;}
.xl64
	{color:black;
	font-weight:700;
	text-align:center;
	border:.5pt solid black;
	background:white;
	mso-pattern:white none;}
.xl65
	{color:black;
	font-weight:700;
	border:.5pt solid black;
	background:#D9D2E9;
	mso-pattern:#D9D2E9 none;
	white-space:normal;}
.xl66
	{color:black;
	font-weight:700;
	border:.5pt solid black;
	background:#B6D7A8;
	mso-pattern:#B6D7A8 none;
	white-space:normal;}
.xl67
	{color:black;
	border:.5pt solid black;
	background:#D9D2E9;
	mso-pattern:#D9D2E9 none;}
.xl68
	{color:black;
	border:.5pt solid black;
	background:#D9EAD3;
	mso-pattern:#D9EAD3 none;}
.xl69
	{color:windowtext;
	border-top:.5pt solid black;
	border-right:none;
	border-bottom:.5pt solid black;
	border-left:none;}
.xl70
	{color:black;
	font-size:12.0pt;
	font-weight:700;
	text-align:center;
	border-top:.5pt solid black;
	border-right:none;
	border-bottom:.5pt solid black;
	border-left:.5pt solid black;
	background:#B6D7A8;
	mso-pattern:#B6D7A8 none;}
.xl71
	{color:windowtext;
	border-top:.5pt solid black;
	border-right:.5pt solid black;
	border-bottom:.5pt solid black;
	border-left:none;}
-->
</head>

<body link="#1155CC" vlink="#1155CC">



  |   |   |   |  
-- | -- | -- | -- | --
  | Activity 4 -   Selection of means for each concepts
Subfunctions | Concept   1 | Concept   2 | Concept   3 | Concept   4
Store   Multiple pens | Acrylic | Acrylic | Acrylic | Acrylic
Easily   Movable | Slope | Belt drive | Spring | Belt drive
Process   Complition | Oled display | LED | Buzzer | LCD display
Sensing the   coin | PIR sensor | Proximity | Ultrasonic | IR sensor
Source | Adaptor | Battery | Adaptor | Adaptor
Dispensing   the pen | Servo Motor | Steper Motor | DC Motor | Servo Motor



</body>

</html>


## 2.7 Pugh Chart
|Design Objectives|Weights|Abhishek|Chandni|Swayam|Sachin|
|-----------------|-------|--------|-------|------|------|
|Safety|9|Datum|-|+|++|
|Ease of use|6|Datum|+|+|++|
|Portability|5|Datum|+|-|++|
Use of standard parts|7|Datum|--|+|-|
|cost|5|Datum|+|+|+|
|Maintenance|8|Datum|+|+|++|
|Score(+)|    |   |24|35|61|
|Score(-)|   |   |-23|-5|-7|
|Total|40|0|1|30|54|

<html xmlns:v="urn:schemas-microsoft-com:vml"
xmlns:o="urn:schemas-microsoft-com:office:office"
xmlns:x="urn:schemas-microsoft-com:office:excel"
xmlns="http://www.w3.org/TR/REC-html40">

<head>

<meta name=ProgId content=Excel.Sheet>
<meta name=Generator content="Microsoft Excel 15">
<link id=Main-File rel=Main-File
href="file:///C:/Users/abhis/AppData/Local/Packages/oice_16_974fa576_32c1d314_353b/AC/Temp/msohtmlclip1/01/clip.htm">
<link rel=File-List
href="file:///C:/Users/abhis/AppData/Local/Packages/oice_16_974fa576_32c1d314_353b/AC/Temp/msohtmlclip1/01/clip_filelist.xml">

<!--table
	{mso-displayed-decimal-separator:"\.";
	mso-displayed-thousand-separator:"\,";}
@page
	{margin:.75in .7in .75in .7in;
	mso-header-margin:.3in;
	mso-footer-margin:.3in;}
.font5
	{color:black;
	font-size:12.0pt;
	font-weight:700;
	font-style:normal;
	text-decoration:none;
	font-family:"\0022Times New Roman\0022";
	mso-generic-font-family:auto;
	mso-font-charset:134;}
.font6
	{color:black;
	font-size:12.0pt;
	font-weight:700;
	font-style:italic;
	text-decoration:none;
	font-family:"\0022Times New Roman\0022";
	mso-generic-font-family:auto;
	mso-font-charset:134;}
tr
	{mso-height-source:auto;}
col
	{mso-width-source:auto;}
br
	{mso-data-placement:same-cell;}
td
	{padding-top:1px;
	padding-right:1px;
	padding-left:1px;
	mso-ignore:padding;
	color:black;
	font-size:10.0pt;
	font-weight:400;
	font-style:normal;
	text-decoration:none;
	font-family:Arial;
	mso-generic-font-family:auto;
	mso-font-charset:134;
	mso-number-format:General;
	text-align:general;
	vertical-align:bottom;
	border:none;
	mso-background-source:auto;
	mso-pattern:auto;
	mso-protection:locked visible;
	white-space:nowrap;
	mso-rotate:0;}
.xl65
	{font-size:12.0pt;
	font-weight:700;
	font-family:"\0022Times New Roman\0022";
	mso-generic-font-family:auto;
	mso-font-charset:134;
	text-align:center;
	border:.5pt solid black;
	white-space:normal;}
.xl66
	{font-size:12.0pt;
	font-weight:700;
	font-family:"\0022Times New Roman\0022";
	mso-generic-font-family:auto;
	mso-font-charset:134;
	text-align:left;
	border:.5pt solid black;
	white-space:normal;}
.xl67
	{color:black;
	text-align:left;
	vertical-align:top;
	border:.5pt solid black;
	white-space:normal;}
.xl68
	{font-size:12.0pt;
	font-weight:700;
	font-family:"\0022Times New Roman\0022";
	mso-generic-font-family:auto;
	mso-font-charset:134;
	text-align:center;
	vertical-align:middle;
	border-top:.5pt solid black;
	border-right:.5pt solid black;
	border-bottom:none;
	border-left:.5pt solid black;
	white-space:normal;}
.xl69
	{color:windowtext;
	border-top:none;
	border-right:.5pt solid black;
	border-bottom:none;
	border-left:.5pt solid black;}
.xl70
	{color:windowtext;
	border-top:none;
	border-right:.5pt solid black;
	border-bottom:.5pt solid black;
	border-left:.5pt solid black;}
.xl71
	{font-size:14.0pt;
	font-weight:700;
	text-align:center;
	background:#CCCCCC;
	mso-pattern:#CCCCCC none;}
-->

</head>

<body link="#1155CC" vlink="#1155CC">

<html xmlns:v="urn:schemas-microsoft-com:vml"
xmlns:o="urn:schemas-microsoft-com:office:office"
xmlns:x="urn:schemas-microsoft-com:office:excel"
xmlns="http://www.w3.org/TR/REC-html40">

<head>

<meta name=ProgId content=Excel.Sheet>
<meta name=Generator content="Microsoft Excel 15">
<link id=Main-File rel=Main-File
href="file:///C:/Users/abhis/AppData/Local/Packages/oice_16_974fa576_32c1d314_2196/AC/Temp/msohtmlclip1/01/clip.htm">
<link rel=File-List
href="file:///C:/Users/abhis/AppData/Local/Packages/oice_16_974fa576_32c1d314_2196/AC/Temp/msohtmlclip1/01/clip_filelist.xml">

<!--table
	{mso-displayed-decimal-separator:"\.";
	mso-displayed-thousand-separator:"\,";}
@page
	{margin:.75in .7in .75in .7in;
	mso-header-margin:.3in;
	mso-footer-margin:.3in;}
.font5
	{color:black;
	font-size:12.0pt;
	font-weight:700;
	font-style:normal;
	text-decoration:none;
	font-family:"\0022Times New Roman\0022";
	mso-generic-font-family:auto;
	mso-font-charset:134;}
.font6
	{color:black;
	font-size:12.0pt;
	font-weight:700;
	font-style:italic;
	text-decoration:none;
	font-family:"\0022Times New Roman\0022";
	mso-generic-font-family:auto;
	mso-font-charset:134;}
tr
	{mso-height-source:auto;}
col
	{mso-width-source:auto;}
br
	{mso-data-placement:same-cell;}
td
	{padding-top:1px;
	padding-right:1px;
	padding-left:1px;
	mso-ignore:padding;
	color:black;
	font-size:10.0pt;
	font-weight:400;
	font-style:normal;
	text-decoration:none;
	font-family:Arial;
	mso-generic-font-family:auto;
	mso-font-charset:134;
	mso-number-format:General;
	text-align:general;
	vertical-align:bottom;
	border:none;
	mso-background-source:auto;
	mso-pattern:auto;
	mso-protection:locked visible;
	white-space:nowrap;
	mso-rotate:0;}
.xl65
	{font-size:12.0pt;
	font-weight:700;
	font-family:"\0022Times New Roman\0022";
	mso-generic-font-family:auto;
	mso-font-charset:134;
	text-align:center;
	border:.5pt solid black;
	white-space:normal;}
.xl66
	{font-size:12.0pt;
	font-weight:700;
	font-family:"\0022Times New Roman\0022";
	mso-generic-font-family:auto;
	mso-font-charset:134;
	text-align:left;
	border:.5pt solid black;
	white-space:normal;}
.xl67
	{color:black;
	text-align:left;
	vertical-align:top;
	border:.5pt solid black;
	white-space:normal;}
.xl68
	{font-size:12.0pt;
	font-weight:700;
	font-family:"\0022Times New Roman\0022";
	mso-generic-font-family:auto;
	mso-font-charset:134;
	text-align:center;
	vertical-align:middle;
	border-top:.5pt solid black;
	border-right:.5pt solid black;
	border-bottom:none;
	border-left:.5pt solid black;
	white-space:normal;}
.xl69
	{color:windowtext;
	border-top:none;
	border-right:.5pt solid black;
	border-bottom:none;
	border-left:.5pt solid black;}
.xl70
	{color:windowtext;
	border-top:none;
	border-right:.5pt solid black;
	border-bottom:.5pt solid black;
	border-left:.5pt solid black;}
.xl71
	{font-size:14.0pt;
	font-weight:700;
	text-align:center;
	background:#CCCCCC;
	mso-pattern:#CCCCCC none;}
-->

</head>

<body link="#1155CC" vlink="#1155CC">



<html xmlns:v="urn:schemas-microsoft-com:vml"
xmlns:o="urn:schemas-microsoft-com:office:office"
xmlns:x="urn:schemas-microsoft-com:office:excel"
xmlns="http://www.w3.org/TR/REC-html40">

<head>

<meta name=ProgId content=Excel.Sheet>
<meta name=Generator content="Microsoft Excel 15">
<link id=Main-File rel=Main-File
href="file:///C:/Users/abhis/AppData/Local/Packages/oice_16_974fa576_32c1d314_2196/AC/Temp/msohtmlclip1/01/clip.htm">
<link rel=File-List
href="file:///C:/Users/abhis/AppData/Local/Packages/oice_16_974fa576_32c1d314_2196/AC/Temp/msohtmlclip1/01/clip_filelist.xml">

<!--table
	{mso-displayed-decimal-separator:"\.";
	mso-displayed-thousand-separator:"\,";}
@page
	{margin:.75in .7in .75in .7in;
	mso-header-margin:.3in;
	mso-footer-margin:.3in;}
.font5
	{color:black;
	font-size:12.0pt;
	font-weight:700;
	font-style:normal;
	text-decoration:none;
	font-family:"\0022Times New Roman\0022";
	mso-generic-font-family:auto;
	mso-font-charset:134;}
.font6
	{color:black;
	font-size:12.0pt;
	font-weight:700;
	font-style:italic;
	text-decoration:none;
	font-family:"\0022Times New Roman\0022";
	mso-generic-font-family:auto;
	mso-font-charset:134;}
tr
	{mso-height-source:auto;}
col
	{mso-width-source:auto;}
br
	{mso-data-placement:same-cell;}
td
	{padding-top:1px;
	padding-right:1px;
	padding-left:1px;
	mso-ignore:padding;
	color:black;
	font-size:10.0pt;
	font-weight:400;
	font-style:normal;
	text-decoration:none;
	font-family:Arial;
	mso-generic-font-family:auto;
	mso-font-charset:134;
	mso-number-format:General;
	text-align:general;
	vertical-align:bottom;
	border:none;
	mso-background-source:auto;
	mso-pattern:auto;
	mso-protection:locked visible;
	white-space:nowrap;
	mso-rotate:0;}
.xl65
	{font-size:12.0pt;
	font-weight:700;
	font-family:"\0022Times New Roman\0022";
	mso-generic-font-family:auto;
	mso-font-charset:134;
	text-align:center;
	border:.5pt solid black;
	white-space:normal;}
.xl66
	{font-size:12.0pt;
	font-weight:700;
	font-family:"\0022Times New Roman\0022";
	mso-generic-font-family:auto;
	mso-font-charset:134;
	text-align:left;
	border:.5pt solid black;
	white-space:normal;}
.xl67
	{color:black;
	text-align:left;
	vertical-align:top;
	border:.5pt solid black;
	white-space:normal;}
.xl68
	{font-size:12.0pt;
	font-weight:700;
	font-family:"\0022Times New Roman\0022";
	mso-generic-font-family:auto;
	mso-font-charset:134;
	text-align:center;
	vertical-align:middle;
	border-top:.5pt solid black;
	border-right:.5pt solid black;
	border-bottom:none;
	border-left:.5pt solid black;
	white-space:normal;}
.xl69
	{color:windowtext;
	border-top:none;
	border-right:.5pt solid black;
	border-bottom:none;
	border-left:.5pt solid black;}
.xl70
	{color:windowtext;
	border-top:none;
	border-right:.5pt solid black;
	border-bottom:.5pt solid black;
	border-left:.5pt solid black;}
.xl71
	{font-size:14.0pt;
	font-weight:700;
	text-align:center;
	background:#CCCCCC;
	mso-pattern:#CCCCCC none;}
-->

</head>

<body link="#1155CC" vlink="#1155CC">

## 2.8 Justification for the score given
|Design no|Objective|Score Allocated|Justification for the score|
|---------|---------|---------------|---------------------------|
|1|Safety|0|Datum|
|  |Ease of use|0|Datum|
|  |Portability|0|Datum|
|   |Use of standard parts|0|Datum|
|   |Cost|0|Datum|
|    |Maintenance|0|Datum|
|  |   |   |  |
|2| Safety|-9|Due to improper design|
|  |Ease of use|6|Wants more modification|
|  |Portability|5|Due to heavy weight|
|   |Use of standard parts|-7|Not aware of components|
|   |cost|5|Cost is fixed i.e.3500|
|    |Maintenance|8|Arrangement of components is good|
|  |   |   |   |
|3|Safety|9|Proper design|
|  |Ease of use|6|Light weighted components are used|
|   |Portability|-5|Some of the components are not portable|
|   |Use of standard parts|7|Aware of components|
|   |Cost|5|cost is fixed i.e.3500|
|   |Maintenance|8|Proper design|
|  |   |   |  |
|4|Safety|18|Proper design with proper concept|
|  |Ease of use|12|Modified and light weighted components|
|   |Portability|10|Light weighted components|
|   |Use of standard parts|-7|Aware about components|
|  |Cost|5|cost is fixed i.e. 3500|
|  |Maintenance|16|Proper design |
 


## 2.9 Subsystem List
|Sl.No|Subsystem List|
|-----|--------------|
|1|Storing Unit|
|2|Interface Unit|
|3|Sensing Unit|
|4|Dispensing Unit|

## 2.10 Interaction Details

<html xmlns:v="urn:schemas-microsoft-com:vml"
xmlns:o="urn:schemas-microsoft-com:office:office"
xmlns:x="urn:schemas-microsoft-com:office:excel"
xmlns="http://www.w3.org/TR/REC-html40">

<head>

<meta name=ProgId content=Excel.Sheet>
<meta name=Generator content="Microsoft Excel 15">
<link id=Main-File rel=Main-File
href="file:///C:/Users/abhis/AppData/Local/Packages/oice_16_974fa576_32c1d314_353b/AC/Temp/msohtmlclip1/01/clip.htm">
<link rel=File-List
href="file:///C:/Users/abhis/AppData/Local/Packages/oice_16_974fa576_32c1d314_353b/AC/Temp/msohtmlclip1/01/clip_filelist.xml">
<!--table
	{mso-displayed-decimal-separator:"\.";
	mso-displayed-thousand-separator:"\,";}
@page
	{margin:.75in .7in .75in .7in;
	mso-header-margin:.3in;
	mso-footer-margin:.3in;}
.font5
	{color:black;
	font-size:10.0pt;
	font-weight:400;
	font-style:normal;
	text-decoration:none;
	font-family:Arial;
	mso-generic-font-family:auto;
	mso-font-charset:134;}
.font6
	{color:black;
	font-size:10.0pt;
	font-weight:700;
	font-style:normal;
	text-decoration:none;
	font-family:Arial;
	mso-generic-font-family:auto;
	mso-font-charset:134;}
.font7
	{color:black;
	font-size:10.0pt;
	font-weight:700;
	font-style:normal;
	text-decoration:none;
	font-family:Arial, sans-serif;
	mso-font-charset:0;}
tr
	{mso-height-source:auto;}
col
	{mso-width-source:auto;}
br
	{mso-data-placement:same-cell;}
td
	{padding-top:1px;
	padding-right:1px;
	padding-left:1px;
	mso-ignore:padding;
	color:black;
	font-size:10.0pt;
	font-weight:400;
	font-style:normal;
	text-decoration:none;
	font-family:Arial;
	mso-generic-font-family:auto;
	mso-font-charset:134;
	mso-number-format:General;
	text-align:general;
	vertical-align:bottom;
	border:none;
	mso-background-source:auto;
	mso-pattern:auto;
	mso-protection:locked visible;
	white-space:nowrap;
	mso-rotate:0;}
.xl65
	{color:black;}
.xl66
	{color:red;
	font-size:11.0pt;
	font-weight:700;
	border:.5pt solid black;
	background:#EFEFEF;
	mso-pattern:#EFEFEF none;}
.xl67
	{color:black;
	font-weight:700;
	border:.5pt solid black;
	background:#EFEFEF;
	mso-pattern:#EFEFEF none;}
.xl68
	{color:black;
	border:.5pt solid black;
	background:#EFEFEF;
	mso-pattern:#EFEFEF none;}
.xl69
	{color:black;
	font-family:Arial, sans-serif;
	mso-font-charset:0;
	border:.5pt solid black;
	background:#EFEFEF;
	mso-pattern:#EFEFEF none;}
.xl70
	{color:black;
	font-weight:700;
	font-family:Arial, sans-serif;
	mso-font-charset:0;
	border:.5pt solid black;
	background:#EFEFEF;
	mso-pattern:#EFEFEF none;}
.xl71
	{color:windowtext;
	border-top:.5pt solid black;
	border-right:none;
	border-bottom:.5pt solid black;
	border-left:none;}
.xl72
	{color:windowtext;
	border-top:.5pt solid black;
	border-right:.5pt solid black;
	border-bottom:.5pt solid black;
	border-left:none;}
.xl73
	{color:black;
	font-size:12.0pt;
	font-weight:700;
	text-align:center;
	border-top:.5pt solid black;
	border-right:none;
	border-bottom:.5pt solid black;
	border-left:.5pt solid black;
	background:#FFE599;
	mso-pattern:#FFE599 none;}
-->
</head>

<body link="#1155CC" vlink="#1155CC">



Activity 3- 15 mins |   |   |   |  
-- | -- | -- | -- | --
Activity 3  :   Interaction Details
  |   |   |   |   |  
Storing Unit| Interface Unit | Sensing Unit | Dispensing Unit |   |  
Spatial |   | + |   |   |  
Data | + | + | + |   |  
Material | + | + | + |   |  
  |   |   |   |   |  
  |   |   |   |   |  
Interface Unit| Storing Unit | Interface Unit | Sensing Unit |   |  
Spatial |   |   | + |   |  
Data | + | + | + |   |  
Material | + | + | + |   |  
  |   |   |   |   |  
Sensing Unit | Storing Unit | Sensing Unit | Dispensing Unit |   |  
Spatial |   | + |   |   |  
Data | + | + | + |   |  
Material | + | + | + |   |  
  |   |   |   |   |  
Dispensing Unit | Storing Unit | Interface Unit | Sensing Unit |   |  
Spatial |   |   | + |   |  
Data | + | + | + |   |  
Material | + | + | + |   |  
  |   |   |   |   |  



</body>

</html>


