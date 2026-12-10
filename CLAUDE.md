# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repository Overview

Personal PC build and home-lab planning, in French markdown:

- [Manual Benchmark.md](Manual%20Benchmark.md) — parts list and budget (EUR). AMD build: Ryzen 9 9950X3D2, RX 7900 XTX 24 GB, 96 GB DDR5-5200, SN850X 4 TB.
- [Guide de Montage.md](Guide%20de%20Montage.md) — hardware assembly.
- [Guide Installation Poste Windows.md](Guide%20Installation%20Poste%20Windows.md) — **current** main-PC setup (v4, Dec 2026): Windows 11 host, WSL2 + Docker Desktop, VMware Workstation pentest lab, local AI (LM Studio, Claude Code on local models, Open WebUI, Playwright MCP, ComfyUI).
- [Guide Installation Lab.md](Guide%20Installation%20Lab.md) — v3. Part A (Proxmox on the main PC) is **obsolete**; parts B/C (laptop: Wazuh SOC, OPNsense, WireGuard, network phases) are still valid.
- [Architecture Lab.md](Architecture%20Lab.md) — v2 architecture rationale; main-PC sections superseded by the v4 guide.

## Conventions

- Write in French, informal "tu", with ☐ checklists and ✅ Vérifier blocks.
- Local-model names and versions go stale fast: date any recommendation and tell the reader to check for newer ones.
