CHRIS CLASS – ADMIN UPDATE

Inhalt: index.html mit erweiterter Registrierung, Freigabeprüfung und Admin-Bereich.

INSTALLATION
1. Öffne dein bestehendes GitHub-Repository ChrisClass.
2. Ersetze dort die vorhandene index.html durch diese index.html.
3. Lasse config.js, icon.svg, manifest.webmanifest und sw.js unverändert.
4. Committe die Änderung und warte, bis GitHub Pages aktualisiert ist.
5. Melde dich mit deinem bereits als globaler Admin eingetragenen Account an.
6. Im Menü sollte „Admin“ erscheinen. Dort kannst du Registrierungen freigeben, ablehnen, sperren und entsperren.

SUPABASE
Das Update erwartet die bereits eingerichteten Tabellen/Funktionen aus upgrade-v2.sql:
- cc_account_profiles mit display_name, school_name, grade, class_name, approval_status
- cc_is_global_admin()
- cc_admin_users()
- cc_admin_set_user_status(p_user_id, p_status)

Das SQL nicht erneut ausführen, wenn die Migration bereits erfolgreich ausgeführt wurde.

HINWEIS
Die JavaScript-Syntax wurde lokal geprüft. Ein Live-Test gegen dein Supabase-Projekt war hier nicht möglich. Wenn die RPC-Namen oder Rückgabefelder in deinem SQL abweichen, zeigt der Admin-Bereich eine Fehlermeldung; dann gleichen wir die Oberfläche mit deinem tatsächlichen SQL ab.
