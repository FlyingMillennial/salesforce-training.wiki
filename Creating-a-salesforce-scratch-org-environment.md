If you have a SalesForce developer hub created, you can create and run a Scratch Org.  A Scratch Org is actually deployed to Salesforce and is linked to your developer hub.

Run the following command on the command line wherever you want to store the source code:

`sfdx force:project:create -n MyAwesomeProject`

Now you have a default salesforce project locally.

`SFDX: Create a Default Scratch Org...`

...you'll then enter a bunch of information to define the scratch org.  Then:

`SFDX: Open Default Org`

...which will run the code and open a browser window.

To view your scratch org and dev hub, use:

`sfdx org list`
