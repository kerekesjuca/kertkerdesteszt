webapp admin jlo: Adm1n@2026
egyéb usr psw:  aA1!0000

Fejlesztői környezet
SQL Server 2022 Developer Edition
SSMS-ben SQL Server authentication-nel kell belépni
sa (master)
New Query-ben futtatni a KertKerdesDb_create.sql scriptet
DB owner usr: kertkerdes
psw: K3rtK3rd3s2026

Visual Studio 2022 Professional
VS-ben Solution explorerben a projekten jobb click: restore nuget packages
appsettings.json connection string-ben update-eld a saját:
- szerver neved,
- adatbázis neved,
- saját felhasználóneved,
- saját jelszóval 
Ha létrehoztad SSMS-ben ezeket, akkor ezt lehet írni az appsettings.json connection string-be
DB owner usr: kertkerdes
psw: K3rtK3rd3s2026