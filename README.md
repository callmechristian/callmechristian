# Christian Simăn-Cherecheș

Founder of Goose Data. I take products from idea to production: neural nets on microcontrollers, reinforcement learning for quantum links, and now AI products. I pick the right AI for each job, from frontier and open models (Claude, DeepSeek, GLM, Qwen) to local models, classifiers, small neural nets and media models. How I build with AI is part of the craft.

Kraków, Poland (my eighth country; I speak six languages) · [Website](https://callmechristian.github.io) · [LinkedIn](https://www.linkedin.com/in/simanchristian)

## Goose Data

I founded it in December 2024 as ChoiceFirst, a consumer privacy app that 28DIGITAL (EIT Digital) invested in through its [MentorMe](https://28digital.eu/mentor-me/) accelerator. In 2026 I reframed it as a cybersecurity-compliance bridge for suppliers and pitched it in China; talking to the suppliers afterwards showed it was a non-issue for them, so I dropped it. I concluded that privacy is dead, the title of my Cynergy talk, and pivoted the company to two products:

**[Testosaurus](https://testosaurus.dev)** is the main bet. Beta testers report what frustrates them; Testosaurus groups and ranks the reports so your coding agent can ship the fix as a tested pull request. Live SaaS, free for one app. The [Claude Code plugin](https://github.com/testosaurus-dev/testosaurus-plugin) is open source.

**[Zimzo](https://zimzo.app)**: AI photo and video effects for consumers, starting from an ordinary phone snapshot. On the web and Android.

From the privacy days, the tracker-blocking engine is open source: [cf-cloak](https://github.com/choicefirst/cf-cloak).

## How I work

**[GoOSe](https://github.com/callmechristian/goose-desktop)** is my own AI-first Linux desktop (open source), and it is where the work happens. A voice agent reads my mail and keeps my notes. Each task goes to the model that fits it on cost and quality (Claude, Codex, GLM or a local model), and the system replays its own runs to improve itself. Tests and builds run on a home server. Most of the commits in my graph this year came out of that setup.

Also:

- [Gatelet](https://github.com/callmechristian/gatelet), an open-source link gate, live at [gatelet.app](https://gatelet.app)
- a multi-store commerce engine on Vendure (private for now)
- talks: ["Privacy is Dead"](https://28digital.eu/newsroom/events/2026/cynergy-2026/) at 28DIGITAL's Cynergy 2026 (Bucharest Tech Week), and the 28DIGITAL Master School graduation (Aalto, November 2026) on my Erasmus for Young Entrepreneurs exchange as Entrepreneur in Residence at [Ingram Technologies](https://ingram.tech/team), Brussels
- AI and security masterclasses for the startups in 28DIGITAL's MentorMe programme

## Research and earlier work

- **Quantum communication** (KTH master's thesis, 2024, with I3S-CNRS): reinforcement-learning agents (PPO, DDPG) that keep qubit error rates down in a simulation of a photonic entanglement experiment over optical fibre, with temperature and wind modelled from real weather data. [Thesis](https://urn.kb.se/resolve?urn=urn:nbn:se:kth:diva-360324) · [code](https://github.com/callmechristian/qnctrl)
- **Gesture-to-infrared control** (bachelor thesis; first-author IEEE paper, ICCC 2022, 12 citations): hand-gesture recognition on a Raspberry Pi 4B that drives infrared remote signals. [Paper](https://doi.org/10.1109/ICCC54292.2022.9805963) · [code](https://github.com/callmechristian/irmr)
- **Edge AI**: a heart-sound classifier (1-D CNN, 16-bit fixed point) running on an STM32 microcontroller in 135 ms per second of audio ([heartbeat-detector-stm32](https://github.com/callmechristian/heartbeat-detector-stm32)), and benchmarks of ImageNet models on constrained hardware ([nn-on-edge-simulation-benchmarks](https://github.com/callmechristian/nn-on-edge-simulation-benchmarks)).
