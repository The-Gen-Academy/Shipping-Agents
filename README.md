# Shipping Agents

Start with the [Google ADK tutorial](ADK%20Tutorial/README.md), then run the
[insurance claims agent](Insurance_Claims/README.md) with its customer and adjuster portals.

| Project | Where to start |
| --- | --- |
| [ADK Tutorial](ADK%20Tutorial/) | Run [ADK fundamentals](ADK%20Tutorial/01_ADK_Fundamentals.ipynb) followed by [the claims workflow](ADK%20Tutorial/02_Insurance_Claims_Agent.ipynb). |
| [Insurance_Claims](Insurance_Claims/) | Follow the [local setup](Insurance_Claims/README.md#local-setup) to seed the example database and launch the app. |

Run each project's commands from its own folder. Each has a separate `uv.lock`
and `.env.example`. Copy the template to `.env` in that folder and add your
own credentials locally. The claims, policies, and photos are demonstration data.

Before committing changes, clear notebook outputs and check the staged files
for credentials or private records. Keep real customer data out of the sample folders.
