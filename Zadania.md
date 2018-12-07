## Zadanie 1: 
### Pobrać dane o organizacjach z pliku csv i wyświetlić na zakładce
1.	Przygotować model danych OrganizationData
2.	Przygotować model widoku OrganizationView ???
3.	Zdefiniować interfejs IOrganizationsImporter
4.	Zaimplementować interfejs (pobrać dane z pliku RegisteredOrganizations.csv)
5.	Napisać mapowanie z modelu danych do modelu widoku ???
6.	Użyć danych do wyświelenia w zakładce

## Zadanie 2: 
### Pobrać dane z pliku csv o czasie pracy wolontariuszy
1.	Zaimplementować interfejs IVolunteersWorkingHoursImporter (Ma przyjmować ścieżkę do folderu z plikiem csv)

## Zadanie 3: 
### Przygotować raport dla klas
1.	Zakładamy, że wszystkie potrzebne dane mamy już dostarczone i na wejściu dostajemy List<VolunteersView>
2.	Napisać konwerter który zamieni List<VolunteersView> na List<ClassView>  
3.	Użyć danych do wyświetlania w zakładce

## Zadanie 4: 
### Pobrać dane o czasie pracy wolontariuszy z pliku xml
1.	Zaimplementować interfejs IVolunteersWorkTimeImporter (Ma przyjmować ścieżkę do folderu z plikiem xml)

## Zadanie 5: 
### Uzupełnic widok VolunteersView o godziny pracy
1.	Napisać  funkcję GetVolunteersWorkingHours która:
a.	Znajdzie foldery z danymi na dysku („2018-09”, „2018-10” i „2018-11”)
b.	Zaimportuje dane z każdego folderu
c.	Dane zwróci w postaci listy
2.	Zmienić VolunteerDataToViewConverter tak żeby przyjmował dodatkowo naszą listę 
3.	Napisać fragment kodu, który policzy sumę godzin dla każdego wolontariusza i doda do VolunteerView
