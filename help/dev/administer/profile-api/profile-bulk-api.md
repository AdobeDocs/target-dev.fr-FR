---
title: API de mise à jour du profil en bloc Adobe Target
description: Découvrez comment utiliser [!DNL Adobe Target] [!UICONTROL l’API de mise à jour de profil en masse] pour envoyer les données de profil de plusieurs visiteurs à [!DNL Target] en vue de leur utilisation dans le ciblage.
feature: APIs/SDKs
contributors: https://github.com/icaraps
exl-id: 0f38d109-5273-4f73-9488-80eca115d44d
TQID: 'https://experienceleague.adobe.com/EVlP71oFI-NIFoTe9fyx2Xzsr9v-sZq0JGdpti1XI64'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: c93393a4-e558-47e1-992e-c91ed4d480ce
    internal-label: Implementation
  - id: a19e8738-9679-599a-b83b-5f2f15f8e4d6
    internal-label: APIs/SDKs
role_v2:
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: d095671a-1355-40aa-8b5f-06c33c68080b
    internal-label: Security
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 78a2ba4a9668cee9813788f03c81eb68f3a6af07
workflow-type: tm+mt
source-wordcount: '1316'
ht-degree: 6%
---
# [!DNL Adobe Target Bulk Profile Update API]

L’API [!DNL Adobe Target] [!UICONTROL de mise à jour de profil en bloc] vous permet de mettre à jour en bloc les profils d’utilisateurs de plusieurs visiteurs d’un site web à l’aide d’un fichier de commandes.

À l’aide de l’API [!UICONTROL de mise à jour de profil en bloc], vous pouvez envoyer facilement des données de profil de visiteur détaillées sous la forme de paramètres de profil pour de nombreux utilisateurs à [!DNL Target] à partir de n’importe quelle source externe. Les sources externes peuvent inclure les systèmes de gestion de la relation client (CRM) ou de point de vente (POS), qui ne sont généralement pas disponibles sur une page web.

| Version | Exemple d’URL | Fonctionnalités |
| --- | --- | --- |
| v1 | `http://CLIENTCODE.tt.omtrdc.net/m2/CLIENTCODE/profile/batchUpdate` | Prise en charge de la mise à jour de profil en masse uniquement. |
| v2 | `http://CLIENTCODE.tt.omtrdc.net/m2/CLIENTCODE/v2/profile/batchUpdate` | <ul><li>Créer le profil s’il est introuvable.</li><li>Mise à jour du statut par ligne.</li></ul> |

>[!NOTE]
>
>La version 2 (v2) de [!DNL Bulk Profile Update API] est la version actuelle. Cependant, [!DNL Target] continue de prendre en charge la version 1 (v1).
>
>* Si votre implémentation de [!DNL Target] utilise [!DNL Experience Cloud ID] (ECID) comme identifiant de profil pour les visiteurs anonymes, n’utilisez pas `pcId` comme clé dans un fichier de commandes de la version 2 (v2). L’utilisation de `pcId` avec la version v2 de [!DNL Bulk Profile Update API] est destinée uniquement aux implémentations [!DNL Target] autonomes qui ne dépendent pas d’ECID.
>
>* Si votre implémentation utilise l’ECID pour l’identification du profil et que vous souhaitez utiliser `pcId` comme clé dans le fichier par lot, utilisez la version 1 (v1) de l’API.
>
>* Si votre implémentation utilise `thirdPartyId` pour l’identification de profil, utilisez la version 2 (v2) de l’API avec `thirdPartyId` comme clé.

## Avantages de l’[!UICONTROL API de mise à jour des profils en masse]

* Nombre d’attributs de profil illimité.
* Les attributs de profil envoyés via le site peuvent être mis à jour via l’API et inversement.

## Avertissements

* La taille du fichier de traitement par lot doit être inférieure à 50 Mo. En outre, le nombre total de lignes ne doit pas dépasser 500 000 lignes par téléchargement.
* Les mises à jour se produisent généralement en moins d’une heure, mais leur prise en compte peut prendre jusqu’à 24 heures.
* Le nombre de lignes que vous pouvez charger sur une période de 24 heures dans les lots suivants n’est pas limité. Cependant, le processus d’assimilation peut être ralenti pendant les heures ouvrables pour s’assurer que les autres processus s’exécutent efficacement.
* Les appels de mise à jour par lots v2 consécutifs sans appels de mbox entre les deux pour le même thirdPartyIds remplacent les propriétés mises à jour dans le premier appel de mise à jour par lots.
* [!DNL Adobe] ne garantit pas que 100 % des données de profil par lot seront intégrées et conservées dans Target et pourront donc être utilisées dans le ciblage. Dans la conception actuelle, il est possible qu’un petit pourcentage de données (jusqu’à 0,1 % des grands lots de production) ne soit pas intégré ou conservé.

## Fichier de commandes

Pour mettre à jour les données de profil en bloc, créez un fichier de commandes. Le fichier de commandes est un fichier texte dont les valeurs sont séparées par des virgules, semblable au fichier d’exemple suivant.

```
batch=pcId,param1,param2,param3,param4
123,value1
124,value1,,,value4
125,,value2
126,value1,value2,value3,value4
```

>[!NOTE]
>
>Le paramètre `batch=` est obligatoire et doit être spécifié au début du fichier.

Vous référencez ce fichier dans l’appel POST aux serveurs [!DNL Target] pour le traiter. Lors de la création du fichier de commandes, tenez compte des points suivants :

* La première ligne du fichier doit spécifier les en-têtes de colonne.
* Le premier en-tête doit être `pcId` ou `thirdPartyId`. L’identifiant visiteur [!UICONTROL Marketing Cloud] n’est pas pris en charge. [!UICONTROL pcId] est un visitorID généré par [!DNL Target]. `thirdPartyId` est un ID spécifié par l’application cliente, qui est transmis à [!DNL Target] par le biais d’un appel de mbox en tant que `mbox3rdPartyId`. Il doit être appelé ici `thirdPartyId`.
* Pour des raisons de sécurité, les paramètres et valeurs que vous spécifiez dans le fichier par lot doivent être encodés en URL à l’aide d’UTF-8. Les paramètres et les valeurs peuvent être transférés vers d’autres nœuds Edge pour traitement via des requêtes HTTP.
* Les paramètres doivent être au format `paramName` uniquement. Les paramètres sont affichés dans [!DNL Target] en tant que `profile.paramName`.
* Si vous utilisez [!UICONTROL l&#39;API de mise à jour de profil en masse] v2, vous n&#39;avez pas besoin de spécifier toutes les valeurs de paramètre pour chaque `pcId`. Les profils sont créés pour tout(e) `pcId` ou `mbox3rdPartyId` introuvable dans [!DNL Target]. Si vous utilisez v1, les profils ne sont pas créés pour les pcIds ou mbox3rdPartyIds manquants. Pour plus d&#39;informations, voir [Gestion des valeurs vides dans le [!DNL Bulk Profile Update API]](#empty) ci-dessous.
* La taille du fichier de traitement par lot doit être inférieure à 50 Mo. En outre, le nombre total de lignes ne doit pas dépasser 500 000. Cette limite permet de s’assurer que les serveurs ne sont pas submergés par un trop grand nombre de requêtes.
* Le nombre d’attributs que vous pouvez charger n’est pas limité. Cependant, la taille totale des données de profil externes, qui comprennent les attributs du client, l’API de profil, les paramètres de profil In-Mbox et la sortie de script de profil, ne doit pas dépasser 64 Ko.
* Les paramètres et les valeurs sont sensibles à la casse.

### Exigences en matière de codage d’URL {#url-encoding}

>[!IMPORTANT]
>
>Tous les noms et toutes les valeurs de paramètre doivent être encodés en URL (UTF-8) avant d’envoyer le lot, envoyé avec `Content-Type: application/x-www-form-urlencoded`, dont le corps commence par `batch=`. Les caractères réservés non codés sont lus en tant que syntaxe de requête au lieu des données, ce qui peut entraîner le rejet du lot, sa troncation ou sa corruption.
>
>Si vous recevez une réponse « Erreur inattendue » sans problème `batchId`, consultez [L’API de mise à jour du profil en masse renvoie « Erreur inattendue »](https://experienceleague.adobe.com/en/docs/experience-cloud-kcs/kbarticles/ka-24281) pour connaître les étapes de dépannage.

Les caractères suivants sont généralement présents dans les valeurs de profil, mais ont une signification spéciale dans les données `application/x-www-form-urlencoded`. Si vous les envoyez sans codage, la requête échoue ou les données sont corrompues sans erreur évidente :

| Caractère | Coder en tant que | En cas d’envoi non codé |
|---|---|---|
| `%` | `%25` | Le lot entier est rejeté. La réponse renvoie un HTTP 200 avec `success=false` et le message « Erreur inattendue », et aucun `batchId` n’est émis. |
| `&` | `%26` | Le lot est tronqué silencieusement au premier `&`. Les lignes restantes sont ignorées, ce qui peut entraîner une mise à jour partielle ou une réponse « Le lot est vide ». |
| `+` | `%2B` | Le caractère est converti silencieusement en un espace, ce qui corrompt la valeur stockée. |
| `=` | `%3D` | Le caractère peut être mal interprété comme une limite de champ. |

_Par exemple, la valeur `50% off & more` doit être envoyée en tant que `50%25 off %26 more`._

Notez que les lettres, les chiffres, les caractères accentués UTF-8 et les caractères `- . ! ~ _ * ( )` ne nécessitent pas de codage. Toutefois, [!DNL Adobe] recommande de coder toutes les valeurs pour éviter toute ambiguïté.

## Requête HTTP POST

Envoyez une requête HTTP POST aux serveurs Edge [!DNL Target] pour traiter le fichier. Voici un exemple de requête HTTP POST pour le fichier batch.txt à l’aide de la commande curl :

```
curl -X POST --data-binary @BATCH.TXT http://CLIENTCODE.tt.omtrdc.net/m2/CLIENTCODE/v2/profile/batchUpdate
```

Où :

BATCH.TXT est le nom du fichier. CLIENTCODE est le code client [!DNL Target].

Si vous ne connaissez pas votre code client, dans l’interface utilisateur [!DNL Target], cliquez sur **[!UICONTROL Administration]** > **[!UICONTROL Implémentation]**. Le code client s’affiche dans la section [!UICONTROL Détails du compte].

### Inspecter la réponse

L’API Profiles renvoie le statut d’envoi du lot à traiter, ainsi qu’un lien sous « batchStatus » vers une autre URL qui indique le statut global du traitement par lots spécifique.

### Exemple de réponse d’API

Le code suivant extrait est un exemple de réponse de l’API Profiles :

```
<response>
    <success>true</success>
    <batchStatus>http://mboxedge45.tt.omtrdc.net/m2/demo/profile/batchStatus?batchId=demo-1701473848678-13029383</batchStatus>
    <message>Batch submitted for processing</message>
</response>
```

En cas d’erreur, la réponse contient `success=false` et un message détaillé correspondant.

### Réponse par défaut au statut du lot

Une réponse par défaut réussie lorsque l’utilisateur clique sur le lien URL `batchStatus` ci-dessus ressemble à ce qui suit :

```
<response><batchId>demo4-1701473848678-13029383</batchId><status>complete</status><batchSize>1</batchSize></response>
```

Les valeurs attendues pour les champs de statut sont les suivantes :

| État | Détails |
| --- | --- |
| [!UICONTROL complete] | La demande de mise à jour du lot de profils a été effectuée avec succès. Aucune action n’est nécessaire. |
| [!UICONTROL incomplet] | La demande de mise à jour par lots de profils est toujours en cours de traitement et n’est pas terminée. Aucune action n’est nécessaire. |
| [!UICONTROL bloqué] | La demande de mise à jour par lots du profil est bloquée et n’a pas pu être terminée. Si un lot reste bloqué même après 24 heures à compter de son chargement, vous devez le charger à nouveau. |

### Réponse détaillée d’URL de statut du lot

Une réponse plus détaillée peut être récupérée en transmettant un paramètre `showDetails=true` à l’URL `batchStatus` ci-dessus.

Par exemple :

```
http://mboxedge45.tt.omtrdc.net/m2/demo/profile/batchStatus?batchId=demo-1701473848678-13029383&showDetails=true
```

#### Réponse détaillée

```
<response>
    <batchId>demo4-1701473848678-13029383</batchId>
    <status>complete</status>
    <batchSize>1</batchSize>
    <consumedCount>1</consumedCount>
    <successfulUpdates>1</successfulUpdates>
    <profilesNotFound>0</profilesNotFound>
    <failedUpdates>0</failedUpdates>
</response>
```

## Gérer les valeurs vides dans le [!DNL Bulk Profile Update API] {#empty}

Lors de l’utilisation de [!DNL Target] [!DNL Bulk Profile Update API] (v1 ou v2), il est important de comprendre comment le système gère les valeurs de paramètre ou d’attribut vides.

### Comportement attendu

L’envoi de valeurs vides (champs « », nuls ou manquants) pour des paramètres ou attributs existants ne réinitialise pas ou ne supprime pas ces valeurs dans la banque de profils. C&#39;est intentionnel.

* **Les valeurs vides sont ignorées** : l’API filtre les valeurs vides pendant le traitement pour éviter les mises à jour inutiles ou dénuées de sens.

* **Pas d&#39;effacement des données existantes** : si un paramètre a déjà une valeur, l&#39;envoi d&#39;une valeur vide la laisse inchangée.

* **Les lots vides uniquement sont ignorés** : si un lot contient uniquement des valeurs vides ou nulles, il est entièrement ignoré et aucune mise à jour n’est appliquée.

### Remarques supplémentaires

Ce comportement s’applique à la fois aux versions v1 et v2 de [!DNL Bulk Profile Update API].

Toute tentative d’effacement ou de suppression d’un attribut en envoyant une valeur vide est sans effet.
