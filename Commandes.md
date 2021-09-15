# Référence des commandes.


## Sommaires
* [!help  |  /help](#help--help)
* [!ping  |  /ping](#ping--ping)
* [!serverinfo  |  /serverinfo](#serverinfo--serverinfo)
* [!userinfo  |  /userinfo](#userinfo--userinfo)
* [!ban](#ban)
* [!unban](#unban)
* [!mute](#mute)
* [!attribute](#attribute)
   * [!attribute role](#attribute-role)
   * [!attribute channel](#attribute-channel)
   * [!attribute can_attribute_role](#attribute-can_attribute_role)
* [!edit](#edit)
   * [!edit role](#edit-role)
* [!get](#get)
   * [!get roles](#get-roles)


#### `!help` | `/help`
> Utilisation 👉 `!help` or `/help`
```command
!help
```
```command
/help
```

❓ | Permets d'avoir une version plus rapide du Wiki avec peut d'information détaillé


***


#### `!ping` | `/ping`
> Utilisation 👉 `!ping` or `/ping`
```command
!ping
```
```command
/ping
```
Output:

![Output-ping-command](https://eapi.pcloud.com/getpubthumb?code=XZNV60Z6yUuMeGIb8zdigFcKo7WARw1jbey&linkpassword=undefined&size=443x157&crop=0&type=auto)

❓ | Permets de calculé la latence entre l'envoie et la réception d'une donnée

❌ | Cette commande vous renvoie une erreur si vous n'avez pas les permissions.

📰 | Pour l'utiliser cette commande, s'il vous plaît, veuillez voir [!attribute role](#attribute-role) si vous êtes le propriétaire du serveur.


***


#### `!serverinfo` | `/serverinfo`
> Utilisation 👉 `!serverinfo` or `/serverinfo`
```command
!serverinfo
```
```command
/serverinfo
```
Output:

![Output-serverinfo-command](https://eapi.pcloud.com/getpubthumb?code=XZ8z60Z3Hae3kGoLFjML3mYWKlPWHcUhSzX&linkpassword=undefined&size=633x374&crop=0&type=auto)

❓ | Permets d'avoir des informations non disponible et en détails sur un serveur grâce à cette commande.

❌ | Cette commande vous renvoie une erreur si vous n'avez pas les permissions.

📰 | Pour l'utiliser cette commande, s'il vous plaît, veuillez voir [!attribute role](#attribute-role) si vous êtes le propriétaire du serveur.


***


#### `!userinfo` | `/userinfo`
> Utilisation 👉 `!userinfo` or `/userinfo`
```command
!serverinfo @JeSuisUnUser or 302050872383242240 
```
```command
/serverinfo @JeSuisUnUser or 302050872383242240 
```
Output:

![Output-userinfo-command](https://eapi.pcloud.com/getpubthumb?code=XZ5460ZOkvhN7OaSbjry0Vknj5JGpFwaNBV&linkpassword=undefined&size=634x509&crop=0&type=auto)

❓ | Permets d'avoir des informations non disponible et en détails sur un utilisateur grâce à cette commande.

❌ | Cette commande vous renvoie une erreur si vous n'avez pas les permissions.

📰 | Pour l'utiliser cette commande, s'il vous plaît, veuillez voir [!attribute role](#attribute-role) si vous êtes le propriétaire du serveur.


***


#### `!ban`
> Utilisation 👉 `!ban <member_id> <days> <reason>`
```command
!ban 302050872383242240 1 "Python est le meilleurs langage"
```
❓ | Permets de bannir, si ID de l'utilisateur spécifié dans la commande est valide, dans la guild où est exécutée la commande, une personne.

❗ 1. Si vous n'avez pas le compte en mode développeur, vous pouvez utiliser: [!userinfo ou /userinfo](#userinfo--userinfo) pour avoir des informations que vous avez pas accès ou mentionnez le membre dans `<member_id>` pour pouvoir le bannir plus simplement.

2. Envoie un message à l'utilisateur banni·e du serveur si le Bot à la permission de le faire.

3. Envoie un message d'information du ban dans le salon textuel où il a été exécuté.

❌ | Cette commande vous renvoie une erreur si vous n'avez pas les permissions.

📰 | Pour l'utiliser cette commande, s'il vous plaît, veuillez voir [!attribute role](#attribute-role) si vous êtes le propriétaire du serveur.


***


#### `!unban`
> Utilisation 👉 `!unban <role_id>`
```command
!unban 302050872383242240
```
❓ | Permet de unban, dans la guild où est exécuté la commande, une personne.

❌ | Cette commande vous renvoie une erreur si vous n'avez pas les permissions.

📰 | Pour l'utiliser cette commande, s'il vous plaît, veuillez voir [!attribute role](#attribute-role) si vous êtes le propriétaire du serveur.


***


#### `!mute`
> Utilisation 👉 `!mute <member_id> <hours> <reason>
```command
!mute 302050872383242240 1 "Tu utilise MEE6"
```
❓ | Permets, si ID de l'utilisateur spécifié dans la commande est valide, d'enlever les permissions d'envoyer les messages

❌ | Cette commande vous renvoie une erreur si vous n'avez pas les permissions.

📰 | Pour l'utiliser cette commande, s'il vous plaît, veuillez voir [!attribute role](#attribute-role) si vous êtes le propriétaire du serveur.


***


#### `!attribute`
> Utilisation 👉 `!attribute <subcommand>`
```command
!attribute role ...
```
❓ | Permet d'attribué de nombreuse choses.

❌ | Cette commande vous renvoie une erreur si vous n'avez pas les permissions.

📰 | Si vous êtes le propriétaire du serveur, vous seul pouvez l’exécutez.

#### Les sous commandes disponible.
* [!attribute role](#attribute-role)


***


#### `!attribute role`
> Utilisation 👉 `!attribute role <role_id> <emoji_label> <information> <permission>`
```command
!attribute role 858744442462666753 ❔ "Ce rôle permet de faire rien" "mute,ban,ping"
```
❓ | Permet d'attribué des rôles pour le système du bot et permet d'attribué des permissions d’exécuté des commandes si le champs n'est pas vide (`!attribute role 858744442462666753 ❔ "Ce rôle permet de faire rien" ""`)

❗ 1. Pour ne pas vous cassé la tête a entrer un par un les commandes, vous pouvez mettre `"*"` pour que le rôle aies toutes les autorisations à exécuté toutes les commandes disponible hors des commandes `propriétaire uniquement`.
2. Certains rôles doivent avoir un nom générique pour lors de l’exécution de la commande ! Par exemple le rôle `mute`. Après avoir inscrit le rôle avec le nom générique vous pouvez le modifier le nom !

❌ | Cette commande vous renvoie une erreur si vous n'avez pas les permissions.

📰 | Si vous êtes le propriétaire du serveur, vous seul pouvez l’exécutez.


***


#### `!attribute can_attribute_role`
> Utilisation 👉 `!attribute can_attribute_role <page> <roles>`
```command
!attribute can_attribute_role "1" "858744442462666753"
```
❓ | Permet d'attribué des rôles au public.

❗ | Vous pouvez crée 5 pages de rôles

❌ | Cette commande vous renvoie une erreur si vous n'avez pas les permissions ou quand il est déjà attribuée.

📰 | Si vous êtes le propriétaire du serveur, vous seul pouvez l’exécutez.


***


#### `!edit`
> Utilisation 👉 `!edit <subcommand>`
```command
!edit role ...
```
❓ | Permet de modifié des valeurs sur de nombreuse choses.

❌ | Cette commande vous renvoie une erreur si vous n'avez pas les permissions.

📰 | Si vous êtes le propriétaire du serveur, vous seul pouvez l’exécutez.

#### Les sous commandes disponible.
* [!edit role](#edit-role)


***


#### `!edit role`
> Utilisation 👉 `!edit role <role_id> <section> <edit_value>`
```command
!edit role 858744442462666753 can_execute_command "mute,ban,ping"
```
❓ | Permets de modifier des informations qui ont été enregistrées grâce à `!attribute role`, des informations mauvaises ou changées par le propriétaire ou un membre de l'équipe de modération ou/et administratrices.

❌ | Cette commande vous renvoie une erreur si vous n'avez pas les permissions, si vous avez rentrer un mauvais identifiant.

📰 | Si vous êtes le propriétaire du serveur, vous seul pouvez l’exécutez.

#### Les valeurs qui peuvent êtres modifier:
* `can_execute_command`
* `role_name`
* `role_id`
* `emoji`
* `info`

❗ | Pour la valeurs `can_execute_command` vous devez faire comme cette exemple `"ping,serverinfo"` pour attribué plusieurs commandes pour ce rôle.


***


#### `!get`
> Utilisation 👉 `!get <subcommand>`
```command
!get roles ...
```
❓ | Permet de prendre des informations sur de nombreuse choses.

❌ | Cette commande vous renvoie une erreur si vous n'avez pas les permissions.

📰 | Si vous êtes le propriétaire du serveur, vous seul pouvez l’exécutez.

#### Les sous commandes disponible.
* [!get roles](#get-roles)


***


#### `!get roles`
> Utilisation 👉 `!get roles Optionnal: <list_roles>`
```command
!get roles Optionnal: "879152886486016030,879149943179345920"
```
Output:

![Output-get-roles](https://eapi.pcloud.com/getpubthumb?code=XZG860ZdX7oXMlaCoHtpN8turJFGk9louLk&linkpassword=undefined&size=579x223&crop=0&type=auto)

❓ | Permet de faire une liste des rôles déjà attribué.

❌ 1. Si aucun nom est spécifier, lors de l'affichage du rôle dans `role_name`, il y aura `NameError`
   
2. Cette commande vous renvoie une erreur si vous n'avez pas les permissions, si vous avez rentrer un mauvais identifiant.

📰 | Si vous êtes le propriétaire du serveur, vous seul pouvez l’exécutez.
