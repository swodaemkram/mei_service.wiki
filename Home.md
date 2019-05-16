### **# mei_service**

is a stand-alone alone service for the MEI validator

This will be a stand-alone service for the MEI validator that will take commands from a "connector" application. This service will be a microservice and will offer an API and will communicate through a "connector" the "connector" will be a translating application that will take the single API provided by the MEI service and broaden the scope of the API to allow access to various disparate architectures. For example a command line connector or a domain socket connector or a REST tcp/ip connector. This should give us unprecedented flexibility.

The service will provide the following

**# COMMANDS:** _**reset**_, _**verify**_, _**stack**_, _**info**_, _**cancel**_, _**status**_|-----**REPLYS** |_**busy** |_**stacking** |_**idling** |_**accepting** |_**returning** |_**escrowed** |_**drawing_in** |_**power_up** |_**processing** |_**stacked** |_**failure** |_**cassett_removed** |_**jamed** |_**full** |_**rejected** |_**cheated** |_**returned**

this service will be writen in ansi c to allow easy cross platform compilation. As an example ARM Linux. I will write a connector imediatly for VSafe. I will also write a command ine and a HTTP (REST) connector and any others as deemed necessary.
