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
|                            | 3. Le système envoie une requête de connexion au serveur.                                                     |
|                            | 4. Le serveur répond avec les informations de l'utilisateur.                                     |
|                            | 5. Le système enregistre ces informations.                                             |
|                            | 6. Le système met à jour la liste latérale des salons.                                                   |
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
|                            | 2. Le système envoie une requête d'adhésion au salon au serveur contenant les données de l'utilisateur ainsi que du salon.           |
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
| Scénario(s) alternatif(s): | Aucun                                                                                  |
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
| Scénario(s) alternatif(s): | Aucun                                                                                  |
|                    Statut: | WIP                                                                                                                                       |
|                    Auteur: | Dany Oliveira da Costa                                                                                                                    |
|               Date/Version | 22.08.2017                                                                                                                                |

### Modifie salon

|                        ID: | 6                                                                                                                                |
|---------------------------:|----------------------------------------------------------------------------------------------------------------------------------|
|                     Titre: | Modifie salon                                                                                                                    |
|               Description: | L’utilisateur peut modifier le salon auquel il est propriétaire.                                                                 |
|          Acteur principal: | L’utilisateur                                                                                                                    |
|             Préconditions: | L'utilisateur a remplit tous les champs                                                                                          |
|             Postconditions | La fenêtre se ferme, la barre latérale des salons se met à jour.                                                                 |
|          Scénario nominal: | 1. L’utilisateur saisit les informations relatives au salon (title, description, keepChannel, owner).                            |
|                            | 2. Pour chaque champ, le système envoie une requête de modification au serveur contenant les informations précédemment remplies. |
|                            | 3. Pour chaque champs, le serveur retourne un message de confirmation.                                                           |
|                            | 4. Le système ferme le formulaire.                                                                                               |
|                            | 5. Le système met à jour la barre latérale des salons.                                                                           |
| Scénario(s) alternatif(s): | Aucun                                                                                                                            |
|                    Statut: | WIP                                                                                                                              |
|                    Auteur: | Dany Oliveira da Costa                                                                                                           |
|               Date/Version | 22.08.2017                                                                                                                       |

### Se déconnecte

|                        ID: | 7                                                                                                                                     |
|---------------------------:|---------------------------------------------------------------------------------------------------------------------------------------|
|                     Titre: | Se déconnecte                                                                                                                         |
|               Description: | L’utilisateur se déconnecte du serveur.                                                                                               |
|          Acteur principal: | L’utilisateur                                                                                                                         |
|             Préconditions: | L'utilisateur est connecté                                                                                                            |
|             Postconditions | La page de connexion à un nouveau serveur s'affiche.                                                                                  |
|          Scénario nominal: | 1. L’utilisateur clique sur le bouton de déconnexion                                                                                  |
|                            | 2. Le système envoie une requête de déconnexion au serveur.                                                                           |
|                            | 3. Le serveur retourne un message de confirmation.                                                                                    |
|                            | 4. Pour chaque salons rejoint, le système envoie une requête de sortie contenant le GUID de l'utilisateur et le nom du salon rejoint. |
|                            | 5. Le serveur retourne une confirmation pour chaque requête envoyée.                                                                  |
|                            | 6. Le système affiche la page de connexion.                                                                                           |
| Scénario(s) alternatif(s): | Aucun                                                                                                                                 |
|                    Statut: | WIP                                                                                                                                   |
|                    Auteur: | Dany Oliveira da Costa                                                                                                                |
|               Date/Version | 22.08.2017                                                                                                                            |