<h1>Instillation</h1>

First, install the prerequisite python modules:<br>
`pip install bottle Threading`

To start a new project, run<br>
`git clone https://github.com/mrmcscreamypant/illiteracy-engine.git`

<h2>Running</h2>

Run<br>
`python3 build.py`<br>
in the newly created directory to build and cache the client code. This should be called after every change.<br><br>
To start the server, run:<br>
`python3 start_server.py`<br>

When developing, it is often best to run<br>
`python3 run.py`<br>
as this runs `build.py`, then `start_server.py`, which is convenient when repeatedly testing the code, as it also removes the overwrite query for the client cache file.