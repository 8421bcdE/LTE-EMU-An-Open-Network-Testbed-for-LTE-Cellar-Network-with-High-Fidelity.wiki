# LTE-EMU : An Open Network Testbed for LTE Cellar Network with High Fidelity
## INTRODUCTION
According to the Global mobile Suppliers Association(GSA), 480 LTE networks, commonly referred to as 4G,
launched in 157 countries by the end of 2015. LTE protocol itself has entered a mature stage. In this situation, transport layer and application layer evaluation and optimization over real LTE network have been hot issue to meet the advancing customers requirements for quality of service. Unfortunately, no convinced platform, which can reproduce the actual transmission characteristics of LTE network, is available. The lack of a common reference platform poses limitations on the demonstration and comparison of the effectiveness of the optimization results claimed by different research groups.

To bridge this gap, herein, we design and implement a high fidelity network testbed for LTE cellar network called **LTE-EMU**, which is able to reproduce the end-to-end transmission characteristics observed on real LTE network.

## DESIGN OF LTE-EMU
The testbed is a hybrid solution by combining methods of simulation and emulation. The wired link is simulated by NS-3 and the wireless last hop of the testbed is a private miniaturized LTE network emulated by a wide-band radio communication tester from [R&S](http://www.rohde-schwarz.com/) as the LTE-TDD Base Station Emulator(BSE).

## SCENARIOS OF LTE-EMU
Now LTE-EMU provides 5 typical scenarios including:
* Indoor
* Outdoor
* Walking
* Driving on Urban Road
* Driving on Highway

We collect the acutual end-to-end transmission characteristics of [ChinaUnicom](http://eng.chinaunicom.com/). Accordingly, for each typical real life scenes, there is a corresponding combination scheme of BSE parameters.
Based on the BSE parameters, the transmission characteristic similarities between real LTE network and LTE-EMU are no less than 0.85.

## OPEN ACCESS to LTE-EMU

LTE-EMU has been designed to be a referencable testbed to cooperate with other research groups to do wireless protocol and application evaluation and optimization. Open access to LTE-EMU requires several steps:

1. Commit the server and client application with IP address as input and expected results as output.[Commit](duhaipeng@xjtu.edu.cn)
2. We will run the test using the combinations of variables that represents the corresponding scenes of our LTE-Network and then report the outputs. 
3. Further more, give us the transmission characteristics collected on your local LTE network and we
will find the corresponding parameters and then carry out the experiments thus making the results more accordant with your actual situations. 
4. In addition, new way of evaluating testbed fidelity is also accepted.