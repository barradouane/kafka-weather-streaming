# Météo en continu

**Apache Kafka · PySpark Structured Streaming · Open-Meteo · Matplotlib**

Comment passer d’une mesure météo à une alerte par ville ? Le pipeline collecte les observations, calcule des niveaux d’alerte pour le vent et la chaleur, puis restitue leur évolution sur trois jours.

![Tableau de bord météo sur trois jours](work/meteo_dashboard_3days.png)

## Deux usages du même flux

```mermaid
flowchart TD
    A["Observations Open-Meteo"] --> B["Kafka · weather_stream"]
    B --> C["Spark · Alertes de vent et de chaleur"]
    C --> D["Kafka · weather_transformed"]
    D --> E["Agrégats par ville sur une minute"]
    D --> F["Archives JSON par pays et par ville"]
    F --> G["Tableau de bord sur trois jours"]
```

## Suivre une observation

| Étape | Traitement |
| --- | --- |
| [Collecte](work/3.py) | Le producteur interroge Open-Meteo et publie les observations dans `weather_stream`. |
| [Transformation](work/4.py) | Spark calcule les deux niveaux d’alerte et alimente `weather_transformed`. |
| [Agrégation](work/5.py) | Les fenêtres d’une minute avancent toutes les 30 secondes pour suivre les variations par ville. |
| [Archivage](work/6.py) | Un consommateur classe les alertes par pays et par ville dans des fichiers `alerts.json`. |
| [Visualisation](work/7.py) | Pandas rassemble les fichiers et Matplotlib génère le tableau de bord. |

## Tester le transport des messages

Configurer `KAFKA_BOOTSTRAP` (par défaut `kafka:9092`). Utiliser le [producteur de test](work/1.py) et le [consommateur](work/2.py) avant de lancer la collecte. Pour l’archivage et la visualisation, pointer `HDFS_BASE` vers le même répertoire monté.

La requête Open-Meteo ne transmet pas de clé. Les clients Kafka présentés utilisent l’adresse du broker sans fournir d’identifiants SASL.
