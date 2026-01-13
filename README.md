## Un autre dépôt absurde lié aux pédales de guitare

La pédale de guitare numérique [basée sur RP2354 et TAC5112]([https://github.com/torvalds/GuitarPedal](https://github.com/artemis62820/artemis62820-pedale-de-guitare)) fonctionne effectivement, même si je ne suis pas ravi de certains de mes choix d'interface analogique (notamment les potentiomètres, et je commence à détester le commutateur au pied cliquable, même si j'apprécie qu'il serve également de sélecteur de démarrage pour la programmation).

Mais tandis que la conception matérielle est archivée pendant que je médite sur les mystères de la vie et des interfaces utilisateur physiques, je continue d'étudier les effets numériques en parallèle. Cependant, pour l'instant, je me dis simplement : « Puisque tout est numérique, simulons-le et ne nous préoccupons pas trop du matériel. »

Ce sont, comme les circuits analogiques qui ont marqué le début de mon parcours, des effets ludiques
à ne pas prendre au sérieux. L'objectif principal de leur conception a été
d'apprendre les bases du traitement audio numérique. Exactement comme la pédale de guitare m'avait permis d'apprendre le fonctionnement du matériel.

Donc pas de vocodeurs sophistiqués basés sur la FFT ni rien de ce genre, juste des filtres IIR
et des boucles de délai basiques. Tout est « échantillon unique en entrée, échantillon unique en sortie
sans latence ». L'échantillon peut être stocké dans une boucle de délai pour être
récupéré ultérieurement (pour chaque effet), mais il ne subit aucun traitement.

J'étais satisfait des latences inférieures à la milliseconde du TAC5112 pour la transmission du signal
à travers la chaîne ADC->DAC, et ce dispositif est conçu pour perpétuer cette performance.
De plus, je n'ai jamais rien fait de tel auparavant, donc c'est
très basique et simple, étant donné mon inexpérience.

En d'autres termes : les filtres IIR ne sont pas des émulations sophistiquées d'ampli guitare ou de baffle, du genre d'une pédale moderne. Non, bien qu'ils émulent des circuits analogiques comme un phaser, ils le font en simulant les effets d'un réseau RC avec un simple filtre passe-tout numérique, sans recourir à des procédés réellement *ingénieux*.

Notez également que l'outil de visualisation Python a été essentiellement écrit par
vibe-coding. Je connais mieux les filtres analogiques — et ce n'est pas grand-chose — que Python. Au départ, c'était ma programmation habituelle du genre « Google
et imitation », mais j'ai ensuite supprimé
l'intermédiaire — moi-même — et j'ai simplement utilisé Google Antigravity pour créer le visualiseur d'échantillons audio.
