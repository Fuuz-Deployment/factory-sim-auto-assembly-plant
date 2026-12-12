# Factory Sim Auto Assembly Plant

**Part 1 of 2: the simulator.** Part 2 is its Fuuz package, [Factory Sim Auto Assembly Plant Package](https://marketplace.fuuz.com/apps/factory-pkg-auto-assembly-plant) ([repo](https://github.com/Fuuz-Deployment/factory-pkg-auto-assembly-plant)).

A vehicle assembly plant feeding a UNS and Sparkplug B from its own broker.

This is the **Automotive assembly plant (MQTT)** simulator (`mqtt-auto-plant`) of the [Factory Simulation Suite](https://github.com/Fuuz-Deployment/factory-simulation-suite). It runs in Docker on
your own computer, speaks its native protocol on ports 1885, 7094, and has its own web page at http://localhost:7094
to watch it run and inject faults. Nothing is installed into Fuuz from here: that is Part 2.

## How the two parts fit

| | What it is | Where it runs | Marketplace listing |
|---|---|---|---|
| Part 1 | This simulator | Docker on your computer | [Factory Sim Auto Assembly Plant](https://marketplace.fuuz.com/apps/factory-sim-auto-assembly-plant) |
| Part 2 | Its Fuuz package: 1 device, 2 device subscriptions, 3 data flows and 1 screen | Your Fuuz tenant | [Factory Sim Auto Assembly Plant Package](https://marketplace.fuuz.com/apps/factory-pkg-auto-assembly-plant) |
| Suite | Installer, launch panel and the shared device gateway (`sims-gateway`) | Your computer | [Factory Simulation Suite](https://marketplace.fuuz.com/apps/factory-simulation-suite) |

The suite's installer and launch panel install only the version Fuuz approved on this simulator's listing: the
release has to come from the approved commit, and its Docker image is pinned by digest.

## Install the simulator

- **Windows:** download [Install-AutoPlant.cmd](https://github.com/Fuuz-Deployment/factory-simulation-suite/releases/latest/download/Install-AutoPlant.cmd) and double-click it, or in PowerShell
  `& ([scriptblock]::Create((irm https://github.com/Fuuz-Deployment/factory-simulation-suite/releases/latest/download/install.ps1))) -Sim mqtt-auto-plant`.
- **macOS or Linux:** `curl -fsSL https://github.com/Fuuz-Deployment/factory-simulation-suite/releases/latest/download/install.sh | bash -s -- mqtt-auto-plant`

The installer installs Docker if you don't have it (it asks first), starts the simulator and the shared device
gateway, and opens the launch panel at http://localhost:7990. Open **Auto Assembly Plant** there, or go to http://localhost:7094.

## Connect it to Fuuz (Part 2)

1. Pair the gateway once: open http://localhost:5990, sign in with your Fuuz email, password and domain, pick your
   tenant, keep the suggested gateway user email and click **Create/Log in user**. It pairs as `sims-gateway`.
2. Install [Factory Sim Auto Assembly Plant Package](https://marketplace.fuuz.com/apps/factory-pkg-auto-assembly-plant) into the same tenant from the Fuuz Marketplace.
3. Give yourself the **Plant Simulators** role, then open **Auto Assembly Plant Dashboard**. The simulator's own page walks through
   the same steps under **Connect to Fuuz**.

For development, demos and training, not for production use.

## The simulator's source

This repo holds the simulator's source, tests and image build. See [SIMULATOR.md](SIMULATOR.md) for the
device, its protocol and how to run it. A `vX.Y.Z` tag (matching `package.json`) runs the tests, pushes
`ghcr.io/fuuz-deployment/plant-sim-mqtt-auto-plant:X.Y.Z` and publishes the release that the Factory Simulation
Suite installs once Fuuz approves the version on the marketplace. It is built on the
[Factory Simulation Suite SDK](https://github.com/Fuuz-Deployment/factory-sim-sdk).
