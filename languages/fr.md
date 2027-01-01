# Telegram Bot de vérification des groupes · Guide d’utilisation

[简体中文](../README.md) · [English](en.md) · [العربية](ar.md) · [Español](es.md) · **Français** · [हिन्दी](hi.md) · [Bahasa Indonesia](id.md) · [日本語](ja.md) · [한국어](ko.md) · [Português](pt.md) · [Русский](ru.md) · [ไทย](th.md) · [Türkçe](tr.md) · [Tiếng Việt](vi.md) · [繁體中文（香港）](zh-HK.md) · [繁體中文（台灣）](zh-TW.md)

Gérez les autorisations de groupe, les mots-clés, les salutations, les préréglages partagés et l'ouverture et la fermeture de session sur Telegram et le Web. L'accès dépend des autorisations du propriétaire et de l'administrateur.

[Page du produit](https://krgbot.com/intl/fr/bots/groupguard?utm_source=github&utm_medium=referral&utm_campaign=krg_handbooks&utm_content=groupguard_fr) · [@KRGBOT](https://t.me/KRGBOT?start=ref_github) · [Tous les bots](https://github.com/mbotj/krgbot-telegram-bot-guides/blob/main/languages/fr.md)

## Fonctionnalités

- Définissez la correspondance exacte ou partielle des mots-clés, les réponses multiples, les rôles éligibles et le statut d'activation.
- Configurez jusqu'à cinq messages de bienvenue avec des contenus, des médias, des boutons et des délais de suppression distincts.
- Enregistrez les mots-clés et les presets de bienvenue et les groupes de liens pour les mises à jour en direct.
- Configurez le texte et les images pour les sessions d'ouverture et de clôture séparément. Enregistrez, prévisualisez et exécutez manuellement des actions de groupe.
- Vérifiez les détails du groupe et les autorisations du bot, épinglez des messages, créez ou renouvelez des liens d'invitation et rechargez des informations.
- Le propriétaire gère les ID d'administrateur et le message de démarrage global. Les administrateurs gèrent uniquement les groupes qui leur sont assignés.

## Guide d’utilisation

### 1. Opérations quotidiennes

Accédez au bot principal par la création des groupes, clonez selon les instructions puis connectez-vous avec la clé de gestion correspondante. Ajoutez votre bot avec les droits nécessaires. La propriété est vérifiée auprès du véritable propriétaire Telegram. Le propriétaire accorde ou retire les administrateurs par Telegram UID et lie comptes web et UID réels. Les administrateurs ne gèrent que les groupes autorisés, sans ajouter d’administrateurs ni modifier le démarrage global. Vérifier un groupe actualise seulement la vérification ; le retirer détache sa configuration de cette instance.

### 2. Messages et paramètres

Un mot-clé exact compare tout le message ; un mot-clé flou cherche le texte contenu. Choisissez l’identité de déclenchement des réponses administrateur. Testez un groupe avant de créer un préréglage partagé. Chaque mot a plusieurs réponses indépendantes : exact/flou, tous/admin, activation, texte, boutons et médias. Cinq accueils maximum, chacun avec délai de nettoyage ; 0 conserve. Les liens en temps réel appliquent les modifications à tous les groupes liés. Supprimer conserve le nom du lien mais désactive mots et accueil ; recréer ce nom les réactive. Vérifiez le périmètre et confirmez effacement et opérations exactes en masse. Réglez séparément textes, images et boutons de début/fin de cours. Enregistrez, prévisualisez et confirmez avant exécution ; les restrictions indépendantes existantes restent. Images : 10 MiB ; animations, vidéos, documents, audio ou voix : 50 MiB ; total 100 MiB par instance. Prévisualisez après envoi ; ID du bot lié automatiquement. Réutilisez aussi les médias de cette instance. Boutons http, https, tg ou callback original par rangée ; le mode avancé conserve le JSON bidimensionnel. Les règles originales gardent les réglages mais n’affichent pas les boutons JSON au démarrage ou aux cours. Emoji ordinaires acceptés, Emoji premium personnalisés exclus.

### 3. Vérification et permissions

Vérifiez instance, groupe et droits. Épinglage, invitation et droits exigent leurs permissions Telegram ; sauvegarde ou liaison réussie ne prouve pas les droits actuels. Groupe absent : vérifiez présence du bot et véritable propriétaire, puis revérifiez. Épingler exige l’ID réel d’un message du groupe. Invitations temporaires, mise à jour de liens et reload sont disponibles. Une mise en file attend encore le résultat Telegram. Réinitialiser avec le texte demandé efface seulement les réglages de cette instance, sans toucher aux autres ou aux comptes de plateforme. Les échecs gardent le brouillon ; rechargez et vérifiez les conflits avant enregistrement.

## Questions fréquentes

### Qui peut gérer des groupes ?

Le propriétaire gère le message de démarrage global, l'accès administrateur et les liens entre les comptes Web et les vrais identifiants d'utilisateur Telegram. Les administrateurs gèrent uniquement les groupes qui leur sont assignés.

### Les mots-clés et les salutations peuvent-ils inclure des médias ?

Télécharger ou réutiliser des médias à partir de cette instance. Enregistrez et prévisualisez-le. Le support des boutons varie. Les messages de démarrage et les messages d'ouverture et de fermeture de session n'affichent pas les boutons JSON.

### Quels groupes sont affectés par les modifications apportées à un paramètre prédéfini ?

Vérifiez tous les groupes liés avant de les modifier, car les modifications s'appliquent immédiatement. La suppression d’un paramètre prédéfini laisse son nom lié. La recréer avec le même nom l'active à nouveau.

### Pourquoi l'épinglage ou la création d'un lien d'invitation a-t-elle échoué ?

Vérifiez que le bot est toujours dans le groupe et qu'il dispose des autorisations d'administrateur requises. Le message ID doit appartenir au groupe cible. L'enregistrement des paramètres ne peut pas accorder de permissions à Telegram.
