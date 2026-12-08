# Imprimantes 3D Elegoo

Suivez vos imprimantes 3D Elegoo dans Gladys, sur votre réseau local, sans le
cloud Elegoo : état de l'impression, progression, couches, temps écoulé et
restant, nom du fichier, températures et ventilateurs, déclencheurs de scène
quand une impression se termine, échoue ou passe en pause, et, si vous
arrêter une impression depuis une scène et, si vous l'autorisez, la mettre
en pause ou la reprendre.

Intégration non officielle, sans lien avec Elegoo.

> **Jamais testée sur une vraie imprimante.** Cette première version n'a
> jamais été testée sur une vraie imprimante : elle suit le protocole public
> SDCP d'Elegoo et l'intégration Home Assistant `elegoo-homeassistant`, et n'a
> été vérifiée qu'avec des imprimantes simulées. Vos retours sont les
> bienvenus sur le forum Gladys.

## Imprimantes compatibles

Les imprimantes Elegoo qui parlent **SDCP V3** par une WebSocket locale
(port 3030) :

- résine : Saturn 4 Ultra, Saturn 4 Ultra 16K, Mars 5 Ultra (et les autres
  Saturn / Mars SDCP V3) ;
- FDM : Centauri Carbon.

Non prises en charge : la Saturn 3 Ultra et les autres imprimantes en SDCP V1
par MQTT (l'intégration les reconnaît et le signale dans son état), la
Centauri Carbon 2 (autre protocole), et les imprimantes sans réseau.

## Mise en place

1. Donnez à chaque imprimante une **adresse IP fixe** dans votre box
   (réservation DHCP). L'adresse s'affiche sur l'écran de l'imprimante, dans
   les réglages réseau.
2. Dans Gladys, ouvrez l'intégration Elegoo, saisissez les adresses dans
   **Adresses IP des imprimantes** (séparées par des virgules), et
   enregistrez. C'est le moyen fiable : l'intégration tourne dans un conteneur
   qui n'entend pas les diffusions du réseau.
3. Ou cliquez sur **Chercher les imprimantes** : Gladys envoie le message de
   découverte SDCP (UDP port 3000) sur votre réseau et liste les imprimantes
   qui répondent. S'il ne trouve rien, saisissez les adresses.
4. Les imprimantes apparaissent dans l'onglet **Découverte** dès qu'elles ont
   envoyé leur état : ajoutez-les.

Une imprimante n'accepte que quelques connexions à la fois (application
Elegoo, trancheur, Home Assistant...) : si elle ne répond pas, fermez-en une.

## Ce que Gladys affiche

| Fonctionnalité                     | Remarques                                                                                                      |
| ---------------------------------- | -------------------------------------------------------------------------------------------------------------- |
| État de l'impression               | Au repos, Préparation, Impression, Mise en pause, En pause, Arrêt en cours, Arrêtée, Terminée, Erreur, Occupée |
| État de la machine                 | Ce que fait l'imprimante (impression, transfert de fichier, autotest, mise à niveau...)                        |
| Progression (%)                    | Donnée par l'imprimante, ou calculée d'après les couches                                                       |
| Couche en cours, nombre de couches |                                                                                                                |
| Temps écoulé, temps restant        | En minutes                                                                                                     |
| Fichier                            | Le fichier en cours d'impression (le dernier au repos)                                                         |
| Erreur, code d'erreur              | 0 et « Aucune » quand tout va bien                                                                             |
| Températures                       | FDM : buse, plateau, enceinte ; résine : LED UV, et la cuve si l'imprimante a un capteur                       |
| Ventilateurs                       | FDM : ventilateurs de pièce, auxiliaire et d'enceinte (%)                                                      |

Chaque imprimante ne reçoit que les températures et ventilateurs qu'elle
signale. Les températures et ventilateurs sont envoyés au plus une fois par
minute ; les autres valeurs dès qu'elles changent. Les imprimantes envoient
seules leurs changements, et Gladys leur demande aussi leur état à chaque
**Intervalle de rafraîchissement** (30 s par défaut).

La **Langue des noms et des états** s'applique aux noms des fonctionnalités
des imprimantes ajoutées ensuite et aux textes (état de l'impression, erreur).

## Scènes

Déclencheurs, chacun avec l'imprimante à surveiller :

- **Impression Elegoo terminée** : une impression vue en cours se termine
  avec succès (une fois par impression). Variable : `file`.
- **Erreur d'impression Elegoo** : un état d'erreur, une erreur
  d'impression, ou un message d'erreur de l'imprimante. Variables : `file`,
  `error`, `error_code`.
- **Impression Elegoo en pause** : l'impression passe en pause, quelle que
  soit l'origine de la pause. Variable : `file`.

Seuls les changements vus pendant que Gladys est connecté comptent : une
impression terminée pendant que l'imprimante ou Gladys était éteint ne
déclenche rien.

## Pilotage des impressions (pause et reprise désactivées par défaut)

L'action de scène **Piloter une impression Elegoo** met en pause, reprend ou
arrête l'impression en cours. Pause et reprise sont refusées tant que vous
n'avez pas coché **Autoriser pause et reprise depuis Gladys** : toute personne
pouvant modifier les scènes de votre Gladys pourrait alors modifier une
impression. L'arrêt est la commande de protection : il n'est jamais bloqué, ni
par cette option, ni par une imprimante qui ne renvoie pas son état.

Règles de sécurité :

- Gladys **ne lance jamais d'impression** et **ne déplace jamais les axes** :
  ces commandes n'existent pas dans l'intégration.
- Avant une pause ou une reprise, l'imprimante est interrogée sur son état.
  Sans réponse récente, rien n'est envoyé. La commande est aussi refusée si
  elle ne convient pas : pause seulement pendant une impression, reprise
  seulement en pause.
- Un arrêt part tel quel dès que l'imprimante est connectée ; si rien
  n'imprime, l'imprimante elle-même le refuse et Gladys rapporte sa réponse.
- Pause et reprise partent une à la fois par imprimante. Un arrêt part
  aussitôt, devant elles, et une pause ou une reprise pas encore partie est
  abandonnée. Une commande que l'imprimante ne confirme pas en 5 secondes est
  signalée comme telle : vérifiez l'imprimante, elle a pu être appliquée.

## Dépannage

- **« Pas encore de réponse de ... »** : l'imprimante est éteinte, l'adresse
  est fausse, ou toutes ses connexions sont prises. Vérifiez qu'elle est
  joignable depuis la machine Gladys. L'intégration réessaie seule, en
  attendant un peu plus à chaque fois (jusqu'à 5 minutes).
- **La recherche ne trouve rien** : saisissez les adresses ; la découverte
  dépend du réseau entre Gladys et les imprimantes.
- **Une imprimante a changé d'adresse** : remplacez l'ancienne adresse par
  la nouvelle dans la configuration ; l'imprimante est reconnue par
  l'identifiant de sa carte, son appareil et son historique sont gardés.
- Pour oublier une imprimante, retirez son adresse et supprimez son appareil.

## Confidentialité

Tout reste sur votre réseau local : Gladys parle directement aux imprimantes
(WebSocket sur le port 3030, UDP sur le port 3000). Rien n'est envoyé à Elegoo
ni à personne d'autre.

ELEGOO et son logo sont des marques de Shenzhen Elegoo Technology Co., Ltd. Cette intégration est non officielle, sans lien avec Shenzhen Elegoo Technology Co., Ltd. ni approuvée par Shenzhen Elegoo Technology Co., Ltd.
