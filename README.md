# Philosophers

Implémentation du problème classique du **dîner des philosophes** en C, avec des
threads POSIX (`pthread`) et des mutex. Projet de l'école 42.

## Le problème

`N` philosophes sont assis autour d'une table ronde. Au centre, un grand plat de
spaghettis ; entre chaque paire de voisins, **une seule fourchette** (donc `N`
fourchettes pour `N` philosophes). Un philosophe alterne trois états : il **mange**,
il **dort**, il **pense**. Pour manger il doit tenir **deux** fourchettes, celle de
sa gauche et celle de sa droite.

S'il ne mange pas pendant `time_to_die` millisecondes depuis le début de son dernier
repas, il meurt. Le but : faire tourner la simulation sans qu'aucun philosophe ne
meure, tout en évitant les interblocages (*deadlock*) et les accès concurrents non
protégés (*data races*).

## Compilation

```bash
cd philo
make
```

Cibles disponibles :

| Cible | Effet |
| --- | --- |
| `make` / `make all` | Compile le binaire `philo` |
| `make clean` | Supprime les objets et les dépendances (`make/`) |
| `make fclean` | `clean` + supprime le binaire |
| `make re` | `fclean` + recompilation complète |

Compilation avec `cc -Wall -Werror -Wextra`, gestion automatique des dépendances
via `-MMD -MP`. Aucune dépendance externe hors la libc et `pthread`.

## Utilisation

```
./philo <nombre_de_philosophes> <time_to_die> <time_to_eat> <time_to_sleep> [nombre_de_repas]
```

| Argument | Description |
| --- | --- |
| `nombre_de_philosophes` | Nombre de philosophes, donc de fourchettes (1 à 200) |
| `time_to_die` | Délai en ms sans manger au-delà duquel un philosophe meurt |
| `time_to_eat` | Durée d'un repas en ms (fourchettes occupées pendant ce temps) |
| `time_to_sleep` | Durée du sommeil en ms |
| `nombre_de_repas` | *Optionnel* : la simulation s'arrête quand chaque philosophe a mangé ce nombre de fois |

Tous les arguments doivent être des entiers strictement positifs. Si le dernier
argument est omis, la simulation ne s'arrête qu'à la mort d'un philosophe.

### Exemples

```bash
# Personne ne devrait mourir
./philo 5 800 200 200

# Personne ne devrait mourir, la simulation s'arrête après 7 repas chacun
./philo 5 800 200 200 7

# Un philosophe seul : il prend une fourchette et meurt (une seule dispo)
./philo 1 800 200 200

# Cas serré : un philosophe devrait mourir
./philo 4 310 200 100
```

### Sortie

Chaque événement est affiché sur une ligne, horodatée en millisecondes depuis le
démarrage de la simulation :

```
0 1 is thinking
101 1 has taken a fork
101 1 has taken a fork
101 1 is eating
301 1 is sleeping
501 1 is thinking
```

Les états sont colorés dans le terminal (fourchettes en jaune/orange, repas en
vert, sommeil en bleu, réflexion en cyan, mort en rouge). Aucune ligne n'est
affichée après l'annonce d'une mort.

## Fonctionnement

- **Un thread par philosophe** exécute la boucle `penser → prendre les fourchettes →
  manger → dormir`.
- **Un thread moniteur** parcourt en continu les philosophes (toutes les ms) pour
  détecter une mort (`now - last_meal >= time_to_die`) ou le fait que tout le monde
  a atteint son quota de repas. Dans les deux cas il lève le drapeau d'arrêt, ce qui
  fait sortir tous les autres threads de leur boucle.
- **Anti-deadlock** : les philosophes d'`id` pair prennent d'abord la fourchette
  gauche, ceux d'`id` impair d'abord la droite, et les reposent dans l'ordre
  inverse. En complément, les pairs attendent `time_to_eat / 2` au démarrage et, si
  le nombre de philosophes est impair, chaque tour commence par la même
  temporisation, ce qui désynchronise les prises de fourchettes.
- **Mutex dédiés** : un par fourchette, plus un mutex pour l'affichage, un pour le
  drapeau de mort, un pour les compteurs de repas, un pour les timestamps de dernier
  repas, un pour le nombre de philosophes. Chaque donnée partagée n'est lue ou
  écrite qu'en section critique.
- **Attentes précises** : `usleep_loop()` découpe les temporisations en tranches de
  500 µs et vérifie le drapeau d'arrêt à chaque tour, pour ne jamais dépasser
  l'échéance et s'arrêter au plus vite quand la simulation se termine.

## Structure du projet

```
philo/
├── Makefile
├── include/
│   └── philo.h              # structures (t_philo, t_data, t_times) et prototypes
└── src/
    ├── main.c               # enchaînement : args → mutex → philos → routines
    ├── args.c               # ft_atoll et validation des arguments
    ├── error.c              # messages d'erreur d'arguments
    ├── mutexes.c            # initialisation des mutex
    ├── mutexes_error.c      # nettoyage en cas d'échec d'init d'un mutex
    ├── threads_errors.c     # nettoyage en cas d'échec de pthread_create
    ├── philos.c             # initialisation des philosophes et de leurs pointeurs
    ├── time.c               # horloge en ms et temps de départ
    ├── routines.c           # création/join des threads, moniteur, boucle de vie
    ├── philo_routine.c      # prise et dépôt des fourchettes, condition d'arrêt
    ├── routine_utils.c      # affichage synchronisé et attente précise
    ├── monitor_routine.c    # quota de repas atteint, arrêt de la simulation
    └── free.c               # destruction des mutex
```

## Contraintes

- Maximum **200** philosophes (`MAX_PHILOS` dans [philo.h](philo/include/philo.h)).
- Aucune variable globale : tout l'état vit dans `t_data`, passé par pointeur.
- Pas d'allocation dynamique : les tableaux sont dimensionnés à `MAX_PHILOS`.
