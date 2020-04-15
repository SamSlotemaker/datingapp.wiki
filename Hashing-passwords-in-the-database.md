# Hashing
Hashing wordt gebruikt om wachtwoorden in op te slaan. Hierbij wordt het wachtwoord opgeslagen in een hash. Wanneer er ingelogd wordt, wordt de hash van het wachtwoord vergeleken met de hash in de database. Je kan dus controleren of iemand het juiste wachtwoord ingevoerd hebt zonder dat wachtwoord opgeslagen is.

## MD5 hashing 
MD5 hashing heeft altijd een 128bit code uit als output genereren. Ook mogen twee verschillende files nooit dezelfde hash genereren. Een MD5 hash is ook herbruikbaar, dat wil zeggen dat een gehashte file of tekst altijd dezelfde hash genereren. De hash is ook niet terug te draaien.

## SALT


bronnen: 
https://www.byte.nl/kennisbank/onderhoud/gegevens-beveiligen-met-encryptie-en-hashing
https://auth0.com/blog/adding-salt-to-hashing-a-better-way-to-store-passwords/