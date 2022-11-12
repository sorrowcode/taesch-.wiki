## Architekturdiagramm

```mermaid
C4Container

title Architecture

Person(user, "User")

Boundary(app, "Taesch!", "Shopping List App") {
	System(frontend, "Frontend")
	System(logic, "Logic")
}

Boundary(firebase, "Firebase", "Cloud") {
	SystemDb(firestore, "Firestore", "noSQL")
}
  
Rel(user, frontend, "interacts")
BiRel(frontend, logic, "communicates")
BiRel(logic, firestore, "requests and sends data")
```

## Klassendiagramm

```mermaid
classDiagram
class APIQuerier
APIQuerier : -_apiUrl String
APIQuerier : -_jsonMapData Map~String, dynamic~
APIQuerier : +makeHTTPRequest() Future<void>
APIQuerier : +extractJSONData() List<MapSpot>

class MapQueryIndexes
MapQueryIndexes : +name$ String
MapQueryIndexes : +latitude$ String
MapQueryIndexes : +longitude$ String

class OSMQueries
OSMQueries : +query1Heilbronn$ String
OSMQueries : +queryTestAreaParis$ String
OSMQueries : +queryTestBoundingBoxPostBox$ String
OSMQueries : +queryTestHighspeedCameras$ String
OSMQueries : +queryTimeoutSeconds$ int
OSMQueries : +OSMQueryBuilder()$ String

class Repository
Repository : +isDarkModeEnabled bool
Repository : -_shoppingListItems List~ShoppingListItem~
Repository : +shoppingListSize ValueNotifier~int~
Repository o-- ValueNotifier~int~
Repository : +shopsCache List~Shop~
Repository : +shopsCacheSize ValueNotifier~int~
Repository o-- ValueNotifier~int~
Repository : -_singleton$ Repository
Repository o-- Repository
Repository : +shoppingListItems List~ShoppingListItem~

class PersistStorage
PersistStorage : +read() dynamic
PersistStorage : +insert() void
PersistStorage : +update() void
PersistStorage : +delete() void

class StorageShopItems
StorageShopItems : -_db Database
StorageShopItems o-- Database
StorageShopItems : +create()$ Future<StorageShopItems>
StorageShopItems : +delete() Future<void>
StorageShopItems : +read() Future<List<ShoppingListItem>>
StorageShopItems : +update() Future<void>
StorageShopItems : +insert() Future<void>
PersistStorage <|.. StorageShopItems

class App
App : -_vm AppVM
App o-- AppVM
App : +createState() State<StatefulWidget>
App : +of()$ _AppState?
StatefulWidget <|-- App

class _AppState
_AppState : +build() Widget
_AppState : +changeTheme() void
State <|-- _AppState

class Discount
Discount : -_shoppingListItem List~ShoppingListItem~
Discount : +shoppingListItem List~ShoppingListItem~

class ErrorCase
<<enumeration>> ErrorCase
ErrorCase : +index int
ErrorCase : +values$ List~ErrorCase~
ErrorCase : +noEmail$ ErrorCase
ErrorCase o-- ErrorCase
ErrorCase : +invalidEmail$ ErrorCase
ErrorCase o-- ErrorCase
ErrorCase : +noPassword$ ErrorCase
ErrorCase o-- ErrorCase
ErrorCase : +noLowerCaseLetter$ ErrorCase
ErrorCase o-- ErrorCase
ErrorCase : +noUpperCaseLetter$ ErrorCase
ErrorCase o-- ErrorCase
ErrorCase : +noNumber$ ErrorCase
ErrorCase o-- ErrorCase
ErrorCase : +noSpecialCharacter$ ErrorCase
ErrorCase o-- ErrorCase
ErrorCase : +tooLongOrTooShort$ ErrorCase
ErrorCase o-- ErrorCase
ErrorCase : +noUsername$ ErrorCase
ErrorCase o-- ErrorCase
ErrorCase : +invalidUsername$ ErrorCase
ErrorCase o-- ErrorCase
ErrorCase : +notSamePassword$ ErrorCase
ErrorCase o-- ErrorCase
ErrorCase : +emptyField$ ErrorCase
ErrorCase o-- ErrorCase
Enum <|.. ErrorCase

class MapSpot
MapSpot : +name String
MapSpot : +long double
MapSpot : +lat double
MapSpot : +address String

class ScreenState
<<enumeration>> ScreenState
ScreenState : +index int
ScreenState : +values$ List~ScreenState~
ScreenState : +shoppingList$ ScreenState
ScreenState o-- ScreenState
ScreenState : +nearShops$ ScreenState
ScreenState o-- ScreenState
ScreenState : +settings$ ScreenState
ScreenState o-- ScreenState
Enum <|.. ScreenState

class Shop
Shop : -_spot MapSpot
Shop o-- MapSpot
Shop : +discount Discount
Shop o-- Discount
Shop : +name String
Shop : +address String

class ShoppingListItem
ShoppingListItem : +title String
ShoppingListItem : +image String
ShoppingListItem : +tags List~Tag~
ShoppingListItem : +weight double
ShoppingListItem : +toMap() Map<String, dynamic>
ShoppingListItem : +toString() String

class Tag
Tag : +tagName String
Tag : -_priorityValue double
Tag : +priorityValue double

class User
User : +username String
User : +email String
User : +loggedIn bool
User : -_singleton$ User
User o-- User

class WidgetKey
<<enumeration>> WidgetKey
WidgetKey : +index int
WidgetKey : +values$ List~WidgetKey~
WidgetKey : +emailLoginKey$ WidgetKey
WidgetKey o-- WidgetKey
WidgetKey : +passwordLoginKey$ WidgetKey
WidgetKey o-- WidgetKey
WidgetKey : +registrationButtonKey$ WidgetKey
WidgetKey o-- WidgetKey
WidgetKey : +loginButtonKey$ WidgetKey
WidgetKey o-- WidgetKey
WidgetKey : +usernameRegisterKey$ WidgetKey
WidgetKey o-- WidgetKey
WidgetKey : +emailRegisterKey$ WidgetKey
WidgetKey o-- WidgetKey
WidgetKey : +firstPasswordRegisterKey$ WidgetKey
WidgetKey o-- WidgetKey
WidgetKey : +secondPasswordRegisterKey$ WidgetKey
WidgetKey o-- WidgetKey
WidgetKey : +submitButtonKey$ WidgetKey
WidgetKey o-- WidgetKey
Enum <|.. WidgetKey

class MyTools
MyTools : +getElements()$ List<dynamic>

class AddItemDialog
AddItemDialog : -_vm AddItemDialogVM
AddItemDialog o-- AddItemDialogVM
AddItemDialog : +createState() State<StatefulWidget>
StatefulWidget <|-- AddItemDialog

class _AddItemDialogState
_AddItemDialogState : -_formKey GlobalKey~FormState~
_AddItemDialogState o-- GlobalKey~FormState~
_AddItemDialogState : +build() Widget
State <|-- _AddItemDialogState

class ShopsTile
ShopsTile : -_vm ShopsTileVM
ShopsTile o-- ShopsTileVM
ShopsTile : +createState() State<StatefulWidget>
StatefulWidget <|-- ShopsTile

class _ShopsTileState
_ShopsTileState : +build() Widget
State <|-- _ShopsTileState

class HomePage
HomePage : -_vm HomePageVM
HomePage o-- HomePageVM
HomePage : +createState() State<StatefulWidget>
StatefulWidget <|-- HomePage

class _HomePageState
_HomePageState : -_scaffoldKey GlobalKey~ScaffoldState~
_HomePageState o-- GlobalKey~ScaffoldState~
_HomePageState : +build() Widget
_HomePageState : -_setupSideBarElements() List<Widget>
_HomePageState : -_getCurrentScreen() Widget
State <|-- _HomePageState

class LoginPage
LoginPage : +createState() State<StatefulWidget>
StartingPage <|-- LoginPage

class _LoginPageState
_LoginPageState : +bodyElements() List<Widget>
StartingPageState <|-- _LoginPageState

class RegisterPage
RegisterPage : +createState() State<StatefulWidget>
StartingPage <|-- RegisterPage

class _RegisterPageState
_RegisterPageState : +bodyElements() List<Widget>
StartingPageState <|-- _RegisterPageState

class SplashPage
SplashPage : +createState() State<StatefulWidget>
StatefulWidget <|-- SplashPage

class SplashPageState
SplashPageState : +initState() void
SplashPageState : +build() Widget
State <|-- SplashPageState

class StartingPage
<<abstract>> StartingPage
StatefulWidget <|-- StartingPage

class StartingPageState
<<abstract>> StartingPageState
StartingPageState : +vm StartingPageVM
StartingPageState o-- StartingPageVM
StartingPageState : +formKey GlobalKey~FormState~
StartingPageState o-- GlobalKey~FormState~
StartingPageState : +build() Widget
StartingPageState : +bodyElements()* List<Widget>
State <|-- StartingPageState

class NearShopsScreen
NearShopsScreen : -_vm NearShopsScreenVM
NearShopsScreen o-- NearShopsScreenVM
NearShopsScreen : +createState() State<StatefulWidget>
StatefulWidget <|-- NearShopsScreen

class _NearShopsScreenState
_NearShopsScreenState : -_getShopList() List<Widget>
_NearShopsScreenState : +build() Widget
State <|-- _NearShopsScreenState

class SettingsScreen
SettingsScreen : -_vm SettingsScreenVM
SettingsScreen o-- SettingsScreenVM
SettingsScreen : +createState() State<StatefulWidget>
StatefulWidget <|-- SettingsScreen

class _SettingsScreenState
_SettingsScreenState : +build() Widget
State <|-- _SettingsScreenState

class ShoppingListScreen
ShoppingListScreen : -_vm ShoppingListScreenVM
ShoppingListScreen o-- ShoppingListScreenVM
ShoppingListScreen : +createState() State<StatefulWidget>
StatefulWidget <|-- ShoppingListScreen

class _ShoppingListScreenState
_ShoppingListScreenState : +build() Widget
State <|-- _ShoppingListScreenState

class AppVM
AppVM : +appTitle String
AppVM : +repository Repository
AppVM o-- Repository
AppVM : +mode ThemeMode
AppVM o-- ThemeMode

class AddItemDialogVM
AddItemDialogVM : +title String
AddItemDialogVM : +textFormHint String
AddItemDialogVM : +temp ShoppingListItem
AddItemDialogVM o-- ShoppingListItem
AddItemDialogVM : +repository Repository
AddItemDialogVM o-- Repository
AddItemDialogVM : +validateShoppingListItem() ErrorCase?

class ShopsTileVM
ShopsTileVM : +title String
ShopsTileVM : +address String

class HomePageVM
HomePageVM : +repository Repository
HomePageVM o-- Repository
HomePageVM : +screenState ScreenState
HomePageVM o-- ScreenState

class LoginPageVM
LoginPageVM : +title String
LoginPageVM : +emailHint$ String
LoginPageVM : +passwordHint$ String
LoginPageVM : +registrationButtonText String
LoginPageVM : +loginButtonText String
StartingPageVM <|-- LoginPageVM

class RegisterPageVM
RegisterPageVM : +title String
RegisterPageVM : +usernameHint$ String
RegisterPageVM : +emailHint$ String
RegisterPageVM : +passwordHint$ String
RegisterPageVM : +submitButtonText String
RegisterPageVM : +passwordController TextEditingController
RegisterPageVM o-- TextEditingController
RegisterPageVM : +validateUsername() ErrorCase?
RegisterPageVM : +validateSamePassword() ErrorCase?
StartingPageVM <|-- RegisterPageVM

class StartingPageVM
<<abstract>> StartingPageVM
StartingPageVM : +validateEMail() ErrorCase?
StartingPageVM : +validatePassword() ErrorCase?

class NearShopsScreenVM
NearShopsScreenVM : -_apiQuerier APIQuerier
NearShopsScreenVM o-- APIQuerier
NearShopsScreenVM : +repository Repository
NearShopsScreenVM o-- Repository
NearShopsScreenVM : +loadShops() void

class SettingsScreenVM
SettingsScreenVM : +repository Repository
SettingsScreenVM o-- Repository
SettingsScreenVM : +switchTitle String

class ShoppingListScreenVM
ShoppingListScreenVM : +repository Repository
ShoppingListScreenVM o-- Repository

```

Sollte das Klassendiagramm etwas zu klein sein, kann durch Klick auf das rechte obere Icon der Quelltext kopiert werden. Damit das dann besser zu sehen ist, kann die Seite https://mermaid.live/ aufgerufen und der Quelltext eingefügt werden. Diese Seite bietet die Möglichkeit, sich das Diagramm etwas näher anzuschauen.

## Overpass API
Open Street Maps verwendet die Overpass API als Schnittstelle, um map-Queries entgegenzunehmen und schließlich eine Antwort zurück zu schicken.
Exemplarisch kann eine Query für das Anzeigen von Supermärkten in der Stadt Heilbronn wie folgt aussehen:

```bat
[out:json][timeout:50];

area[name="Heilbronn"]->.searchArea;
(
  nwr["shop"="supermarket"](around:2000,49.1427,9.2109)(area.searchArea);
);

out;
```

Zu Beginn kann festgelegt werden in welchem Outputformat die Queryergebnisse zurückgegeben werden sollen (hier JSON).
Das Element "area" definiert den zu durchsuchenden Standort, das Tag "shop" filtert hier die Suche nach Standpunkten mit der Beschreibung "supermarket". Hier kann man die Suche weiter einschränken, wie beispielsweise Name des Supermarkts, Erscheinungsdatum, oder Zugänglichkeit.
Das Tag "around" steht für den zu durchsuchenden Bereich relativ zum Standort. Hier wird in einem Radius von 2000m mit dem Mittelpunkt `lat: 49.1427; long: 9.2109` (Koordinaten für Heilbronn) nach allen Kartenelementen mit der Beschreibung "supermarket" (also nach allen möglichen Supermärkten) gesucht.

Die Anfrage kann man auf der Online-Plattform [overpass-turbo](https://overpass-turbo.eu/) der Overpass API ausprobieren.

## Priorisierungsalgorithmus

Damit die Einkaufselemente eine Priorisierung erhalten bzw. in eine Reihen gebracht werden können, müssen in aller erster Linie Parameter für die Priorisierung definiert werden. Hierbei haben wir uns auf folgende Parameter geeinigt:

- $Produkte = \lbrace produkt_1, produkt_2, ... \rbrace$
- $Einkaufszettel \subseteq Produkte$
- $Einkauf \subseteq Einkaufszettel$
- $Basis = \lbrace Einkauf_1, Einkauf_2, ... \rbrace$
- $Basis = \mathop{\bigcup}\limits_{j\in [k]} Einkauf_j \subseteq Produkte$
- $Größe = |Basis|$
- $Ladenprodukte \subseteq Produkte$
- $Angebotprodukte \subseteq Ladenprodukte$