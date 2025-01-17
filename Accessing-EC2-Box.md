## This lab covers creating and accessing any AWS EC2 instance via ssh.

**Step 1:** In the Sandbox Environment Click "AWS" on the top right of the screen next to Details, Start Lab & End Lab. 

**Step 2:** In the AWS Console, search for "EC2" > Instances > Launch Instances. 

**Step 3:** Once configured, find the Details page back in the Sandbox Environment which is accessed through canvas. ![](https://github.com/tmansfield42/Tech-Journal/blob/main/details%20page.png)


Under details, click "Show" under the AWS tab. Download the .PEM file in the SSH key section.


**Step 4:** Once downloaded, open Powershell and type "ssh -i <filename>.pem ec2-user@<public-ip-address>". You can find the public IP address of your EC2 machine under the Instances tab in the AWS dashboard.