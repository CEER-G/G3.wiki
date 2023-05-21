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
## 2.5 Selection of means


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
