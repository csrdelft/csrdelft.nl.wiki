# Controller

In de controller komt alles bij elkaar, deze hangt namelijk [Models](Framework-Model) aan [Views](Framework-View) gebasseerd op de gegeven route. Een controller wordt vanuit `htdocs/index.php` aangeroepen en is dus het eerste wat er tegen wordt gekomen.

Er zijn twee smaakjes controller in het framework, de `AclController` en de `Controller`. De AclController is het makkelijkst om te gebruiken.

## Functies

### `__construct($query)`

De query variabele bevat alle data van de opgevraagde url, deze moet doorgespeeld worden naar `parent::__construct`, samen met de model die gebruikt wordt. De eerste regel van `__construct` is dus altijd in de vorm `parent::__construct($query, EenSoortModel::instance());`

Hierna wordt de acl (Acces Control List) ingesteld, hier wordt per functie van de controller aangegeven wie het mag doen. Dit is een ingewikkeld process (zie AccessModel.class.php). De woorden in `AccessModel->permissions` kunnen worden gebruikt (AccessModel.class.php vanaf regel 281), maar ook groepen zoals commissie:PubCie en rollen binnen een groep zoals bestuur:fiscus of zelfs groepstatus zoals commissie:soccie:ot en nog veel meer.

Deze acl is een array met als key de functie in controller en als waarde de permissie die nodig is en wordt opgeslagen in `$this->acl`. `$this->getRequestMethod() === 'POST'` is handig om te kijken of de request een post request is, op deze manier kan 1 pagina opslaan en bekijken tegelijk, waarbij voor opslaan andere rechten nodig zijn.

Als een doel niet in acl gevonden wordt, wordt een 404 pagina aan de eindgebruiker gepresenteerd.

### `performAction(array $args)`

Dit is de functie die door de controller aangeroepen wordt en kan worden gebruikt om de parameters van de request door te pluizen. In deze functie moet `$this->action` gezet worden, dit is een string die overeen komt met de functie die aangeroepen wordt.

Aan het eind moet `parent::performAction(array)` uitgevoerd worden, deze zorgt ervoor dat de functie in `$this->action` uitgevoerd wordt met de waarden die aan de parent worden meegegeven.

Functies die in performAction te gebruiken zijn om de parameters te bekijken zijn `$this->getParam($key)` en `$this->getParams($num)`, om respectievelijk de `$key`de parameter op te vragen (named: KVP of positional: REST) of alle parameters na `$num` op te vragen (let op de s in getParams).

Probeer niet teveel logica in `performAction` te stoppen, wat hier gebeurd moet voor _alle_ routes in de controller gelden, dus houdt het generiek.

### Verzin je functie

De functie die parent::performAction uitvoert moet er uiteindelijk voor zorgen dat `$this->view` een view bevat, deze wordt dan uiteindelijk gerendered met `$view->view()` door index.php.

Gebruik de hulpfunctie `view($template, $vars)` om een (Blade) view te creeeren. 

## Aanbevolen structuur
```PHP
/**
 * @property VoorbeeldModel $model
 */
class VoorbeeldController extends AclController {
  public function __construct($query) {
    parent::__construct($query, VoorbeeldModel::instance());
    if (!this->isPosted()) {
      $this->acl = array(
        'lijst' => 'P_VOORBEELD_READ',
        'bekijken' => 'P_VOORBEELD_DETAIL'
      );
    } else {
      $this->acl = array(); // Mag niet posten
    }
  }

  public function performAction(array $args = array()) {
    $this->action = 'lijst';
    if ($this->hasParam(1)) {
      $this->action = 'bekijken';
      $args = $this->getParams(1);
    }
    $this->view = parent::performAction($args);
  }

  public function lijst() {
    return view('voorbeeld.lijst', [
      'voorbeelden' => $this->model->find()
    ]);
  }

  public function bekijken($id) {
    return view('voorbeeld.bekijken', [
      'voorbeeld' => $this->model->get($id)
    ]);
  }
}
```
