Below is an example of the ZPL sent to the nominated printer.

The sequence of events is this.

The order is assigned to the production line in Commander4j which exports all the required data to a CSV (dataset).

Autolab4j collects the dataset and loads it into memory.

When a modbus request to print a label is received the format of the label is loaded from the nominated label template file (specified in the CSV) and combined with the data in the dataset. The result it then sent to the labeller via a direct TCP/IP socket connection.

A good way of rendering ZPL to see what the label looks like is to use the [Labelary](https://labelary.com/viewer.html) website.

AutoLab4j can do this for you automatically.

## Example ZPL
````text
^XA
^LT0040
^XZ
^XA
^PW1200
^FO567,0107
^GB0,400,6
^FS
^FO17,0087
^GB0,53,6
^FS
^FO1180,0087
^GB0,53,6
^FS
^FO37,0107
^GB1127,0,6
^FS
^FO40,0002
^A0N,80,73
^CI27
^FH
^FDMy Company
^FS
^FO10835,0002
^A0N,80,73
^CI27
^FDL0
^FS
^FO1000,0065
^A0N,20,20
^CI27
^FDCommander4j 1.00
^FS
^FO620,0133
^A0N,33,33
^CI27
^FDCODIGO PRODUCTO
^FS
^FO620,0173
^A0N,67,67
^CI27
^FD00000001
^FS
^BY4,3.0
^FO53,130
^BUN,80,N,N,Y
^FD00000001
^FS
^FO53,0253
^A0N,33,33
^CI27
^FDCONTENT
^FS
^FO53,0293
^A0N,67,67
^CI27
^FD07613030436171
^FS
^FO620,0253
^A0N,33,33
^CI27
^FDCANTIDAD
^FS
^FO620,0293
^A0N,67,67
^CI27
^FD0084
^FS
^FO53,380
^A0N,33,33
^CI27
^FDNUMERO LOTE
^FS
^FO53,420
^A0N,67,67
^CI27
^FD411500000002
^FS
^FO620,380
^A0N,33,33
^CI27
^FDFECHA CADUCIDAD
^FS
^FO620,420
^A0N,67,67
^CI27
^FD04 2026
^FS
^FO17,0487
^GB0,53,6
^FS
^FO1180,0487
^GB0,53,6
^FS
^FO37,0507
^GB1127,0,6
^FS
^FO53,553
^A0N,33,33
^CI27
^FDDESCRIPCION
^FS
^FO053,593
^A0N,67,50
^CI27
^FH
^FDDemo Material 00000001
^FS
^FO53,680
^A0N,33,33
^CI27
^FDSSCC
^FS
^FO053,720
^A0N,100,107
^CI27
^FD384
^FS
^FO260,720
^A0N,100,107
^CI27
^FD13318
^FS
^FO567,720
^A0N,100,107
^CI27
^FD40000
^FS
^FO867,720
^A0N,100,107
^CI27
^FD14392
^FS
^FO17,833
^GB0,53,6
^FS
^FO1180,833
^GB0,53,6
^FS
^FO37,853
^GB1127,0,6
^FS
^BY3,3.0
^FO0107,889
^BCN,300,N,N,Y,N
^FR
^FD>;>8020761303043617110411500000002>817260430370084
^FS
^FO200,1197
^A0N,37,35
^CI27
^FR
^FD(02)07613030436171(10)411500000002(17)260400(37)0084
^FS
^BY6,2.0
^FO107,1260
^BCN,300,N,N,Y,N
^FR
^FD>;>800384133184000014392
^FS
^FO450,1569
^A0N,37,35
^CI27
^FR
^FD(00)384133184000014392
^FS
^FO17,1613
^GB0,53,6
^FS
^FO1180,1613
^GB0,53,6
^FS
^FO37,1633
^GB1127,0,6
^FS
^XZ
````

This ZPL when sent to the printer will resemble the image below.


![label](https://github.com/C4J/Commander4j-AutoLab/assets/20553038/d1b48dd7-32e0-49ba-b138-a4b261c5e1c5)

