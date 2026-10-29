**Hello all.**  There is a new Fairfield County specific meshcore channel #fairfield-county.  
This is the first channel that utilizes the Fairfield County specific region ct-ffc.  
The messages sent in this channel will only travel within Fairfield County by repeaters that have the new region added.  
Our goal is to have all repeaters in fairfield county to add this region setting.

**What is the purpose of doing this?**  
Because we don't want our packets traveling too far, as the purpose of this channel is for local communication.

**Why don't use private channel?**  
The purpose of Private channel is to encrypt the message, not limit how far the message can travel. People with no key will not be able to decrypt the message, but the message still be a burden to faraway repeaters, wasting resources, air time, battery power, etc. 

**Are we benefit anything doing this?**  
This is not gaining us (people in fairfield county) anything. Our repeaters still forward all the messages. our air traffic is still busy, this is not reducing any airtime in our region. However, doing this lower the burden of others. Repeaters outside of fairfield county will not have to forward our messages. It's kinda like waring a mask during COVID, it doesn't benefit the person waring the mask, but benefit the others.

**If you want to join the fun, please continue.**

**How to scope the message?**  
The best way for now, in the testing phase, I suggest only scope the message in #fairfield-county channel. to do this, as a user, go inside the #fairfield-county channel and make sure there is ct-ffc region under the channel name.

<img width="225" height="488" alt="IMG_3523" src="https://github.com/user-attachments/assets/52864b06-50f8-41a8-be3a-aefe760e40d8" />

If there is, like the photo above. you are good. All the message originate from you in this channel will be stopped to ct-ffc.

However, If there is no Region ct-ffc under the channel name. You will need to add it by click the three dot menu on the upper right corner and select "Set Region Scope"

<img width="225" height="488" alt="IMG_3524" src="https://github.com/user-attachments/assets/8c7f95d2-e36e-48c3-a318-1b20b08a609e" />

now add ct-ffc and make sure you have Region ct-ffc under the channel name. 
That is all you need as a user to set scope to your message.

----------------------

Now that we have users sending their messages using ct-ffc region scope. As a repeater owner, we need to set our repeaters to forward the scoped message.
 
Login to your repeater(s) and select "Manage Region" from the menu
 
<img width="225" height="488" alt="IMG_3526" src="https://github.com/user-attachments/assets/ff52b799-63fa-43c8-aada-d22413c3bf6d" />

Then click the three dot menu on the upper right corner and add region

<img width="225" height="488" alt="IMG_3527" src="https://github.com/user-attachments/assets/53405828-af9b-437b-9126-c204e2ac28c3" />

Now add ct-ffc and make sure it said flood allowed, and don't forget to save the settings by clicking the check mark on the upper right corner.
 
NOW your repeater(s) will repeat messages with ct-ffc scoped.
 
Again, Why are we doing this? because we do not want our packet travel too far. By doing this any repeaters that do not have ct-ffc programmed in will not repeat the scoped messages.
