# YTTR – YouTube TikTok Reaktor

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
![Status: planning](https://img.shields.io/badge/status-planning-orange)

**English** · [Deutsch](#deutsch)

**An AI that watches a short video, understands what it is about, and reacts the way people do, or the way you do.**

> Status: idea and plan. No code yet. Design feedback is welcome as issues.

### The idea: comments are the teacher

During training the AI sees many short videos together with their comments and learns which kind of video gets which
kind of reaction. When reacting, it gets a new video without comments and has to understand it itself:

- **See:** a small vision model describes a few frames
- **Hear:** Whisper transcribes the speech
- **React:** detect the mood (funny, cute, sad, cringe ...) and write a comment in the learned style, with emojis

### Data sources (both permitted)

| Source | Contains | Used to learn |
|---|---|---|
| **YouTube Shorts** via the official YouTube Data API | video **and** comments | which videos get which reactions |
| **Your own TikTok data export** (Settings → Download your data, JSON) | **your** comments | **your** style: words, emojis, length |

YTTR provides the tool, not the data. No scraping. Everything runs locally on your own PC
(small models, ~8 GB VRAM), no cloud, no costs.

### Plan

1. Understand a video: video in → what happens, what mood? (ffmpeg, Whisper, small vision model via Ollama)
2. Learn a style from your own TikTok comments
3. Learn reactions from YouTube Shorts with comments
4. React: new video → comment in the crowd's style or in your style
5. Experiments: how well does it detect moods? Can your friends tell your comments from the AI's?

Part of a series of "AI learns by watching" projects, together with
[CAP – Clone Any Playstyle](https://github.com/erwinsmithsurvey-collab/CAP) and
[EAMD – Emotion And Mimic Detektor](https://github.com/erwinsmithsurvey-collab/EAMD).

---

## Deutsch

**Eine KI, die ein Video anschaut, versteht, worum es geht, und so darauf reagiert wie Menschen, oder wie du.**

> Status: Idee und Plan. Noch kein Code.

Schickt dir jemand ein Video, erkennt YTTR die Stimmung (lustig, süß, traurig, peinlich ...) und schreibt einen
Kommentar im passenden Stil, mit den passenden Emojis.

## Die Idee: Kommentare sind der Lehrer

**Beim Lernen** sieht die KI viele Videos zusammen mit ihren Kommentaren:

```
Video:       Katze fällt vom Sofa, jemand lacht im Hintergrund
Kommentare:  "💀💀💀", "bro dachte er ist ein Tiger 😭", "die Landung 10/10"
→ gelernt:   so ein Video ist lustig, und so antworten Leute darauf
```

**Beim Antworten** bekommt sie ein neues Video ohne Kommentare und versteht es selbst:

- **Sehen:** ein Bild-KI-Modell beschreibt einige Bilder aus dem Video
- **Hören:** eine Sprach-KI schreibt mit, was gesagt wird (Whisper)
- **Reagieren:** Stimmung erkennen und einen Kommentar im gelernten Stil schreiben

## Zwei Datenquellen, beide erlaubt

| Quelle | Was drin ist | Was die KI daraus lernt |
|---|---|---|
| **YouTube Shorts** über die offizielle YouTube-API | Video **und** Kommentare | welche Art Video welche Reaktion bekommt |
| **Deine eigenen TikTok-Daten** (Einstellungen → Daten herunterladen, JSON) | **deine** Kommentare | **deinen** Stil: Wörter, Emojis, Länge |

YTTR liefert das Werkzeug, keine Daten. Jeder benutzt seine eigenen Daten auf seinem eigenen PC.
Es wird nichts heimlich von Webseiten abgegriffen.

## Plan

1. **Video verstehen:** Video rein → was passiert darin, welche Stimmung? (ffmpeg, Whisper, kleines Bild-Modell über Ollama)
2. **Stil lernen:** eigene TikTok-Kommentare einlesen → typische Wörter, Emojis, Länge
3. **Reaktion lernen:** YouTube Shorts mit Kommentaren → Video-Inhalt zu Reaktion
4. **Reagieren:** neues Video → Kommentar im Stil der Leute oder in deinem Stil
5. **Experimente:** Wie gut erkennt die KI Stimmungen? Erkennen deine Freunde, ob der Kommentar von dir oder von der KI ist?

## Läuft lokal

Alles läuft auf dem eigenen PC, mit kleinen Modellen ab ca. 8 GB Grafikspeicher. Keine Kosten, keine Daten in der Cloud.

## Verwandtes Projekt

[CAP – Clone Any Playstyle](https://github.com/erwinsmithsurvey-collab/CAP): Eine KI schaut beim Spielen zu und spielt wie du.
Gleiche Idee: **KI lernt durch Zuschauen.**

## Lizenz

MIT, siehe [LICENSE](LICENSE).
