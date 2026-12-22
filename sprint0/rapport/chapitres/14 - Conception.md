# Conception

La conception relie les parcours utilisateurs aux responsabilités serveur et au modèle de données. Le système est organisé autour des comptes et rôles, des thèmes, des sessions, des profils métier et des inscriptions.

## Principes

- Les routes et Policies contrôlent les permissions côté serveur.
- Les Form Requests valident les données entrantes; les Services portent les règles métier.
- Une session est liée à un thème et à un intervenant.
- Une inscription relie un participant à une session; la capacité est vérifiée transactionnellement.
- Une session terminée n'accepte plus d'inscription.
- Les vues publiques et les dashboards sont responsives; les maquettes restent à valider.

## Parcours principaux

1. Le visiteur filtre le catalogue, consulte une session, puis crée un compte ou se connecte.
2. Le participant connecté demande une inscription; le système vérifie rôle, doublon, état et capacité avant confirmation.
3. Le participant annule selon la règle à définir; la place est libérée.
4. L'intervenant consulte et modifie uniquement le statut de ses propres sessions selon les transitions autorisées.
5. L'administrateur gère les données et consulte les statistiques.

## Décisions restant ouvertes

Le modèle exact des rôles et profils, les statuts et transitions, la fenêtre d'accès au lien, le délai d'annulation et la visibilité des sessions doivent être confirmés avant les migrations et les maquettes finales.
