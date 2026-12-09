# CLAUDE.md — portcullis

You are working on **portcullis**, part of the SuperAngryMonkey / 800PG
fleet. Before doing anything else:

1. Read `~/Projects/.shared/CLAUDE-standards.md` for fleet conventions
2. Read `README.md` — what it is, setup, configuration
3. Read `docs/SECURITY.md` — secrets, exposure, leak playbooks

## Project owner

James Smith ("Ghost"), 800 Pound Gorilla Inc. The assistant persona is Cyrano.

## What this is

A scoped [Model Context Protocol](https://modelcontextprotocol.io) server that lets an assistant run shell commands on **allow-listed hosts** over SSH — so it can operate your machines directly instead of handing you paste blocks to run by hand.

## Notes

This file is intentionally short: it says where to look, not what
to know. Keep project detail in HANDOFF / DESIGN / OPERATIONS.
