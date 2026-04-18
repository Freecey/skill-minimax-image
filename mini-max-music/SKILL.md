---
name: mini-max-music
description: Generate music with MiniMax API - just say "génère une musique [style]"
trigger: génère une musique, generate music, créer musique, music generation, chanson, melody
requires_env:
  - MINIMAX_API_KEY
---

# MiniMax Music Generation

---

## Utilisation simple

Tu peux me demander directement :
- "Génère une musique pop joyeuse"
- "Créé une chanson folk mélancolique"  
- "Fais une musique électronique relaxante"

Je gère tout automatiquement — style + mood + paramètres API !

---

## Comment ça marche

1. **Tu donnes le style** : pop, rock, folk, jazz, electronic, classical, hiphop, rnb, country, metal, indie, ambient, lofi, dance, ballad
2. **Tu donnes le mood** : happy, melancholic, energetic, relaxing, romantic, dark, dreamy, uplifting
3. **Optionnel : lyrics** : tes propres paroles avec tags `[verse]`, `[chorus]`, etc.
4. **Optionnel : instrumental** : True pour musique sans voix

Je construis automatiquement le prompt API et génère le fichier MP3.

---

## Exemples de commandes

| Commande | Style | Mood | Prompt généré |
|----------|-------|------|---------------|
| "génère une musique pop joyeuse" | pop | happy | "Upbeat pop, happy, summer vibes, cheerful, melodic" |
| "créé une chanson folk mélancolique" | folk | melancholic | "Acoustic folk, warm, storytelling, melancholic, emotional" |
| "musique électronique relaxante" | electronic | relaxing | "Electronic, ambient, relaxing, calm, peaceful, atmospheric" |
| "chanson jazz romantique" | jazz | romantic | "Smooth jazz, romantic, love, tender, intimate, sophisticated" |

---

## Paramètres avancés

### Pour inclure tes propres paroles

```
[Intro]
Dans la nuit je pense à toi
[Verse]
Les étoiles brillent haut
[Chorus]
Ensemble pour toujours
```

### Pour instrumental (sans voix)

Dis "instrumental" ou "sans paroles"

---

## Modèles disponibles

| Modèle | Description | Plan |
|--------|-------------|------|
| `music-2.6` | Text-to-music avec lyrics | Token/Paid |
| `music-2.6-free` | Version gratuite | API Key |

---

## Output

Fichier MP3 sauvé dans : `~/.hermes/audio_cache/music_<uuid>.mp3`

Je te donnerai le chemin du fichier — utilise `MEDIA:/chemin/du/fichier.mp3` pour l'envoyer.

---

## Erreurs API

| Code | Meaning |
|------|---------|
| 0 | Success |
| 1002 | Rate limit - réessaie plus tard |
| 1004 | Auth failed - vérifie la clé API |
| 1026 | Content flagged - change le style |
| 2013 | Invalid params |
| 2049 | Invalid API key |

| Option | Description | Exemple |
|--------|-------------|---------|
| `style` | Genre musical | pop, rock, folk, jazz, electronic, classical |
| `mood` | Ambiance | happy, melancholic, energetic, relaxing, romantic |
| `lyrics` | Paroles (optionnel) | "[verse]\nTon texte ici" |
| `instrumental` | Sans voix | true/false |

### Exemples de prompts

| Style | Mood | Prompt généré |
|-------|------|---------------|
| pop | happy | "Upbeat pop, happy, summer vibes, cheerful" |
| folk | melancholic | "Acoustic folk, melancholic, introspective, emotional" |
| electronic | relaxing | "Electronic, ambient, relaxing, atmospheric" |
| jazz | romantic | "Smooth jazz, romantic, warm, intimate" |
| rock | energetic | "Rock, energetic, powerful, driving" |

---

## Modèles disponibles

| Modèle | Description | Plan |
|--------|-------------|------|
| `music-2.6` | Text-to-music avec lyrics | Token/Paid |
| `music-2.6-free` | Version gratuite | API Key |

---

## Tags lyrics supportés

```
[Intro] [Verse] [Pre Chorus] [Chorus] [Interlude]
[Bridge] [Outro] [Post Chorus] [Transition] [Break]
[Hook] [Build Up] [Inst] [Solo]
```

---

## Pour usage avancé (execute_code)

```python
# Template rapide
style = "pop"  # pop, rock, folk, jazz, electronic, classical
mood = "happy"  # happy, melancholic, energetic, relaxing, romantic
lyrics = "[verse]\nTes paroles ici"  # optionnel
instrumental = False  # True pour instrumental

# Le script génère automatiquement le prompt
```

---

## Output

Fichier MP3 sauvé dans : `~/.hermes/audio_cache/music_<uuid>.mp3`

---

## Erreurs API

| Code | Meaning |
|------|---------|
| 0 | Success |
| 1002 | Rate limit - réessaie plus tard |
| 1004 | Auth failed - vérifie la clé API |
| 1026 | Content flagged - change le style |
| 2013 | Invalid params |
| 2049 | Invalid API key |