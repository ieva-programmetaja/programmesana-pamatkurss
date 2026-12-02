# Ievade
1. Pajautāt spēlētāja vārdu.
2. Pajautāt pirmo skaitli.
3. Pajautāt otro skaitli.

# Apstrāde
4. Sareizināt abus skaitļus.
5. Pieskaitīt 10.
6. Izdalīt rezultātu ar 2, atmetot atlikumu.
7. Saglabāt iegūtos punktus.

# Izvade
8. Parādīt spēlētāja vārdu.
9. Parādīt punktu skaitu.

# Mainīgie

| Mainīgais | Tips | Ko glabā |
|---|---|---|
| speletaja_vards | str | Spēlētāja vārds no input() |
| skaitlis1 | int | Pirmais skaitlis no input() |
| skaitlis2 | int | Otrais skaitlis no input() |
| punkti | int | Aprēķinātais punktu skaits |

# Formula

punkti = (skaitlis1 * skaitlis2 + 10) // 2

# Mainīgo izcelsme

speletaja_vards, skaitlis1, skaitlis2 - no input()
punkti - tiek aprēķināts pēc formulas.

# Formulas pārbaude

Mazie skaitļi: 2 un 3
(2 * 3 + 10) // 2 = 8

Vidējie skaitļi: 10 un 20
(10 * 20 + 10) // 2 = 105

Lielie skaitļi: 100 un 200
(100 * 200 + 10) // 2 = 10005

# Secinājums

Formulu ir vērts pārbaudīt pirms programmas
rakstīšanas, lai laikus atrastu kļūdas.