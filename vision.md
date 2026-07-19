**My Homelab & Home Automation Setup**

At home, I run a homelab built around a Raspberry Pi and a QNAP NAS, which handles Home Assistant for home automation and a personal music server (accessible remotely).

For local AI and automation, I use a Mac mini running OpenClaw.

My smart home devices connect through a mix of hubs and protocols: SLZB (Zigbee), Philips Hue, Tuya, and Somfy TaHoma.

For networking, I use a GL.iNet Flint 3 as my main gateway — bypassing the ISP box entirely — to expose my services via NAT and WireGuard VPN. I also use a GL.iNet Slate 7 routers at different locations for secure VPN and travel access.

I also use a comete pro (rm-10) to access my Mac mini remotely
 
For redundancy and flexibility, I run Tailscale alongside WireGuard, connecting the Flint 3 and a GL.iNet Comet to select devices. 

I'm also experimenting with ESP32 devices to extend the automation further

Full network setup and documentation here: [github.com/scoulomb/home-assistant/tree/main/2025-new-gen-setup](https://github.com/scoulomb/home-assistant/tree/main/2025-new-gen-setup)

—

I’d like to share my home-lab experience with others — covering external access, how to bypass your ISP’s box (and why, specifically in France), and remote access to a local AI setup using GL.iNet routers, among other things.

I already share this with a colleague who’s now using the same setup as me but wants to go further. I also keep notes on GitHub, though mostly as personal documentation rather than a polished resource. I’m now planning to turn this into a proper blog, plus some short videos.

-----

Remote AI access via Onyx — see [Local AI remote access](../ACS-sre-manager/learn/AI/Nvidia-self-hosted-local-managed-ai/self-hosted-local-managed-ai-concept-remote-access.md)

<!-- OK:19 jul 3:20 am fully ccl -->