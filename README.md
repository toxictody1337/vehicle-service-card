# Vehicle Service Card — moved into the integration

> **This repository is no longer maintained.**
> Since **Vehicle Service Manager 2.1.0** the dashboard cards ship **inside the integration** and are loaded automatically.
> Please use **[toxictody1337/vehicle-service-manager](https://github.com/toxictody1337/vehicle-service-manager)** instead.

## How to switch

1. Install or update **Vehicle Service Manager** to **2.1.0 or newer**.
2. Remove **Vehicle Service Card** from HACS (or the Home Assistant marketplace).
3. Restart Home Assistant and reload the browser (`Ctrl+Shift+R`).

Your dashboards keep working: the card types `custom:vehicle-service-card` and `custom:vehicle-service-compact-card` stay the same. Old dashboard resource entries pointing to this card are removed by the integration automatically.

What you get with the built-in cards: a visual card editor (also in the card picker), English / German / French, seasonal tyre swap, costs, inspection rules per country and km or miles per vehicle.

---

# Vehicle Service Card — jetzt in der Integration

> **Dieses Repository wird nicht mehr gepflegt.**
> Seit **Vehicle Service Manager 2.1.0** sind die Dashboard-Karten **in der Integration enthalten** und werden automatisch geladen.
> Bitte **[toxictody1337/vehicle-service-manager](https://github.com/toxictody1337/vehicle-service-manager)** verwenden.

## Umstieg

1. **Vehicle Service Manager** auf **2.1.0 oder neuer** installieren bzw. aktualisieren.
2. **Vehicle Service Card** in HACS (bzw. im Home-Assistant-Marketplace) entfernen.
3. Home Assistant neu starten und den Browser neu laden (`Strg+Shift+R`).

Deine Dashboards funktionieren weiter: Die Kartentypen `custom:vehicle-service-card` und `custom:vehicle-service-compact-card` bleiben gleich. Alte Ressourcen-Einträge für diese Karte entfernt die Integration automatisch.
