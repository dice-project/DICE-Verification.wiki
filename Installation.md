D-VerT has a Client-Server architecture: the client consists is distributed distributed as Eclipse plugin, while the server can be installed as a multi-container Docker application. 

### <a name="inst-client">D-VerT Client (Eclipse Plugin)</a>
#### <a name="inst-client-ide">DICE IDE installation</a>
The client component is already installed in the DICE IDE, therefore no installation step is required.
#### <a name="inst-client-standalone">Standalone Installation (Eclipse Neon)</a>
On an [Eclipse Neon](https://projects.eclipse.org/releases/neon) instance with [Papyrus](http://www.eclipse.org/papyrus/download.html) installed, from the menu bar, select `Help -> Install New Software...` and use <http://dice-project.github.io/DICE-Verification/updates> to install the DICE-Verification plugin.
### <a name="inst-server">Server (multi-container Docker application)</a>
Clone the [DICE-Verification](https://github.com/dice-project/DICE-Verification) repository. From the `d-vert-server` directory, run the `docker-compose up --build` command to build the docker images and run the server application.

