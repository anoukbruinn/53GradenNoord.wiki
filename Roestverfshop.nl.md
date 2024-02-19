
## Analyseren

Als eerste project ga ik een website maken voor Roestverfshop. Van Rogier heb ik het design gekregen voor deze webshop. 

[Design voor Roestverfshop](https://xd.adobe.com/view/701c6cd7-aa7f-4700-86f5-45949ff7a32a-254f/)

In dit design kan ik de groottes van alles zien. Welke lettertypes er worden gebruik en welke afbeeldingen. De afbeeldingen kan ik hier ook downloaden. Ik heb alles geanalyseerd. Dit heb ik genoteerd in de code van deze website. Hiermee bedoel ik: De kleuren in de script code van Tailwind zetten, zodat ik hierna alleen nog maar primary of secondary hoef te gebruiken. 

## Ontwerpen

Ondanks dat ik een ontwerp heb gekregen moet ik zelf ook ontwerpen. Ik krijg alleen de homepagina van de mobiele versie. De rest van de mobiele pagina's moet ik zelf verzinnen. Net als de tablet versies. De header en de Footer neem ik over van de homepagina. Deze laat ik op elke pagina terugkomen. De styling die op de homepagina is toegepast die gebruik ik ook als inspiratie voor mijn eigen ontwerp. Zo past het wel bij de rest van de website.

## Intergreren

De website Roestverfshop heb ik live gezet via github. Het is een statische website met een css framework: Tailwind. 
Dit is de livelink van de website: https://anoukbruinn.github.io/roestverfshop.nl/

## Bouwen 

De website is gebouwd met html en javascript een css framework. Het CSS framework dat ik heb gebruikt voor deze website is Tailwind. Als je werkt met Tailwind dan zet je alle styling in de classes van html. Dit kan je wel pas doen nadat je de extentie heb gedownload en in de head een bepaalde code heb toegevoegd. De code die je moet toevoegen is deze. 

``` 
<head>
    <meta charset="UTF-8" />
    <meta http-equiv="X-UA-Compatible" content="IE=edge" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>VanderWal.nl</title>
    <link rel="STYLESHEET" href="style.css" type="text/css" />
    <script src="https://cdn.tailwindcss.com"></script>
    <link
      rel="stylesheet"
      href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.1/css/all.min.css"
      integrity="sha512-DTOQO9RWCH3ppGqcWaEA1BIZOC6xxalwEsw9c2QQeAIftl+Vegovlnee1c9QX4TctnWMn13TZye+giMm8e2LwA=="
      crossorigin="anonymous"
      referrerpolicy="no-referrer"
    />

    <link rel="stylesheet" href="https://use.typekit.net/nmy7wmq.css" />
    <script
      src="https://code.jquery.com/jquery-3.7.1.slim.min.js"
      integrity="sha256-kmHvs0B+OpCW5GVHUNjv9rOmY0IvSIRcf7zGUDTDQM8="
      crossorigin="anonymous"
    ></script>
    <script>
      tailwind.config = {
        theme: {
          extend: {
            colors: {
              primary: "#EE6E00",
              secondary: "#1D1D1B",

              fontFamily: {
                primary: "eurostile",
                secondary: "eurostile-extended",
              },
            },
          },
        },
      };
    </script>
``` 

Hier is ook te zien dat ik zelf nog handmatig de kleuren en lettertypes heb toegevoegd. Dit heb ik gedaan zodat ik makkelijk deze kleuren kan gebruiken. Als ik bijvoorbeeld de tekst oranje wil hebben hoef ik alleen maar ```text-primary``` toe te voegen in mijn class in plaats van ```text-[#EE6E00]```

## Testen 

