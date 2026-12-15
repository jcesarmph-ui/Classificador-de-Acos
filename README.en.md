<p align="center">
  <b>🌐 Choose your language · Escolha o idioma</b><br/><br/>
  <img src="https://img.shields.io/badge/✓_English-current-1F6FEB?style=for-the-badge" alt="English (current)"/>
  <a href="README.md">
    <img src="https://img.shields.io/badge/Português-clique_para_ler_→-2EA043?style=for-the-badge" alt="Ler em português"/>
  </a>
</p>

---

<img width="100%" src="docs/img/ca_en_hero.svg" alt="Steel Classification"/>

<p align="center">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=19&pause=1200&color=58A6FF&center=true&vCenter=true&width=820&lines=Steel+grade+from+mechanical+and+chemical+properties%3B4+standards%2C+22+grades+transcribed+in+YAML%3BOut-of-the-ordinary+warnings+by+machine+learning%3BIn+use+at+the+company+since+version+1.0.0" alt=""/>
</p>


<p align="center">
  <img src="https://img.shields.io/badge/Python-3.12+-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python"/>
  <img src="https://img.shields.io/badge/PySide6-Qt-41CD52?style=for-the-badge&logo=qt&logoColor=white" alt="PySide6"/>
  <img src="https://img.shields.io/badge/SQLite-003B57?style=for-the-badge&logo=sqlite&logoColor=white" alt="SQLite"/>
  <img src="https://img.shields.io/badge/YAML-CB171E?style=for-the-badge&logo=yaml&logoColor=white" alt="YAML"/>
  <img src="https://img.shields.io/badge/Pydantic-E92063?style=for-the-badge&logo=pydantic&logoColor=white" alt="Pydantic"/>
  <img src="https://img.shields.io/badge/scikit--learn-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white" alt="scikit-learn"/>
  <img src="https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=numpy&logoColor=white" alt="NumPy"/>
</p>
<p align="center">
  <img src="https://img.shields.io/badge/Pytest-0A9EDC?style=for-the-badge&logo=pytest&logoColor=white" alt="Pytest"/>
  <img src="https://img.shields.io/badge/Ruff-D7FF64?style=for-the-badge&logo=ruff&logoColor=black" alt="Ruff"/>
  <img src="https://img.shields.io/badge/PyInstaller-.exe-4B8BBE?style=for-the-badge&logo=python&logoColor=white" alt="PyInstaller"/>
  <img src="https://img.shields.io/badge/Windows-0078D6?style=for-the-badge&logo=windows&logoColor=white" alt="Windows"/>
  <img src="https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white" alt="Git"/>
  <img src="https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub"/>
  <img src="https://img.shields.io/badge/Claude_Code-D97757?style=for-the-badge&logo=claude&logoColor=white" alt="Claude Code"/>
</p>
<p align="center">
  <img src="https://img.shields.io/badge/status-in_use_at_the_company-brightgreen?style=flat-square" alt="Status"/>
  <img src="https://img.shields.io/badge/version-1.0.0-blue?style=flat-square" alt="Version"/>
  <img src="https://img.shields.io/badge/standards-ABNT-009739?style=flat-square" alt="ABNT standards"/>
  <img src="https://img.shields.io/badge/app_language-Portuguese-green?style=flat-square" alt="App language"/>
</p>

<p align="center">
  Desktop application from <b>MG Centro de Serviços</b> that classifies flat steel (cold-rolled, hot-rolled and
  galvanized) from its mechanical and chemical properties, indicating the grade according to the Brazilian ABNT
  standards. Currently <b>in use at the company</b> (version 1.0.0), with a history shared on the network and
  <b>machine learning</b> warnings learned from that history.
</p>

<p align="center">
  <a href="#-overview">Overview</a> •
  <a href="#-in-numbers">In numbers</a> •
  <a href="#-screens">Screens</a> •
  <a href="#-features">Features</a> •
  <a href="#-how-the-classification-works">How it works</a> •
  <a href="#️-architecture">Architecture</a> •
  <a href="#-data-model">Data model</a> •
  <a href="#️-how-it-was-built">Development</a> •
  <a href="#-phase-history">History</a> •
  <a href="#-repository-structure">Structure</a>
</p>

---

<img width="100%" src="docs/img/ca_en_sec_1.svg" alt=""/>

## 📌 Overview

Classifying a steel coil means comparing dozens of values (yield strength, tensile strength, elongation, carbon,
manganese, aluminum…) against the tables of several standards, applying footnotes that change the limits
according to thickness and coating. Done by hand, the process is slow and error-prone.

This system automates that comparison: the user types in the values from the mill certificate and gets the
classification in the format used day to day, for example:

| Finish | Example result |
|---|---|
| Cold-rolled (FF) | `EEP G2` |
| Hot-dip galvanized (GI) | `ZEE G2 - Z275` |
| Galvannealed, zinc-iron (GA) | `ZE - ZF100` |
| Electrogalvanized (EG) | `EEP G3 EG 50/50` |

> [!NOTE]
> The application interface is in Portuguese, since it is used by a Brazilian company and follows Brazilian
> standards (ABNT NBR). Grade codes such as `EEP G2` are the standards' own codes and are kept as they are.

| ❌ Problem | 💡 Solution | ✅ Result |
|---|---|---|
| Each certificate compared **by hand** against the tables of several standards, with footnotes that change the limits by thickness and coating. | **Rules engine** that tests every grade of the right standard for the finish and applies the footnotes automatically. | Classification in **~0.1 ms**, always at the **highest grade** met, with the standard used. |
| A grade missed because of a single value went unnoticed; so did blank fields. | **Warnings** for "almost passed" and for missing values, shown with the result. | Whoever classifies sees **why** the material did not reach a higher grade and what was not entered. |
| Thickness tolerance and equivalent standards (automakers) looked up in other tables. | **Tolerance** (NBR 11888 / NBR 7013) and **equivalent standards** on the same screen, plus **reverse lookup**. | Inside/outside in green/red, with the range; any standard becomes the list of required values. |
| Typing errors the standard accepts (e.g., LR 29 instead of 290) and errors that have happened before. | Shared **history** + **discrepancies** + **machine learning** that compares with what has already been saved. | Yellow warning for an unusual value or for a case similar to a past discrepancy, **without ever changing the result**. |
| Use from more than one computer, without a server or IT. | Program and SQLite database in a **shared network folder**, with a launcher that copies the program to each PC. | Opens in **1–2 s** over the network; updating = replacing a folder. |

```mermaid
%%{init: {'theme':'base','themeVariables':{'primaryColor':'#1f6feb','primaryTextColor':'#ffffff','primaryBorderColor':'#ffffff','lineColor':'#d4a373','secondaryColor':'#8957e5','tertiaryColor':'#2ea043','fontSize':'15px','cScale0':'#1f6feb','cScale1':'#8957e5','cScale2':'#2ea043','cScale3':'#db2777','cScale4':'#0ea5a5','cScale5':'#f59e0b','cScale6':'#ef4444','cScale7':'#64748b','cScaleLabel0':'#fff','cScaleLabel1':'#fff','cScaleLabel2':'#fff','cScaleLabel3':'#fff','cScaleLabel4':'#fff','cScaleLabel5':'#fff','cScaleLabel6':'#fff','cScaleLabel7':'#fff'}}}%%
mindmap
  root((Material Classification))
    Classify
      Highest grade
      Footnotes
      Result + coating
      Almost passed
      Missing values
    Standards
      NBR 5915-2
      NBR 5906
      NBR 7008-2 and 7008-3
      Automaker equivalents
      Reverse lookup
    Tolerance
      NBR 11888
      NBR 7013
      Inside or outside
    History
      Save with coil number
      Free-text search
      Recycle bin
      Discrepancies
    Machine learning
      Unusual value
      Similar case
      Only warns
    Network
      Launcher with local copy
      Daily backup
      Two people at the same time
```

### 🎯 Goals

| | Goal |
|---|---|
| ⚙️ | Automate the comparison of certificates against the ABNT standards. |
| 🏅 | Always indicate the highest grade met, in the format used day to day. |
| ⚠️ | Explain the result: what lowered the grade, what was missing and which limits changed. |
| 📏 | Check the thickness tolerance on the same screen. |
| 🗂️ | Keep a single, searchable history for the whole team. |
| 🔁 | Turn every error found into a fix and a test case (continuous improvement). |
| 🤖 | Use the history to flag what looks wrong, without taking the decision away from the standard. |

---

<img width="100%" src="docs/img/ca_en_sec_2.svg" alt=""/>

## ⏱️ Impact: Before × After

| Task | ⏳ Before | ⚡ After | 📉 Gain |
|---|---|---|---|
| Classify one steel (grade and coating) | ~5 min | ~30 s | ≈ **90%** less time (10× faster) |

For every 100 classifications, the time drops from over 8 h to about 50 min.

> [!NOTE]
> Times are **estimated averages** per task.

---

<img width="100%" src="docs/img/ca_en_sec_3.svg" alt=""/>

## 📊 In numbers

<table>
<tr><td width="25%"><img src="docs/img/ca_en_card_1.svg" alt="291 automated tests"/></td><td width="25%"><img src="docs/img/ca_en_card_2.svg" alt="~4,000 lines"/></td><td width="25%"><img src="docs/img/ca_en_card_3.svg" alt="10 pull requests"/></td><td width="25%"><img src="docs/img/ca_en_card_4.svg" alt="1 version delivered"/></td></tr>
<tr><td width="25%"><img src="docs/img/ca_en_card_5.svg" alt="12 architecture decisions"/></td><td width="25%"><img src="docs/img/ca_en_card_6.svg" alt="4 classification standards"/></td><td width="25%"><img src="docs/img/ca_en_card_7.svg" alt="~0.1ms to classify"/></td><td width="25%"><img src="docs/img/ca_en_card_8.svg" alt="1 –2 s"/></td></tr>
</table>

<details>
<summary><b>📋 See all numbers with explanations</b></summary>

| | Number | What it means |
|---|---|---|
| 🧪 | **291 automated tests** (+ 37 local) | Engine, standards, tolerance, history, ML and screen tested with a fictitious standard; the 37 local tests use the real standards and stay out of GitHub. |
| 🐍 | **~4,000 lines** of code + **~2,800** of tests | Layered program: the business rules know nothing about the screen. |
| 🔀 | **10 pull requests** in **9 phases** (0 to 8) | Each phase on its own branch, reviewed and approved before merging. |
| 🏷️ | **1 version delivered** (`v1.0.0`) | Semantic versioning, version visible on screen; `0.x` during development. |
| 📝 | **12 architecture decisions** (ADRs) | From the YAML format of the standards to machine learning. |
| 📚 | **4 classification standards, 22 grades** + **2 tolerance standards** | Transcribed into YAML and checked line by line. |
| ⚡ | **~0.1 ms** to classify · **~60 ms** to load the standards | Measured in the project itself. |
| 🚀 | **1–2 s** to open over the network | Launcher with a local copy (1st opening 1.6 s, following ones 1.0 s). |
| 🤖 | **0 false alarms** in 340 classifications | Demonstration with a fictitious history: the "unusual value" warning did not fire on normal classifications. |

</details>

<img width="100%" src="docs/img/ca_en_sec_4.svg" alt=""/>

## 📸 Screens

> Images generated with a **100% fictitious history** (coil numbers, people, computers, dates and values made
> up), with no real information. The interface is in Portuguese.

  <br/><em>Classify: result with the coating (green outline), standard used, equivalent standards and tolerance
<p align="center">
  <img width="100%" src="docs/img/ca_en_tela_1.svg" alt="01 classificar"/><br/>
  <img width="100%" src="docs/telas/01_classificar.png" alt="01 classificar"/><br/>
</p>

<p align="center">
  <img width="100%" src="docs/img/ca_en_tela_2.svg" alt="02 pesquisa reversa"/><br/>
  <img width="100%" src="docs/telas/02_pesquisa_reversa.png" alt="02 pesquisa reversa"/><br/>
</p>

<p align="center">
  <img width="100%" src="docs/img/ca_en_tela_3.svg" alt="03 historico"/><br/>
  <img width="100%" src="docs/telas/03_historico.png" alt="03 historico"/><br/>
</p>

<p align="center">
  <img width="100%" src="docs/img/ca_en_tela_4.svg" alt="04 divergencias"/><br/>
  <img width="100%" src="docs/telas/04_divergencias.png" alt="04 divergencias"/><br/>
</p>

<p align="center">
  <img width="100%" src="docs/img/ca_en_tela_5.svg" alt="05 ml fora do comum"/><br/>
  <img width="100%" src="docs/telas/05_ml_fora_do_comum.png" alt="05 ml fora do comum"/><br/>
</p>

  inside (green). The yellow warning comes from machine learning: a similar case already had a recorded
  discrepancy.</em>

<table>
  <tr>
    <td width="50%" align="center">
      <br/><em>Reverse lookup: after typing an equivalent standard (DC04), the matching NBR grade appears and,
      next to each field, the required range.</em>
    </td>
    <td width="50%" align="center">
      <br/><em>History: list (date/time, coil, result) and, beside it, the complete record exactly as it was
      obtained at the time, with warnings, tolerance and the values typed.</em>
    </td>
  </tr>
  <tr>
    <td width="50%" align="center">
      <br/><em>Discrepancies: each one shows the correct classification, the reason and the original record,
      until it is marked as resolved.</em>
    </td>
    <td width="50%" align="center">
      <br/><em>Machine learning: LR 29 was typed instead of 290. The standard only limits the maximum LR and
      accepts it, but the ML compares it with saved classifications of the same grade and warns.</em>
    </td>
  </tr>
</table>

<sub>Red only on the main button and on errors, yellow on warnings and green on what is correct (tolerance inside
and the result outline).</sub>

<img width="100%" src="docs/img/ca_en_sec_5.svg" alt=""/>

## ✨ Features

- 🔎 **Automatic classification**: always at the **highest grade** met.
- ⚠️ **Smart warnings**: missing values and "almost passed"
  (*"It would be EEP G3, but the elongation lowered it"*).
- 📏 **Thickness tolerance**: inside/outside (green/red), with the range and the standard used.
- 🔗 **Equivalent standards**: automaker equivalents (Honda, Toyota, GM, VW, Stellantis…) with the manufacturer
  identified on hover.
- ↩️ **Reverse lookup**: type any standard and see the required ranges.
- 🗂️ **History**: each classification saved with the coil number, who saved it, on which PC and with which
  program version; free-text search across everything saved.
- 🗑️ **Recycle bin**: deleting does not erase; the record can be restored or permanently deleted, always with
  confirmation.
- 🔁 **Continuous improvement**: when a saved classification was wrong, a **discrepancy** is recorded (correct
  classification + reason); each one becomes a rule fix and a test case.
- 🛡️ **Network use without a server**: SQLite database in a shared folder, with an automatic daily backup; two
  people can classify and save at the same time.
- 🚀 **Windows executable**: nothing to install; it lives in the network folder, but opens in 1–2 seconds because
  each PC keeps a local copy of the program.
- 🤖 **Machine learning**: learns from the history and the discrepancies and **warns** when a value is unusual
  for the grade (e.g., a typing error the standard accepts) or when the material is similar to a case that already
  had a discrepancy. It learns in real time, without code changes, and only alerts: the classification always
  follows the standard's rule.

<details>
<summary><b>📚 Standards covered</b> (click to expand)</summary>

| Standard | Product | Grades |
|---|---|---|
| NBR 5915-2 | Cold-rolled, drawing quality | EM, EP, EEP G1–G4 |
| NBR 5906 | Hot-rolled | EM, EP, EPA |
| NBR 7008-2 | Hot-dip galvanized, drawing quality | ZE, ZEE G1–G4 (ZC in the standard, never a result) |
| NBR 7008-3 | Hot-dip galvanized, structural | ZAR |
| NBR 11888 | Tolerances, uncoated | — |
| NBR 7013 | Tolerances, galvanized | — |

</details>

<img width="100%" src="docs/img/ca_en_sec_6.svg" alt=""/>

## 🧠 How the classification works

```mermaid
%%{init: {'theme':'base','themeVariables':{'primaryColor':'#1f6feb','primaryTextColor':'#ffffff','primaryBorderColor':'#ffffff','lineColor':'#d4a373','secondaryColor':'#8957e5','tertiaryColor':'#2ea043','fontSize':'15px','cScale0':'#1f6feb','cScale1':'#8957e5','cScale2':'#2ea043','cScale3':'#db2777','cScale4':'#0ea5a5','cScale5':'#f59e0b','cScale6':'#ef4444','cScale7':'#64748b','cScaleLabel0':'#fff','cScaleLabel1':'#fff','cScaleLabel2':'#fff','cScaleLabel3':'#fff','cScaleLabel4':'#fff','cScaleLabel5':'#fff','cScaleLabel6':'#fff','cScaleLabel7':'#fff'}}}%%
flowchart TD
    A[Values typed in<br/>mechanical + chemical] --> B{Finish}
    B -->|FF| C[NBR 5915-2]
    B -->|FQ / FQ DO| D[NBR 5906]
    B -->|EG| E[NBR 5915-2<br/>EM to EEP G3]
    B -->|GI / GA| F[NBR 7008-2<br/>ZE to ZEE G4]
    F -->|no grade met| G[NBR 7008-3 · ZAR]
    C & D & E & F & G --> H[Tests every grade<br/>and applies the footnotes]
    H --> I[Picks the highest grade<br/>= lowest row in the table]
    I --> J[Result + coating<br/>e.g., ZEE G2 - Z275]
    C & D & E -->|no grade met| K[1006/08]
    classDef cor0 fill:#1f6feb,stroke:#ffffff,stroke-width:1.5px,color:#ffffff
    classDef cor1 fill:#8957e5,stroke:#ffffff,stroke-width:1.5px,color:#ffffff
    classDef cor2 fill:#2ea043,stroke:#ffffff,stroke-width:1.5px,color:#ffffff
    classDef cor3 fill:#db2777,stroke:#ffffff,stroke-width:1.5px,color:#ffffff
    classDef cor4 fill:#0ea5a5,stroke:#ffffff,stroke-width:1.5px,color:#ffffff
    classDef cor5 fill:#f59e0b,stroke:#ffffff,stroke-width:1.5px,color:#ffffff
    classDef cor6 fill:#ef4444,stroke:#ffffff,stroke-width:1.5px,color:#ffffff
    classDef cor7 fill:#64748b,stroke:#ffffff,stroke-width:1.5px,color:#ffffff
    class A cor0
    class B cor1
    class C cor2
    class D cor3
    class E cor4
    class F cor5
    class G cor6
    class H cor7
    class I cor0
    class J cor1
    class K cor2
```

<details>
<summary><b>⚠️ Warnings shown with the result</b></summary>

Example output (translated from the Portuguese interface):

```text
RESULT: ZEE G2 - Z275
According to standard NBR 7008-2:2021
Equivalent standards: EN 10346 DX54D, EN 10327 DX54D, GMW 2M CR2, FG 52806 FEP02, MS 50002 CR02, …
🟢 Within tolerance: 0.74 to 0.86 mm (± 0.06, with +0.01 for coating ≥ 275 g/m²) — NBR 7013, Table 1
⚠ It would be ZEE G3, but C (0.04 > 0.01 max) lowered it
⚠ Missing values (not evaluated): elongation Lo80
⚠ Limits adjusted for thickness: Table 2, note d
```

| Warning | When it appears |
|---|---|
| **Almost passed** | A higher grade failed because of a single variable |
| **Missing values** | A required field was left empty (counts as zero, or is not evaluated for drawability/elongation) |
| **Grade does not exist for the finish** | E.g., meets EEP G4, but EEP G4 EG does not exist → result is EEP G3 EG |
| **Limits adjusted** | A footnote changed the limits (thickness or zinc-iron) |
| **Grade note** | A note from the standard, e.g., EEP G4 does not replace EEP G3 without authorization |

The **equivalent standards** (classification sheet + equivalence spreadsheet) appear in a simple list next to the
result.

The **reverse lookup** does the opposite: type any standard (NBR or an equivalent, such as `DC04` or
`GMW 2M CR3`) and, optionally, the thickness, and it shows what each field on the screen must contain, using the
same limits as the classifier.

</details>

<img width="100%" src="docs/img/ca_en_sec_7.svg" alt=""/>

## 🔁 Continuous improvement

A wrong classification never goes unnoticed: it becomes organized data to fix the program and to let machine
learning warn about similar cases.

```mermaid
%%{init: {'theme':'base','themeVariables':{'primaryColor':'#1f6feb','primaryTextColor':'#ffffff','primaryBorderColor':'#ffffff','lineColor':'#d4a373','secondaryColor':'#8957e5','tertiaryColor':'#2ea043','fontSize':'15px','cScale0':'#1f6feb','cScale1':'#8957e5','cScale2':'#2ea043','cScale3':'#db2777','cScale4':'#0ea5a5','cScale5':'#f59e0b','cScale6':'#ef4444','cScale7':'#64748b','cScaleLabel0':'#fff','cScaleLabel1':'#fff','cScaleLabel2':'#fff','cScaleLabel3':'#fff','cScaleLabel4':'#fff','cScaleLabel5':'#fff','cScaleLabel6':'#fff','cScaleLabel7':'#fff'}}}%%
flowchart LR
    A[Classify<br/>and save] --> B[(History)]
    B --> C{Was it<br/>correct?}
    C -->|no| D[Record discrepancy<br/>correct + reason]
    D --> E[Fix standard/rule<br/>+ test case]
    E --> F[New version<br/>marked as resolved]
    D -.->|learns immediately| G[🤖 ML warns about<br/>similar cases]
    classDef cor0 fill:#1f6feb,stroke:#ffffff,stroke-width:1.5px,color:#ffffff
    classDef cor1 fill:#8957e5,stroke:#ffffff,stroke-width:1.5px,color:#ffffff
    classDef cor2 fill:#2ea043,stroke:#ffffff,stroke-width:1.5px,color:#ffffff
    classDef cor3 fill:#db2777,stroke:#ffffff,stroke-width:1.5px,color:#ffffff
    classDef cor4 fill:#0ea5a5,stroke:#ffffff,stroke-width:1.5px,color:#ffffff
    classDef cor5 fill:#f59e0b,stroke:#ffffff,stroke-width:1.5px,color:#ffffff
    classDef cor6 fill:#ef4444,stroke:#ffffff,stroke-width:1.5px,color:#ffffff
    classDef cor7 fill:#64748b,stroke:#ffffff,stroke-width:1.5px,color:#ffffff
    class A cor0
    class B cor1
    class C cor2
    class D cor3
    class E cor4
    class F cor5
    class G cor6
```

<details>
<summary><b>🤖 How machine learning decides to warn</b></summary>

```mermaid
%%{init: {'theme':'base','themeVariables':{'primaryColor':'#1f6feb','primaryTextColor':'#ffffff','primaryBorderColor':'#ffffff','lineColor':'#d4a373','secondaryColor':'#8957e5','tertiaryColor':'#2ea043','fontSize':'15px','cScale0':'#1f6feb','cScale1':'#8957e5','cScale2':'#2ea043','cScale3':'#db2777','cScale4':'#0ea5a5','cScale5':'#f59e0b','cScale6':'#ef4444','cScale7':'#64748b','cScaleLabel0':'#fff','cScaleLabel1':'#fff','cScaleLabel2':'#fff','cScaleLabel3':'#fff','cScaleLabel4':'#fff','cScaleLabel5':'#fff','cScaleLabel6':'#fff','cScaleLabel7':'#fff'}}}%%
flowchart TD
    A[CLASSIFY] --> B[Result from the standard<br/>never changes]
    A --> H[(History<br/>+ discrepancies)]
    H --> C{Case similar to<br/>a discrepancy?}
    H --> D{Value far outside<br/>the usual for the grade?}
    C -->|same finish and grade,<br/>values within margins| E[⚠ History: in a similar<br/>case, the correct one was…]
    D -->|far from the median,<br/>from 20 records on| F["⚠ History: LR 29 unusual,<br/>normal 270 to 311"]
    classDef cor0 fill:#1f6feb,stroke:#ffffff,stroke-width:1.5px,color:#ffffff
    classDef cor1 fill:#8957e5,stroke:#ffffff,stroke-width:1.5px,color:#ffffff
    classDef cor2 fill:#2ea043,stroke:#ffffff,stroke-width:1.5px,color:#ffffff
    classDef cor3 fill:#db2777,stroke:#ffffff,stroke-width:1.5px,color:#ffffff
    classDef cor4 fill:#0ea5a5,stroke:#ffffff,stroke-width:1.5px,color:#ffffff
    classDef cor5 fill:#f59e0b,stroke:#ffffff,stroke-width:1.5px,color:#ffffff
    classDef cor6 fill:#ef4444,stroke:#ffffff,stroke-width:1.5px,color:#ffffff
    classDef cor7 fill:#64748b,stroke:#ffffff,stroke-width:1.5px,color:#ffffff
    class A cor0
    class B cor1
    class H cor2
    class C cor3
    class D cor4
    class E cor5
    class F cor6
```

| Warning | How it works |
|---|---|
| **Similar case** | Nearest-neighbor search (`NearestNeighbors`, scikit-learn) among the cases that had a discrepancy: same finish, same grade and each value within its margin (e.g., yield strength ± 20 MPa, chemistry ± 25%). Shows the closest one, with the correct classification and the reason. |
| **Unusual value** | Robust statistics per finish and grade: median and central range of each value, which are not fooled by an old error that was saved. Only flags what is far outside, so it does not become noise. |

In a demonstration with a fictitious history of 340 classifications, the "unusual value" warning raised **no
false alarms** on normal classifications.

</details>

<img width="100%" src="docs/img/ca_en_sec_8.svg" alt=""/>

## 🏛️ Architecture

Independent layers: the interface **contains no rules** and the engine **knows nothing about the interface**,
which is why the engine is tested automatically without opening any window.

```mermaid
%%{init: {'theme':'base','themeVariables':{'primaryColor':'#1f6feb','primaryTextColor':'#ffffff','primaryBorderColor':'#ffffff','lineColor':'#d4a373','secondaryColor':'#8957e5','tertiaryColor':'#2ea043','fontSize':'15px','cScale0':'#1f6feb','cScale1':'#8957e5','cScale2':'#2ea043','cScale3':'#db2777','cScale4':'#0ea5a5','cScale5':'#f59e0b','cScale6':'#ef4444','cScale7':'#64748b','cScaleLabel0':'#fff','cScaleLabel1':'#fff','cScaleLabel2':'#fff','cScaleLabel3':'#fff','cScaleLabel4':'#fff','cScaleLabel5':'#fff','cScaleLabel6':'#fff','cScaleLabel7':'#fff'}}}%%
flowchart LR
    UI[🖥️ Interface<br/>PySide6] --> M[⚙️ Classification<br/>engine]
    M --> N[(📄 Standards<br/>YAML)]
    UI --> R[🗄️ History<br/>repository]
    R --> H[(SQLite<br/>+ daily backup)]
    classDef cor0 fill:#1f6feb,stroke:#ffffff,stroke-width:1.5px,color:#ffffff
    classDef cor1 fill:#8957e5,stroke:#ffffff,stroke-width:1.5px,color:#ffffff
    classDef cor2 fill:#2ea043,stroke:#ffffff,stroke-width:1.5px,color:#ffffff
    classDef cor3 fill:#db2777,stroke:#ffffff,stroke-width:1.5px,color:#ffffff
    classDef cor4 fill:#0ea5a5,stroke:#ffffff,stroke-width:1.5px,color:#ffffff
    classDef cor5 fill:#f59e0b,stroke:#ffffff,stroke-width:1.5px,color:#ffffff
    classDef cor6 fill:#ef4444,stroke:#ffffff,stroke-width:1.5px,color:#ffffff
    classDef cor7 fill:#64748b,stroke:#ffffff,stroke-width:1.5px,color:#ffffff
    class UI cor0
    class M cor1
    class N cor2
    class R cor3
    class H cor4
```

<details>
<summary><b>🚀 Network distribution (no server)</b></summary>

The network folder shows a single file: the **launcher**. It copies the program to the PC once per version and
opens the local copy; standards and history stay on the network, the same for everyone.

```mermaid
%%{init: {'theme':'base','themeVariables':{'primaryColor':'#1f6feb','primaryTextColor':'#ffffff','primaryBorderColor':'#ffffff','lineColor':'#d4a373','secondaryColor':'#8957e5','tertiaryColor':'#2ea043','fontSize':'15px','cScale0':'#1f6feb','cScale1':'#8957e5','cScale2':'#2ea043','cScale3':'#db2777','cScale4':'#0ea5a5','cScale5':'#f59e0b','cScale6':'#ef4444','cScale7':'#64748b','cScaleLabel0':'#fff','cScaleLabel1':'#fff','cScaleLabel2':'#fff','cScaleLabel3':'#fff','cScaleLabel4':'#fff','cScaleLabel5':'#fff','cScaleLabel6':'#fff','cScaleLabel7':'#fff'}}}%%
flowchart LR
    subgraph REDE[📁 Shared network folder]
        L[Launcher<br/>.exe]
        P[program<br/>hidden]
        D[(data<br/>standards + history)]
    end
    subgraph PC[💻 Each computer]
        C[Local copy<br/>of the program]
    end
    L -->|1st time for each version| P
    P -->|copies| C
    L -->|opens in 1–2 s| C
    C <-->|reads standards,<br/>writes history| D
    classDef cor0 fill:#1f6feb,stroke:#ffffff,stroke-width:1.5px,color:#ffffff
    classDef cor1 fill:#8957e5,stroke:#ffffff,stroke-width:1.5px,color:#ffffff
    classDef cor2 fill:#2ea043,stroke:#ffffff,stroke-width:1.5px,color:#ffffff
    classDef cor3 fill:#db2777,stroke:#ffffff,stroke-width:1.5px,color:#ffffff
    classDef cor4 fill:#0ea5a5,stroke:#ffffff,stroke-width:1.5px,color:#ffffff
    classDef cor5 fill:#f59e0b,stroke:#ffffff,stroke-width:1.5px,color:#ffffff
    classDef cor6 fill:#ef4444,stroke:#ffffff,stroke-width:1.5px,color:#ffffff
    classDef cor7 fill:#64748b,stroke:#ffffff,stroke-width:1.5px,color:#ffffff
    class L cor0
    class P cor1
    class D cor2
    class C cor3
```

- **Updating** = replacing the program folder; each PC copies the new version on its own.
- **Corrected standard** = replacing the YAML file, without rebuilding the program.
- Safe copying: an interrupted copy is never used and two simultaneous openings do not interfere with each other.

</details>

| Technology | Use in the project |
|---|---|
| Python | Rules engine, validation and application logic. |
| PySide6 (Qt) | Full-screen desktop interface, with tabs and tooltips. |
| SQLite | History, recycle bin and discrepancies in a network folder (rollback journal, daily backup). |
| scikit-learn + NumPy | Machine learning: cases similar to discrepancies and unusual values. |
| YAML + Pydantic | Readable standards base, validated on load. |
| Pytest + Ruff | Automated tests and code quality. |
| PyInstaller | Windows executable, with a launcher that copies the program to the PC and opens fast. |
| Git + GitHub | Version control and documentation. |
| Claude Code | AI-assisted development: rules defined and each step approved by the author. |

<details>
<summary><b>📝 Architecture decisions (ADRs, in Portuguese)</b></summary>

| ADR | Decision |
|---|---|
| [0001](docs/decisoes/0001-python-pyside6.md) | Python + PySide6 for the desktop program |
| [0002](docs/decisoes/0002-sqlite-historico.md) | SQLite for the history (with recycle bin) |
| [0003](docs/decisoes/0003-repositorio-publico-dados-fora-do-git.md) | Public repository with the standards data kept out of Git |
| [0004](docs/decisoes/0004-normas-em-yaml.md) | Standards base in YAML files |
| [0005](docs/decisoes/0005-formato-yaml-normas.md) | Detailed YAML format and interpretation rules |
| [0006](docs/decisoes/0006-motor-de-classificacao.md) | Classification engine: steps and rules |
| [0007](docs/decisoes/0007-notas-por-motivo-e-correlatas.md) | Notes by reason/finish and equivalent standards |
| [0008](docs/decisoes/0008-tolerancia-de-espessura.md) | Thickness tolerance (NBR 11888 and NBR 7013) |
| [0009](docs/decisoes/0009-interface-e-resultado-sem-grau.md) | Interface (band layout, colors, version) and result without a grade (ZC as a last resort) |
| [0010](docs/decisoes/0010-historico-lixeira-e-divergencias.md) | History, recycle bin and discrepancies (network SQLite, tabs, continuous improvement) |
| [0011](docs/decisoes/0011-executavel-e-entrega-na-rede.md) | Executable and delivery in the network folder (launcher with local copy) |
| [0012](docs/decisoes/0012-machine-learning-avisos-do-historico.md) | Machine learning: warnings learned from the history (never changes the result) |

</details>

<img width="100%" src="docs/img/ca_en_sec_9.svg" alt=""/>

## 💾 Data model

Two kinds of data: the **standards**, in YAML files (data, not code), and the **history**, in a SQLite database
in the network folder.

<details>
<summary><b>🧩 Data model of a standard</b></summary>

Each standard is a YAML file validated on load; full example in
[`tests/dados/norma-ficticia.yaml`](tests/dados/norma-ficticia.yaml). Class and field names are in Portuguese
(`Norma` = standard, `Grau` = grade, `Limite` = limit, `Ajuste` = adjustment, `Soma` = sum).

```mermaid
%%{init: {'theme':'base','themeVariables':{'primaryColor':'#1f6feb','primaryTextColor':'#ffffff','primaryBorderColor':'#ffffff','lineColor':'#d4a373','secondaryColor':'#8957e5','tertiaryColor':'#2ea043','fontSize':'15px','cScale0':'#1f6feb','cScale1':'#8957e5','cScale2':'#2ea043','cScale3':'#db2777','cScale4':'#0ea5a5','cScale5':'#f59e0b','cScale6':'#ef4444','cScale7':'#64748b','cScaleLabel0':'#fff','cScaleLabel1':'#fff','cScaleLabel2':'#fff','cScaleLabel3':'#fff','cScaleLabel4':'#fff','cScaleLabel5':'#fff','cScaleLabel6':'#fff','cScaleLabel7':'#fff'}}}%%
classDiagram
    direction LR
    Norma "1" *-- "1..*" Grau : grades (last = highest)
    Norma "1" *-- "0..*" Ajuste : footnotes
    Norma "1" *-- "0..1" TabelaEmbutimento
    Grau "1" *-- "0..*" Limite : per property
    Grau "1" *-- "0..*" Soma : e.g. Ti + Nb
    Ajuste "1" *-- "1" FaixaEspessura : when
    Ajuste "1" *-- "1..*" Variacao : effect
    class Norma {
        codigo
        titulo
    }
    class Grau {
        sigla
        nome_na_norma
        avisos
    }
    class Limite {
        min
        max
    }
    class Soma {
        elementos
        max
    }
    class FaixaEspessura {
        min
        max
        min_inclusivo
        max_inclusivo
    }
    class Variacao {
        soma ao min
        soma ao max
    }
    class TabelaEmbutimento {
        linhas por espessura
        minimo por grau
    }
```

Transcription errors (misnamed field, duplicated key, `min > max`, nonexistent grade…) are reported with **file,
line and field**, for example:

```text
nbr-exemplo.yaml, linha 8 (graus → 1 → limites → LE): mínimo (280) maior que o máximo (140)
```

(*"line 8 (grades → 1 → limits → LE): minimum (280) greater than maximum (140)"*)

</details>

<details>
<summary><b>🗄️ History database (SQLite)</b></summary>

```mermaid
%%{init: {'theme':'base','themeVariables':{'primaryColor':'#1f6feb','primaryTextColor':'#ffffff','primaryBorderColor':'#ffffff','lineColor':'#d4a373','secondaryColor':'#8957e5','tertiaryColor':'#2ea043','fontSize':'15px','cScale0':'#1f6feb','cScale1':'#8957e5','cScale2':'#2ea043','cScale3':'#db2777','cScale4':'#0ea5a5','cScale5':'#f59e0b','cScale6':'#ef4444','cScale7':'#64748b','cScaleLabel0':'#fff','cScaleLabel1':'#fff','cScaleLabel2':'#fff','cScaleLabel3':'#fff','cScaleLabel4':'#fff','cScaleLabel5':'#fff','cScaleLabel6':'#fff','cScaleLabel7':'#fff'}}}%%
erDiagram
    CLASSIFICACAO ||--o{ DIVERGENCIA : "may have"
    CLASSIFICACAO {
        int id PK
        text criado_em
        text usuario "Windows user"
        text computador
        text versao_programa
        text volume "required"
        text acabamento
        json valores "screen field → text typed"
        text resultado "e.g. ZEE G2 - Z275"
        text norma
        json correlatas
        json avisos
        text tolerancia
        int tolerancia_dentro "1 inside, 0 outside"
        text excluido_em "filled = in the Recycle bin"
        text excluido_por
    }
    DIVERGENCIA {
        int id PK
        int classificacao_id FK
        text correta
        text motivo
        text criado_em
        text usuario
        text computador
        text resolvida_em "filled = already fixed"
        text resolvida_por
    }
```

- The record stores the result **exactly as obtained at the time** (with warnings and tolerance) and is read-only.
- **Soft delete:** deleting only fills `excluido_em`; the Recycle bin restores or deletes permanently.
- Machine learning reads this database: records with a discrepancy are used with the **correct classification**.

</details>

<img width="100%" src="docs/img/ca_en_sec_10.svg" alt=""/>

## 🛠️ How it was built

| Practice | How it was applied |
|---|---|
| 🧭 **Phases with deliveries** | Roadmap in 9 phases; each one on a **branch** with a **pull request**, merged only after approval. |
| 📋 **Standards checked line by line** | Each standard transcribed into YAML was printed in the format of the ABNT tables and checked line by line before entering the program. |
| 🧪 **Tests first in the engine** | Classification engine written test-first, using a fictitious standard; real cases run only locally. |
| 📸 **Approval by screenshot** | Each screen change produced "photos" of the window (without opening it) for approval before moving on. |
| 📝 **Recorded decisions** | Architecture choices and standard interpretation rules in ADRs (`docs/decisoes/`). |
| 🏷️ **Semantic versioning** | `0.x` during development (one version per phase), `1.0.0` when it went into use, a Git tag per version. |
| 🔒 **Protected data** | Transcribed standards, real cases and history stay out of the public repository; tests and screenshots use fictitious data. |
| 🤖 **AI as a tool** | Developed with Claude Code: the author defines the business rules, reviews and approves each step. |

### 🗺️ Roadmap

- [x] **Phase 0**: Foundation: repository, ADRs, Python environment, Claude Code permissions
- [x] **Phase 1**: Data model, validated YAML format and NBR 5915-2 transcribed and checked
- [x] **Phase 2**: Classification engine (test-first): sequence per finish, "almost passed", missing values,
  formatted output and reverse lookup
- [x] **Phase 3**: NBR 5906, 7008-2 and 7008-3 transcribed and checked; equivalent standards and reverse lookup by
  any standard
- [x] **Phase 4**: Thickness tolerance: NBR 11888 (Table 11) and NBR 7013 (Tables 1–4) transcribed and checked;
  inside/outside with range and standard
- [x] **Phase 5**: PySide6 interface: screen in symmetric bands, dark theme with fixed-meaning colors,
  classification, tolerance, equivalents and reverse lookup on screen
- [x] **Phase 6**: SQLite history on the network (daily backup), History, Discrepancies and Recycle bin tabs,
  free-text search and discrepancy recording (continuous improvement)
- [x] **Phase 7**: Windows executable in the network folder: launcher with local copy (opens in 1–2 s), data next
  to the program and a test with two PCs saving at the same time
- [x] **Phase 8**: Machine learning: warnings for unusual values and for cases similar to recorded discrepancies
  (learns immediately, never changes the result)
- [x] **Version `1.0.0`**: first version in use at the company (November 2026)

<img width="100%" src="docs/img/ca_en_sec_11.svg" alt=""/>

## 📜 Phase history

The program was built from scratch, one phase at a time, each one delivered and approved before the next. Below
is what each phase brought.

<details>
<summary><b>🧱 Phases 0 and 1: Foundation and standards format</b></summary>

- Public repository with the standards data **out of Git** (copyright), ADRs from day one and a Python environment
  with tests and linting.
- YAML format for the standards with validation on load (errors point to file, line and field) and a command that
  prints the standard in the format of the ABNT tables for checking.
- NBR 5915-2 transcribed as a pilot and checked line by line.

</details>

<details>
<summary><b>⚙️ Phase 2: Classification engine</b></summary>

- Table sequence per finish, highest grade by the order of the standard's rows and declarative footnotes
  (thickness, zinc-iron).
- "Almost passed" and missing value warnings; result without a grade (`1006/08`, ZC) when no grade is met.
- Reverse lookup: the classifier's own limits, in the opposite direction.

</details>

<details>
<summary><b>📚 Phases 3 and 4: Remaining standards, equivalents and tolerance</b></summary>

- NBR 5906, 7008-2 and 7008-3 transcribed and checked; automaker and European equivalent standards merged from two
  sources.
- Thickness tolerance by NBR 11888 (uncoated) and NBR 7013 (galvanized), with the allowance for coating ≥ Z275.

</details>

<details>
<summary><b>🖥️ Phase 5: Interface</b></summary>

- Screen in symmetric bands, always maximized, dark theme with fixed-meaning colors (red = main action and error,
  yellow = warning, green = correct).
- Typing errors shown in the warnings area, without alert dialogs; the mouse wheel only scrolls the screen.

</details>

<details>
<summary><b>🗂️ Phase 6: History, recycle bin and discrepancies</b></summary>

- SQLite database prepared for a network folder (rollback journal, waits when busy, daily backup keeping the last
  30 copies).
- History, Discrepancies and Recycle bin tabs; free-text search; discrepancy recording with the correct
  classification and reason.

</details>

<details>
<summary><b>🚀 Phase 7: Executable and network delivery</b></summary>

- Executable built with PyInstaller and a launcher that copies the program to each PC once per version (opens in
  1–2 s), with standards and history on the network.
- Tested with two computers saving at the same time.

</details>

<details>
<summary><b>🤖 Phase 8 and version 1.0.0: Machine learning and going live</b></summary>

- Warnings for unusual values (robust statistics per grade) and for cases similar to a discrepancy (nearest
  neighbors with scikit-learn); learns immediately and never changes the result.
- Demonstration with a fictitious history and version `1.0.0` in use at the company.

</details>

<img width="100%" src="docs/img/ca_en_sec_12.svg" alt=""/>

## 📁 Repository Structure

```text
SistemaDeClassificacao/
├── src/classificador/
│   ├── dominio/         # properties, sample, models (standard, grade, classification sheet)
│   ├── normas/          # YAML loader and checking command
│   ├── motor/           # limits, evaluation, classification, sequence, output, reverse lookup
│   ├── tolerancia/      # thickness tolerance (actual × nominal)
│   ├── historico/       # SQLite database, repository, recycle bin, discrepancies and backup
│   ├── aprendizado/     # machine learning: similar cases and unusual values
│   ├── interface/       # PySide6 window with tabs (display only; the rules live in the engine)
│   └── lancador.py      # network launcher: copies the program to the PC and opens fast
├── tests/               # automated tests
│   └── dados/           # fictitious standard, sheet, equivalents and tolerance used in the tests
├── docs/decisoes/       # architecture decision records (ADRs)
├── docs/telas/          # screenshots (fictitious data)
├── dados/               # NOT versioned
│   ├── normas/          # transcribed standards (YAML)
│   ├── tolerancias/     # NBR 11888 and NBR 7013 transcribed (YAML)
│   ├── casos/           # real certificates with the expected classification
│   ├── testes/          # tests with values from the real standards
│   ├── folha-classificacoes.yaml
│   └── correlatas.yaml
├── pyproject.toml       # dependencies and tool configuration
├── CLAUDE.md            # project instructions for Claude Code
├── README.en.md            # this page (English)
└── README.md      # this page (Portuguese)
```

<img width="100%" src="docs/img/ca_en_sec_13.svg" alt=""/>

## 🏅 Applications and Skills Demonstrated

| | Skill |
|---|---|
| 🐍 | Desktop application development in Python with PySide6. |
| ⚙️ | Declarative business rules engine, with the standards as data (validated YAML). |
| 🔬 | Interpretation of ABNT technical standards for flat steel (mechanical, chemical, tolerances). |
| 🤖 | Responsibly applied machine learning: it only alerts, explains why and never decides. |
| 🗃️ | Persistence in SQLite in a network folder, with soft delete and daily backup. |
| 🚀 | Packaging and distribution without a server (executable + launcher with local copy). |
| 🧪 | Automated tests and layered architecture, with rules independent of the screen. |
| 🔁 | Continuous improvement: every recorded error becomes a fix and a test case. |
| 🤝 | Use of AI (Claude Code) as a development tool, with the author in control of the rules. |

<img width="100%" src="docs/img/ca_en_sec_14.svg" alt=""/>

## ⚖️ Copyright

The content of the ABNT standards is protected and **is not part of this repository**. The transcribed tables stay
only in the local `dados/` folder, listed in `.gitignore`.

---

<p align="center">
  <b>Software development project applied to quality in the steel industry, focused on process automation,
  traceability and reducing classification errors.</b>
</p>

<p align="center">
  🌐 <a href="README.md">Ler esta página em português</a>
</p>

<p align="center">
  <img width="100%" src="docs/img/ca_rodape.svg" alt=""/>
</p>
