In ROAH network
====

If you are in ROAH24 or ROAH5 network you can ssh into the computer "Harode" (assuming the ip is set as static to 10.2.0.24) with the terminal command:

        ssh harode@10.2.0.24
or by using the alias

        harode

In ISR network
====

If you are in ISR network you can connect into Harode by using the command:
    
       ssh harode@10.0.21.147

Currently we are not being able to access harode from the ISR network when harode it is connected to ROAH network. So temporarily, if you want to access it through ISR network, please switch the Ethernet cable connected to harode to the one that connects to ISR. Once you do that you can access it using the command:
    
       ssh harode@10.0.29.134