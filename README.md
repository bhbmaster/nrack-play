# <img src="assets/mark.svg" width="34" alt=""> nrack

**[Play nrack](https://nrack-play.web.app/)** · Version 2.1.2 · [Guest mirror](https://bhbmaster.github.io/nrack-play/) · [Visitor stats](https://nrack-play.web.app/?stats) · [License](LICENSE.txt)

A training job uses eight GPUs, but they're busy only 60% of the time. Are the drives too slow? Is the network congested? Can the CPUs decode the photos quickly enough? Wire the cluster, run tests and prove what fixed the slowdown.

nrack is a single-player GPU cluster simulator for desktop and phone. The hardware, terminal commands, costs and team messages are simulated. You can play without installing software or creating an account.

[Watch the 78-second walkthrough](https://youtu.be/coUMW-PIQkM) · [Try the 27-second challenge](https://www.youtube.com/shorts/_TiHX_KlhRI)

[Your first shift](#your-first-shift) · [Terminal examples](#try-the-simulated-terminal) · [Specialist missions](#specialist-missions) · [Account and privacy](#accounts-and-privacy)

**Switching devices?** [Sign in before starting](#continue-on-another-device) to sync your progress across 88 levels, Zero to AI Factory, Academy and the practice tools. Guests can play immediately with a separate local save.

## Zero to AI Factory

Choose **Zero to AI Factory** on the home screen. Spend a simulated $10M on a site, power, cooling, storage, networking and servers. Place racks, connect the four paths, test the plant and launch. Training needs 48 GPUs first. Chat arrives in month two. Keep an eye on reserve capacity, downtime, customer trust and the cash ledger.

Run at least twelve months, earn $500,000 in operating cash, reach 80 trust and finish a profitable month serving both contracts without credits. Continue after the first year to expand or try a new strategy. After each month, compare the outcome with the other choice. Try for twelve months in a row without service credits.

## Specialist missions

Try **Specialist missions** on the home screen or use **Choose level**. You can start anywhere. Customer messages give you a target and respond when you sign off.

| Missions | Campaign | What you practice |
| --- | --- | --- |
| 29–33 | Distributed training | Collective performance, parallelism and stragglers |
| 34–38 | GPU programming | CUDA memory access, occupancy and profiling |
| 39–43 | Networking | RDMA, fabric bottlenecks and optics |
| 44–48 | Kubernetes | Placement, GPU sharing, scaling and availability |
| 49–53 | Slurm | Cluster admission, allocations and scheduling |
| 54–58 | Liquid cooling | Heat transfer, capacity and backup margins |
| 59–63 | AI applications | Retrieval, embeddings and multimodal services |
| 64–68 | Cloud | Sizing, placement and hybrid costs |
| 69–73 | Tenant isolation | Workload separation, permissions and exposure |
| 74–78 | Disaster recovery | Recovery windows, replicas and failover |
| 79–83 | Solutions Architect | Workload discovery, sizing and acceptance |
| 84–88 | Economics | Utilization, pricing and operating margins |

Run the diagnostic before changing settings. Pass both normal and stress tests with one configuration, then sign off. Each change clears both results. Earn 70 for passing, 15 for taking the baseline, 10 for avoiding hints and 5 for fewer than two misses. The debrief includes the reasoning and a technical reference. All timings, service limits and prices are teaching examples.

Try a three-mission weekly sprint or six-mission monthly circuit. Start from the rotation to count toward it. Resume an unfinished mission from the specialist menu. Weekly sprints reset on Monday at 00:00 UTC and monthly circuits on the first of the month. **Create a challenge** lets you send a link with your chosen starting conditions and constraints. Custom games are unscored practice.

## Practice tools

- **Academy** recommends drills from 120 cards across 21 skill areas. Practice five different cards each UTC day. A missed card comes back in ten minutes. Check **Skills** for a weak spot, play the related mission, then try a 10-question exam drawn from 88 tasks. Eight correct answers earn an independent nrack practice certificate. Mock interviews include follow-ups and self-assessment. The game never records your microphone.
- **3D service bay** has three rooms and six repair tickets. Walk with the arrow keys or the on-screen pad. Look at heat, cables, cooling and power. The technician handles physical work. These fictional exercises are for learning only.
- **Terminal lab** offers Linux, NVIDIA, Kubernetes and Slurm tickets. Use **Commands** for examples you can edit. Each ticket tracks the evidence you still need.
- **Hardware bench** compares two rack designs and exports your equipment list as CSV.
- During a cluster level, open **Monitor** from the header or phone menu. On the report, open **Postmortem** to collect evidence and export your review before leaving. The checklist reviews completeness. Drafts live only in the current session.
- **Preferences** includes color filters, shortcuts and two secrets. Press **?** to see the keys. Adjust speech speed and detail under **Sound & voice**.

## Install and offline play

On either official site choose **Install & offline → Save for offline play** while online. Wait for confirmation and reopen the site's main URL for offline guest play. The home-screen icon is optional. On iOS, open the site in Safari, choose Share and Add to Home Screen, then save the game from that window. Updates activate after closing all windows of the game. Browsers can evict offline data. Reopen online to use your account. Online voices and source links need a connection.

## Choose a look

Switch at the top of the main menu. **Realistic** is the default with carbon-black cases, silver panels and colored cables. **Classic** keeps the original navy and teal. **Ember** gives the room warm lighting and bronze hardware. The choice applies to 2D, 3D, terminal, replays and score cards.

You can change your mind mid-run. Select the **nrack logo**, choose a look and resume. The setting stays in your browser on this site.

## Inference, study and voice

Open **Choose level → Inference** to start at **20 · Token Factory** or jump directly to any of nine serving challenges. Use **Profile** before the first change for 20 points. Pass both tests on one configuration for 40 points each, then **Sign off**. Every change clears earlier test results. Replay for a different customer.

Open **Study guide** on the main menu or **Study this level** during a run. Each of the 28 lessons includes a worked example and a self-check. The Parts guide is available inside Study guide.

Open **Sound & voice → Voice guide** to try **Milestones** for recorded Kokoro briefings and achievements. **Milestones + results** adds spoken updates from your browser. Choose a voice and try both preview buttons. The guide starts off. Browser voices vary and online voices can send the spoken text to the browser’s speech provider. Recorded milestones play from this site. There is no microphone input.

## Your first shift

1. Choose **Guided tour** to work through the first incident. For independent play, select **Start campaign** or choose any of the 28 cluster levels.
2. Use **Auto-wire** and start training. Read **Goal**, **Now** and **Next**. Run a baseline test before changing anything.
3. Inspect hardware in 2D or 3D and follow the heat map. Use the controls or type `help` in the simulated terminal. Try `tail train.log` to check how long training waits for input.
4. When the GPUs reach 100%, verify the fix. Repeat the step timer after the last change and compare it with a synthetic run. The recovery panel shows missing evidence and the points at stake.
5. Open the report or replay. Step through each decision and compare GPU use, network traffic, storage latency, power and estimated idle cost. You can save a result card or share the score.

Select the **nrack logo** to pause and return to the menu. **Sound** controls the fan ambience, cable clicks, optional typing and alerts.

### Try the simulated terminal

In level 1, start training, then enter `ssh gpu-07` and `tail train.log`. How much time is spent waiting for input? Compare the readings below, change one setting and check again. The storage examples show local scratch activity. Use the level’s own tests to investigate a remote file server. Use the recovery checklist for the tests that earn verification points.

| In-game command | What to look for |
| --- | --- |
| `lscpu` | How many logical CPUs are available to feed the GPUs? |
| `nvidia-smi -L` | Which GPUs does this node have? |
| `nvidia-smi --query-gpu=index,name,utilization.gpu,power.draw --format=csv` | Do the GPUs show similar load and power draw? |
| `nvidia-smi dmon -s pu -c 3` | Does the pattern persist across three samples? |
| `lsblk -o NAME,SIZE,MOUNTPOINT` | Which block device backs the volume? |
| `iostat -xz 1 3` | Compare request rate, queueing and latency. A busy SSD can still have spare capacity. |
| `fio --readonly --name=probe --rw=randread --bs=4k --direct=1 --ioengine=libaio --iodepth=16` | How do IOPS and bandwidth change when you switch just the block size from `4k` to `1M`? |

Type `diagnostics` to pick an editable example. These extra readings are free practice. In level 1, bare `nvidia-smi` and `fio` still run the timed incident tests. Type `help` for the current phase. Tab completes a command. Up and Down recall earlier commands in this session. The game accepts a limited set of commands and flags. Everything runs in the simulation. The prompt has no operating-system shell, real SSH connection or disk access. The sample `fio` job is for the game only.

## From one rack to a GPU hall

Open **Choose level** to jump straight to any assignment. The videos above show the original 12-level campaign.

| Track | What you do |
| --- | --- |
| Core · 1–12 | Diagnose training stalls, repair networks, manage storage and schedule workloads. |
| Facilities · 13–16 | Trace hot inlets, tune GPU power caps, isolate failing hardware and keep cooling online after an ice storm takes down a utility line. |
| Solutions Architect · 17–19 | Build a 42U rack, plan an eight-rack pod and size a hybrid-cooled GB200 hall. Test loss of a feed, a spine or a cooling module before handover. |
| Inference · 20–28 | Serve chat, documents, code, captions and APIs. Balance latency, batching, model fit, KV cache, handoff bandwidth, cost, readiness and failover. |

Replay an assignment for another fault or customer brief. **Hardware** links to technical references. Site limits, performance curves, prices and incident timelines are part of the simulation. Real facilities work requires qualified site teams.

## More ways to play

- **Sandbox** lets you build a custom cluster, inject faults and test repairs without scoring. Try **Mystery** to uncover one, two or three faults depending on difficulty.
- **Daily challenge** starts a new incident at midnight UTC. Beat your score or finish faster to break a tie.
- **Career** tracks ten ranks and fifteen achievements. Improve your best scores to move from Junior Technician to Principal AI Architect.
- **Interview practice** offers 60 timed questions. The **Parts guide** explains the hardware.

## Accounts and privacy

[Firebase Hosting](https://nrack-play.web.app/) supports Google or username and password sign-in. Save your username and password in a password manager.

After you sign in or create an account, the dialog closes. Select your username or Google display name at the top right to reopen **Player account** or sign out. Long names may appear shortened on small screens.

The **cloud icon** beside your name shows whether the game is saving, synced or offline. Tap it in the main menu or during a cluster level for automatic save details and **Sync now**. The private checkpoint and public rankings have separate controls under **Sync & rankings**.

**Set up recovery before you forget your password.** Sign in with your username, select your name → **Set up recovery**, verify your password and select **Link Google for recovery**. Choose a Google account you control that has no other nrack profile. This gives it access to the same saved progress and lets it reset your password.

If you forget your password, select **Sign in → Forgot password? → Sign in with linked Google**, then **Reset with Google**. Enter a new password twice and verify the linked Google account. If you still know your password, select your name → **Change password**. An unlinked Google login opens a separate profile. A username with no prior link has no reset method.

### Continue on another device

1. Sign in on [the main site](https://nrack-play.web.app/) **before** starting. If you played under this account in an earlier version, first open the updated game in that same browser on the same site.
2. Wait for the cloud to show **Synced** before switching devices. Pending changes may exist only on this device. If you go offline, reconnect in the same browser on the same device. The game retries automatically.
3. Sign in to the same account on the other device, let sync finish and reopen the activity. Timed cluster runs resume paused. A daily incident expires at midnight UTC.

| Progress | What follows your account |
| --- | --- |
| Cluster levels 1–28 | Best scores, play counts, faults, achievements, interview practice and a checkpoint for each unfinished level |
| Specialist missions 29–88 | Best scores, play counts, unfinished attempts and weekly and monthly challenges |
| Zero to AI Factory | The design and decisions that rebuild your plant, contracts, finances and operating history |
| Academy | Card grades and review dates, recent activity, daily goals, unfinished exam and best result |
| Other activities | Daily challenge scores and today's unfinished challenge, repair and terminal tickets, hardware bench designs and secret badges |

Higher scores survive replays. When two devices change the same factory or unfinished run, the newer save takes priority. Finish syncing on one device before continuing on another. If two factory histories diverge, check the menu for **Other factory save** on the device that detected the conflict. That alternate copy stays on that device.

**Guest saves stay separate.** The [GitHub Pages mirror](https://bhbmaster.github.io/nrack-play/) and offline launches support guest play. Each site and browser has its own storage. Signing in leaves guest progress where it was. On the same Firebase site and browser, choose **Import guest save** on the signed-in main menu to copy your own guest progress. Higher scores win and existing account runs, factory and bench take priority. The original guest game stays here. Clearing site data can erase guest or unsynced progress. Sign-out leaves local copies on the device.

**Private practice.** Your settings, typed terminal commands, terminal logs, replays, inbox, undo history, certificate name and postmortem notes stay out of cloud saves. Download a report or certificate yourself if you want a copy. Sandbox and custom challenges are practice only.

**Sync & rankings** also offers one optional private checkpoint. Save a snapshot of one unfinished cluster level, a factory or specialist bests. Uploading another selection replaces the slot. Restoring specialist bests keeps the higher scores. Deleting this slot leaves automatic saves intact.

Public rankings are optional. Publishing shares a random rack identifier and the sum of your best scores on levels 1–28, up to 2,800 points. The game displays ten entries at a time. These self-reported scores are for friendly competition. You can update or remove your entry under **Sync & rankings**. The factory, specialist practice and learning history are scored separately.

### What the operator can see

Firebase handles sign-in and stores synced game progress. The operator has access to account and game records. An encrypted daily backup to private Dropbox storage covers synced progress, the optional private checkpoint and limited account metadata including email addresses. The scheduled job keeps up to 30 successful snapshots. It excludes passwords, password hashes, login sessions, public listings and device-only data.

The private operator dashboard shows activity estimates, statistics for all 88 levels, progress summaries for the other activities and pseudonymous rankings. [Public visitor counts](https://nrack-play.web.app/?stats) use Abacus and a local browser flag. They are approximate. The game sends no player ID, score or terminal history to the counter. Do Not Track and Global Privacy Control suppress counting.

## How the repositories fit together

| Repository | Purpose |
| --- | --- |
| `bhbmaster/nrack` · private | The main project holds readable source, development history, internal guides, tests and build tools. |
| [bhbmaster/nrack-play](https://github.com/bhbmaster/nrack-play) · public | This repository contains the playable export and [finished videos](https://github.com/bhbmaster/nrack-play/tree/main/videos). GitHub Pages serves `main`. The same build is deployed separately to Firebase Hosting. |

Public history starts with the minified v0.7.1 export. Each [game release](https://github.com/bhbmaster/nrack-play/releases) contains the playable bundle, HTML, styles, assets and license notices. The build leaves out source maps and development hooks. The game runs in the browser, so its delivered files are visible.

## License and credits

© 2026 bhbmaster. All rights reserved. You may play on the official sites for personal, noncommercial use and share game links and generated result cards. Read the [nrack Proprietary License](LICENSE.txt) before reusing any part of the game. To ask for permission, [open an issue](https://github.com/bhbmaster/nrack-play/issues/new) describing your intended use. Issues are public, so omit private details.

Bundled components keep their own licenses. [three.js](assets/three-LICENSE.txt) uses the MIT License. [Inter](assets/inter-LICENSE.txt) and [Space Grotesk](assets/space-grotesk-LICENSE.txt) use the SIL Open Font License 1.1.

nrack is an independent study game, unaffiliated with NVIDIA. Hardware rates and prices include estimates.
