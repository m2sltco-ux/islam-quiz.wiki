Voici les idées et améliorations que je prévois d’ajouter dans les prochaines versions du Quiz Islam.  
Elles sont classées par priorité approximative (mais ça peut changer selon les retours).

## 1. Nouveau mode : Mode Ramadan (priorité haute)
Un mode spécial activé automatiquement pendant le mois de Ramadan 2026 (et peut-être les années suivantes).

**Fonctionnalités prévues :**
- Questions avec thème Ramadan (Tarawih, Laylat al-Qadr, zakat al-fitr, itikaf, dua spécifiques…)
- Bonus quotidien automatique pendant le mois (ex: +20 % XP chaque jour)
- Mode "Tarawih Challenge" : série de questions après chaque prière (optionnel)
- Intégration avec le calendrier cadeaux : les jours déjà claimés donnent un boost supplémentaire
- Fin du mode : message "Ramadan Mubarak – Merci d’avoir joué pendant le mois béni !"

## 2. Compatibilité complète des bonus / indices avec tous les modes
Actuellement, certains bonus ne fonctionnent pas partout. Objectif : uniformiser.

**Améliorations prévues :**
- **Indice** → utilisable dans **TOUS** les modes (y compris QCM et Chrono)
- **Double XP** → s’applique aussi au Mode Infini et au Défi du Jour
- **Revive** → utilisable aussi en Mode Chrono (revive 1 timeout) et en QCM (revive 1 erreur)
- **Daily Reroll** → pourra aussi reroll une question aléatoire dans une partie en cours (pas seulement le Défi du Jour)
- Affichage clair dans chaque mode : "Bonus actif : Double XP ×2" ou "Indice restant : 2"

## 3. Amélioration du Mode Chrono + nouveaux succès
Le mode Chrono va devenir plus fun et plus motivant.

**Améliorations prévues :**
- Plusieurs niveaux de difficulté Chrono (Facile 15s, Normal 10s, Difficile 7s)
- Classement spécifique Chrono (meilleur temps total ou meilleur score sans erreur)
- Nouveaux succès :
  - "Chrono Passionné" → 10 parties Chrono terminées
  - "Maître Chrono" → 3 × 10/10 en Chrono Difficile
  - "Vitesse Éclair +" → 10/10 en moins de 60 secondes totales
- Animation "Perfect Chrono" avec confettis si 10/10 sans aucun warning timer

## 4. Niveaux de difficulté dans le mode QCM
Actuellement le QCM est fixe. On va le rendre progressif comme le mode Classique.

**Ajouts prévus :**
- QCM Facile : questions niveau 1 (bases simples)
- QCM Normal : mix niveau 1 + 2
- QCM Difficile : niveau 2 + 3 (questions avancées, hadiths précis…)
- XP différent selon la difficulté : 5 / 10 / 15 XP par bonne réponse
- Succès spécifiques par niveau : "Expert QCM Facile", "Maître QCM Difficile", etc.

## 5. Sécurité & anti-triche (priorité moyenne-haute)
Actuellement tout est en localStorage → facile à modifier via la console.

**Améliorations envisagées :**
- Hashage simple du mot de passe + stats (pour éviter les modifications directes)
- Vérification côté client des scores incohérents (ex: 1000 questions en 5 min → suspicion)
- Option "mode cloud" (Firebase anonyme) pour sauvegarde en ligne + classement réel
- Détection de triche basique (ex: trop de points gagnés sans jouer)
- Possibilité de "vérifier l’intégrité" dans les paramètres (bouton qui recalcule les stats)

## Autres idées en vrac (pas encore priorisées)
- Mode "Révision" : rejouer seulement les questions ratées
- Catégories de questions (Aqida, Sirah, Fiqh, Hadith…)
- Thème sombre/clair toggle
- Partage de score (image ou lien)
- Discord officiel pour la communauté

Si une de ces idées te plaît particulièrement ou si tu en as d’autres à ajouter :  
→ Ouvre une discussion ici : [[Discussions sur GitHub]]  
ou propose directement tes questions pour le Mode Ramadan !

Dernière mise à jour de cette page : 22 janvier 2026

Reviens sur [[Accueil]] pour naviguer dans le Wiki.