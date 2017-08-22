### Se connecte

|                        ID: | 1                                                                                                |
|---------------------------:|--------------------------------------------------------------------------------------------------|
|                     Titre: | Se connecte                                                                                      |
|               Description: | L'utilisateur remplit le formulaire (adresse, nom) et se connecte grâce au bouton de validation. |
|          Acteur principal: | L’utilisateur                                                                                    |
|             Préconditions: | Aucune                                                                                           |
|             Postconditions | La page principale s'affiche.                                                                    |
|          Scénario nominal: | 1. L’utilisateur a spécifié son nom d’utilisateur ainsi que l’adresse du serveur.                |
|                            | 2. L’utilisateur clique sur le bouton se connecter.                                                         |
|                            | 3. Le système envoie une requête au serveur.                                                     |
|                            | 4. Le serveur répond avec les informations de l'utilisateur.                                     |
|                            | 5. Le système enregistre ces informations.                                                       |
| Scénario(s) alternatif(s): | 2.1 L’adresse du serveur est incorrecte; affichage d'un message d'erreur.                        |
|                    Statut: | OK                                                                                      |
|                    Auteur: | Dany Oliveira da Costa                                                                           |
|               Date/Version | 22.08.2017                                                                                       |

### Entre dans salon

|                        ID: | 2                                                                                                                |
|---------------------------:|------------------------------------------------------------------------------------------------------------------|
|                     Titre: | Entre dans salon                                                                                                 |
|               Description: | L’utilisateur entre dans un salon existant                                                                       |
|          Acteur principal: | L’utilisateur                                                                                                    |
|             Préconditions: | L’utilisateur s’est connecté.                                                                                    |
|             Postconditions | Le chat s’affiche, l’élément dans la liste latéral se met à jour.                                                |
|          Scénario nominal: | 1. L’utilisateur clique sur le salon grâce à la liste latérale des salons disponibles                            |
|                            | 2. Le système envoie une requête au serveur contenant les données de l'utilisateur ainsi que du salon.           |
|                            | 3. Le serveur retourne les informations du salon rejoint ainsi que la liste des utilisateur connectés à celui-ci |
|                            | 4. Le système met à jour la barre latérale des salons.                                                           |
|                            | 5. Le système affiche la page de chat.                                                                           |
| Scénario(s) alternatif(s): | 2.1. L’utilisateur entre dans un salon qui n’existe plus; affichage d'un message d'erreur                        |
|                    Statut: | OK                                                                                     |
|                    Auteur: | Dany Oliveira da Costa                                                                                           |
|               Date/Version | 22.08.2017                                                                                                       |

### Envoie message

|                        ID: | 3                                                                                                |
|---------------------------:|--------------------------------------------------------------------------------------------------|
|                     Titre: | Envoie message                                                                                   |
|               Description: | L’utilisateur envoie un message dans un chat.                                                    |
|          Acteur principal: | L’utilisateur                                                                                    |
|             Préconditions: | L’utilisateur est entré dans un salon.                                                           |
|             Postconditions | Le message s’affiche dans le chat.                                                               |
|          Scénario nominal: | 1. L’utilisateur saisit son message dans la zone de saisie et l'envoie (touche enter ou bouton). |
|                            | 2. Le système envoie une requête au serveur contenant le message, le salon ainsi que le GUID.    |
|                            | 3. Le serveur retourne une confirmation de réception ainsi que le message envoyé.                |
|                            | 4. Le système ajoute le message envoyé dans le chat.                                             |
| Scénario(s) alternatif(s): | 1.1. L’utilisateur n'a pas saisit de message; le message ne s'envoie pas.                        |
|                    Statut: | WIP                                                                                              |
|                    Auteur: | Dany Oliveira da Costa                                                                           |
|               Date/Version | 22.08.2017                                                                                       |

### Sort d'un salon

|                        ID: | 4                                                                                               |
|---------------------------:|-------------------------------------------------------------------------------------------------|
|                     Titre: | Sort d'un salon                                                                                 |
|               Description: | L’utilisateur sort d'un salon auquel il est connecté                                            |
|          Acteur principal: | L’utilisateur                                                                                   |
|             Préconditions: | L’utilisateur est entré dans un salon.                                                          |
|             Postconditions | Le chat se ferme, l’élément salon dans la liste latérale se met à jour.                         |
|          Scénario nominal: | 1. L’utilisateur sort du salon en utilisant le bouton situé sur la liste latérale.              |
|                            | 2. Le système envoie une requête au serveur contenant le GUID ainsi que le nom du salon quitté. |
|                            | 3. Le serveur retourne une confirmation de réception ainsi que le salon quitté.                 |
|                            | 4. Le système met à jour la liste latérale des salons et ferme le chat.                         |
| Scénario(s) alternatif(s): | Aucun                                                                                           |
|                    Statut: | WIP                                                                                             |
|                    Auteur: | Dany Oliveira da Costa                                                                          |
|               Date/Version | 22.08.2017                                                                                      |

### Crée salon

|                        ID: | 5                                                                                                                                         |
|---------------------------:|-------------------------------------------------------------------------------------------------------------------------------------------|
|                     Titre: | Crée salon                                                                                                                                |
|               Description: | L’utilisateur saisit les informations relatives au salon et y est automatiquement connecté.                                               |
|          Acteur principal: | L’utilisateur                                                                                                                             |
|             Préconditions: | L’utilisateur est connecté au serveur.                                                                                                    |
|             Postconditions | Le chat s’affiche, la liste latérale d’éléments salons se met à jour.                                                                     |
|          Scénario nominal: | 1. L’utilisateur saisit les informations relatives au serveur (title, description, keepChannel).                                          |
|                            | 2. Le système envoie une requête d'admission au serveur contenant le GUID de l'utilisateur ainsi que le nom du salon précédemment saisit. |
|                            | 3. Le serveur retourne le salon fraichement créé ainsi que la liste des utilisateurs.                                                     |
|                            | 4. Pour chaque champs, le système envoie une requête de modification au serveur contenant les informations précédemment remplies.         |
|                            | 5. Le serveur retourne une confirmation de réception pour chaque champ modifié.                                                           |
|                            | 6. Le système ferme le formulaire, met à jour la barre latérale des serveur et affiche la page de chat.                                   |
| Scénario(s) alternatif(s): | Aucun                                                                                                                                     |
|                    Statut: | WIP                                                                                                                                       |
|                    Auteur: | Dany Oliveira da Costa                                                                                                                    |
|               Date/Version | 22.08.2017                                                                                                                                |

### Affiche informations salon

|                        ID: | 6                                                                                   |
|---------------------------:|-------------------------------------------------------------------------------------|
|                     Titre: | Affiche informations salon                                                          |
|               Description: | L’utilisateur affiche les informations du salon qu’il a précédemment rejoint.       |
|          Acteur principal: | L’utilisateur                                                                       |
|             Préconditions: | L’utilisateur a rejoint un salon.                                                        |
|             Postconditions | Une fenêtre affichant les informations s’ouvre.                                     |
|          Scénario nominal: | L’utilisateur a rejoint un salon et souhaite afficher les informations de celui-ci. |
| Scénario(s) alternatif(s): | Le salon n’existe plus                                                              |
|                    Statut: | WIP                                                                                 |
|                    Auteur: | Dany Oliveira da Costa                                                              |
|               Date/Version | 22.08.2017                                                                          |

### Modifie salon

|                        ID: | 7                                                                                      |
|---------------------------:|----------------------------------------------------------------------------------------|
|                     Titre: | Modifie salon                                                                          |
|               Description: | L’utilisateur peut modifier le salon auquel il est propriétaire.                       |
|          Acteur principal: | L’utilisateur                                                                          |
|             Préconditions: | Une fenêtre contenant un formulaire s’ouvre et l’utilisateur peut modifier les champs. |
|             Postconditions | La fenêtre se ferme, les informations du salon ont été mises à jour.                   |
|          Scénario nominal: | L’utilisateur modifie les paramètres du salon (description, KeepChannel, Owner).       |
| Scénario(s) alternatif(s): | Tous les champs ne sont pas rempli.                                                    |
|                    Statut: | WIP                                                                                    |
|                    Auteur: | Dany Oliveira da Costa                                                                 |
|               Date/Version | 22.08.2017                                                                             |

### Lance conversation privée

|                        ID: | 8                                                                                      |
|---------------------------:|----------------------------------------------------------------------------------------|
|                     Titre: | Lance conversation privée                                                              |
|               Description: | L’utilisateur lance une conversation privée avec un autre utilisateur.                 |
|          Acteur principal: | L’utilisateur                                                                          |
|             Préconditions: | L’utilisateur est connecté                                                             |
|             Postconditions | Un élément s’ajoute dans la liste latérale des conversation privée, le chat s’affiche. |
|          Scénario nominal: | L’utilisateur cible est connecté                                                       |
| Scénario(s) alternatif(s): | L’utilisateur cible est déconnecté                                                     |
|                    Statut: | WIP                                                                                    |
|                    Auteur: | Dany Oliveira da Costa                                                                 |
|               Date/Version | 22.08.2017                                                                             |

### Ferme conversation privée

|                        ID: | 9                                                                                       |
|---------------------------:|-----------------------------------------------------------------------------------------|
|                     Titre: | Ferme conversation privée                                                               |
|               Description: | L’utilisateur ferme une conversation privée avec un autre utilisateur.                  |
|          Acteur principal: | L’utilisateur                                                                           |
|             Préconditions: | L’utilisateur a initié une conversation privée                                          |
|             Postconditions | L’élément se supprime dans la liste latérale des conversation privée, le chat se ferme. |
|          Scénario nominal: | L’utilisateur ferme une conversation existante.                                         |
| Scénario(s) alternatif(s): | Aucun                                                                                   |
|                    Statut: | WIP                                                                                     |
|                    Auteur: | Dany Oliveira da Costa                                                                  |
|               Date/Version | 22.08.2017                                                                              |

### Ferme fenêtre

|                        ID: | 10                                                                             |
|---------------------------:|--------------------------------------------------------------------------------|
|                     Titre: | Ferme fenêtre                                                                  |
|               Description: | L’utilisateur peut à tout moment fermer une fenêtre pop-up affichée à l’écran. |
|          Acteur principal: | L’utilisateur                                                                  |
|             Préconditions: | Une fenêtre pop-up est ouverte.                                                |
|             Postconditions | La fenêtre pop-up se ferme.                                                    |
|          Scénario nominal: | L’utilisateur une fenêtre pop-up affichée à l’écran.                           |
| Scénario(s) alternatif(s): | Aucun                                                                          |
|                    Statut: | WIP                                                                            |
|                    Auteur: | Dany Oliveira da Costa                                                         |
|               Date/Version | 22.08.2017                                                                     |