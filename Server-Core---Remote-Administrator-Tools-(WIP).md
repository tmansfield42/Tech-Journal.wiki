Lab Summary:
N/A (yet)
Process:
N/A (yet)


Steps for Deliverable 5:

Open the Group Policy Management Console (GPMC).

Create a new Group Policy Object (GPO) and link it to the Sales-Users group.

Edit the GPO and navigate to User Configuration -> Preferences -> Windows Settings -> Drive Maps.

Right-click on Drive Maps and select "New -> Mapped Drive."

Configure the following settings:
Action: Create
Location: Specify the network share path
Drive letter: S
Reconnect: Select if you want the drive to reconnect at logon

Apply the settings and close the Group Policy Management Editor.

Ensure the GPO is applied to the correct Organizational Unit (OU) containing the Sales-Users group.