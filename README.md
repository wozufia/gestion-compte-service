# gestion-compte
Gestionnaire des comptes des différents utilisateurs

## Accès au contrat

Le build télécharge le contrat depuis GitHub Packages. Dans le workflow, le
`GITHUB_TOKEN` est utilisé par défaut. Si ce token n'a pas accès au dépôt
`wozufia/gestion-compte-contrat`, configurez le secret Actions
`PACKAGES_READ_TOKEN` avec un jeton personnel classique ayant le droit
`read:packages` et accès au dépôt du contrat. Définissez aussi la variable
Actions `PACKAGES_READ_USERNAME` avec le nom du propriétaire du jeton.
