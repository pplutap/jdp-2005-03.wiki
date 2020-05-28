## Propozycja konwencji w zakresie nazw i organizacji projektu.

**1. nazwy pakietów dla poszczególnych typów obiektów - zgodnie z konwencją przyjętą w całym kursie:**
* pakiet com.kodilla.ecommercee.domain dla obiektów domenowych (w tym Dto)
* pakiet com.kodilla.ecommercee.service dla obiektów serwisowych 
* pakiet com.kodilla.ecommercee.repository dla obiektów obsługujących bazy danych
* pakiet com.kodilla.ecommercee.controler dla kontrolerów
* pakiet com.kodilla.ecommercee.mapper dla obiektów mapujących

**2. mapowanie kontrolerów i ich metod**
Proponuję tak jak w kursie:
* dla kontrolera: "/v1/ecommercee/"
* dla metod odpowiednio get/delete/update/create{nazwaObiektu} np "getProduts" "getProduct" "deleteProduct" itp.

## 3. Propozycja zależności pomiędzy encjami projektu:
![Zależności pomiędzy encjami](https://snipboard.io/YM7UAj.jpg)