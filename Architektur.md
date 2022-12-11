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
class IProductAction
<<abstract>> IProductAction
IProductAction : +insertProduct()* Future<void>
IProductAction : +getProductList()* Future<List<Product>>
IProductAction : +deleteProduct()* Future<void>
IProductAction : +deleteProductList()* Future<void>
Action <|.. IProductAction

class ProductDTO
ProductDTO : +product Product
ProductDTO o-- Product
ProductDTO : +map Map~String, dynamic~
ProductDTO : +logger LoggerWrapper
ProductDTO o-- LoggerWrapper
ProductDTO : +toMap() void
ProductDTO : +toProduct() void

class SQLDatabase
SQLDatabase : -_database Database
SQLDatabase o-- Database
SQLDatabase : +initialized bool
SQLDatabase : -_generatedTable String
SQLDatabase : -_effectiveTable String
SQLDatabase : +logger LoggerWrapper
SQLDatabase o-- LoggerWrapper
SQLDatabase : +init() Future<void>
SQLDatabase : +deleteProduct() Future<void>
SQLDatabase : +deleteProductList() Future<void>
SQLDatabase : +getProductList() Future<List<Product>>
SQLDatabase : +insertProduct() Future<void>
IProductAction <|.. SQLDatabase

class APIQuerier
APIQuerier : +repository Repository
APIQuerier o-- Repository
APIQuerier : -_apiUrl String
APIQuerier : -_jsonMapData Map~String, dynamic~
APIQuerier : +makeHTTPRequest() Future<void>
APIQuerier : +extractJSONData() List<MapSpot>

class GeolocationTools
GeolocationTools : +repository Repository
GeolocationTools o-- Repository
GeolocationTools : +locateTimeout int
GeolocationTools : +locationTimerPause int
GeolocationTools : +getCurrentPosition() Future<void>
GeolocationTools : -_geolocatorPermissionIsSet() bool
GeolocationTools : +handleLocationPermission() Future<bool>
GeolocationTools : +startGeoTimer() void

class OverpassQueryIndexes
<<enumeration>> OverpassQueryIndexes
OverpassQueryIndexes : +index int
OverpassQueryIndexes : +values$ List~OverpassQueryIndexes~
OverpassQueryIndexes : +name$ OverpassQueryIndexes
OverpassQueryIndexes o-- OverpassQueryIndexes
OverpassQueryIndexes : +latitude$ OverpassQueryIndexes
OverpassQueryIndexes o-- OverpassQueryIndexes
OverpassQueryIndexes : +longitude$ OverpassQueryIndexes
OverpassQueryIndexes o-- OverpassQueryIndexes
OverpassQueryIndexes : +street$ OverpassQueryIndexes
OverpassQueryIndexes o-- OverpassQueryIndexes
OverpassQueryIndexes : +houseNumber$ OverpassQueryIndexes
OverpassQueryIndexes o-- OverpassQueryIndexes
Enum <|.. OverpassQueryIndexes

class OSMQueries
OSMQueries : +query1Heilbronn String
OSMQueries : +queryTestAreaParis String
OSMQueries : +queryTestBoundingBoxPostBox String
OSMQueries : +queryTestHighspeedCameras String
OSMQueries : +queryTimeoutSeconds int
OSMQueries : +maxSearchRadius int
OSMQueries : +minSearchRadius int
OSMQueries : -_searchRadius int
OSMQueries : -_locationLat double
OSMQueries : -_locationLong double
OSMQueries : -_fixedLocation QueryLocation
OSMQueries o-- QueryLocation
OSMQueries : +setSearchRadiusMeters() void
OSMQueries : +getSearchRadiusMeters() int
OSMQueries : +setQueryLocation() void
OSMQueries : +getQueryLocation() QueryLocation
OSMQueries : +setCustomLocation() void
OSMQueries : +getCustomLocation() LatLng
OSMQueries : +osmQueryBuilder() String

class OSMQueryBuilder

class Repository
Repository : +nearShopsScreenTitle String
Repository : -_isDarkModeEnabled bool
Repository : +shopsCache List~Shop~
Repository : +shopsCacheSize ValueNotifier~int~
Repository o-- ValueNotifier~int~
Repository : +sqlDatabase SQLDatabase
Repository o-- SQLDatabase
Repository : -_userPosition Position
Repository o-- Position
Repository : +geolocationTools GeolocationTools
Repository o-- GeolocationTools
Repository : +tools MyTools
Repository o-- MyTools
Repository : +queries OSMQueries
Repository o-- OSMQueries
Repository : -_singleton$ Repository
Repository o-- Repository
Repository : +isDarkModeEnabled bool
Repository : +setPosition() void
Repository : +getUserPosition() Position
Repository : +fillUpCache() void

class App
App : -_vm AppVM
App o-- AppVM
App : -_controller ThemeController
App o-- ThemeController
App : +createState() State<StatefulWidget>
StatefulWidget <|-- App

class _AppState
_AppState : +build() Widget
_AppState : -_mode() ThemeMode
State <|-- _AppState

class QueryException
QueryException : +logCause() void
IException <|-- QueryException

class IException
<<abstract>> IException
IException : +cause String
IException : +logger LoggerWrapper
IException o-- LoggerWrapper
IException : +logCause()* void
Exception <|.. IException

class ThemeController
ThemeController : +themePrefKey$ String
ThemeController : -_darkTheme bool
ThemeController : -_prefs SharedPreferences
ThemeController o-- SharedPreferences
ThemeController : +darkTheme bool
ThemeController : +of()$ ThemeController
ChangeNotifier <|-- ThemeController

class ThemeControllerProvider
ThemeControllerProvider : +controller ThemeController
ThemeControllerProvider o-- ThemeController
ThemeControllerProvider : +updateShouldNotify() bool
InheritedWidget <|-- ThemeControllerProvider

class LoggerWrapper
LoggerWrapper : -_errorLogger$ Logger?
LoggerWrapper o-- Logger
LoggerWrapper : -_logger$ Logger?
LoggerWrapper o-- Logger
LoggerWrapper : +log() void

class LogLevel
<<enumeration>> LogLevel
LogLevel : +index int
LogLevel : +values$ List~LogLevel~
LogLevel : +debug$ LogLevel
LogLevel o-- LogLevel
LogLevel : +info$ LogLevel
LogLevel o-- LogLevel
LogLevel : +error$ LogLevel
LogLevel o-- LogLevel
Enum <|.. LogLevel

class Action
<<abstract>> Action

class Discount
Discount : -_productList List~Product~
Discount : +productList List~Product~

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

class LogMessage
LogMessage : +message dynamic
LogMessage : +title dynamic
LogMessage : +stackTrace StackTrace?

class MapSpot
MapSpot : +name String
MapSpot : +long double
MapSpot : +lat double
MapSpot : +address String

class Product
Product : +name String
Product : +imageUrl String
Product : +quantity int
Product : +tags List~Tag~
Product : +metadata ProductMetadata
Product o-- ProductMetadata

class ProductDTOMapData
<<enumeration>> ProductDTOMapData
ProductDTOMapData : +index int
ProductDTOMapData : +values$ List~ProductDTOMapData~
ProductDTOMapData : +name$ ProductDTOMapData
ProductDTOMapData o-- ProductDTOMapData
ProductDTOMapData : +imageUrl$ ProductDTOMapData
ProductDTOMapData o-- ProductDTOMapData
ProductDTOMapData : +quantity$ ProductDTOMapData
ProductDTOMapData o-- ProductDTOMapData
ProductDTOMapData : +tags$ ProductDTOMapData
ProductDTOMapData o-- ProductDTOMapData
ProductDTOMapData : +positionValue$ ProductDTOMapData
ProductDTOMapData o-- ProductDTOMapData
ProductDTOMapData : +sumOfAllWeights$ ProductDTOMapData
ProductDTOMapData o-- ProductDTOMapData
ProductDTOMapData : +timesBought$ ProductDTOMapData
ProductDTOMapData o-- ProductDTOMapData
Enum <|.. ProductDTOMapData

class ProductMetadata
ProductMetadata : +positionValue double
ProductMetadata : +sumOfAllWeights double
ProductMetadata : +timesBought int

class QueryLocation
<<enumeration>> QueryLocation
QueryLocation : +index int
QueryLocation : +values$ List~QueryLocation~
QueryLocation : +heilbronn$ QueryLocation
QueryLocation o-- QueryLocation
QueryLocation : +neckarsulm$ QueryLocation
QueryLocation o-- QueryLocation
QueryLocation : +karlsruhe$ QueryLocation
QueryLocation o-- QueryLocation
QueryLocation : +stuttgart$ QueryLocation
QueryLocation o-- QueryLocation
Enum <|.. QueryLocation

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
ScreenState : +shopsMap$ ScreenState
ScreenState o-- ScreenState
Enum <|.. ScreenState

class Shop
Shop : -_spot MapSpot
Shop o-- MapSpot
Shop : +discount Discount
Shop o-- Discount
Shop : +name String
Shop : +address String
Shop : +mapSpot MapSpot
Shop o-- MapSpot

class Tag
Tag : +name String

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
WidgetKey : +shoppingListScreenListTile$ WidgetKey
WidgetKey o-- WidgetKey
WidgetKey : +searchButtonKey$ WidgetKey
WidgetKey o-- WidgetKey
WidgetKey : +redMarkerKey$ WidgetKey
WidgetKey o-- WidgetKey
Enum <|.. WidgetKey

class IsolateExecutor
IsolateExecutor : -_function Function
IsolateExecutor : +run() Future<void>

class MyTools
MyTools : +getElements() List<dynamic>
MyTools : +spawnIsolate() void

class AddItemDialog
AddItemDialog : -_vm AddItemDialogVM
AddItemDialog o-- AddItemDialogVM
AddItemDialog : +createState() State<StatefulWidget>
StatefulWidget <|-- AddItemDialog

class _AddItemDialogState
_AddItemDialogState : -_formKey GlobalKey~FormState~
_AddItemDialogState o-- GlobalKey~FormState~
_AddItemDialogState : +logger LoggerWrapper
_AddItemDialogState o-- LoggerWrapper
_AddItemDialogState : +build() Widget
State <|-- _AddItemDialogState

class ShopsTile
ShopsTile : -_vm ShopsTileVM
ShopsTile o-- ShopsTileVM
ShopsTile : +callBack void Function
ShopsTile o-- void Function
ShopsTile : +createState() State<StatefulWidget>
StatefulWidget <|-- ShopsTile

class _ShopsTileState
_ShopsTileState : +logger LoggerWrapper
_ShopsTileState o-- LoggerWrapper
_ShopsTileState : +build() Widget
State <|-- _ShopsTileState

class HomePage
HomePage : +createState() State<StatefulWidget>
StatefulWidget <|-- HomePage

class _HomePageState
_HomePageState : -_scaffoldKey GlobalKey~ScaffoldState~
_HomePageState o-- GlobalKey~ScaffoldState~
_HomePageState : +logger LoggerWrapper
_HomePageState o-- LoggerWrapper
_HomePageState : +screen Widget
_HomePageState o-- Widget
_HomePageState : -_vm HomePageVM
_HomePageState o-- HomePageVM
_HomePageState : +build() Widget
_HomePageState : -_setupSideBarElements() List<Widget>
_HomePageState : -_getCurrentScreen() void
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

class _SplashPageState
_SplashPageState : +logger LoggerWrapper
_SplashPageState o-- LoggerWrapper
_SplashPageState : +repository Repository
_SplashPageState o-- Repository
_SplashPageState : +initState() void
_SplashPageState : +build() Widget
State <|-- _SplashPageState

class StartingPage
<<abstract>> StartingPage
StatefulWidget <|-- StartingPage

class StartingPageState
<<abstract>> StartingPageState
StartingPageState : +vm StartingPageVM
StartingPageState o-- StartingPageVM
StartingPageState : +formKey GlobalKey~FormState~
StartingPageState o-- GlobalKey~FormState~
StartingPageState : +logger LoggerWrapper
StartingPageState o-- LoggerWrapper
StartingPageState : +build() Widget
StartingPageState : +bodyElements()* List<Widget>
State <|-- StartingPageState

class NearShopsScreen
NearShopsScreen : -_vm NearShopsScreenVM
NearShopsScreen o-- NearShopsScreenVM
NearShopsScreen : +createState() State<StatefulWidget>
StatefulWidget <|-- NearShopsScreen

class _NearShopsScreenState
_NearShopsScreenState : +logger LoggerWrapper
_NearShopsScreenState o-- LoggerWrapper
_NearShopsScreenState : -_getShopList() List<Widget>
_NearShopsScreenState : +build() Widget
State <|-- _NearShopsScreenState

class SettingsScreen
SettingsScreen : -_vm SettingsScreenVM
SettingsScreen o-- SettingsScreenVM
SettingsScreen : +createState() State<StatefulWidget>
StatefulWidget <|-- SettingsScreen

class _SettingsScreenState
_SettingsScreenState : +logger LoggerWrapper
_SettingsScreenState o-- LoggerWrapper
_SettingsScreenState : +build() Widget
State <|-- _SettingsScreenState

class ShoppingListScreen
ShoppingListScreen : -_vm ShoppingListScreenVM
ShoppingListScreen o-- ShoppingListScreenVM
ShoppingListScreen : +createState() State<StatefulWidget>
StatefulWidget <|-- ShoppingListScreen

class _ShoppingListScreenState
_ShoppingListScreenState : +logger LoggerWrapper
_ShoppingListScreenState o-- LoggerWrapper
_ShoppingListScreenState : +build() Widget
State <|-- _ShoppingListScreenState

class ShopsMapScreen
ShopsMapScreen : -_vm ShopsMapScreenVM
ShopsMapScreen o-- ShopsMapScreenVM
ShopsMapScreen : +createState() State<StatefulWidget>
StatefulWidget <|-- ShopsMapScreen

class _ShopsMapScreenState
_ShopsMapScreenState : +logger LoggerWrapper
_ShopsMapScreenState o-- LoggerWrapper
_ShopsMapScreenState : -_getMarkersFromSpot() List<Marker>
_ShopsMapScreenState : +build() Widget
State <|-- _ShopsMapScreenState

class AppVM
AppVM : +appTitle String
AppVM : +mode ThemeMode
AppVM o-- ThemeMode

class AddItemDialogVM
AddItemDialogVM : +title String
AddItemDialogVM : +textFormHint String
AddItemDialogVM : +tagFormHint String
AddItemDialogVM : +temp Product?
AddItemDialogVM o-- Product
AddItemDialogVM : +tags HashSet~Tag~
AddItemDialogVM o-- HashSet~Tag~
AddItemDialogVM : +repository Repository
AddItemDialogVM o-- Repository
AddItemDialogVM : +validateShoppingListItem() ErrorCase?
AddItemDialogVM : +validateTags() dynamic
AddItemDialogVM : +tagValidator() bool

class ShopsTileVM
ShopsTileVM : +title String
ShopsTileVM : +address String

class HomePageVM
HomePageVM : +screenState ScreenState
HomePageVM o-- ScreenState
HomePageVM : +init bool
HomePageVM : +repository Repository
HomePageVM o-- Repository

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
NearShopsScreenVM : +isMap bool
NearShopsScreenVM : +selectedShop Shop
NearShopsScreenVM o-- Shop
NearShopsScreenVM : +loadShops() void

class SettingsScreenVM
SettingsScreenVM : +repository Repository
SettingsScreenVM o-- Repository
SettingsScreenVM : +switchTitle String

class ShoppingListScreenVM
ShoppingListScreenVM : +products List~Product~
ShoppingListScreenVM : +repository Repository
ShoppingListScreenVM o-- Repository

class ShopsMapScreenVM
ShopsMapScreenVM : +repository Repository
ShopsMapScreenVM o-- Repository
ShopsMapScreenVM : +shop Shop?
ShopsMapScreenVM o-- Shop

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
- $Basis = \mathop{\bigcup}\limits_{j\in [k]} Einkauf_j \subseteq Produkte$
- $Größe = |Basis|$
- $Ladenprodukte \subseteq Produkte$
- $Angebotprodukte \subseteq Ladenprodukte$

Der Algorithmus soll dazu dienen, eine möglichst genaue Vorhersage einer Einkaufsliste zu generieren. Optimalerweise soll sich der Nutzer keine Gedanken mehr über das was eingekauft werden soll Gedanken machen. 
Das istz aber zu Beginn nicht möglich, da der Algorithmus noch keine Vorstellung davon hat, welche Päferenzen zum Benutzer gehören. Deshalb muss es einen Weg geben, durch den der Algorithmus kontinuierlich lernen und sich anpassen kann, sodass, nach einer bestimmten Anzahl von Iterationen, immer bessere Einkaufslisten generiert werden können.

Das interne Objekt mit dem gearbeitet wird kann als Formular bezeichnet werden, dessen Inhalte widerum auf eine Einkaufsliste/-Zettel abgebildet werden können. Das Formular kann schematisch so dargestellt werden:

![form](https://user-images.githubusercontent.com/48109762/202008418-8078994d-5fc4-4914-8b41-e22feedc744d.PNG)

Wie man sieht besteht ein Eintrag des Formulars aus drei Attributen. Hier sind es drei, diese können aber beliebig und nach Bedarf erwietert und verändert werden. Dieses Schema soll nur als theoretisches Modell wirken, mit dem eine Grundfunktion der Vorhersage (für Einkaufslisten) erklärt wird.
Wichtig bei diesem Eintrag ist, dass es durch das Attribut "Produktname" eindeutig identifiziert werden kann.

Jetzt gibt es zwei solche Formulare, einmal das $GF$ (generiertes Formular) und das $EF$ (effektives Formular). Das GF ist das vom Algorithmus generierte, und das EF ist die eigentliche (richtige) Liste. Diese Unterscheidung ist dadurch motiviert, dass der Algorithmus während des Lernens einen Vergleich (das EF) braucht, um künftige GFs zu optimieren. Daraus folgt die Notwendigkeit den Unterschied zw. GF und EF zu berechnen. Man betrachte dies des Weiteren als iterativen Prozess, gekennzeichnet durch $GF_t$ und $EF_t$ für die $t$-te Iteration. Für jede Iteration soll ein 'Objekt' generiert werden, das für die Differenz zw. $GF_t$ und $EF_t$ steht. Wir nennen es $P_{\Delta ,t}$. Weiter muss man sich im Klaren sein, wie die Mengen (im Bezug zur Gesamtmenge der $Produkte$) verhalten. Hier das Schema dazu:


![m](https://user-images.githubusercontent.com/48109762/202013545-6149da81-e73d-497f-80f7-a5295b6c71fa.PNG)

Je größer die Schnittmenge $S$ ist umso besser ist die Approximation von $GF$ an $EF$. Aber es ist auch wichtig zu bemerken, dass Elemente die weder in $GF$ noch $EF$ sind, auch nicht in der Differenz $P_{\Delta ,t}$ aufgeführt werden dürfen. Wir arbeiten also nur mit der Menge $EF \cup GF \subseteq P = Produkte$. Basierend auf dem Beispiel mit drei Attributen kann man $P_{\Delta ,t}$ folgendermaßen definieren:
$P_{\Delta ,t} := \mathop{\bigcup}\limits_{p\in S}\set{(prio_{p,EF}-prio_{p,GF},0,Menge_{p,EF}-Menge_{p,GF})} \cup \mathop{\bigcup}\limits_{p\in GF\\EF}\set{(prio_p,1,Menge_p)} \cup \mathop{\bigcup}\limits_{p\in EF\\GF}\set{(-prio_p,-1,-Menge_p)}$.
Der Term $prio_{p\in EF}-prio_{p\in GF}$ kann auch als Differenz $\Delta prio_p$ zusammengefasst werden. Das mittlere Attribut, wo normalerweise der Produktname stehen müsste, ist hier eine Zahl (-1, 0 oder +1). 0 bedeutet, dass das Produkt korrekterweise vorhergesagt wurde, +1 dass es fälschlicherweise vorhergesagt (also zu viel), und -1 fälschlicherweise nicht vorhergesagt wurde (zu wenig).
Alle Iterationen $P_{\Delta ,t}$ kann man schließlich in ein großes  $P_{\Delta}$ zusammenfassen, das alle Iterationen mittelt:
 $P_{\Delta}:=\mathop{\Delta}\limits_{t\in [n]} P_{\Delta,t}:= \mathop{\bigcup}\limits_{p\in P}\set{(\frac{\mathop{\Sigma}\limits_{t\in [n]}\Delta prio_{p_t}}{n}, \frac{\mathop{\Sigma}\limits_{t\in [n]}\Delta Produktname_{p_t}}{n}, \frac{\mathop{\Sigma}\limits_{t\in [n]}\Delta Menge_{p_t}}{n})}$, wo 
$p = p_t \land p_t \in P_{\Delta, t}$ und $n$ ist die Anzahl der Iterationen.
Das neue $P_{\Delta}$ kann als Grundlage benutzt werden, um basierend auf den Differenzen die in $P_{\Delta}$ enthalten sind schließlich ein neues optimiertes $GF_{n+1}$ zu generieren.

Analog zum $P_{\Delta}$ benötigen wir aber auch ein $P_{ref}$. Das $P_{ref}$ soll anders als $P_{\Delta}$ nicht den durchscnittlichen $\Delta$-Wert, sondern den durchschnittlichen Wert aller $n$ Iterationen beinhalten. Entsprechend ist es definiert:
$P_{ref} := \mathop{\bigcup}\limits_{p\in P}\set{(\frac{\mathop{\Sigma}\limits_{t\in [n]}prio_{p_t}}{n},\frac{\mathop{\Sigma}\limits_{t\in[n]}Produktname_{p_t}}{n},\frac{\mathop{\Sigma}\limits_{t\in [n]}Menge_{p_t}}{n})}$, wo $p = p_t \land p_t \in EF_t$. $P_{ref}$ steht somit für den Schnitt der letzten $n$ effektiven (o. tatsächlichen) Einkäufe, und kann deswegen in diesem Sinn als Referenz verstanden werden. De Grund für diese Definition ist, dass nur durch die Kombination eines tatsächlcihen Werts eines Attributs zusammen mit der geschätzten Differenz dieses Wertes, ein neuer Wert geschätzt werden kann. Zusammengefasst bedeutet dies, dass durch $P_{\Delta}$ und $P_{ref}$ ein $GF_{n+1}$ generiert werden kann.
Die einzige Ausnahme für diese Regel ist während der Auswahl der Produkte die im nächsten $GF_{n+1}$ erscheinen sollen. Hierfür reicht es die Differenz des Schlüsselattributs, also $\Delta Produktname$, zu betrachten. Hier orientiert man sich nach dem negativsten Wert, bis hin zum positivsten. Ein negativer Wert steht für ein Produkt welches gekauft, aber vom Algorithmus nicht vorgeschlagen wurde. Solche Produkte sollten künftig vorgeschlagen werden, und sollten aus diesem Grund im nächsten $GF$ auftauchen. Dahingegen stehen pos. Werte für solche die vorgeschlagen, aber nocht gekauft wurden (im Schnitt). Solche Produkte sollten im nächsten $GF$ tendenziell nicht mehr auftauchen, und deshalb weniger priorisiert werden. Da es sich um einen Durchschnitt von diskreten Werten handelt, ist $\Delta Produktname \in [-1;1]$.
Nachdem das Produkt für das nächste $GF$ gewählt wurde, müssen alle weiteren dazugehörigen Attribute gesetzt werden, hier beispielhaft an $Menge$ erklärt:
Die $Menge_{n+1}$ setzt sich zusammen aus $Menge_n - \Delta Menge_n$. Das '-'-Vorzeichen bewirkt, dass zu hohe Schätzungen (positiv) und zu niedrige (negativ) im Bezug zur eigentlichen $Menge$ ausgeglichen werden.

### Laufzeitanforderungen

Dieser Algorithmus ist ein modellhafter Prozess, an welchen man sich orientieren kann wenn es zur Implementierung kommt. Würde der Algorithmus in dieser Form zum Einsatz kommen, gibt es folgenden Nachteil zu beachten:
Zu jedem Zeitpunkt müssen Objekte für $P_{\Delta, t}$, $EF_t$ und $GF_t$ hinterlegt werden. Dies entspricht $3n$ Objekten die zu Laufzeit existieren müssen. Für ein großes $n$ kann dies entsprechend hohe Speicheranforderungen bedeuten.
Eine Optimierungsmöglichkeit die dieses Problem löst ist es die Durchschnittswerte in $P_{\Delta}$ kontinuierlich zu akkumulieren, anstatt sie nach $n$ Schritten neu zu berechnen. Dies könnte wie folgt aussehen (wieder am Beispiel $Menge$):
$\Delta Menge_{n+1}=\frac{((\frac{\Delta Menge_n}{n}*n)+Menge_{n+1})}{n+1}$. Das Problem das hieraus entsteht, ist dass $n$ nun unbegrenzt weiter wächst. Wenn man für $n$ aber einen konstanten Wert wählt, müsste man für jeden neuen Iterationswert einen alten (vor den letzten $n$ Iterationen) verwerfen, wobei man eigentlich jede Iteration berücksichtigen möchten. Eine mögliche Lösung dafür ist folgende:
Der existente $\Delta Menge$-Wert ist repräsentativ für die letzten $n$ Iterationen. Da $n$ nicht inkrementiert werden darf, transformiert man $\Delta Menge$ so, dass es nur noch repräsentativ für $n-1$ Iterationen ist. Dafür muss ein Iterationswert verworfen werden, der "Platz" für den neuen kommenden Iterationswert macht, womit schließlich alles wieder repräsentativ für $n$ Iterationen ist. Die Transformation und folgliche Addition des neuen Werts lautet: $\Delta Menge' = \frac{\Delta Menge}{n}*n - (\frac{\Delta Menge}{n})+\Delta Iteration_{++}$. Der Wert der verworfen wird ist der $\Delta$ Wert selbst, aber subtrahiert mit dem mit $n$ skalierten $\Delta$ Wert.

Diese Maßnahmen haben zur Folge, dass statt $3n$ Objekte nur $3$ vorhanden sein müssen (ein $EF$, ein $GF$ und das ständig aktualisierte $P_{\Delta}$).

### Implementierung PoC

```dart
void main() {
  var items = initItems(); // erstellen einer einkaufsliste
  printItems(items);
  for (int i = 0; i < 100; i++) {
    shopping(items); // simulieren 100 einkäufe
  }
  items = sort(items); // sortieren nach neuen Erkenntnissen
  printItems(items); // ausgabe
}

/// erstellen von prio items
List<PrioItem> initItems() {
  List<PrioItem> items = [];
  for (int i = 0; i < 5; i++) {
    items.add(PrioItem(id: i));
  }
  return items;
}

/// ausgeben von prio items
printItems(List<PrioItem> list) {
  for (int i = 0; i < list.length; i++) {
    print("--------");
    print("position: ${i+1}, id: ${list[i].id}");
    print("prio value: ${list[i].info.prioValue}");
    print("times bought = ${list[i].info.timesBought}");
    print("all weights = ${list[i].info.allWeights}");
    print("weight now = ${list[i].info.weightNow}");
    print("--------");
  }
}

/// einkauf
shopping(List<PrioItem> items) {
  items.shuffle(); // zufällige einkaufssimulation
  for (int i = 0; i < items.length; i++) { // berechnen der neuen Werte
    items[i].info.weightNow = (items.length-i) / items.length;
    items[i].info.timesBought ++;
    items[i].info.allWeights += items[i].info.weightNow;
    items[i].info.prioValue = items[i].info.allWeights / items[i].info.timesBought;
  }
  print("--------");
  print("shopping");
  print("--------");
}

/// neu sortieren der items
List<PrioItem> sort(List<PrioItem> items) {
  print("--------");
  print("new sort");
  print("--------");
  items.sort((a, b) => a.info.prioValue.compareTo(b.info.prioValue));
  return List<PrioItem>.from(items.reversed);
}

class PrioItem {
  final int id;
  MetaInformation info = MetaInformation();

  PrioItem({required this.id});
}

class MetaInformation {
  int timesBought = 0;
  double allWeights = 0.0;
  double weightNow = 0.0;
  double prioValue = 0.0;
}
```