---
title: Research
permalink: /research/
---

# Research

Our group designs and builds wireless networking and mobile computing systems, validated through end-to-end implementations on custom hardware or off-the-shelf equipment. Our work is organized around three directions: **AI for Wireless**, which uses learning to model, design, and run radio systems; **Wireless for AI**, which turns radios into the senses, the compute, and the infrastructure of AI systems; and **Pervasive Low-Power IoT**, the connectivity fabric that grounds both in the physical world. Below are the major themes and selected publications from each. The complete list lives on the [Publications](/publications/) page.

<figure class="research-fig">
<div class="fig-scroll">{% include research/overview.svg %}</div>
<figcaption>How the three directions fit together: AI makes radios smarter, radios give AI perception, compute, and infrastructure, and pervasive low-power IoT connects both to the physical world.</figcaption>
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
- *AI for localization* — LocGPT (MobiSys'24), [iArk](https://www.youtube.com/watch?v=-zrk6UHad0w) (MobiSys'20)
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
- *Vibration sensing* — mmWave (TMC'24), RFID (INFOCOM'19)
- *In-sensor computing* — RF Neural Networks (MobiHoc'24), Binary Optical ML (MobiCom'24)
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
