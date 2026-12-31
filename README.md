# XYZ Services plugin

Connects your own agent to the XYZ Services workspace. It is for people who work at XYZ Services and already have an account there. It holds the workspace's address and instructions for the agent, and runs no program on your computer. Installing it gives nobody access: you sign in to the workspace and choose what your agent may do.

## Claude Code

```shell
claude plugin marketplace add local-service-sites/xyz-services-plugin
claude plugin install xyz-services@xyz-services
claude mcp login plugin:xyz-services:xyz-services
```

## Codex

```shell
codex plugin marketplace add local-service-sites/xyz-services-plugin
codex plugin add xyz-services@xyz-services
codex mcp login xyz-services
```

## Another app

In the workspace, open Settings, then My agents, and choose your app.
