<p align="center">
  <img src="docs/assets/header.svg" alt="Development Environments: ED, 1st year of DAM, IDEs, testing, Git and UML" width="100%">
</p>

<p align="center"><b>Practicals and evidence for the Development Environments module, one folder per practical.</b></p>

1st year of DAM (Multiplatform Application Development). Each folder holds one practical. It contains some or all of these: source files, the submitted report (`.odt` or `.pdf`), the grading rubric and step-by-step screenshots.

```text
   RA2         RA3          RA4          RA5           RA6
 +------+    +-------+    +-------+    +--------+    +----------+
 | IDEs | -> | tests | -> |  Git  | -> | UML <> | -> |   UML    |
 |      |    | debug |    | clean |    |  code  |    | behaviour|
 +------+    +-------+    +-------+    +--------+    +----------+
```

---

## Getting started

```powershell
gh repo clone joseantoniopastorrivera-dev/development-environments
cd development-environments
```

Run the RA3 unit tests (JUnit 5 and Mockito, jars in `lib/`):

```powershell
cd ra3-verificacion-funcionamiento-pruebas-depuracion
javac -d out -cp "lib/*" src/*.java
java "-XX:+EnableDynamicAgentLoading" "-Dnet.bytebuddy.experimental=true" -cp "out;lib/*" org.junit.platform.console.ConsoleLauncher --scan-classpath
```

Run the RA4b Maven tests (Java 21 or later):

```powershell
cd ra4b-proyecto-fenix-refactorizacion
mvn test
```

Render a diagram from its `.puml` source with the PlantUML extension for VS Code or `plantuml <file>.puml`. The `.puml` file is the source; the `.png` next to it is generated.

---

## Learning outcomes

| Folder | Outcome | Practical | Key idea |
| --- | --- | --- | --- |
| `ra2-instalacion-configuracion-y-automatizacion-ides/` | RA2 | Install and customise VS Code and IntelliJ IDEA; `HolaMundo.py` and the `mejora-hola-mundo/` theme screenshots | Each developer can customise the IDE |
| `ra3-verificacion-funcionamiento-pruebas-depuracion/` | RA3 | `Calculadora` and `GestorFacturas` with JUnit 5 tests and a Mockito mock | Tests check behaviour; a mock stands in for a dependency |
| `ra4a-control-de-versiones-git-y-github/` | RA4 | First Git repository, commits, branches and GitHub, step by step | Git records every committed change |
| `ra4b-proyecto-fenix-refactorizacion/` | RA4 | Project Fénix: refactor `ProcesadorUsuarios` into a Maven project with tests, Javadoc and a CI workflow (inactive here: GitHub runs only the workflows in the root `.github/workflows/`) | Refactor only under green tests |
| `ra5a-uml-a-codigo/` | RA5 | Logistics class diagram turned into Java classes | Forward engineering: model first |
| `ra5b-codigo-a-uml/` | RA5 | Workshop Java classes turned into a class diagram | Reverse engineering: code first |

<details>
<summary><b>RA6: UML behaviour diagrams</b></summary>

| Folders | Diagram | Key idea |
| --- | --- | --- |
| `ra6-1a-casos-de-uso-biblioteca/` and `ra6-1b-casos-de-uso-hospital/` | Use cases for a library and a hospital | Include, extend and actor inheritance |
| `ra6-2a-diagrama-secuencia-cajero/` and `ra6-2b-diagrama-secuencia-vuelos/` | Sequence diagrams for a cash machine and flight booking | Messages ordered in time |
| `ra6-3a-diagrama-actividades-soporte/` and `ra6-3b-diagrama-actividades-onboarding/` | Activity diagrams for support tickets and onboarding | Decisions, forks and swimlanes |
| `ra6-4a-diagrama-estados-expendedora/` and `ra6-4b-diagrama-estados-cerradura/` | State diagrams for a vending machine and a smart lock | Events trigger transitions |

</details>

A Git quick reference sits at the root: [`github-git-cheat-sheet.pdf`](github-git-cheat-sheet.pdf).

---

## Stack

| Area | Tools |
| --- | --- |
| IDEs | Visual Studio Code, IntelliJ IDEA |
| Languages | Java, Python |
| Testing and build | JUnit 5, Mockito, Maven |
| Version control | Git, Git Bash, GitHub, GitHub Desktop |
| Modelling | PlantUML |
| CI | GitHub Actions runs markdownlint on every Markdown file outside `target/` |

---

## Maintainer

| | Name | GitHub | Role |
| --- | --- | --- | --- |
| <img src="https://github.com/joseantoniopastorrivera-dev.png?size=120" width="60" height="60" alt="José Antonio Pastor Rivera"> | **José Antonio Pastor Rivera** | [@joseantoniopastorrivera-dev](https://github.com/joseantoniopastorrivera-dev) | Creator |
| <img src="https://github.com/TawnySwine.png?size=120" width="60" height="60" alt="TawnySwine"> | **TawnySwine** | [@TawnySwine](https://github.com/TawnySwine) | Collaborator account for practising version-control workflows |
