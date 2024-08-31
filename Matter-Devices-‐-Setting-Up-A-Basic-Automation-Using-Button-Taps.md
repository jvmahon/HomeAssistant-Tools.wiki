# Using Automations with Matter Button Devices

Note that for the Inovelli VTM31, you can find a blueprint here: [Blueprint for Inovelli Matter Switch Devices](https://github.com/jvmahon/HomeAssistant-Tools/blob/main/inovelli_matter_switch_tap_sequences.yaml) that sets up all the options for a HomeAssistant automation and works with all 3 buttons in a single automation. If you're using that device, you should check out the blueprint as it makes setup of automations much easier. 


## Purpose
This page will step you through setting up a HomeAssistant automation that is triggered by a button tap event.

Example devices that support Matter button Events are the Tuo Smart Button and the Inovelli VTM31SN dimmer.

## Setting Up the trigger
### Set Up Clear Button Entity Names

Start by renaming the button event entities. To do that, look for an Events section on the device's web page. It looks like this:

![image](https://github.com/user-attachments/assets/da0b484d-de9d-4d46-9ac0-0c5e3a0e1dbc)

For each of the events, click on the event name, then the gear icon, to bring up the detail for that event entity. 
Then rename the "Entity ID" to something that is more recognizable. I find it useful to use a location_deviceName_buttonName format. I also like to use the HomeAssistant "Add label" feature to give the button a more recognizable label.

![image](https://github.com/user-attachments/assets/5d81ff28-b264-47fa-be1f-e8caf5e954d6)

## Set Up an Automation
Start by going to the "Automations" section, then click "Create Automation" and "Create New Automation"

### Set up your trigger ("When") section of the automation.
The first step is to add a trigger. To do that, click on the "Add Trigger" button:

![image](https://github.com/user-attachments/assets/71ccc50e-4019-4493-943b-83ac3337c4c7)

Then, in the dialog box that appears, select "Entity"

![image](https://github.com/user-attachments/assets/88027a2b-40c3-41c3-890c-d72bf22c1f7e)

Followed by "State"

![image](https://github.com/user-attachments/assets/4be39a14-a860-4616-ab71-2cbb625fa508)

Finally, complete the trigger by filling in the button Entity as shown below.

#### *CAUTION* - You *must* leave the Attribute, From, and To fields blank.  
You'll be tempted to  take a shortcut of selecting the "Event Type" attribute and a "To" value like "Pressed 2 times". Don't do it! This will cause the automation to be unreliable.
- The reason for this is that a HomeAssistant State Change trigger requires that the state *change*.
- If you leave the Attribute and "To" fields blank, a state change occurs based on the *time* of the event, so every button press is a state change.
- If you fill in the Attribute and "To" fields, a state change only occurs if the event's specific attribute values are not the same as the prior ones. So, for example, if you have a double-press event, followed by another double-press event hours later, only the first one is a "change" and causes a trigger, while the second double-press has the same EventType so it doesn't trigger.  Rarely, if ever, is that what you want!
- You'll detect which button event occurred using a later-evaluated "State Condition" test in the "Then Do" action block of the Automation.

![image](https://github.com/user-attachments/assets/7fde46b3-ac4f-4048-ad9a-bc6e85909c2a)

## Now Detect the Button Event
After the trigger occurs, you'll then need to evaluate what type of button event occurred and act on it. I find the easiest way do that is to use a "Choose" block which can set out the options.

### Add a "Choose" Block
In the "Then do" section of the automation, click "Add Action", then in the search box, enter "Choose" to select the "Choose" action

![image](https://github.com/user-attachments/assets/2dd41890-44ac-42ac-a290-3a6bf77cd61d)

### Add Choose Options
You then use "Add Option" to add a Choose "Option" for each button state that you want to act on. So, for example, if you want to act on single press, double press, and long press, you'll need 3 "option" sections in the choose.

![image](https://github.com/user-attachments/assets/0c69ed77-c745-4c3f-ac40-b01b18d05c08)

### Now Test for Button States
For each of the choose Options, you then set a "Condition" which evaluates the state of the event entity. As you did when setting up the trigger, click on "Add Condition", then "Entity", then "State" to add the State condition. But this time, you will fill in the Attribute and State fields. So, for example, for my first "Choose" option, I check if the button was pressed once. That setup looks like this:

![image](https://github.com/user-attachments/assets/1f8a9693-24e2-4b20-bf0f-6c7d1454d076)


### Add the actions
Finally, add your Actions for that button Event. For example, the action shown below will turn on a light when a single tap is detected. 

![image](https://github.com/user-attachments/assets/486fe119-dd36-4fad-9462-01355c2ee811)

Now repeat the steps of completing the "condition" and "Action" for the remaining options.
