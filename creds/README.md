# Put your .ionapi file(s) here

The server looks in this folder first. Name each file for its environment:

| Sign-in type | Production | Training (TRN) |
|---|---|---|
| Your own Infor login (Web App) | `webapp-compass-prd.ionapi` or `webapp-compass.ionapi` | `webapp-compass-trn.ionapi` |
| Client credentials or service account | `credentials.ionapi` | `credentials_trn.ionapi` |

You only need the file for the environment you use. If both types are here for one
environment, the Web App file is used.

Git ignores everything in this folder except this README, so your files are never
committed.
