# Carte des sources

Échelle : fiabilité et pertinence de 1 (faible) à 5 (forte).
Pilier = fiabilité ≥ 4 et pertinence ≥ 4.

| N° | Source | Type | Format | Primaire | Fiab. | Pert. | Place sur la carte | Justification |
|----|--------|------|--------|----------|-------|-------|--------------------|---------------|
| 1 | arXiv cs.MA | Recherche | RSS | Oui | 4 | 5 | Pilier | Publications brutes sur les systèmes multi-agents, mais non relues par des pairs |
| 2 | arXiv cs.AI | Recherche | RSS | Oui | 4 | 4 | Pilier | Large, donc bruyant, utile pour planification et évaluation |
| 3 | Releases GitHub LangGraph | Dépôt | Atom | Oui | 5 | 5 | Pilier | Évolution exacte du framework, version par version |
| 4 | Releases GitHub CrewAI | Dépôt | Atom | Oui | 5 | 4 | Pilier | Second framework multi-agents, point de comparaison |
| 5 | Releases GitHub AutoGen | Dépôt | Atom | Oui | 5 | 4 | Pilier | Framework de Microsoft, trajectoire à suivre |
| 6 | Spécification et releases MCP | Spécification | Atom | Oui | 5 | 5 | Pilier | Standard d'accès aux outils et données externes |
| 7 | Blog Anthropic (ingénierie, recherche) | Blog éditeur | Web | Oui | 4 | 4 | Pilier | Retours sur la conception et les limites d'agents |
| 8 | Blog OpenAI | Blog éditeur | Web | Oui | 4 | 3 | À surveiller | Annonces d'agents, ton parfois promotionnel |
| 9 | Blog Google DeepMind | Blog éditeur | Web | Oui | 4 | 3 | À surveiller | Recherche en planification et agents |
| 10 | OWASP GenAI Security Project | Référentiel | Web | Oui | 5 | 4 | Pilier | Risques de sécurité des applications LLM et agents |
| 11 | Hugging Face blog | Blog communautaire | RSS | Non | 3 | 4 | À surveiller | Bonne vulgarisation technique, qualité variable |
| 12 | Newsletter IA généraliste | Newsletter | E-mail | Non | 3 | 3 | À surveiller | Sert de détecteur de sujets, jamais de preuve |

## Carte fiabilité × pertinence

```mermaid
quadrantChart
    title Carte des sources
    x-axis Fiabilité faible --> Fiabilité forte
    y-axis Pertinence faible --> Pertinence forte
    quadrant-1 Piliers
    quadrant-2 Pertinentes mais incertaines
    quadrant-3 A ecarter
    quadrant-4 Fiables mais peu pertinentes
    S1: [0.70, 0.90]
    S2: [0.68, 0.70]
    S3: [0.92, 0.92]
    S4: [0.86, 0.70]
    S5: [0.90, 0.72]
    S6: [0.88, 0.88]
    S7: [0.72, 0.72]
    S8: [0.68, 0.50]
    S9: [0.72, 0.50]
    S10: [0.94, 0.70]
    S11: [0.50, 0.70]
    S12: [0.50, 0.50]
```