# Hi, I'm Eduardo Ordoñez (`@tirasmisu`)

CS grad (B.S. Computer Science, University of North Florida) and Founder of [Ordonez Technologies](https://ordoneztechnologies.com/) based in Jacksonville, FL. I built and operate [Nemesis](https://nemesisbot.xyz/), a 30,000+ user Node.js and Rust-tested SaaS platform saving staff teams 150 hours every week, while holding a 100% NPS technical role at Apple. Focused on scalable backends, bare-metal Rust, and token-efficient AI automation.

## Featured Projects

### [Nemesis](https://nemesisbot.xyz/) (`nemesisbot.xyz`)
Hosted Discord moderation, audit logging, DM support tickets, raid protection, and XP leveling SaaS serving 30,000+ users and partnered communities like Tranium.

- **30,000+ users** in production, saving moderation teams **150 hours weekly**
- **22 of 28 modules free forever** with no member cap, no time limit, and no card
- **No Administrator permission**: uses 25 individual scoped permissions (4 required groups)
- **69 slash commands and 6 context menus** (75 total), plus direct MEE6 XP import via `/importxp`
- **Stack:** Sharded Node.js, Express, MongoDB, discord.js, Linux, PM2, Jest & Rust regression tests

[Website](https://nemesisbot.xyz/) · [Architecture Repo](https://github.com/tirasmisu/nemesis-architecture) · [Website Repo](https://github.com/tirasmisu/nemesis-website) · [Features](https://nemesisbot.xyz/features) · [Compare](https://nemesisbot.xyz/compare) · [Pricing](https://nemesisbot.xyz/pricing)

### [Rustex OS](https://github.com/tirasmisu/rustex-os)
Custom phone operating system written from the top down in `no_std` Rust for the Vortex V3 flip phone (MediaTek MT6739 ARMv7, 2 GB RAM, keypad + hinge). Zero Android framework, zero libc, zero Java.

- Custom `vortex-init` PID 1 and raw ARM syscall UI with **adaptive dual-display refresh** (240x320 main + 128x128 outer, pipelined DBI transfers) that scales smoothly during interaction and throttles/sleeps when idle for high battery efficiency
- **Deep-sleep standby power engineering**: true suspend/wake via hall-sensor hinge interrupt, dark-phone cellular reachability without waking the radio or display, automatic audio codec power-down, and fast-charge DTB fix (`SwitchCharging`, 845 mA)
- **Live cellular stack**: voice call audio (speaker, mute, Sound/Vibrate/Silent ringer modes), SMS, contacts, persistent `nvdata` settings, and verified IPv4/IPv6 packet data

### [StarBurst Technologies](https://github.com/tirasmisu/starburst-technologies)
Pure Rust core library (`starburst-core`), CLI, Axum web dashboard, and Particle Boron LTE/BLE firmware for controlling fiber and copper verification relays.

- Async Particle Cloud LTE client with offline simulation mode for hardware-free testing
- Shared wire protocol (`on`, `off`, `toggle`, timed `pulse`, `all:off`) across LTE Cloud and BLE GATT
- Local Axum web dashboard and CLI for real-time desktop and mobile browser control

## Links & Contact

- **Portfolio:** [eduardoordonez.com](https://eduardoordonez.com/)
- **Company:** [ordoneztechnologies.com](https://ordoneztechnologies.com/)
- **LinkedIn:** [linkedin.com/in/Eduardo-Ordonez](https://linkedin.com/in/Eduardo-Ordonez)
- **Email:** Eduardo@EduardoOrdonez.com
- **Discord:** `buff_`
- **Fun fact:** I can solve a Rubik's cube in under a minute.