# Noah Rebyffé

Étudiant en **MSc AI applied to business** à Eugenia School (Paris) · données, IA et automatisation.

## Projets

### [Passerelle](https://github.com/nRebyffe/passerelle) · le copilote du financement étudiant
*Hackathon « Build The Future » 2026, Eugenia School × H Company · **CTO** d'une équipe de 5 · [site en ligne](https://passerelle-drab.vercel.app)*
Next.js, Supabase, n8n, agents computer-use H Company, Hugging Face

Un étudiant a droit à l'APL, à la bourse, à la prime d'activité ou à un prêt garanti, mais chaque aide se demande sur un site différent, sans API. Passerelle lit ses documents une seule fois, calcule ses droits, puis **des agents IA remplissent les simulateurs et les formulaires sur les vrais sites officiels** (caf.fr, etudiant.gouv.fr, banques…), comme le ferait un humain. L'étudiant suit les agents en direct et valide toujours lui-même avant tout envoi.

- **9 agents computer-use** orchestrés par 5 workflows n8n : **88 % de réussite sur 60 passages réels** mesurés
- **Lecture des documents par un modèle de vision**, choisi après une évaluation de 3 modèles (100 % de réponses justes pour le modèle retenu) et un contrôle croisé du dossier (adresses, dates, montants)
- **Éligibilité calculée par des règles écrites dans le code**, jamais par le modèle, qui invente des règles CAF
- **0,41 € par dossier complet**, avec un business model B2B payé par les écoles

### [Festival de Cannes 1946-2026](https://github.com/ymaaref-ops/Cannes-Movies) · 80 ans de sélections passées au crible
*Projet de groupe MSc, 5 personnes · [site en ligne](https://cannes-movies.streamlit.app) · [rapport](https://github.com/ymaaref-ops/Cannes-Movies/tree/main/rapport)*
Python, scraping (requests, BeautifulSoup), pandas, classification par IA, Streamlit

Comment la sélection de Cannes a-t-elle évolué en 80 ans ? Scraping complet de la rétrospective du site officiel (7 128 films, 4 826 réalisateurs, 97 Palmes d'or), nettoyage, puis analyse par nationalité, section et genre.

- **Genres déduits des synopsis par une IA** : 3 699 films envoyés, 92 % classés pour 0,11 $, avec une règle de doute qui laisse sans genre les films trop ambigus plutôt que de les classer au hasard
- **Une chaîne reproductible** : le scraping et l'IA ont leur cache, tout se relance sans retélécharger ni repayer, et le nettoyage redonne exactement les mêmes fichiers
- **Des résultats nuancés** : la France pèse 50 % des films dans les années 1970, mais 23 % sans ses sections réservées ; le documentaire passe de 4 à 18 films sur 100 depuis 1990
- **Un site Streamlit** de 6 pages (globe des Palmes d'or, course des nationalités, genres), vérifié par 27 tests automatiques

### [Jets privés et CO₂](https://github.com/nRebyffe/jets-prives-co2) · une semaine de vols européens passée au crible
*Projet personnel*
Python, API OpenSky, OpenAP, tests automatisés

Le CO₂ de 27 480 vols au départ de 23 aéroports européens sur une semaine. Résultat : un passager de jet privé émet **13 fois plus** qu'un passager d'avion de ligne sur la même distance (de ×9 à ×32 selon les hypothèses). Le modèle de carburant est vérifié sur 114 valeurs publiées.
