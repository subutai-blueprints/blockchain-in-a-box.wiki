During installation of the blueprint, users will be prompted for application and environment configuration information. This document explains all the configuration parameters of the **Blockchain-in-a-Box** blueprint.

![Wizard Configuration Screen](images/biab_wizard.png)

ethereumPassword
----------------

This is the password for the primary account when running in private mode.

ethereumNetworkId
-----------------

This is the value of the Ethereum Network id.  It should only be filled in if "private" network is selected.  Since a private blockchain is not publicly available the network ID is not that important.  Avoid single-digit ones and "42" but pick a random 5 digit number.

ethereumNetwork
---------------

Can be either "rinkeby", "testnet" (Ropsten) or "private".  If private is selected, a network ID MUST be included (see above).

environmentName
---------------

The name of the environment created.

containerSize
-------------

Can be either LARGE or HUGE.

<!--
PARENT_PATH: /Guides
ORIGIN: github
-->
