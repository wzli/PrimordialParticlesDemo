# PrimordialParticlesDemo

Distributed [Primordial Particle System](https://www.nature.com/articles/srep37969) (PPS) simulation demo running over [VirtualSpaceMeshnet](https://github.com/wzli/VirtualSpaceMeshnet) (`vsm::MeshNode`), with an embedded ZeroMQ-backed HTTP server and live gzip-compressed SVG viewer.

Each `sim_node` process simulates particles inside a circular 2D region, exchanges particle state across neighboring peers over UDP via VirtualSpaceMeshnet, migrates its region origin relative to connected peers, and serves a split-screen browser UI showing the local mesh neighborhood and live particle field.

## Overview & Architecture

```mermaid
flowchart LR
    Browser["Browser Client (index.html)"]
    subgraph SimNode["sim_node process"]
        Http["ZmqHttpServer (ZMQ_STREAM TCP + ZmqTimers)"]
        Loop["SimNode Orchestration (src/sim_node.cpp)"]
        Particles["Particles (Boost R*-tree)"]
        Display["Display (SVG + gzip)"]
        Vsm["VirtualSpaceMeshnet (vsm::MeshNode over UDP)"]
    end
    Peers["Remote sim_node Peers"]

    Browser -- "GET /, /particles, /network, /spawn" --> Http
    Http -- "HTTP request handlers" --> Loop
    Loop -- "spawnParticle / update" --> Particles
    Loop -- "drawParticlesSvg / drawNetworkSvg" --> Display
    Display -- "gzipped SVG response" --> Http
    Http -- "sim_interval timer" --> Loop
    Loop -- "getEntities / updateEntities" --> Vsm
    Vsm -- "mesh_interval origin migration timer" --> Loop
    Vsm <-->|"UDP peer discovery and entity sync"| Peers
```

### Runtime Threading & Loops

- **Main thread (`http_server.poll()`)**: Handles incoming TCP HTTP requests on `--http-port` and runs a periodic timer every `--sim-interval` ms that:
  1. Loads the latest simulation origin coordinates (`origin_x`, `origin_y` atomics).
  2. Imports remote particle entities from `mesh_node.getEntities()` (any entity with at least 2 coordinates and `data.size() == sizeof(Particles::Point)` carrying its velocity vector).
  3. Runs `particles.update()` (respawn, prune, rebuild R\*-tree, count neighbors, update velocities and positions).
  4. Serializes all particles into `vsm::EntityT` updates (`filter = vsm::Filter::NEAREST`, `range = sim_radius`, `expiry = sim_interval * 5 * 1000 * 1000` ns, velocity bytes in `data`).
  5. Calls `mesh_node.offsetRelativeExpiry(entities)` and `mesh_node.updateEntities(entities)`.
- **Detached mesh thread (`mesh_node.getTransport().poll(-1)`)**: Drives VirtualSpaceMeshnet UDP I/O, peer discovery, and a periodic timer every `--mesh-interval` ms that nudges `self.coordinates` relative to each connected peer toward a target squared separation of `2 * sim_radius^2` (distance $\sqrt{2} \cdot r$, matching the inscribed square SVG viewport):

  $$\Delta\mathbf{p} = -g \cdot (2r^2 - d^2) \cdot \frac{\mathbf{p}_{\text{peer}} - \mathbf{p}_{\text{self}}}{d}$$

  where $g$ is `--distance-gain`, $r$ is `--sim-radius`, and $d = \|\mathbf{p}_{\text{peer}} - \mathbf{p}_{\text{self}}\|$. Peers with `coordinates.size() != 2` or $d^2 \le 0$ are skipped.

### Particle Simulation (`Particles`)

`Particles` (`include/particles.hpp`, `src/particles.cpp`) maintains a `std::unordered_map<uint32_t, Particle>` and rebuilds a Boost.Geometry R\*-tree (`rstar<16>`) each step for nearest-neighbor queries:

- **Respawn / Prune**: Maintains at least `4 * r^2 * simulation_min_density` particles (spawned uniformly in `[-r, r] x [-r, r]` around `simulation_origin` with initial velocity `{travel_speed, 0}`). Erases particles exceeding `4 * r^2 * simulation_max_density` or outside squared radius `r^2` (`sim_node` sets `simulation_max_density = 2 * sim_density`).
- **Neighbor classification**: Queries nearest neighbors within `neighbor_radius` (including self at distance `0`; also counting `close_neighbors` strictly inside `close_radius`), splitting them into `left_neighbors` (`cross_product(neighbor_direction, velocity).x() > 0`) and `right_neighbors` (`<= 0`).
- **Velocity & position update**: Rotates each particle's velocity vector and advances `position += velocity`:

  $$\Delta\phi = \alpha + \beta \cdot (L + R) \cdot \operatorname{sign}(L - R)$$

Default `Particles::Config` constants:

| Parameter | Default | Exposed via CLI |
| --- | --- | --- |
| `simulation_origin` | `{0, 0}` | `--x-coord`, `--y-coord` |
| `simulation_radius` | `25` | `--sim-radius` |
| `simulation_min_density` | `0.08` | `--sim-density` |
| `simulation_max_density` | `0.15` (`sim_node` sets `2 * sim_density`) | Derived from `--sim-density` |
| `travel_speed` | `0.67f` | No |
| `neighbor_radius` | `5.0f` | No |
| `close_radius` | `1.3f` | No |
| `alpha` | `M_PI` (180 deg) | No |
| `beta` | `17 * M_PI / 180` (17 deg) | No |

Constructor validation throws `std::invalid_argument` if `simulation_radius <= 0`, `neighbor_radius <= 0`, `simulation_min_density <= 0`, or `simulation_max_density < simulation_min_density`.

### SVG Rendering (`Display`)

`Display` (`include/display.hpp`, `src/display.cpp`) renders `1000 x 1000` SVGs on a `black` background:

- **Particles view (`/particles`)**: Square viewBox centered on `simulation_origin` with half-width `simulation_radius * M_SQRT1_2` (inscribed square inside the simulation circle). Particles outside the square are clipped; visible circles have radius `0.3` and color assigned in priority order (`total = left_neighbors + right_neighbors`):
  - `yellow`: `total > 35`
  - `blue`: `total > 16`
  - `magenta`: `close_neighbors > 15`
  - `brown`: `total > 13`
  - `green`: otherwise
- **Network view (`/network`)**: ViewBox centered on self coordinates with half-width `2 * sim_radius`. Draws `dimgray` edges to connected peers, a `maroon`-outlined ellipse for self, and `darkslategray`-outlined ellipses for peers, labeled with host/IP, `(x, y)` coordinates, and node name. Each ellipse links to `http://<ip>` (or `http://<name>` when `--name-as-link` is enabled).

## Requirements

Grounded in `CMakeLists.txt`, `.gitmodules`, `docker/Dockerfile`, and `VirtualSpaceMeshnet/CMakeLists.txt`:

- **Compiler**: C++14 compiler (`g++`; built with `-Wall -Wextra -Wpedantic -Wshadow`)
- **Build system**: CMake (`>= 3.0.2`) and `make`
- **Boost**: `iostreams` (gzip compression) and `program_options`, plus header-only `boost/geometry` (`libboost-all-dev` on Ubuntu)
- **VirtualSpaceMeshnet submodule**: Vendored under `VirtualSpaceMeshnet/` (URL: `https://github.com/wzli/VirtualSpaceMeshnet`), which recursively bundles its own submodules built by CMake:
  - `libzmq` (ZeroMQ with `ENABLE_DRAFTS ON`)
  - `cppzmq` (`ZMQ_BUILD_DRAFT_API=1`, linked statically via `cppzmq-static`)
  - `flatbuffers`
  - `quickhull`
  - `Catch2` (for VSM unit tests when enabled)
- **Docker (optional)**: Docker Engine (and Docker Compose supporting file format `2.2` for the 32-node cluster in `docker/docker-compose.yaml`)
- **Python (optional)**: `numpy` and `matplotlib` only if running `docker/spiral.py`

## Build & Run

### Build from Source (CMake)

Initialize the `VirtualSpaceMeshnet` submodule and its nested dependencies (`libzmq`, `cppzmq`, `flatbuffers`, `quickhull`):

```bash
git clone --recursive https://github.com/wzli/PrimordialParticlesDemo.git
cd PrimordialParticlesDemo
```

Or, if already cloned without submodules:

```bash
git submodule update --init --recursive
```

Configure and build `sim_node`:

```bash
mkdir -p build && cd build
cmake ..
make -j
```

### Run Locally

Start a single node (required positional `address`, or `-a`):

```bash
./sim_node --name node1 --address 127.0.0.1 --mesh-port 11511 --http-port 8000
```

Then open `http://127.0.0.1:8000` in a browser.

To run a second node on the same machine bootstrapping against the first:

```bash
./sim_node --name node2 --address 127.0.0.1 --mesh-port 11512 --http-port 8001 \
  -x 35 -y 0 --bootstrap-peer 127.0.0.1:11511
```

Click anywhere inside the particle panel in the browser UI to spawn a new particle at that position.

### Build & Run with Docker

Ensure `VirtualSpaceMeshnet` (and its nested submodules) are initialized before building, since `docker/Dockerfile` copies `VirtualSpaceMeshnet` directly from the build context:

```bash
git submodule update --init --recursive
docker build -f docker/Dockerfile -t wzli/primordial_particles .
```

The Dockerfile uses a two-stage `ubuntu:22.04` build:

- Stage 0 builds `VirtualSpaceMeshnet`, compiles `docker/spiral.c` into `/usr/local/bin/spiral`, and compiles `sim_node`.
- Stage 1 installs `curl`, copies `sim_node`, `spiral`, `libboost_iostreams*`, and `libboost_program_options*`, exposes `80/tcp` and `11511/udp`, and runs `docker/entrypoint.sh`.

Launch a 32-node mesh with Docker Compose (`docker/docker-compose.yaml`):

```bash
docker compose -f docker/docker-compose.yaml up --build
```

`docker/entrypoint.sh` configures `sim_node` using the following environment variables:

| Variable | Default | Notes |
| --- | --- | --- |
| `ADDRESS` | `$(hostname -i)` | Passed as `--address` |
| `EXTERNAL_ADDRESS` | `$(hostname)` | Passed as `--name`; overridden from GCP metadata API when `GOOGLE_CLOUD_PLATFORM` is set |
| `HTTP_PORT` | `80` | Passed as `--http-port` (note: differs from binary default `8000`) |
| `MESH_PORT` | `11511` | Passed as `--mesh-port` |
| `BOOTSTRAP_PEER` | `${ADDRESS%.*}.2:$MESH_PORT` | Passed as `--bootstrap-peer` |
| `SIM_RADIUS` | `20` | Passed as `--sim-radius` (binary default `25`) |
| `SIM_DENSITY` | `0.04` | Passed as `--sim-density` (binary default `0.08`) |
| `SIM_INTERVAL` | `50` | Passed as `--sim-interval` (binary default `20`) |
| `DISTANCE_GAIN` | `0.002` | Passed as `--distance-gain` |
| `COORDS` | `$(spiral $((${ADDRESS##*.} - 2)) $SIM_RADIUS)` | Computed via `docker/spiral.c` to place nodes along a spiral |
| `NAME_AS_LINK` | unset | Appended to command line (e.g., `--name-as-link`) |
| `CONNECTION_DEGREE` | `4` | Defined in `entrypoint.sh`; not currently passed to `sim_node` |

If `sim_node` exits inside the container, `entrypoint.sh` runs `sleep infinity` so the container remains inspectable.

## CLI Options

Usage from `src/sim_node.cpp`:

```text
sim_node [options] address [bootstrap-peer] [bootstrap-peer] ...
```

`address` (positional 1) is required; any additional positional arguments are treated as `bootstrap-peer` entries.

| Flag | Short | Type | Default | Description |
| --- | --- | --- | --- | --- |
| `--name` | `-n` | `std::string` | `"node"` | Mesh node name |
| `--address` | `-a` | `std::string` | *(required)* | Mesh node external address (forms `udp://<address>:<mesh-port>`) |
| `--name-as-link` | `-l` | `bool` switch | `false` | Use node name instead of IP/host in `/network` SVG hyperlinks |
| `--bootstrap-peer` | `-b` | `std::vector<std::string>` | none | Mesh bootstrap peer (`address:port`, repeatable / trailing positionals) |
| `--x-coord` | `-x` | `float` | `0` | Initial mesh node and simulation origin x coordinate |
| `--y-coord` | `-y` | `float` | `0` | Initial mesh node and simulation origin y coordinate |
| `--distance-gain` | `-g` | `float` | `0.002` | Gain for peer-relative origin migration controller |
| `--sim-radius` | `-r` | `float` | `25` | Simulation region radius |
| `--sim-density` | `-d` | `float` | `0.08` | Minimum simulation particle density (`max_density = 2 * sim_density`) |
| `--mesh-port` | `-P` | `uint32_t` | `11511` | Mesh node UDP port (binds `udp://*:<mesh-port>`) |
| `--http-port` | `-p` | `uint32_t` | `8000` | HTTP server TCP port (binds `tcp://*:<http-port>`) |
| `--sim-interval` | `-i` | `uint32_t` | `20` | Simulation update interval (ms); `entity_expiry_interval = 30 * sim_interval` |
| `--mesh-interval` | `-I` | `uint32_t` | `500` | Mesh peer update and origin migration interval (ms) |
| `--message-size` | `-m` | `uint32_t` | `7000` | VSM entity updates transmission message size (bytes) |
| `--verbosity` | `-v` | `uint32_t` | `2` (`vsm::Logger::INFO`) | Log verbosity filter `0`–`6` (`TRACE`=0, `DEBUG`=1, `INFO`=2, `WARN`=3, `ERROR`=4, `FATAL`=5, `N_LEVELS`=6) |
| `--help` | `-h` | — | — | Print usage and options |

`vsm::EgoSphere::ENTITY_UPDATED` log entries are filtered out in `sim_node.cpp` to avoid per-entity log spam; `INITIALIZED`, `PEER_LATCHED`, `NEW_PEER_DISCOVERED`, and `MESSAGE_VERIFY_FAIL` events print extra context fields.

## HTTP Endpoints

Served by `ZmqHttpServer` (`src/zmq_http_server.cpp`), which matches `GET <path> HTTP` (stopping at the first non-alphanumeric character after `/`, max buffer 128 bytes):

| Path | Query Params | Response | Content-Type / Encoding | Description |
| --- | --- | --- | --- | --- |
| `/` | — | `200 OK` | `text/html` | Serves embedded `include/index.html` split-screen viewer (polls `/particles` continuously, retries `/network` on error, displays smoothed FPS) |
| `/particles` | — | `200 OK` | `image/svg+xml`, `gzip` | Gzip-compressed (`best_compression`) SVG of particles inside the inscribed square around `simulation_origin` |
| `/network` | — | `200 OK` | `image/svg+xml`, `gzip` | Gzip-compressed (`best_compression`) SVG of self and connected VSM peers with clickable links |
| `/spawn` | `x`, `y` (`float` in `[0, 1]`) | `204 No Content` | — | Maps normalized viewport coordinates via `(pos - 0.5) * sim_radius * sqrt(2) + origin` and calls `particles.spawnParticle()` |
| *(any other path)* | — | `404 Not Found` | `text/plain` | Returns `404 Page Not Found` |

## Project Structure

| Path | Purpose |
| --- | --- |
| `CMakeLists.txt` | Top-level CMake build for `sim_node` (C++14, Boost `iostreams` & `program_options`, `VirtualSpaceMeshnet`) |
| `.gitmodules` | Declares the `VirtualSpaceMeshnet` submodule (`https://github.com/wzli/VirtualSpaceMeshnet`) |
| `include/particles.hpp`, `src/particles.cpp` | `Particles` simulation, Boost.Geometry R\*-tree neighbor queries, respawn/prune, velocity rotation |
| `include/display.hpp`, `src/display.cpp` | `Display` SVG generators for particles and connected mesh topology plus neighbor-count color mapping |
| `include/zmq_http_server.hpp`, `src/zmq_http_server.cpp` | Minimal `ZMQ_STREAM` HTTP/1.1 GET server integrated with `vsm::ZmqTimers` |
| `include/index.html` | Raw string-literal HTML/JS split-screen viewer compiled directly into `sim_node` |
| `src/sim_node.cpp` | Entry point: CLI parsing, `vsm::MeshNode` setup, entity/particle sync, origin migration, HTTP routes, threads |
| `docker/Dockerfile` | Two-stage `ubuntu:22.04` image build for `sim_node` and `spiral` |
| `docker/docker-compose.yaml` | Compose v2.2 stack launching 32 `sim_node` containers |
| `docker/entrypoint.sh` | Container launcher mapping env vars and `spiral` output to `sim_node` CLI flags |
| `docker/spiral.c` | C helper printing `-x <float> -y <float>` initial coordinates on a spiral (`r = sqrt(n / pi)`) |
| `docker/spiral.py` | Standalone `numpy`/`matplotlib` script plotting 32 spiral coordinates (`scale = 30`, negated `y`) |
| `VirtualSpaceMeshnet/` | Git submodule providing `vsm::MeshNode`, `vsm::ZmqTransport`, `vsm::ZmqTimers`, and `vsm::Logger` |
| `.clang-format` | Repository C++ formatting configuration |

## Related Repos

- [wzli/VirtualSpaceMeshnet](https://github.com/wzli/VirtualSpaceMeshnet) — underlying spatial peer-to-peer mesh networking library used as a submodule here.
- [wzli/gazebo_vsm](https://github.com/wzli/gazebo_vsm) — Gazebo `SystemPlugin` bridging multiple Gazebo simulations over VirtualSpaceMeshnet.
