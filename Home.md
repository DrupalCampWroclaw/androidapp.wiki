# Menu aplikacji
![menu_glowne](https://cloud.githubusercontent.com/assets/8748753/7787415/3042aff8-020b-11e5-8eef-8846ce36c304.png)

1. Lista sponsorów
2. Mapa hotelu
3. Odświeżenie listy sesji

# Lista sesji
Lista sesji pobierana jest z http://www.drupalcampwroclaw.pl/api/sessions (JSON). 
Adres można zmienić w słowniku tłumaczeń (parametry: json_server, session_json_path).
## Widok pionowy
![screenshot_2015-05-23-20-03-08](https://cloud.githubusercontent.com/assets/8748753/7785510/d58cc67a-0192-11e5-85f8-fbdfa92694ed.png)
## Widok poziomy
![screenshot_2015-05-23-20-03-17](https://cloud.githubusercontent.com/assets/8748753/7785509/d58546fc-0192-11e5-9766-6e8c0476c7d7.png)

# Sponsorzy
Sponsorów można edytować w pliku https://github.com/DrupalCampWroclaw/androidapp_2015/blob/master/app/DrupalCamp2015/app/src/main/java/pl/drupalcampwroclaw/drupalcamp2015/SponsorActivity.java w metodzie *loadListsSponsors()*.

```php
private ArrayList<InterfaceSponsor> loadListsSponsors() {
    String group_name = "Sponsor gold";
    items.add(new GroupSponsorsItem(diamond_name));
    items.add(new SponsorItem("XYZ"));   // not logo

    String group_name = "Sponsor silver";
    items.add(new GroupSponsorsItem(diamond_name));
    items.add(new SponsorItem("XYZ", R.drawable.logo_xyz));   // with logo.
}
```
Loga dodawane do katalogu https://github.com/DrupalCampWroclaw/androidapp_2015/tree/dev/app/DrupalCamp2015/app/src/main/res/drawable-mdpi. Wymagana wysokość loga to ~110 pikseli.

## Widok pionowy
![screenshot_2015-05-23-20-03-25](https://cloud.githubusercontent.com/assets/8748753/7785508/d57a155c-0192-11e5-956a-4ca4cacf8978.png)
## Widok poziomy
![screenshot_2015-05-23-20-03-26](https://cloud.githubusercontent.com/assets/8748753/7785577/59691bd0-0196-11e5-82aa-d435748dbc4e.png)

# Sale konferencyjne
## Widok pionowy 
![screenshot_2015-05-23-20-03-38](https://cloud.githubusercontent.com/assets/8748753/7785506/d575f27e-0192-11e5-87b6-136e126ef491.png)
## Widok pionowy po powiększeniu
![screenshot_2015-05-23-20-03-39](https://cloud.githubusercontent.com/assets/8748753/7785507/d5764670-0192-11e5-881d-e490cccad858.png)
## Widok poziomy
![screenshot_2015-05-23-20-03-40](https://cloud.githubusercontent.com/assets/8748753/7785505/d56ec238-0192-11e5-87a9-4f3a6179785a.png)
## Widok poziomy po powiększeniu
![screenshot_2015-05-23-20-04-20](https://cloud.githubusercontent.com/assets/8748753/7785504/d569e88a-0192-11e5-974a-c255f79104f9.png)

# Słownik tłumaczeń
## Lokalizacje słowników
* **en** https://github.com/DrupalCampWroclaw/androidapp_2015/blob/master/app/DrupalCamp2015/app/src/main/res/values/strings.xml
* **pl** https://github.com/DrupalCampWroclaw/androidapp_2015/blob/master/app/DrupalCamp2015/app/src/main/res/values-pl/strings.xml