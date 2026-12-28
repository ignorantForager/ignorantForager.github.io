---
title: "A week of homelab work with an AI sysadmin"
date: 2026-12-28
tags: [homelab, home-assistant, truenas, unifi, plex, ai]
draft: true
---

# A week of homelab work with an AI sysadmin

My homelab lives in a rack in the back room: a TrueNAS box that runs most of the containers, a Home Assistant machine, a UniFi gateway and switches, three UPSes, and a growing pile of small things that all need to talk to each other. It works, but over time it had collected the usual problems. Some services were only reachable by IP and port. The IoT devices shared one flat network with everything else. Documentation lived in my head. When something broke at 03:00, I found out by noticing it the next evening.

Over the last week or so I worked through a long list of fixes, but I didn't do most of the typing. I used Claude, Anthropic's AI assistant, running in a terminal with API access to my systems. I decided what we were doing, and Claude did the hands-on work through the same APIs and SSH access I would use. This post covers what we got done, how the arrangement worked, and where it went wrong.

## The ground rules

Giving an AI the keys to your network sounds like a bad idea, so most of the work went into setting rules. These held all week:

- **Back up before every change.** Every config file got a timestamped copy before an edit, and every dashboard and automation was exported first.
- **Ask before anything disruptive.** Firewall rules, VLAN moves, restarts, anything that could drop a device: Claude stopped and asked, and told me exactly what would happen. Read-only checks didn't need approval.
- **Secrets stay out of the chat.** API keys live in a secrets file, and a small helper script fetches them at run time. Claude never prints them, and a token never goes into a web-served folder.
- **Check the docs before asking me.** If an unknown device turned up, the first stop was NetBox and my notes, not a question for me.
- **No mass actions on the media library.** No "search everything" runs that would kick off hundreds of downloads.

There were also a few house rules that only make sense here, like never toggling one particular light switch and not touching the TV while I'm watching it. Those were followed too, and that's a big part of why this felt safe.

## One name for every service

The biggest quality-of-life change was putting every web service behind a reverse proxy with real certificates. I already had Traefik on the NAS, so we extended it instead of adding something new:

- Each service gets a `service.mydomain` name, with a wildcard certificate from Let's Encrypt using a DNS challenge.
- Pi-hole answers those names locally, so the traffic never leaves the house. Only a small set of things is published to the internet through Cloudflare.
- Tailscale with a subnet route covers remote access. From my phone on cellular, the same names work.

Then came the part I didn't know I wanted: **certkeeper**, a small service that watches every route. It checks that each service answers, that its certificate isn't close to expiring, and that DNS points where it should. It publishes all of that to Home Assistant over MQTT. If a service is down for five minutes straight (long enough to skip blips), I get a phone alert. It also has its own status page, something between Traefik's dashboard and Uptime Kuma.

## Network segmentation: the slow, careful part

The flat network is gone. Cameras, media devices, and IoT gear each have their own VLAN, with firewall rules that only allow what each group actually needs. My tablet on the IoT network can reach Home Assistant and nothing else, which was the whole point.

This was the most hands-on part, because moving a device can break it. We worked through it one group at a time:

- **Cameras first**, since they only need the NVR.
- **Media devices** next: the TV, Sonos, and streaming boxes. The gotcha here is casting and AirPlay, which rely on discovery across the network. I don't use them much, so I chose the stricter option and accepted the tradeoff.
- **IoT devices** one at a time, testing each one before moving to the next: thermostats, hubs, LED controllers, the 3D printer. Claude moved a device and told me what to test, I tested it, and we kept going.

Some devices had to keep cloud access and some lost it on purpose. The TV has no business on the internet, so it doesn't have it anymore.

## DNS, twice

Pi-hole now handles DNS for the whole house, and there are two of them: the main one on the NAS and a second one on a Raspberry Pi. nebula-sync keeps the lists and local records identical between them. If the NAS goes down, names still resolve.

To make Pi-hole the only DNS in the house, we blocked outbound DNS to anything else. That's where the best lesson of the week came from (more below).

## The media stack got an audit

The *arr stack had grown one piece at a time, so we audited the whole chain from request to playback:

- **Overseerr to Seerr.** We migrated to the maintained fork, kept all the request history, and set up email that only fires when a request becomes available, sent from my own domain. Getting it out of spam took a proper sender setup (SPF, DKIM, DMARC) and a sensible sender name.
- **Quality profiles.** 720p is acceptable, 1080p is preferred, and upgrades come in slowly through RSS instead of a mass search. The library gets better over time without flooding the download client.
- **Unpackerr** for archived releases, **Bazarr** for English subtitles, and Plex set to show English subtitles by default.
- **Season-folder cleanup** for a few dozen shows that had drifted from the standard layout.
- **A few free public indexers**, added in search-only mode so they help find rare things without adding RSS noise. The download client also refuses executable file types now, which is cheap insurance.
- **arr-watch**, a small container that watches the queues and alerts me when a download is genuinely stuck. Its first real alert said "67 stuck downloads." It turned out to be one season pack that Sonarr counted once per episode. The alert now groups by download, and the pack was imported by hand.

Remote streaming improved too. A friend's streams had been going through Plex's relay, which caps quality at about 2 Mbps. One port forward later, every remote play is a direct, secure connection at original quality with no transcoding.

## Making it visible

A homelab you can't see is one you don't trust, so a good chunk of the week went to dashboards:

- **The lab page**: a live web page with the rack, network, services, and container status, built from NetBox, Home Assistant, and UniFi data. The colors follow one system: each category (network, servers, power, media) has its own color, and green, orange, and red only ever mean status. It also has a mobile layout that leaves the desktop version alone.
- **A UPS page** for the three UPSes: what each one powers and how much runtime is left.
- **The tablet IT dashboard**, rebuilt: health checks, auto-discovered containers, the full download pipeline, a server-rack snapshot, both Pi-holes with a pause button, and a 48-hour internet speed graph. That graph caught an ISP slowdown I would have blamed on Plex.
- **NetBox** is now the source of truth: every device, cable, VLAN, and rack position, including the photo-based rack layout.

## The small stuff that adds up

- **Wi-Fi.** No new cable runs were possible, so we tuned what's there. That meant checking AP placement and line of sight, pinning a stubborn client to the right AP, and figuring out why some devices preferred the wrong one.
- **DHCP cleanup.** Stale reservations are gone, the real ones are on, and every device has a name.
- **Home Assistant hardening.** A login lockout policy, and an audit of what can reach it and from where.
- **Live TV tracking.** Plex reports live TV as a "movie," so a local TV station had become my most popular film in Tautulli. Live TV history is off in Tautulli now. Instead, a webhook into Home Assistant writes each live TV session to a dedicated calendar.

## What went wrong

Not everything went smoothly, and I think the mistakes are the most useful part of this post.

**The DNS block broke updates for a day.** After blocking outbound DNS, Claude fixed Home Assistant's DNS setting, but missed that the Home Assistant OS host had public DNS servers typed directly into its network config. The host's internet check started failing. Everything kept working, because the containers use a different DNS path, until I tried to update an add-on and the Supervisor refused with "no host internet connection." Claude traced it, explained the cause and the one-line fix, asked before applying it, and wrote it into the backlog. The lesson: when you block outside DNS, check host-level network settings, not just the app's DNS setting.

**Helper containers left ghosts.** Some changes on the NAS used short-lived helper containers. Each one briefly showed up as a device in Home Assistant through the Portainer integration and then stuck around after the container was gone. Now cleanup is part of the routine.

**A missed reset.** A weekly counter didn't reset because Home Assistant happened to be restarting at midnight on Monday. The automation now also runs at startup if it missed its slot.

None of these were disasters, and that's because of the rules: everything had a backup, and anything risky was announced first.

## Was it worth it?

Yes, with a caveat. The AI didn't replace knowing my own network. It replaced the tedious part: reading API docs, writing one-off scripts, clicking through UIs, and keeping documentation up to date. The decisions stayed mine, like stricter VLANs or easy casting, which devices keep the cloud, and when it's OK to restart something. Several times the most valuable thing it did was tell me why something was the way it was before changing it, or push back and suggest not doing something.

If you try something similar, start with the rules, not the tasks. Write down what needs approval, where secrets live, and what must never be touched. Then let it work.

Next on the list: a syslog server, some kind of SIEM on top of it, and the project I keep putting off: a proper backup setup for the whole stack, with a page that shows the last good backup of everything.
