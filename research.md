---
title: Research
permalink: /research/
---

# Research

Our group builds and tests wireless networking and mobile computing systems on both custom and off-the-shelf hardware. Our research spans [AI for Wireless](#ai-for-wireless), [Wireless for AI](#wireless-for-ai), [Smart Glasses](#smart-glasses), and [Pervasive Low-Power IoT](#pervasive-low-power-iot). Each section highlights selected work. See [Publications](/publications/) for the full list.

<figure class="research-fig">
<div class="fig-scroll">{% include research/overview.svg %}</div>
<figcaption>AI helps us model wireless networks, and wireless signals help AI sense the physical world. Smart glasses can show us where coverage is strong and use what they see to keep us connected.</figcaption>
</figure>

## AI for Wireless

Future wireless systems will be extraordinarily complex, and we believe AI should be designed into them from the ground up rather than bolted on afterward — an *AI-native* approach in which learning is a first-class part of how a system communicates, localizes, and senses. Much like robotics, wireless has to cope with data that is scarce, high-dimensional, and highly diverse, largely because the radio environment itself is so complex. Our work therefore starts by building *radio twins*: physics-grounded, learnable simulations of the wireless environment that can generate large amounts of synthetic data on demand. On top of this foundation, we design AI-native networks that can be trained from synthetic data, real-world measurements, or both — for example, predicting mmWave beams for XR users before a blockage happens.

<figure class="research-fig">
<div class="fig-scroll">{% include research/ai-native.svg %}</div>
<figcaption>The AI-native loop. LLM agents turn an intent into a radio twin and a runnable simulation, then learn from what they observe. The twin generates synthetic data for AI-native networks and sensing, and real measurements flow back to keep it calibrated.</figcaption>
</figure>

Most recently, we have put *LLM agents* into this loop. Setting up a valid wireless experiment means keeping scene geometry, radio materials, device placement, channel assumptions, and PHY settings consistent with one another, which normally takes an expert days. Our agents take a natural-language request, build the radio twin, run the simulation, and check the result for physical plausibility. Each failure is turned into a reusable skill, so the agents improve with every experiment. Because the radio twin is interactive, an agent can act within it, observe how the radio world responds, and improve from that feedback — closing the loop between simulation and reality.

Learning also reaches into the core functions of a radio. We use generative models to discover waveforms directly from bits, so that the transmitter and receiver learn how to communicate over the channel they face instead of relying on a hand-designed modulation. We also use language-model-style reasoning to understand and improve indoor localization, deep learning to track devices across protocols, neural machine translation to bridge technologies that speak different "languages," and reinforcement learning to design antennas.

<div class="thrust-works" markdown="1">
**Representative work**

- *Agentic networks* — [AutoNetSim](https://pervasive-intelligence-lab.github.io/agentic-sionna/) (ICNP'26)
- *Radio twins and neural RF fields* — [NeRF2](https://xpengzhao.github.io/NeRF2/) (MobiCom'23), [RadioSight](https://pervasive-intelligence-lab.github.io/radiosight/) (MobiCom'26), RadioTwin (DySPAN'25), RIS-NeRF2 (INFOCOM'25 / TMC'26)
- *Multi-band measurements* — [RF Rendering Benchmark](https://arxiv.org/abs/2612.08298) (arXiv preprint, 2026)
- *AI for localization* — [AirLog](https://arxiv.org/abs/2609.31864) (arXiv preprint, 2026), LocGPT (MobiSys'24), [iArk](https://www.youtube.com/watch?v=-zrk6UHad0w) (MobiSys'20)
- *AI for communication* — [G-Wave](https://arxiv.org/abs/2611.29885) (waveform discovery, arXiv'26), XiTuXi (SenSys'23), Transfer Beamforming (INFOCOM'23), ColiCode (MobiCom'21)
</div>

## Wireless for AI

<figure class="research-fig">
<div class="fig-scroll">{% include research/sensing.svg %}</div>
<figcaption>Ordinary signals from commodity devices, combined with physics-aware learning and computation inside the hardware itself, tell AI where people are, how they move, what is happening, and what is around them.</figcaption>
</figure>

For AI to act in the physical world, it needs to perceive that world — and the signals that already surround us carry far more information than they were designed for. We build systems that turn ordinary radio, acoustic, and vibration signals into senses for AI: fusing radio with vision so that radios can effectively "see," sensing fine-grained motion and gestures with the microphones and speakers already in everyday devices, guiding robots with embedded acoustic signals, and reading subtle vibrations that reveal what is happening around a sensor. We are also building agents that interpret IoT sensing data to support health and daily life.

Wireless hardware can do more than collect data for AI; it can compute for it. We build *physical neural networks* that run inference directly in the radio-frequency and optical domains, so that sensing and learning happen in the same place, at a fraction of the energy of digital processing.

At the scale of the network, wireless is becoming AI infrastructure in its own right. In the *AI-RAN* vision, the accelerated computing that runs the radio access network can also host AI workloads at the edge (*AI-on-RAN*), turning cell sites into distributed inference nodes close to users and sensors. We are exploring how to co-design radio and AI on this shared infrastructure, so that one network can communicate, sense, and compute for AI at the same time.

<div class="thrust-works" markdown="1">
**Representative work**

- *Wireless sensing for physical AI* — RFCamera (SECON'20), [LeakyFeeder](https://leekyfeeder.github.io/results/) (SenSys'25), [MetaSonic](https://anplus.github.io/metasonic/) (RAL'25), Ultrasound Localization (MobiCom'19)
- *Radar simulation for human sensing* — [HumaRadar](https://arxiv.org/abs/2612.15604) (arXiv preprint, 2026)
- *Vibration sensing* — mmWave (TMC'24), RFID (INFOCOM'19)
- *In-sensor computing* — RF Neural Networks (MobiHoc'24), Binary Optical ML (MobiCom'24)
</div>

## Smart Glasses

**We see smart glasses as the next smartphone and the most natural way to interact with AI assistants.** Imagine looking at your phone and asking, “Which button do I tap?” An assistant that sees what you see could point right to it. We want that kind of help to be available all day, wherever you look.

<figure class="research-fig glasses-fig">
{% include research/smart-glasses.svg %}
<figcaption>On the left, RadioLens maps signal strength in color. The solid line shows a reflected path that RadioSight can use when someone blocks the direct path. On the right, GlassGround tests whether an agent can locate a button on a phone.</figcaption>
</figure>

**Efficient AI on glasses.** Capturing and processing video continuously drains a small battery. EventBridgeVLM uses a low-power event camera to track changes in the scene and trigger a color image only when needed. The changes between images also tell the vision-language model what moved.

**Making radio signals visible.** With RadioLens, you can see wireless coverage overlaid on the room around you. As you walk through the room, you can spot where the signal weakens and see how those areas line up with walls and furniture.

**Environment-aware communication.** RadioSight uses cameras and head tracking on smart glasses to follow the wearer and nearby people. An edge server aligns these observations with radio measurements in a *radio twin* of the room. If someone is about to block the direct 28 GHz signal, the twin predicts which reflected path can carry it. The network can then switch beams before the connection weakens.

**AI agents on glasses.** A graphical user interface (GUI) agent looking through glasses often sees a phone screen at an angle or through glare. GlassGround pairs these camera views with screenshots of the same tasks. We use those pairs to measure and improve how accurately an agent can locate the button or icon you need. Our broader goal is to build agents that can guide you through tasks across devices and in the physical world.

<div class="thrust-works" markdown="1">
**Representative work**

- *Low-power vision* — [EventBridgeVLM](https://arxiv.org/abs/2612.03156) (arXiv preprint, 2026)
- *Radio visualization* — [RadioLens](https://dl.acm.org/doi/abs/10.1145/3860945.3860948) (ACM GetMobile, 2026)
- *Environment-aware mmWave communication* — [RadioSight](https://pervasive-intelligence-lab.github.io/radiosight/) (ACM MobiCom, 2026)
- *GUI grounding* — [GlassGround](https://arxiv.org/abs/2611.33760) (arXiv preprint, 2026)
</div>

## Pervasive Low-Power IoT

<figure class="research-fig">
<div class="fig-scroll">{% include research/iot.svg %}</div>
<figcaption>Three ways we stretch off-the-shelf low-power devices: reading many tags at once, reaching into concrete, water, and the body, and letting different technologies talk directly.</figcaption>
</figure>

Billions of devices are already deployed around us — RFID tags, NFC chips, backscatter radios — yet each was designed for a single narrow task. We stretch these off-the-shelf, ultra-low-power devices far beyond their original specifications, turning them into a connectivity fabric that reaches places conventional networks cannot. This work makes RFID systems faster and more scalable, pushes communication into challenging media such as concrete, water, and the human body, and lets heterogeneous technologies that were never meant to interoperate — WiFi, RFID, NFC, AM radio, and smartphones — talk directly to one another.

Deploying devices everywhere also means they must be trustworthy everywhere. We identify devices by the physical-layer fingerprints they cannot fake, expose side channels through which ordinary hardware can be coerced into leaking or accepting signals, and use metasurfaces to protect people's privacy against wireless sensing — all without new hardware. The goal is ubiquitous, near-zero-power, trustworthy connectivity woven invisibly into the physical world.

<div class="thrust-works" markdown="1">
**Representative work**

- *Efficient RFID* — RFID+ (NSDI'24), Hash Protocol (MobiCom'17, INFOCOM'19)
- *IoT in challenging media* — Air–Water (MobiCom'24), [In-Concrete](https://anplus.github.io/In-concrete-Backscatter/) (SIGCOMM'22), In-Vivo (INFOCOM'21)
- *Cross-technology communication* — WiFi–RFID (MobiCom'18), RFID–AM Radio (ToN'22), [NFC–Smartphone](https://donghui-dai.github.io/magcode/) (MobiCom'23)
- *Trustworthy deployment* — RF-DNA (MobiCom'22), NFChain (INFOCOM'23), [Audio Injection](https://anplus.github.io/magsound/) (S&P'23), [RF-Parrot](https://genglinwang.github.io/RFRA4audio/) (INFOCOM'24), MetaRFence (INFOCOM'25 / TMC'26)
</div>
