# Cursus Optimalisatie – notebooks

Notebooks bij de eendaagse workshop **Optimalisatie**: lineair programmeren (LP), geheeltallig programmeren (ILP), simulated annealing, gradient descent en convexe optimalisatie. De hele dag volgt één case: de fictieve webwinkel **WebShop NL**.

[![Binder](https://mybinder.org/badge_logo.svg)](https://mybinder.org/v2/gh/markchristianen/optimalisatie-workshop/HEAD?labpath=notebooks)

## Zo begin je

- **Binder** (geen account nodig): klik op een Binder-knop. Het opstarten duurt de eerste keer 1–3 minuten.
- **Google Colab** (Google-account nodig): klik op een Colab-knop. De eerste codecel installeert PuLP.
- **Lokaal**: `pip install -r requirements.txt` en open de map `notebooks/` in Jupyter.

Elk notebook is een begeleide leesroute in kleine stappen. Per stap lees je waarom je hem zet en wat je moet doen. Een ✅ controle laat zien wat je zou moeten zien, en een 💬 denkvraag zet je aan het nadenken.

Werk in de **opgave** en vul de cellen met `TODO` zelf in. Loop je vast? Klap dan de 💡 hint open: die geeft een denkrichting, geen antwoord. De **uitwerking** bevat dezelfde stappen, met ingevulde code, de uitvoer en per stap een 📝 toelichting.

## Programma en notebooks

| # | Blok | Case | Opgave | Uitwerking |
|---|---|---|---|---|
| 01 | Introductie & modelleren | Productmix met trial-and-error | [![Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/markchristianen/optimalisatie-workshop/blob/main/notebooks/01_modelleren_opgave.ipynb) [![Binder](https://mybinder.org/badge_logo.svg)](https://mybinder.org/v2/gh/markchristianen/optimalisatie-workshop/HEAD?labpath=notebooks/01_modelleren_opgave.ipynb) | [![Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/markchristianen/optimalisatie-workshop/blob/main/notebooks/01_modelleren_uitwerking.ipynb) [![Binder](https://mybinder.org/badge_logo.svg)](https://mybinder.org/v2/gh/markchristianen/optimalisatie-workshop/HEAD?labpath=notebooks/01_modelleren_uitwerking.ipynb) |
| 02 | Lineair programmeren | Productmix (LP) en schaduwprijzen | [![Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/markchristianen/optimalisatie-workshop/blob/main/notebooks/02_lp_opgave.ipynb) [![Binder](https://mybinder.org/badge_logo.svg)](https://mybinder.org/v2/gh/markchristianen/optimalisatie-workshop/HEAD?labpath=notebooks/02_lp_opgave.ipynb) | [![Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/markchristianen/optimalisatie-workshop/blob/main/notebooks/02_lp_uitwerking.ipynb) [![Binder](https://mybinder.org/badge_logo.svg)](https://mybinder.org/v2/gh/markchristianen/optimalisatie-workshop/HEAD?labpath=notebooks/02_lp_uitwerking.ipynb) |
| 03 | Geheeltallig programmeren | Locaties van distributiecentra | [![Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/markchristianen/optimalisatie-workshop/blob/main/notebooks/03_ilp_opgave.ipynb) [![Binder](https://mybinder.org/badge_logo.svg)](https://mybinder.org/v2/gh/markchristianen/optimalisatie-workshop/HEAD?labpath=notebooks/03_ilp_opgave.ipynb) | [![Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/markchristianen/optimalisatie-workshop/blob/main/notebooks/03_ilp_uitwerking.ipynb) [![Binder](https://mybinder.org/badge_logo.svg)](https://mybinder.org/v2/gh/markchristianen/optimalisatie-workshop/HEAD?labpath=notebooks/03_ilp_uitwerking.ipynb) |
| 04 | Heuristieken & simulated annealing | Route van de bezorgbus | [![Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/markchristianen/optimalisatie-workshop/blob/main/notebooks/04_sa_opgave.ipynb) [![Binder](https://mybinder.org/badge_logo.svg)](https://mybinder.org/v2/gh/markchristianen/optimalisatie-workshop/HEAD?labpath=notebooks/04_sa_opgave.ipynb) | [![Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/markchristianen/optimalisatie-workshop/blob/main/notebooks/04_sa_uitwerking.ipynb) [![Binder](https://mybinder.org/badge_logo.svg)](https://mybinder.org/v2/gh/markchristianen/optimalisatie-workshop/HEAD?labpath=notebooks/04_sa_uitwerking.ipynb) |
| 05 | Optimalisatie in AI | Vraagmodel fitten, convexiteit en ridge | [![Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/markchristianen/optimalisatie-workshop/blob/main/notebooks/05_gd_opgave.ipynb) [![Binder](https://mybinder.org/badge_logo.svg)](https://mybinder.org/v2/gh/markchristianen/optimalisatie-workshop/HEAD?labpath=notebooks/05_gd_opgave.ipynb) | [![Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/markchristianen/optimalisatie-workshop/blob/main/notebooks/05_gd_uitwerking.ipynb) [![Binder](https://mybinder.org/badge_logo.svg)](https://mybinder.org/v2/gh/markchristianen/optimalisatie-workshop/HEAD?labpath=notebooks/05_gd_uitwerking.ipynb) |
| 06 | Integratie | Prijs én mix: eerst voorspellen, dan optimaliseren | [![Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/markchristianen/optimalisatie-workshop/blob/main/notebooks/06_eind_opgave.ipynb) [![Binder](https://mybinder.org/badge_logo.svg)](https://mybinder.org/v2/gh/markchristianen/optimalisatie-workshop/HEAD?labpath=notebooks/06_eind_opgave.ipynb) | [![Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/markchristianen/optimalisatie-workshop/blob/main/notebooks/06_eind_uitwerking.ipynb) [![Binder](https://mybinder.org/badge_logo.svg)](https://mybinder.org/v2/gh/markchristianen/optimalisatie-workshop/HEAD?labpath=notebooks/06_eind_uitwerking.ipynb) |

## Benodigdheden

Python 3.10 of hoger met `pulp` (versie 3, zie hieronder), `numpy`, `scipy` en `matplotlib`. Alle data wordt in de notebooks zelf gemaakt; er zijn geen losse databestanden.

**Let op de PuLP-versie.** PuLP 4 heeft een nieuwe API die niet werkt met deze notebooks (onder andere `LpVariable(..., lowBound=0)`). `requirements.txt` en de installatiecel pinnen daarom `pulp<4`.

## Programma van de dag

| Tijd | Blok |
|---|---|
| 09:00–10:00 | Welkom, introductie & modelleren |
| 10:15–11:00 | Lineair programmeren |
| 11:15–12:00 | Geheeltallig programmeren |
| 13:00–13:45 | Heuristieken & simulated annealing |
| 14:00–14:45 | Optimalisatie in AI |
| 15:00–16:00 | Integratie, methodekeuze & afsluiting |
