# keytag

A small personal tool that adds **BPM** and **musical key** to songs in an Apple Music
library, to make planning DJ-style mixes easier (harmonic mixing with the Camelot wheel).

- BPM is written to Music's own **BPM** field.
- Key is written to **Grouping** as a Camelot code plus key name, e.g. `8A · Am`.
- Fields you've already filled in are never overwritten, and every change can be undone.

BPM and key data by [GetSongBPM](https://getsongbpm.com).

## Mixing with Camelot codes

Songs blend smoothly when their codes are:
- the **same** (8A → 8A)
- **one step up or down, same letter** (8A → 7A or 9A)
- **same number, other letter** (8A ↔ 8B, relative major/minor)

| Camelot | Minor (A) | Camelot | Major (B) |
|---|---|---|---|
| 1A | A♭m | 1B | B |
| 2A | E♭m | 2B | F♯ |
| 3A | B♭m | 3B | D♭ |
| 4A | Fm | 4B | A♭ |
| 5A | Cm | 5B | E♭ |
| 6A | Gm | 6B | B♭ |
| 7A | Dm | 7B | F |
| 8A | Am | 8B | C |
| 9A | Em | 9B | G |
| 10A | Bm | 10B | D |
| 11A | F♯m | 11B | A |
| 12A | D♭m | 12B | E |

---

Song tempo and key data provided by <a href="https://getsongbpm.com">GetSongBPM.com</a>.
