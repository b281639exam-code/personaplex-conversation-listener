# PersonaPlex conversation listener

An interactive listener for **1,120 self-generated conversations** produced by seven PersonaPlex model conditions. The corpus contains 160 recordings per condition across eight matched conversational scenarios.

**[Open the conversation listener](https://b281639exam-code.github.io/personaplex-conversation-listener/)**

This repository accompanies the MSc dissertation *Auxiliary Adaptation of Full-Duplex Speech Models for Conversational Coordination*.

## Using the listener

The listener opens with recordings grouped into matched comparison blocks. Each block shares a scenario, random seed, role order, and pair of voices.

1. Use **Model** or **Scenario** to narrow the corpus.
2. Use the voice controls to filter by accent, gender pairing, or pitch.
3. Under **Matched sets contain**, select conditions that must occur in the same comparison block. This is useful for listening to matched model outputs side by side.
4. Under **Transcript words**, enter one or more words and set their minimum frequency. Every entered word must occur at least that many times.
5. Select the star beside a recording to save it as a favourite in the current browser. The listener stores favourites locally and does not transmit them.

Only one recording plays at a time. Search and filtering happen entirely in the browser.

## Corpus design

| Condition | Description |
| --- | --- |
| Base PersonaPlex | Unadapted baseline |
| Generation control | Generation fine-tuning without an auxiliary turn-taking objective |
| DA MFL λ0.3 | Dialogue-act objective with lighter weighting |
| DA MFL λ2 | Dialogue-act objective with stronger weighting |
| DualTurn gw0.3 | Future-activity objective with generation weight 0.3 |
| Base-start joint λ2 | Dialogue-act and future-activity objectives trained jointly from the base model |
| Curriculum joint λ2 | Joint training initialised from a DualTurn-adapted checkpoint |

The eight scenarios cover device troubleshooting, event debriefing, household repair, picnic planning, recipe planning, study coordination, travel planning, and volunteer-shift planning. Voice assignments were balanced across metadata-based accent groups, gender labels, and pitch positions.

The recordings are synthetic research outputs, not recordings of human conversations. Generated speech may contain transcription errors, repetition, instability, or other model artefacts.

## Repository structure

```text
.
├── index.html     # Self-contained listener, metadata, and transcripts
└── audio/         # Stereo AAC recordings, organised by scenario and matched block
```

The site is static: it has no backend, tracking, analytics, or data collection.

## Running locally

Browsers may restrict audio loaded directly from a local HTML file, so serve the repository over HTTP:

```sh
git clone https://github.com/b281639exam-code/personaplex-conversation-listener.git
cd personaplex-conversation-listener
python3 -m http.server 8000
```

Then open [http://localhost:8000](http://localhost:8000).

## Citation

During anonymous examination, please cite the accompanying dissertation as:

> B281639 (2026). *Auxiliary Adaptation of Full-Duplex Speech Models for Conversational Coordination*. MSc dissertation, University of Edinburgh.

GitHub also exposes structured citation metadata from [`CITATION.cff`](CITATION.cff).

## Rights

The recordings are made publicly available for research inspection. No additional licence for redistribution, modification, or commercial reuse is granted by this repository.
