# Nové Concepts – website

Persoonlijke website van Robin (Nové Concepts): één statische pagina, zonder build-stap of framework.

## Structuur

```
index.html   De hele site: HTML, CSS (in <style>) en een klein beetje JavaScript
img/         Foto's (.jpg) en logo's (.svg) die de pagina gebruikt
```

## Lokaal bekijken

Open `index.html` in een browser, of start een simpele server in deze map:

```
python3 -m http.server 8000
```

en ga naar http://localhost:8000.

## Live zetten

De site draait op Netlify. Elke map met `index.html` en `img/` kan zo gepubliceerd worden (slepen naar Netlify of via een gekoppelde repo).

## Werkwijze

- Werk op een eigen branch en open een pull request naar `main`.
- Houd afbeeldingen klein (bij voorkeur onder ~300 KB) en zet ze in `img/`.
- Voeg alleen afbeeldingen toe die de pagina echt gebruikt.

## Let op

De versie die sinds 13 december 2026 live staat, is op Robins Mac nog verder bijgewerkt (onder andere met een mobiel hamburgermenu). Die wijzigingen zitten nog niet in deze repo. Zet die versie er eerst in voordat je verder bouwt.
