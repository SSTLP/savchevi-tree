# Savchev Family Tree

Interactive genealogy web application for the Savchev family built with HTML, Tailwind CSS, and vanilla JavaScript, hosted on GitHub Pages and synced in real time via Firebase Realtime Database.

## Features

- **Interactive Tree & Visual Diagram:** Browse the trunk and all 7 main family branches, search by name, year, or location code, and filter by role or generation leaves.
- **PIN-Protected Collaborative Editor:** Family members can add or edit entries directly in the browser using PIN `****` (`EDITOR_PIN_CODE`).
- **Real-Time Cloud Sync:** Changes are read from and saved to Firebase Realtime Database (`savchevi_tree/data`) so updates appear across devices after refresh.
- **Print / Export Support:** Includes print/PDF styling as well as JSON/HTML export helpers inside the editor modal.

# Родословно дърво на фамилия Савчеви

Интерактивно уеб приложение за родословието на фамилия Савчеви, изградено с HTML, Tailwind CSS и чист JavaScript, хоствано на GitHub Pages и синхронизирано онлайн чрез Firebase Realtime Database.

## Възможности

- **Интерактивно дърво и визуална схема:** Разглеждане на основния ствол и всичките 7 основни клона, търсене по име, година или населено място и филтриране по роля или най-младо поколение (листа).
- **Редактор с ПИН защита:** Близките могат да добавят и редактират записи директно в браузъра с ПИН код `****` (`EDITOR_PIN_CODE`).
- **Онлайн синхронизация:** Промените се четат и записват във Firebase Realtime Database (`savchevi_tree/data`), за да са достъпни на различни устройства след опресняване.
- **Печат и експорт:** Поддръжка на печат/PDF, както и копиране на `FAMILY_TREE_DATA` и сваляне на резервно `.html` копие от редактора.
