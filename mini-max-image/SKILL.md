---
name: mini-max-image
description: Generate images using MiniMax API (image-01 model)
trigger: génère une image, generate image, créer image, image generation, dessiner
requires_env:
  - MINIMAX_API_KEY
---

# MiniMax Image Generation

Génère des images via l'API MiniMax `image-01`.

## Utilisation simple

Dis juste "génère une image de [description]" ou "dessine [sujet]".

---

## API Details

```
POST https://api.minimax.io/v1/image_generation
Headers: Authorization: Bearer <MINIMAX_API_KEY>
         Content-Type: application/json
```

### Paramètres

| Paramètre | Type | Description |
|-----------|------|-------------|
| `model` | str | `image-01` (seul modèle dispo) |
| `prompt` | str | Description max 1500 chars |
| `aspect_ratio` | str | `1:1`, `16:9`, `4:3`, `3:2`, `2:3`, `3:4`, `9:16`, `21:9` |
| `response_format` | str | `url` (expire 24h) ou `base64` |
| `n` | int | Nombre d'images [1-9] |
| `prompt_optimizer` | bool | Optimise automatiquement le prompt |

### Aspect ratios courants

| Ratio | Dimensions | Usage |
|-------|------------|-------|
| `1:1` | 1024x1024 | Instagram, portraits |
| `16:9` | 1280x720 | Paysages, cinema |
| `3:2` | 1248x832 | Photographie |
| `9:16` | 720x1280 | Stories, mobile |

---

## Exemple de code

```python
import requests
import uuid
from pathlib import Path
import urllib.request

# Load API key from .env
with open('/home/cedric/.hermes/.env') as f:
    for line in f:
        if line.startswith('MINIMAX_API_KEY='):
            API_KEY = line.split('=')[1].strip()
            break

URL = "https://api.minimax.io/v1/image_generation"
payload = {
    "model": "image-01",
    "prompt": "A woman with long wavy brown hair, warm smile, natural lighting, portrait photography",
    "aspect_ratio": "3:2",
    "response_format": "url",
    "n": 1,
    "prompt_optimizer": True
}
headers = {
    "Authorization": f"Bearer {API_KEY}",
    "Content-Type": "application/json"
}

resp = requests.post(URL, json=payload, headers=headers, timeout=120)
data = resp.json()

if data.get("base_resp", {}).get("status_code") == 0:
    image_url = data["data"]["image_urls"][0]
    output_path = f"/home/cedric/.hermes/image_cache/img_{uuid.uuid4().hex[:8]}.png"
    urllib.request.urlretrieve(image_url, output_path)
    print(f"Saved: {output_path}")
```

---

## Erreurs API

| Code | Meaning |
|------|---------|
| 0 | Success |
| 1002 | Rate limit - réessaie plus tard |
| 1004 | Auth failed |
| 1008 | Balance insuffisante |
| 1026 | Contenu sensible détecté |
| 2013 | Paramètres invalides |
| 2049 | Clé API invalide |

---

## Tips

- `prompt_optimizer: true` améliore les résultats
- URLs expirent en 24h — download immédiatement
- Le modèle `image-01` est le seul disponible
- Temps de génération: ~30-60 secondes