## <a name="installation">Installation</a> 
D-VerT has a Client-Server architecture: the client consists is distributed distributed as Eclipse plugin, while the server can be installed as a multi-container Docker application. 

#### <a name="inst-client">Client (Eclipse Plugin)</a>
In the Eclipse Menu bar, select `Help -> Install New Software...` and use <http://dice-project.github.io/DICE-Verification/updates>
#### <a name="inst-server">Server (multi-container Docker application)</a>
Get the `docker-compose.yml` from [here](https://raw.githubusercontent.com/dice-project/DICE-Verification/master/installation/docker-compose.yml) or clone the [DICE-Verification](https://github.com/dice-project/DICE-Verification) repository. From the directory same directory of the file, run the `docker-compose up` command to fetch the docker images and run the server application.

