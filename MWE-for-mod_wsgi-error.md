```
def application(environ, start_response):
    import numpy
    import sys
    import os

    status = '200 OK'

    output = 'environ: ' + str(environ)
    output = output + '\n\nos.getcwd(): ' + str(os.getcwd())
    output = output + '\n\nsys.executable: ' + str(sys.executable)
    output = output + '\n\nsys.path: ' + str(sys.path)

    # trying to import pytorch will fail because sys.path only contains non-existent paths
    # this will be caught by the except block
    try:
        import torch
    except:
        output = output + "\n\nCouldn't import torch without virtual environment"

    # activate virtual environment to one that contains pytorch
    activate_this = '/hpc/users/sawana02/www/myapp/venv/bin/activate_this.py'
    exec(open(activate_this).read(), {'__file__': activate_this})

    output = output + '\n\npost-venv sys.path: ' + str(sys.path)

    # now that pytorch is available, trying to import it causes the server process to crash
    # this shouldn't happen - if there is a problem, it should generate an exception
    # which is handled by the except block
    #try:
    #    import torch
    #except:
    #    output = output + "\n\nCouldn't import torch with venv"

    response_headers = [('Content-Type', 'text/plain'), ('Content-Length', str(len(output)))]

    start_response(status, response_headers)

    return [output.encode('UTF-8')]
```