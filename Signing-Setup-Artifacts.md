## &lt;UNDER CONSTRUCTION&gt;

Signing all setup artifacts produced during WiX builds - such as MSI packages, bootstrapper EXEs, and cabinet files—is essential for ensuring authenticity, integrity, and trustworthiness of the installation process. 

A valid digital signature verifies that the setup files originated from a trusted publisher and have not been tampered with after being built. This protects end users from maliciously altered installers, prevents security warnings during installation, and ensures compliance with modern Windows security requirements such as SmartScreen and driver signing policies. In professional software distribution, signing is a critical final step that conveys both security and credibility.

Signing the setup artifacts is straightforward if authoring is a manual multistep process. It's enough just to insert extra steps for signing, and the problem is solved. However, if authoring is a part of the automated CI process (WiX, WixSharp, etc.) the things are a little more complicated.

WixSharp still allows for very manual end-to-end signing: 
1. Build CA assembly (VS C# project)
2. Sign CA assembly
3. Build MSI (VS WixSharp project)
4. Sign MSI file
5. 


<img width="1133" height="248" alt="image" src="https://github.com/user-attachments/assets/846d76cb-4906-46f4-a7c4-fcbe3d8b0610" />
