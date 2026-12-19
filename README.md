<p align="center">
  <a href="https://github.com/black-reaper000/m06-npc-physics">
    <img src="./assets/hero-spider-lily.svg" alt="BLACK_REAPER — AI for NPCs" width="100%" />
  </a>
</p>

<p align="center">
  <img src="./assets/ticker-strip.svg" alt="Player contact, arm bracing, post-fall recovery and motion tracking" width="100%" />
</p>

<p align="center">
  <a href="https://github.com/black-reaper000">
    <img src="./assets/kaneki-megatron-17s.gif" alt="Kaneki from Tokyo Ghoul with a CRT scanline effect" width="100%" />
  </a>
</p>

## AI for NPCs

What should an NPC do when a player knocks it off balance? In [M06 NPC Physics](https://github.com/black-reaper000/m06-npc-physics), I’m testing whether a character can brace for impact and get back on its feet.

A SOMA motion tracker guides the character’s movement. One policy adjusts the arms to brace for impact. When the pelvis drops below 48 cm, a second policy takes over and coordinates the whole body to try to stand up.

<p align="center">
  <a href="https://github.com/black-reaper000/m06-npc-physics/blob/main/GETUP_MILESTONE.md">
    <img src="./assets/npc-ai-crt.svg" alt="M06 controller schematic showing motion tracking, player contact, arm bracing and full-body recovery" width="100%" />
  </a>
</p>

**Current focus** — The NPC made corrective movements but [couldn’t regain and hold a standing pose in six test impacts](https://github.com/black-reaper000/m06-npc-physics/blob/main/GETUP_MILESTONE.md). My next step is to compare contact timing and body motion in MuJoCo and MuJoCo Warp before running recovery trials in parallel.

### Tech stack

| Area | Tools |
| --- | --- |
| Motion tracking | NVIDIA ProtoMotions 3 · SOMA |
| Physics simulation | MuJoCo 3.5.0 · CPU |
| Reinforcement learning | Python 3.11 · PyTorch 2.11.0 · PPO |
| [GPU benchmarks](https://github.com/black-reaper000/m06-npc-physics/blob/main/CUDA_TRAINING.md) | CUDA 12.8 · MuJoCo Warp |
