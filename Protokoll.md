# Vor dem Design Sprint
Anhand eines Kickoff-Meetings wurden mit den Project-Ownern Christian Noss und Nathalie Kuhn die Kernaspekte des Projekts besprochen. Erste Notizen mit Ideen, Ansätzen und Fragestellungen wurden aufgeschrieben.

<img src="https://user-images.githubusercontent.com/63352229/195091340-cbb535f6-7f95-4437-9add-6740669e5b47.png" data-canonical-src="https://user-images.githubusercontent.com/63352229/195091340-cbb535f6-7f95-4437-9add-6740669e5b47.png" width="600" height="400"/>


# Tag 1: 10.10.2022
Zunächst wurden fiktive Experteninterviews zum Thema "Barrierefreiheit auf Webseiten" durchgeführt. Aus den Interviews entstanden neue Aspekte, welche "How might we..." Fragen aufwarfen. Ein wichtiger Aspekt war beispielsweise die Erkenntnis, dass es verschiedene Arten und Schweregrade von körperlichen Einschränkungen gibt, welche die Interaktion mit Webseiten erschweren. Probleme, welche identifiziert wurden und welche es zu beheben gilt, wurden zunächst auf Post-Its festgehalten und anschließend anhand eines Miro-Boards dokumentiert, und anschließend wurde anhand eines Dot-Votings abgestimmt, welche Probleme im Fokus stehen sollten.

<img src="https://user-images.githubusercontent.com/63352229/195092262-6689f505-d2f9-4713-88e3-f08f7abab68a.jpg" data-canonical-src="https://user-images.githubusercontent.com/63352229/195092262-6689f505-d2f9-4713-88e3-f08f7abab68a.jpg" width="400" height="400" />


Aus diesen allgemeineren Hürden wurden langfristige Ziele erarbeitet, und erneut über dessen Relevanz abgestimmt. Hierbei wurde deutlich, dass alle Teammitglieder einstimmig das selbe Ziel als besonders Relevant ansehen.


<img src="https://user-images.githubusercontent.com/63352229/195092870-3b9748b1-8c06-4615-a0fe-0385940924b0.jpg" data-canonical-src="https://user-images.githubusercontent.com/63352229/195092870-3b9748b1-8c06-4615-a0fe-0385940924b0.jpg" width="400" height="400" />


Basierend auf dem langfristigen Ziel wurden Hürden erdacht, welche wahrscheinlich dem Erreichen des Ziels im Weg stehen könnten. Auch über diese Ziele wurde anhand eines Dot-Votings in der Gruppe abgestimmt.


<img src="https://user-images.githubusercontent.com/63352229/195093725-c26f2983-d6eb-44a3-a26f-b20d4683b887.jpg" data-canonical-src="https://user-images.githubusercontent.com/63352229/195093725-c26f2983-d6eb-44a3-a26f-b20d4683b887.jpg" width="400" height="400" />

Als letzter Arbeitsschritt des Tages wurde gemeinsam im Team eine Customer-Journey-Map erarbeitet.


<img src="https://user-images.githubusercontent.com/63352229/195094215-14e80652-7124-4f49-bff5-4204856881a4.jpg" data-canonical-src="https://user-images.githubusercontent.com/63352229/195094215-14e80652-7124-4f49-bff5-4204856881a4.jpg" width="600" height="400" />

Retrospektiv kann der erste Design-Sprint-Tag als Erfolg gewertet werden. Alle Arbeitsschritte wurden erfolgreich und innerhalb des vorgegebenen Zeitrahmens erledigt und anschließend dokumentiert. Es konnte spezifiziert werden, welche Probleme in dem Projektkontext existieren, und welche Hürden bei der Lösung dieser entstehen könnten. Auf den Ergebnissen dieses ersten Arbeitstages können anschließend die weiteren Arbeitsschritte aufbauen.

# Tag 2: 11.10.2022

Zunächst wurde recherchiert, welche Lösungen und Produkte bereits für den gegebenen Problemkontext der Barrierefreiheit im Web existieren.  Anhand der Lightning Demo wurden diese anschließend zusammengetragen und gruppiert bzw. strukturiert. Der "Sweet-Spot", an welchem das Projekt anknüpfen soll, wurde an der Tafel anhand von orangenen Post-Its festgehalten. Die Lösungen, welche erdacht wurden, waren dabei drastisch unterschiedlicher Natur. So entstand die Idee eines "accessibility-Linters", welcher als Add-On für eine IDE wie VisualStudioCode umzusetzen wäre, und HTML-Inhalte bereits während der Entwicklung auf Barrierefreiheit prüft (auf dem Foto der Tafel oben rechts zu sehen). Der Entwickler würde dann gegebenenfalls direkt informiert, sollten Elemente beispielsweise ungünstig für die Nutzung mit Screenreadern implementiert sein.

Da durch die Project Owner allerdings bereits vorgegeben wurde, dass das Konzept des Projekts eine "Offene Plattform für Implementierungsansätze" sein soll, wurde diese Idee im weiteren Verlauf des Design Sprints nicht weiter erforscht.

<img src="https://user-images.githubusercontent.com/63352229/195103344-4d5a6a49-90f8-4608-95ec-6b20a3f91b37.jpg" data-canonical-src="https://user-images.githubusercontent.com/63352229/195103344-4d5a6a49-90f8-4608-95ec-6b20a3f91b37.jpg" width="600" height="400"/>

# Tag 3: 12.10.2022

An Tag 3 des Design Sprints stand die Erarbeitung des User Test Flows, der Storyboards sowie des ersten Prototypen an. Da das Ziel des Systems sein soll, vor allem Nutzern aus dem Web-Space Wissen zu vermitteln, wurden für diese Schritte vor allem Entwickler als potenzielle Testnutzer erdacht.

<img src="https://user-images.githubusercontent.com/63352229/195391827-d85b6603-1483-4169-96fc-721db48239ce.jpg" data-canonical-src="https://user-images.githubusercontent.com/63352229/195391827-d85b6603-1483-4169-96fc-721db48239ce.jpg" width="800" height="400" />

<img src="https://user-images.githubusercontent.com/63352229/195392029-b2cc5f7f-eeb9-4652-adab-e5285d17543b.jpg" data-canonical-src="https://user-images.githubusercontent.com/63352229/195392029-b2cc5f7f-eeb9-4652-adab-e5285d17543b.jpg" width="400" height="500" />


***

Auf Basis der Storyboards konnte nun die Entwicklung des Prototypen anhand von Figma erfolgen. Stilistisch bedient sich das Layout sehr stark dem Style der Medieninformatik-Webseite, da durch die Project Owner angegeben wurde, dass die Plattform nahtlos zu integrieren ist. Wichtig zu erwähnen ist, dass die Plattform in ihrem Prinzip stark darauf aufbaut, dass es Nutzer gibt, welche einen Sonderstatus als "Experten" zugeschrieben bekommen können. Guidelines und Beiträge können von diesen Nutzern bestätigt werden, sodass für die "regulären" Nutzer der Plattform direkt ersichtlich ist, welche Inhalte mit hoher Wahrscheinlichkeit sinnvoll als Informationsquelle zu gebrauchen sind. 

Dennoch können Nutzer Annotationen in Guidelines verfassen, welche anderen Nutzern angezeigt werden, damit der kollaborative Aspekt der Plattform sich nicht lediglich auf eine gewählte Handvoll an Personen beschränkt. Diese Annotationen werden allen Nutzern angezeigt und können positiv oder negativ bewertet werden. So erhalten Experten Feedback zu Inhalten, und Input von Nutzern, welche nicht für einen Expertenstatus qualifiziert sind, kann kontrolliert in die Plattform einfließen.

# Nach dem Design Sprint

Der in Figma entwickelte Prototyp ([Link](https://www.figma.com/proto/H6dCswH7iSZ7NxNCQo0yCK/Prototype-Design-Sprint-P1?page-id=0%3A1&node-id=39%3A745&viewport=469%2C78%2C0.2&scaling=min-zoom&starting-point-node-id=39%3A745)) wurde stets weiterentwickelt. In ca. 2-3wöchigen Abständen wurden Meetings mit den Project Ownern abgehalten, um neue Ideen oder Erkenntnisse zu besprechen.

## Nutzerinterviews
Parallel zur ständigen Weiterentwicklung des Prototypen wurden Nutzerinterviews nach dem "Think Aloud" Prinzip durchgeführt. Die Testnutzer sollten sich durch den Figma-Prototypen klicken und dabei sagen, was sie gut oder schlecht finden. Zusätzlich wurden den Nutzern parallel die vorher erarbeiteten Sprintfragen gestellt, um Antworten spezifisch zu diesen Fragen erhalten zu können. Die Ergebnisse wurden stichpunktartig festgehalten. So konnten durch die Interviews Prinzipien wie die Annotationen oder der grundsätzliche Aufbau als sinnvoll bestätigt werden, doch es wurden andere Punkte deutlich, welche Verbesserungsdarf aufweisen oder Fragen aufwarfen, welche sich im bisherigen Prozess nicht stellten.

### Interview-Fragen (Bezug zu Sprintfragen)
* Kommst du mit der Bedienung des Systems gut zurecht?
* Hast du den Eindruck, dass die Informationen sinnvoll sind und dass du etwas für deinen Alltag gelernt hast?
* Hast du das Gefühl, die Informationen haben eine wissenschaftliche Grundlage und sind generell Vertrauenswürdig?
* Hast du das Gefühl, Accessibility-Probleme werden aus verschiedenen Perspektiven betrachtet?
* Findest du, es werden auch spezifische Problemfälle durch die Plattform abgedeckt?
* Hast du den Eindruck, die Plattform ist kollaborativ?

### Positive Punkte
* Die generelle Navigation und der Aufbau des Prinzips ist schlüssig
* Der Eindruck über das System ist gut und professionell
* Das Annotationsprinzip kam sehr gut an und funktioniert den Interviewpartnern nach besser als "herkömmliche" Kommentare
* Es wurde universell bestätigt, dass das System das Potenzial besitzt, spezifische Fälle zum Thema Barrierefreiheit im Web abzudecken
* Der kollaborative Charakter des Systems wurde deutlich, und Nutzer hatten den Eindruck, dass das Wissen einer Vielzahl von Personen beigetragen wurde

### Negative Punkte
* Visuelle/Gestalterische Elemente: Schrift der Guidelines zu klein, Blocksatz würde in Guidelines besser aussehen, die Bilder für die Kategorien auf der Übersichtsseite sind unpassend gewählt, der Button zum Vorlesen einer Guideline wäre als ein Ohr-Symbol verständlicher
* Haben Guidelines ohne den Status "bestätigt" überhaupt eine Daseinsberechtigung im System gegenüber von Nicht-Experten-Nutzern? Die Informationen wirken so nicht seriös
* Das Bestätigungsprinzip von Nutzern und Guidelines ist verständlich, aber es muss trotzdem garantiert werden, dass die Informationen einer Guideline vertrauenswürdig sind. (Selbst das Einreichen einer Bachelorarbeit muss eine Person nicht unbedingt zu einem Experten machen)
* Eine eigene Sektion mit Quellen zu jeder Guideline könnte Vertrauen in die Informationen schaffen
* Auch im Prototypen sollten korrekte Inhalte vorhanden sein (z.B. kein Lorem Ipsum), damit der Prototyp seriös wirkt und nah an der Realität getestet werden kann

## Möglicher Ansatz einer Implementation
### Backend
<img height="1000" alt="Flowchart" src="https://user-images.githubusercontent.com/12944992/227259125-74d3dd46-5646-4d6d-aa45-cc2aeeb02b73.png">

### Collaborative Editor (inkl. System)
<img width="2986" alt="Frame 3" src="https://user-images.githubusercontent.com/12944992/227260337-499e9028-c4e5-4fb1-a838-8f82ac398d3d.png">


## Backlog

Im [Projekt-Board](https://github.com/users/sebastianbroc/projects/1/views/1) dieses Repositories wurde im Anschluss der Nutzerinterviews der Backlog angelegt. Dabei wurden für alle erforderlichen Funktionalitäten Issues als User-Storys nach dem Schema des [Behavior Driven Development](https://de.wikipedia.org/wiki/Behavior_Driven_Development) angelegt. 

So erhalten Potenzielle Entwickler, welche das System umsetzen sollen, alles, was benötigt wird, um die Anforderungen umzusetzen. Zusätzlich sind Motivation, Zweck und Ziele der Funktionalitäten somit eindeutig dokumentiert.




