# Neues Feature auf Test commiten:

1a. Wenn lokal Testbranch noch nicht ausgecheckt: Remote Testbranch auschecken (VCS -> Git -> Branches... -> Remote Branches -> origin/test -> checkout as new local branch)

1b. Wenn lokal Testbranch schon ausgecheckt: Auf Branch Test wechseln (VCS -> Git -> Branches... -> Local Branches -> origin/test) -> checkout 

2. Test branch lokal aktualisieren: VCS -> Git -> Pull -> Rebase!
3. Veränderungen im Code machen (z.B. Features implementieren etc.)
4. Lokal testen mit meteor run (Grüner Pfeil)
5a. VCS -> Git -> Commit File... -> Sinnvolle commit message angeben (vorherige message aus dem Feld auch löschen!)
5b. Bei Button Commit and Push auswählen (rechts beim Dropdown des blauen Commit Buttons)
6. Commit drücken
7. Push drücken

# Test Branch mit Master mergen:
1. Auf Branch Master wechseln (VCS -> Git -> Branches... -> Local Branches -> origin/master) -> checkout
2. Test branch lokal aktualisieren: VCS -> Git -> Pull -> Rebase!
3. VCS -> Git -> Branches... -> Remote Branches -> origin/test -> Merge
4. Push drücken
5. Sich freuen :)