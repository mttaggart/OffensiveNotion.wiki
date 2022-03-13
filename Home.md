
> _"Hey, you got your notetaking app in my C2!"_

> _"Hey, you got your C2 in my notetaking app!"_

# OffensiveNotion
Want to document your red team operation, but think it's lame your notetaking application can't aid in your post-exploitation efforts? Now your notetaking app _is_ your C2, with OffensiveNotion!

![on](https://user-images.githubusercontent.com/57866415/155601098-c21f84fa-80e9-40cc-8d52-49c84ebf5430.gif)

OffensiveNotion combines the capabilities of a post-exploitation agent with the power and comfort of the Notion notetaking application. The agent sends data to and receives commands from your Notion page. Your C2 traffic blends right in as the agent receives instructions and posts results via the Notion developer API. And when your blue team looks for evidence of shenanigans, none will be the wiser.
## Features

* 📡 A full-featured C2 platform built on the Notion notetaking app.
* 🚧 Easy setup: set up your Notion developer API account, drop the Agent to the target, run and enjoy!
* 🖥️ Cross-platform agent built in Rust that compiles for Linux and Windows with the same code base. Includes a Python setup/controller script to simplify the process.
* ☢️ A range of capabilities including port-scanning, privilege escalation, asynchronous command execution, file download, and shellcode injection, all controlled from the comfort of a Notion page!
* 📜 Document as you go! The agent identifies special syntax to run commands, so feel free to use the rest of the Notion page to document your operation.
* 🤝 Collaborative by design! Notion allows for multiple people to edit and view your notes. Your listener page can handle multiple agents and you can invite your red team friends to your page. Congratulations, that's a teamserver!
* 📱Mobile C2! Use the Notion application from your mobile device to issue commands to your agents from anywhere in the world.
* 🕵️‍♀️ Stealth! C2 comms ride over the Notion API natively. Your C2 traffic looks like someone is using Notion for its intended purpose.
---


## So What Can It Do?
With a little setup, you can...

* Receive an agent check in to your notion page:

![image](https://user-images.githubusercontent.com/57866415/155601245-074cf30f-cb59-49bd-b46a-edc6a9c6c49a.png)

* Run shell commands (parsed by the agent with special 🎯 syntax!):

![image](https://user-images.githubusercontent.com/57866415/155601401-b02bff64-e0ad-42cb-a496-5299dc6704d3.png)

* Stack up a bunch of commands to do initial check-in safety checks...

![image](https://user-images.githubusercontent.com/57866415/155603101-c8cb9442-544b-426c-b1d8-f845550dc2a6.png)

* ...and then execute them all by adding the 🎯 emoji:

![image](https://user-images.githubusercontent.com/57866415/155603134-be68fd07-3363-48c3-9f2f-b44db86e5851.png)

![image](https://user-images.githubusercontent.com/57866415/155603611-9ebed7e3-1150-4ac0-9fcf-05bd99aa58b3.png)

* Document your findings on the same page as you go:

![image](https://user-images.githubusercontent.com/57866415/155603788-0cc68495-b0e9-4aaa-be77-2a8a15e033d6.png)

* Portscan another host or subnet:

![image](https://user-images.githubusercontent.com/57866415/155856542-766917f5-6842-4810-a3eb-fa96364f80cd.png)

![image](https://user-images.githubusercontent.com/57866415/155859976-abd7d912-019e-4555-98f7-d02c854e6697.png)

* Elevate to the administrator context:

![image](https://user-images.githubusercontent.com/57866415/155604454-97bcec84-29e9-43a7-960d-5fb7eb66e615.png)

![image](https://user-images.githubusercontent.com/57866415/155604564-f2b12f26-b2c5-4317-845b-56fbb56cffed.png)


* Persist using one of many different methods:

![image](https://user-images.githubusercontent.com/57866415/155604711-177509fe-26a2-49e2-a3a5-63918569c9c7.png)

![image](https://user-images.githubusercontent.com/57866415/155604758-f362af96-5fe0-4425-88e3-b0170ce1e8c6.png)

Collaborate with your friends and red team colleagues:

![image](https://user-images.githubusercontent.com/57866415/158070014-41057f9f-33ec-4577-ae01-21b8bc889748.png)


Even interact with your agents on your mobile device!

![image](https://user-images.githubusercontent.com/57866415/158070028-4251f23f-9ea8-4d2b-bb1e-7a1daff69b68.png)

* And [much more!](https://github.com/mttaggart/OffensiveNotion/wiki/6.-Agent-Interaction)

---

## Getting Started
Please see the [Quickstart guide](https://github.com/mttaggart/OffensiveNotion/wiki/2.-Quickstart) for info on how to get going!