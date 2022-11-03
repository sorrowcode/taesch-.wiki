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