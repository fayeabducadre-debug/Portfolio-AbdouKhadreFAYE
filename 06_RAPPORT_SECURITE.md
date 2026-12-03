# Rapport de sécurité

> Modèle à compléter après les tests. Ne déclarer aucun test réussi sans l'avoir exécuté sur le projet.

## 1. Informations générales

- **Projet :** Portfolio Abdou Khadre FAYE
- **Date des tests :** À renseigner
- **Environnement :** [Local / Préproduction / Production]
- **Version ou commit testé :** À renseigner
- **Personne ayant réalisé les tests :** À renseigner

## 2. Objectif

Vérifier que l'espace Admin, les données, les fichiers et les formulaires sont protégés conformément aux règles du projet.

## 3. Résultats des tests

| N° | Test | Procédure | Résultat attendu | Résultat observé | Statut |
|---:|---|---|---|---|---|
| 1 | Accès Admin sans connexion | Ouvrir directement `/admin` dans une session déconnectée | Redirection vers la connexion ou refus d'accès | À renseigner | Non testé |
| 2 | Accès aux actions Admin | Tenter une action d'écriture sans session autorisée | Action refusée côté serveur et par RLS | À renseigner | Non testé |
| 3 | Lecture des contenus masqués | Consulter les pages publiques et les URL de détail d'un projet masqué | Aucun contenu masqué exposé | À renseigner | Non testé |
| 4 | Protection des secrets | Examiner le dépôt, les fichiers publics et le navigateur | Aucun secret privé exposé | À renseigner | Non testé |
| 5 | Validation des champs | Envoyer des champs vides ou invalides | Données invalides refusées côté client et serveur | À renseigner | Non testé |
| 6 | Upload de fichier interdit | Tester un fichier d'un type non autorisé | Fichier rejeté côté serveur | À renseigner | Non testé |
| 7 | Limite de taille fichier | Envoyer un fichier dépassant la limite définie | Fichier rejeté | À renseigner | Non testé |
| 8 | Formulaire anti-spam | Tester les protections prévues sans envoyer de spam réel | Soumissions abusives limitées | À renseigner | Non testé |
| 9 | Messages d'erreur | Provoquer une erreur contrôlée | Aucun secret ou détail technique sensible affiché | À renseigner | Non testé |
| 10 | Suppression | Demander la suppression d'un contenu | Confirmation explicite avant suppression | À renseigner | Non testé |

## 4. Vulnérabilités ou anomalies observées

Pour chaque anomalie :

### Anomalie [numéro]

- **Description :**
- **Étapes de reproduction :**
- **Impact :**
- **Correction appliquée :**
- **Commit de correction :**
- **Test de vérification :**
- **Statut :** [Ouvert / Corrigé / À surveiller]

## 5. Vérification des secrets

- [ ] `.env.local` est ignoré par Git.
- [ ] Aucun mot de passe n'est présent dans le code.
- [ ] Aucune clé privée n'est présente dans le dépôt.
- [ ] Les variables d'environnement de production sont configurées dans Vercel.
- [ ] La clé de service Supabase n'est pas exposée au navigateur.
- [ ] Les captures et prompts partagés ne contiennent aucun secret.

## 6. Conclusion

- **Nombre de tests exécutés :** À renseigner
- **Nombre de tests réussis :** À renseigner
- **Nombre d'anomalies ouvertes :** À renseigner
- **Conclusion générale :** À rédiger après les tests.

## 7. Limites

Ce rapport décrit uniquement les vérifications effectivement réalisées. Il ne constitue pas une certification de sécurité ni un audit exhaustif.
