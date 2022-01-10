`
def application(environ, start_response):
    import numpy
    import sys
    import os

    # uncommenting either of the following two lines causes the app to freeze
    #import sklearn
    #import torch

    status = '200 OK'

    output = str(environ)
    output = output + '\nPackage import status: ' + import_suspect_package
    output = output + '\nos.getcwd(): ' + str(os.getcwd())
    output = output + '\nsys.executable: ' + str(sys.executable)
    output = output + '\nsys.path: ' + str(sys.path)

    activate_this = '/hpc/users/sawana02/www/myapp/venv/bin/activate_this.py'
    exec(open(activate_this).read(), {'__file__': activate_this})

    output = output + '\npost-venv sys.path: ' + str(sys.path)

    response_headers = [('Content-Type', 'text/plain'), ('Content-Length', str(len(output)))]

    start_response(status, response_headers)

    return [output.encode('UTF-8')]
`