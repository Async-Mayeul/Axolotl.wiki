# Welcome to the Axlotl C2 Wiki !

* C2 Structure
* Manage Listener
* Manage Stager Listener
* Agent
* Blockchain Backup
* AWS Front Door

# C2 Structure

![](https://github.com/Async-Mayeul/Axolotl/blob/axo-10-c2-amelioration/wiki/img/axo_schema.png)

Flux in direction of Axolotl C2 is filter by an AWS Lambda Function, then send to the C2 server.

When this AWS Lambda Function go down, attacker can make transaction on a Solana Wallet to communicate the IP address of the new AWS Lambda Function to the agent/implant.

**NOTE** : More information about the use of Solana in the Blockchain page.

Axolotl C2 console interface offers 3 main commands : 
* listener
* stager
* agent

When the operator want to create a listener to send task to the agent/implant, he enter in the listener interface with the command `listener`. Here, he can create a listener with `create <ip> <port> <name>`.

For sealthy operation, attacker can create stager, that deliver the final implant. The command `stager` enter in the stager interface. Here, the operator can create x64 shellcode for windows that will execute the command he want and create a stager listener that can deliver the final implant.

The agent interface is used to personalize the agent/implant, send tasks to the agent and retrieve tasks result.