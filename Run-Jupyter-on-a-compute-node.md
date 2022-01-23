Start an interactive session: `bsub -P acc_EHR_ML -q interactive -n 1 -W 3:00 -R rusage[mem=3000] -Is /bin/bash`

Forward a port on the compute node to a login node over SSH: `ssh -N -f -R 8992:localhost:8992 li03c04`

Start Jupyter notebook: `jupyer-notebook --no-browser --port 8992`

Copy the URL with the access token

Log in to the same login node from the local machine: `ssh -L 8992:localhost:8992 minerva14`

Open a browser window on the local machine and use the URL to access Jupyter notebook.