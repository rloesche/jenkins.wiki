# Automate Jenkins Installation on Windows

## Plan
Install Jenkins master and agents from scratch without manual intervention on your local machine. 

## Install Master
1. Download Jenkins war
2. Download Plugins: JCASC, 

In JCASC define
* admin Credential in order to avoid grabbing it from the secrets dir. With this credential you can log in
* define nodes that you want to have.
* define jobs you want to create at startup

As system property define that you don't want the basic setup

## Install Agents
1. In order to start an agent you need to download the agent.war
2. In order to start the agent you need the agent secret. You can get it from the master through a http request to $NODE_URL/slave-agent.jnlp that need to be authenticated. With Postman request to http://localhost:9081/computer/agent1/slave-agent.jnlp and basic-auth it works: you get the xml data with the client secret

So all the buildingblocks are available


