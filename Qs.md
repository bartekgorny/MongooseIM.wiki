Do dyskusji:

Czy ja dobrze rozumiem że cuesport jest tam po to żeby nie zabić serwera http?

mod_http_notification:make_req - czy to jest proces per request, per user, per host? Na ile sychroniczność fusco:request zatrzymuje całość? Bo można z tym zrobić kilka rzeczy:
* obsługiwać to asynchronicznie, kolejkując w tle, ale wtedy trzba by pewnie zrobić inny bezpiecznik w postaci np drugiego, większego poola
* założyć bezpiecznik - w przypadku timeouta na kilka sekund wyłączyć powiadamianie
* uznać że na high trafic sites ta funkcjonalność i tak nie ma sensu więc problem ma małe szanse wystąpić
