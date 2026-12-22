# Mes Tâches — outil simple de gestion quotidienne

Petite application web de gestion de tâches, en **un seul fichier**, sans installation
ni dépendance. Les données sont sauvegardées localement dans le navigateur
(`localStorage`) : rien n'est envoyé sur un serveur.

## Utilisation

Ouvrir `index.html` dans un navigateur (double-clic suffit).

## Fonctionnalités

- Ajouter une tâche avec un titre, une **priorité** (haute / moyenne / basse)
  et une **échéance** optionnelle.
- Cocher une tâche pour la marquer comme terminée.
- **Modifier une tâche** (bouton `✎`) : changer son nom, sa priorité ou son
  échéance, puis « Enregistrer » (ou touche `Entrée`). « Annuler » (ou touche
  `Échap`) abandonne les modifications.
- Supprimer une tâche (bouton `×`).
- Filtrer : toutes / à faire / terminées.
- Tri automatique : tâches à faire d'abord, puis par priorité et échéance.
- Les tâches en retard sont signalées en rouge.
- Compteur de tâches terminées.

## Personnalisation

Tout est dans `index.html` : styles dans la balise `<style>`, logique dans la
balise `<script>`. La clé de sauvegarde `localStorage` est `mes-taches-v1`.
