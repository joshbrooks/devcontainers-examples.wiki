## Part 2: Port Forwarding

In part 1 we created a Python container. Let's run an HTTP server in it and see how 'Port Forwarding' works.

Port Forwarding is how Docker containers communicate with each other and with the outside world.

There are 2 ways to forward ports: using the `forwardPorts` property in `devcontainer.json` and `ports` in the Dockerfile.

