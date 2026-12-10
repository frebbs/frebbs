## Hi there

I'm Aaron, a **test engineer and developer** in the UK. By day I build test automation. The rest of the time I build
game engines in C, an operating system for a 1988 PC, random thing I want to try and websites.

<p>
  <a href="https://perdia.co.uk"><b>perdia.co.uk</b></a> · my portfolio: the engines in motion, my work and how I build
</p>

### What I'm building

| | |
|---|---|
| **[PerDia Engine](https://github.com/frebbs/PerDia-Engine)** | A C17 engine for lit 3D worlds and first-person games: planets from a seed, thousands of lights, water, machines, levels as text files. Pre-1.0 and where most of my time goes. |
| **[PerDia Arcade Engine](https://github.com/frebbs/PerDia-Arcade-Engine)** | Its sister engine for neon vector arcade games, in 2D and projected 3D: fixed shooters, side views, top-down rooms, a ring-station space fighter. Version 1.0. |
| **[PerDia Physics Simulator](https://perdia.co.uk/physics)** | A bench of known physics built on the PerDia Engine, made for fun and to learn: orbits, waves, atoms, colliding stars and black holes, each rebuilt in C from its published source and tested against it. Code coming soon. |
| **[perdiaOS](https://github.com/frebbs/perdiaOS)** | A UNIX-style graphical operating system for the IBM PS/2 Model 30-286 (1988), written from nothing in NASM assembly and C. It boots from one 720 KB floppy or its own hard disk and offers two desktops at the login screen. Not even alpha yet. |

Both engines started as one engine (Neon Kit) and were split in two in December 2026. No editor and no scripting language:
a game is a folder of C files and text data, and the simulation is a pure function of its seed and input, so it
can be tested headless.

#### Video

<a href="https://perdia.co.uk/physics"><img src="media/physics-neutron-star-merger.webp" width="100%" alt="PerDia Physics Simulator: two neutron stars spiral together over a grid of space, merge into a spinning remnant in a torus, and collapse to a black hole"></a><br>
<b>A neutron star merger</b> in the PerDia Physics Simulator: the stars stretch into teardrops, merge, and the remnant collapses to a black hole.

#### In pictures

**PerDia Engine**

<table>
  <tr>
    <td width="50%"><img src="media/engine-planet.webp" alt="A planet made from seed 42 in the PerDia Engine: continents, mountains and sea, seen from orbit"><br><b>A planet from a seed:</b> land, mountains and sea, all made from one number.</td>
    <td width="50%"><img src="media/engine-shooter.webp" alt="A first-person shooter level in the PerDia Engine: a hall of spotlights, walking machines and a sidearm in view"><br><b>The shooter:</b> a hall of coloured lights and machines, as a level written in a text file.</td>
  </tr>
</table>

**PerDia Arcade Engine**

<table>
  <tr>
    <td width="50%"><img src="media/arcade-orbit.webp" alt="A neon vector space fighter defending a ring station from a swarm, with weapon and shield gauges"><br><b>Orbit:</b> the ring-station space fighter, holding off a swarm on the hull.</td>
    <td width="50%"><img src="media/arcade-spheres.webp" alt="One of the engine's labs: a lit, ringed planet and a small red moon, drawn in neon vector lines"><br><b>A lab:</b> lit spheres and rings, one of the 39 labs that teach the engine piece by piece.</td>
  </tr>
</table>

**PerDia Physics Simulator**

<table>
  <tr>
    <td width="50%"><img src="media/physics-black-hole.webp" alt="A black hole with a glowing blue accretion disc over a warped grid of space"><br><b>A black hole</b> and its disc, over a grid that shows space bending.</td>
    <td width="50%"><img src="media/physics-star-surface.webp" alt="The orange surface of a star with two dark sunspots and loops of magnetic field arching above them"><br><b>A star close up:</b> sunspots, with loops of magnetic field rising off the surface.</td>
  </tr>
</table>

#### perdiaOS: an operating system for the 286

<table>
  <tr>
    <td width="50%"><img src="media/perdiaos-tiling.png" alt="perdiaOS's tiling session: a shell, btop listing the processes, the Mandelbrot set and the Game of Life in four tiles"><br><b>Tiling:</b> a keyboard-driven tiling window manager in the manner of Hyprland. btop is watching mandel and life share the 286.</td>
    <td width="50%"><img src="media/perdiaos-desktop.png" alt="perdiaOS's desktop session: icons down the left, Minesweeper's window over Solitaire's, and a taskbar with a button for each window and the date and time"><br><b>Desktop:</b> overlapping windows, desktop icons, a taskbar and a start menu, in the manner of the mid-90s. Mines and Solitaire are running.</td>
  </tr>
</table>

Started on 7 December 2026, it is a protected-mode kernel with processes, signals and job control. It has its own file
system, a Sound Blaster 16 driver, an NE2000 network card with a TCP/IP stack of its own, a login screen and about
sixty programs, from btop to Paint, all written for it and covered by 391 tests that boot it in QEMU. No outside
software runs on it, and maybe none ever will, so anything useful on it is built for it. Next on the list is a BBS
client of its own, to reach whichever BBSes are still worth dialling into. It still has plenty of bugs.

### How I work

- **Tests are the gate.** Headless runs, fixed seeds, unit tests in C, Playwright and Cucumber suites at work.
- **Docs ship with the code**, in the same change.
- **Built with AI agents, in the open.** Most of my own work is done with Claude Code. I plan and design with one
  session, which hands the work to subagents: up to 12 so far, working at once, each on its own branch. They write the
  code, its tests and its docs, review and clean up code, keep this profile and my website up to date, look after my
  homelab server, set up and run its infrastructure, prepare deployments and track down problems. I set the direction,
  review every change and play the result; nothing merges until the tests pass, and production deploys stay with me.
  At work I write the code myself, with AI as an assistant.

### Toolkit

`C17` `NASM (x86, 286)` `SDL3` `SDL_GPU / Vulkan` `GLSL` `CMake` · `TypeScript` `React` `Node` `Fastify` · `Java` `Playwright`
`Cucumber` · `PostgreSQL` `SQLite` · `Docker` `Traefik` `GitLab CI` `Jenkins` · `Claude Code` `MCP`

### Off the clock

Open-world RPGs and retro arcade games, building and tuning PCs, a homelab, physics and space, and two dogs.

---

The older Neon games here are archived: their engine lives on as the PerDia Arcade Engine.

I prefer to host my own code, so my projects live on a GitLab server at home. The repos here are the public copies:
the code is byte-for-byte the same, but the history is tidied for GitHub. The full history, warts and all, is available
for review on request.
