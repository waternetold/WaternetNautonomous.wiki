## (Optioneel) Maak een SSH key

Genereer een key

`ssh-keygen -t rsa -b 4096 -C"my_email@address.com"`

Toon het publieke deel

`cat ~/.ssh/id_rsa.pub`

Op de github website ga naar 

`Settings | SSH Keys | Add new key `

Kopieer de inhoud uit het cat commando onder de SSH sleutel

## Klonen van de repository

Initialiseer git in je werkmap

`git init`

Voer het git clone commando uit

`git clone git@github.com:waternet/WaternetNautonomous.git`

Ga naar de map en initieer en update de submodules

`cd WaternetNautonomous`

`git submodule update --init --recursive`

