* Creating a New Device
  * Click on **Management** then **Devices**
  * In the top right click **Add**
  * Enter **Description** and **Hostname**
  * Set up SNMP as needed
  * Add notes if desired

* Adding Graphs
  * Click on **Management** then **Devices**
  * Select the device to which you'd like to add a graph
  * Select the desired **Associated Graph Template** then click **Add*
  * Click **Save**
  * At the top of the page click **Create Graphs for this Host**
  * Select the desired graph
  * Click **Create**
  * Choose colors and axis labels
  * Click **Create** again
  * Choose additional graphs if desired.

* Using SNMP
  * Check if SNMP is running on the target host - on linux use `snmpwalk -On -c public -v 2c localhost HOST-RESOURCES-MIB::hrSystemProcesses.0`
  * Go to **Templates | Data Templates**
  * Click on **Add** in the top right
  * Enter desired **Name**
  * Enter **|host_description|** then a description of the SNMP data being checked
  * Select **Get SNMP Data**
  * Select the desired **RRA**
  * Enter desired **Data Source Name**
  * Enter a valid **Maximum Value**
  * Enter the proper **Data Source Type** this can be queried using the snmpwalk command above or by checking https://www.mibdepot.com
  * Click **Create**
  * Enter the proper **OID** (again checking snmpwalk or the web if it's unknown)
  * Click **Save**