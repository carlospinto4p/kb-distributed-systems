---
title: Distributed Systems
type: hub
status: draft
tags: []
created: 2026-11-06
updated: 2026-11-29
---

# Distributed Systems

What is known about getting machines that fail and lose messages to agree,
order events and keep copies of data in step. Each topic has a hub note;
start there.

- [[concepts]]: time and ordering, quorums, consistency models, CAP.
- [[consensus]]: the consensus problem, why it is hard, Paxos and Raft.
- [[systems]]: Dynamo and Spanner, two systems that made opposite choices.
- [[questions]]: what the notes cannot answer yet.

How the notes connect, each box a note and each arrow a claim its notes
cite:

![[how-the-ideas-connect]]

Raw material waiting to be processed sits in `inbox/`; processed material is
in `sources/`, one note per paper or page.
