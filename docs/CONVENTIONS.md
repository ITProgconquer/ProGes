# CONVENTIONS

Python :
- Respect PEP8
- Pas de logique métier dans controllers
- Utiliser ORM Odoo uniquement
- Éviter SQL brut sauf nécessité critique

XML :
- XPath robustes
- Vues lisibles
- Héritages minimaux

Git :
- Une branche par feature
- Commits petits et fréquents
- Messages explicites

Sécurité :
- Vérifier ACL
- Vérifier record rules
- sudo uniquement justifié

Performance :
- Éviter N+1 queries
- Optimiser compute fields
- Préférer batch processing