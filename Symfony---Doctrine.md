Doctrine is kort geleden geintroduceerd en de overstap is nog lang niet klaar.

De trait `CsrDelft\model\OrmTrait` is er om er voor te zorgen dat de overstap makkelijk gaat. Deze trait bevat een aantal functies die modellen in csrdelft/orm hebben en die in Doctrine net ietsje anders werken. Deze trait is bedoeld om gebruikt te worden in combinatie met een `Doctrine\Bundle\DoctrineBundle\Repository\ServiceEntityRepository`.

# Stappenplan voor omschrijven naar Doctrine

## Entity ombouwen

1. Laat de entity class niets extenden
1. Verplaats de entity class naar `lib/entity`
1. Voeg `use Doctrine\ORM\Mapping as ORM;` toe  aan de usings.
1. Voeg een annotatie toe om te verwijzen naar de repository (model) en eventueel `@ORM\Table('tablename')`
```php
/**
 * @ORM\Entity(repositoryClass="CsrDelft\repository\eetplan\EetplanRepository")
 */
class Eetplan {
```
5. Voeg annotaties toe aan de properties (zie https://www.doctrine-project.org/projects/doctrine-orm/en/latest/reference/basic-mapping.html), ze kunnen gewoon public blijven.
```php
/**
 * @ORM\Column(type="string", length=4)
 * @var string
 */
public $uid;
```
6. Verwijder de static attributen die door het orm gebruikt werden.

## Model ombouwen

1. Laat het model `Doctrine\Bundle\DoctrineBundle\Repository\ServiceEntityRepository` extenden ipv `PersistenceModel`. En hernoem naar `<Entity>Repository` (voor het overzicht).
2. Verplaats het model naar `lib/repository `
2. Repareer de constructor van het model

```php
public function __construct(ManagerRegistry $registry) {
	parent::__construct($registry, /*EntityClass*/Eetplan::class);
}
```
4. Loop alle plekken na waar er functies op de model worden aangeroepen (bijv. `count`, `retrieveByUUID`) en controleer of deze gedefinieerd zijn. Breid `OrmTrait` uit waar nodig.

5. Zorg er voor dat op alle plekken de repository door de servicecontainer wordt opgepakt. Gebruik desnoods `ContainerFacade::getContainer()->get(Repository::class)` om aan de repository te komen.

## Verdere zaken

- `ContainerFacade` kan worden gebruikt om toegang te krijgen tot de servicecontainer van Symfony. Deze moet spaarzaam gebruikt worden, als er echt geen andere manier is. Op dit moment wordt hij bijvoorbeeld in DataTable gebruikt, deze klasse moet eigenlijk omgeschreven worden naar een factory die wel toegang heeft tot de service container.

- Foreign keys worden heel mooi ondersteund door Doctrine, dit zou redelijk makkelijk om te schrijven moeten zijn. Heb er nog niet heel erg hard naar gekeken.

- Groepen worden waarschijnlijk een kriem.

- Migraties worden nog met Phinx gedaan. Ik weet niet op welk punt we de migraties van doctrine kunnen gaan gebruiken.

- Caching moet nog worden uitgezocht.

- Types in Doctrine werken beter, zo zijn datums ook daadwerkelijke Date objecten. Als dit niet zo is gaan er dingen stuk.
