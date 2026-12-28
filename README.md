# <img src="assets/mark.svg" width="34" alt=""> nrack

**[Play nrack in your browser](https://bhbmaster.github.io/nrack-play/)** · [Visitor stats](https://bhbmaster.github.io/nrack-play/?stats) · [License](LICENSE.txt)

A training job has eight GPUs and only uses 60% of their capacity. Is the problem in storage, the network or the CPU workers decoding the next batch? Wire the cluster, run a test and prove your fix.

nrack is a GPU cluster simulation game for desktop and phone. The hardware, workloads and terminal commands are simulated. You can play without installing software or signing in.

## Start playing

1. Select **Start campaign** on the main menu. In **Sixty percent**, choose **Auto-wire** and start training.
2. Follow **Goal**, **Now** and **Next**. Take a baseline before you change a setting.
3. Read the terminal, inspect the hardware in 2D or 3D and try a repair. When speed returns, check the evidence and preview your score before closing the incident.
4. Check the outcome and score. Select **Review report** for the breakdown or continue to the next level.

Select the **nrack logo** to pause and return to the main menu. Check your campaign progress, choose any of 12 levels, try the daily challenge, explore the parts guide or practice with 44 timed interview questions.

The browser saves your best scores locally. Unfinished campaign runs stay in this tab until you reload. After a reload, the menu offers the first unplayed level or a replay if you’ve tried all 12.

## How the repositories fit together

| Repository | Purpose |
| --- | --- |
| `bhbmaster/nrack` · private | The main project. Development, readable source modules, tests, internal documentation and game releases live here. |
| [bhbmaster/nrack-play](https://github.com/bhbmaster/nrack-play) · public | This repository. It hosts the playable export on GitHub Pages. Changes reach players when a reviewed export lands on `main`. |

The public history starts with the minified v0.7.1 export. Each [game release](https://github.com/bhbmaster/nrack-play/releases) contains the playable bundle, HTML, styles, assets and license notices. The build leaves out source maps and development hooks. The game runs in the browser, so its delivered files are visible.

## License and credits

© 2026 bhbmaster. All rights reserved. You may play on the official site for personal, noncommercial use and share the game link. Read the [nrack Proprietary License](LICENSE.txt) before reusing any part of the game. To ask for permission, [open an issue](https://github.com/bhbmaster/nrack-play/issues/new) describing your intended use. Issues are public, so omit private details.

Bundled components keep their own licenses. [three.js](assets/three-LICENSE.txt) uses the MIT License. [Inter](assets/inter-LICENSE.txt) and [Space Grotesk](assets/space-grotesk-LICENSE.txt) use the SIL Open Font License 1.1.

nrack is an independent study game, unaffiliated with NVIDIA. Some rates and prices are estimates.
