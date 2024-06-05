## Introduction
<p align="justify">
The Shadow Duck is a hardware platform designed for performing keystroke injection attacks. Our goal with this platform is to provide a budget-friendly, educational, and ethical pen-testing tool that resembles a legitimate USB stick, avoiding unnecessary scrutiny. We aim to give newcomers to cybersecurity the opportunity to experiment with these tools and eventually apply their skills in legitimate, professional roles within the industry. 

The firmware for our platform is a fork of another RP2040-based BadUSB and is released under the MIT license. This means there are no restrictions on what firmware you can run on the hardware, as long as you are using it for learning and acting ethically. 
</p>

### How It Works 
<p align="justify">
Shadow Duck, powered by the RP2040 IC, is a sophisticated tool designed to perform keystroke injection attacks seamlessly. While it may appear as an ordinary USB flash drive or cable, the Shadow Duck conceals a powerful microcontroller programmed to mimic a USB keyboard. Once plugged into a target computer, it can quickly open a terminal and execute predefined commands, effectively hijacking the system within seconds. 
</p>

### What is a BadUSB? 
<p align="justify">
A BadUSB device like Shadow Duck exploits the inherent trust that computers have in USB peripherals, particularly keyboards. On the surface, it looks like any regular USB device, but internally, it is equipped with a microcontroller that can simulate human keyboard input. This trust is abused because computers assume that keystrokes are entered by humans who have legitimate access. The Shadow Duck takes advantage of this by sending keystrokes at incredibly high speeds, performing tasks that a human could, but much faster and often without detection. 
</p>

### Keystroke Injection Attack 
<p align="justify">
A keystroke injection attack involves sending a rapid sequence of keystrokes to the computer through a device like the Shadow Duck. The computer interprets these keystrokes as if they were typed by a user, allowing the device to execute commands and potentially compromise the system. These commands can range from installing malware to exfiltrating sensitive data, effectively allowing the attacker to perform any action that a human user could. 
</p>

### Limitations 
<p align="justify">
Despite its capabilities, the Shadow Duck is not omnipotent. It requires physical access to the target device, meaning an attacker must either physically insert the device into the target computer or trick someone else into doing so. Additionally, the target computer typically needs to be on and unlocked, as the device does not have the intelligence to bypass login screens or detect specific application states. 
</p>

### Legal Disclaimer 
<p align="justify">
This product is intended for educational and authorized use only. The information contained within this manual is provided for the purpose of understanding and using the "Shadow Duck" product in a safe and responsible manner. 

Important Notice: 

- Educational Use: The contents of this manual are designed to assist in the educational use of the "Shadow Duck" product. Any other use of this manual, including but not limited to commercial exploitation, is strictly prohibited without explicit authorization. 
- Authorized Use: Only individuals who have received proper authorization are permitted to use the "Shadow Duck" product. Unauthorized use of this product may violate local, state, federal, or international laws and regulations. 
- Limitation of Liability: Kobol Systems assumes no responsibility for any damages or losses resulting from the misuse or unauthorized use of the "Shadow Duck" product. Users are responsible for ensuring that their use of the product complies with all applicable laws and regulations. 
- Compliance with Laws: Users of the "Shadow Duck" product are required to adhere to all relevant legal and regulatory requirements. Any deviation from these requirements is solely at the user's risk. 
- No Warranties: Kobol Systems makes no warranties, either express or implied, regarding the accuracy or completeness of the information contained in this manual. The use of the "Shadow Duck" product is at the user's own risk. 

By using the "Shadow Duck" product, you agree to comply with the terms and conditions outlined in this legal disclaimer. If you have any questions or require further clarification, please contact Kobol Systems before proceeding. 
</p>