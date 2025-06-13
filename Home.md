# Welcome to the Axlotl C2 Wiki !

* C2 Structure
* Manage Listener
* Manage Stager Listener
* Agent
* Blockchain Backup

# C2 Structure

![](https://github.com/Async-Mayeul/Axolotl/blob/axo-10-c2-amelioration/wiki/img/axo_schema.png)

Traffic directed to Axolotl C2 is filtered by an AWS Lambda Function, then sent to the C2 server.

When this AWS Lambda Function goes down, the attacker can make a transaction on a Solana wallet to communicate the IP address of the new AWS Lambda Function to the agent/implant.

**NOTE**: More information about the use of Solana is available on the Blockchain page.

The Axolotl C2 console interface offers 3 main commands:
* listener
* stager
* agent

When the operator wants to create a listener to send tasks to the agent/implant, they enter the listener interface with the command `listener`. Here, they can create a listener with `create <ip> <port> <name>`.

For stealthy operations, the attacker can create a stager that delivers the final implant. The command `stager` enters the stager interface. Here, the operator can create x64 shellcode for Windows that will execute the desired command and create a stager listener that delivers the final implant.

The agent interface is used to customize the agent/implant, send tasks to the agent, and retrieve task results.

# Manage Listener

Listeners are responsible for waiting for inbound connections from agents/implants. To manage listeners, go to the listener menu with `listener`. In this menu, you can start a listener with the command `start <ip> <port> <name>`. When an agent registers with the listener using a POST request, you can then interact with it.

# Manage Stager Listener

During a red teaming mission, an agent/implant might be too large to deploy directly. In such cases, a stealthy payload is needed to download the second-stage payload (the agent). This payload is called a stager. A stager can be a simple shellcode embedded in a PowerShell command, C# program, or Nim program that bypasses common defense mechanisms and executes the shellcode to download the agent.

To download the agent, a stager listener must be launched, which is used solely to deliver the final payload.

Before launching the stager listener, the stager payload must be generated in the stager menu. Axolotl C2 provides shellcode only for x64 Windows machines. This shellcode can be formatted for embedding in Nim, C#, or Python programs, or it can be XOR-encrypted.

# Agent

Axolotl provides a Python agent in the `agent` directory. This agent can serve as a blueprint if you wish to create your own. This agent is not designed to bypass EDR/AV, as bypass techniques evolve frequently. The most important part to implement in your own agent is the communication method with the C2 and the algorithm used to retrieve the new C2 address via a Solana wallet.

# Blockchain Backup

Axolotl C2 uses the blockchain as a means to obfuscate the IP address of a new C2 server when the current one is taken down.

To do this, Axolotl uses Solana wallet transactions and Solana RPC. The IP address is split in two parts, each corresponding to a transaction. Each transaction contains two bytes of the IPv4 address. You need to create two Solana wallets: one wallet will be credited, and the other will receive the transaction. The agent needs the second wallet's address. When it can no longer communicate with the C2, it will check whether the wallet has received a new transaction and compute the new IP address.

The operator can use the backup script provided by Axolotl to generate, from an IP address, the amount needed to send to the second wallet so the agent can calculate the backup IP address.