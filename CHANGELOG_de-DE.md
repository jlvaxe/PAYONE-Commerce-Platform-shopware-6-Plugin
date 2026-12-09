# Changelog

Alle wesentlichen Änderungen an diesem Projekt werden in dieser Datei dokumentiert. Das Format orientiert sich an [Keep a Changelog](https://keepachangelog.com/de/1.1.0/).

## [7.1.0] - 2026-12-09

- PHP 8.2 wird nicht mehr unterstützt; das Plugin benötigt PHP 8.3 oder neuer
- PayPal: Checkout mit dem PayPal JS SDK; der PayPal-Button ersetzt den Bestell-Button, mit Live-PayPal-Merchant-ID und Pay-Later-Schalter im Zahlungsprofil
- Google Pay: Google-Pay-Button im Checkout, ersetzt den Bestell-Button wie bei Apple Pay
- Webhooks: neue Seite „Webhooks“ neben Profilen und Logs sowie ein Tab „Webhooks“ im Zahlungsprofil mit Webhook-URL, empfangenen Ereignissen und letzter Ablehnung
- Apple Pay: das Zahlungsprofil akzeptiert das Händlerzertifikat nur als .pem und den privaten Schlüssel nur als .key; unterstützte Kartennetzwerke sind Visa, Mastercard und girocard
- Merchant-Referenz: die Bestellnummer kann als Merchant-Referenz übertragen werden, mit optionalem Präfix in der Plugin-Konfiguration
- Bestell-Tab: Logs werden je Typ geladen; Plugin-Icon ergänzt
- Getestet mit Shopware 6.7.17.0

## [7.0.0]

- [#86cavp9v0] Erste Veröffentlichung
