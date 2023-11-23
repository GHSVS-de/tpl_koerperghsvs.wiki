Das Anmeldeformular wird durch ein Modul angezeigt, das inhaltlich nur über PHP-Code angepasst werden kann (siehe bei Bedarf Override `\templates\koerperghsvs\html\mod_custom\newsletter-neu.php`).

ABER einzelne Textblöcke darin, können aus dem Backend heraus geändert werden.

Für diese Textblöcke werden Module vom Typ _"Benutzerdefiniertes" Modul ohne Editor von GHSVS_ verwendet. [mod_custom_blankghsvs](https://github.com/GHSVS-de/mod_custom_blankghsvs/releases)

## Text(e) oberhalb Sicherheitsabfrage
- Für Admins: Module, die dort angezeigt werden sollen, haben Position `newsletter-text-above-captcha`.
- Gehe in die Module _Erweiterungen > Site Module_
- Suche nach Modulen in _Position_ `newsletter-text-above-captcha`. Es können auch mehrere sein.
- Öffne das betr. Modul.
- Im Reiter _Content_ das HTML anpassen.
- Soll der Text gar nicht mehr angezeigt werden, dann **deaktiviere** das Modul anstatt es zu löschen, bitte!
 
## Text(e) oberhalb Absenden/ANmelden-Button
- Für Admins: Module, die dort angezeigt werden sollen, haben Position `newsletter-text-above-submit`.
- Gehe in die Module _Erweiterungen > Site Module_
- Suche nach Modulen in _Position_ `newsletter-text-above-submit`. Es können auch mehrere sein.
- Öffne das betr. Modul.
- Im Reiter _Content_ das HTML anpassen.
- Soll der Text gar nicht mehr angezeigt werden, dann **deaktiviere** das Modul anstatt es zu löschen, bitte!

![image](https://github.com/GHSVS-de/tpl_koerperghsvs/assets/21013232/ba3e9b0e-3807-41c2-b000-b1f797e056f9)
