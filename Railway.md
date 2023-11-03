#ACCESS #softwaredev #deployment 

# CLI

# ENV

# Debugging

Railway

NIXPACKS_PYTHON_VERSION python3.11


This error occurs when Railway is unable to connect to your application, making your request fail with status code 503 (Bad Gateway).

Railway needs to know how to communicate with your application. When you deploy and expose a web application on Railway, we expect your web server to be available at host `0.0.0.0` and a port that we provide in the form of a `PORT` variable. The `PORT` variable is automatically injected by Railway into your application's environment.

Thus, your web server must listen on host `0.0.0.0` and the port that Railway provides in the `PORT` environment variable.

### [](https://docs.railway.app/troubleshoot/fixing-common-errors#solution)Solution

To fix this, start your application's server using:

- Host = `0.0.0.0`,
- Port = Value of the `PORT` environment variable provided by Railway.