## Part 2: Port Forwarding

In part 1 we created a Python container. Let's run an HTTP server in it and see how 'Port Forwarding' works.

Port Forwarding is how Docker containers communicate with each other and with the outside world.

There are 2 ways to forward ports: using the `forwardPorts` property in `devcontainer.json` and `ports` in the Dockerfile.

If I run `python -m http.server`, I'll get a port forwarded automatically:

![image](https://github.com/joshbrooks/devcontainers-examples/assets/4409570/84185759-c585-4438-a942-b1ee3e1d4e4b)

I can also specify which ports to forward in `forwardPorts` to have this always forwarded and avoid that auto detect behaviour




