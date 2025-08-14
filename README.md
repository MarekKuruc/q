# Spustenie projektu

Odporúčam použiť **Visual Studio Code**.

---

## Klonovanie repozitára
```bash
git clone https://github.com/MarekKuruc/q
cd q
```


## Potrebné nástroje
Je potrebné mať nainštalované **Python 3** a **Jupyter** vo VS Code (nainštalujete cez Extensions – hľadaj "Python" potom "Jupyter").

## Vytvorenie virtuálneho prostredia (iba raz)
Vytvorte si virtuálne prostredie, aby ste oddelili závislosti projektu od systému.
Tento krok stačí spraviť **iba pri prvom spustení projektu**.  
Po vypnutí prostredia ho už nemusíte znova vytvárať – stačí ho len znova aktivovať.

Linux / macOS:
```bash
python3 -m venv quantum_env
source quantum_env/bin/activate
```

Windows:
```bash
python -m venv quantum_env
.\quantum_env\Scripts\activate
```


## Inštalácia závislostí
Nainštalujte všetky potrebné knižnice:
```bash
pip install -r requirements.txt
```

## Nastavenie kernelu vo VS Code
V pravom hornom rohu notebooku vo VS Code je potrebné vybrať kernel **quantum_env**

## Vypnutie virtuálneho prostredia
Keď skončíte prácu, môžete prostredie vypnúť príkazom:
```bash
deactivate
```

## Opätovné zapnutie prostredia (pri ďalšom spustení)
Linux / macOS:
```bash
source quantum_env/bin/activate
```

Windows:
```bash
.\quantum_env\Scripts\activate
```

Projekt je teraz pripravený na spustenie.

