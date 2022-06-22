Das Backend ist durch Spring Security abgesichert. Dieses Framework wird von Spring zur Verfügung gestellt, um Zugriff auf bestimmte Funktionen von Anwendungen zu beschränken, und Stellt Funktionalitäten zur Nutzerauthentifizierung zur Verfügung. Jede Request, die im Backend eintrifft durchläuft zunächst die verschiedenen Stationen von Spring Security. Spring Security prüft anhand eines Auth-Headers, ob ein Nutzer authentifiziert ist. Ist dies der Fall, wird die Request zu den Controllern durchgestellt und entsprechend verarbeitet. Ist das nicht der Fall, wird der Nutzer zu `/login` weitergeleitet, und kann dort seinen Nutzernamen und Passwort eingeben.

# AtlasAuthFilter
Der AtlasAuthFilter wird aufgerufen, wenn ein POST Request auf `/login` eintrifft. Er erweitert die Klasse `UsernamePsswortAuthenticationFilter`, welche die Default Klasse von Spring Security für Authentifizierung mit Benutzername und Passwort ist. Implementiert wird die Methode `attepmtAuthentication`. Diese nimmt eine HTTP Request und eine HTTP Response entgegen und gibt eine `Authentication zurück`. Innerhalb dieser Funktion wird die JSON im Payload der Request zu einem Objekt der Klasse `AuthReq` geparst, die den angegebenen Benutzernamen, und das angegebene Passwort enthält. 
Diese Klasse gilt ausschließlich dazu, mit den Daten aus der JSON weiter arbeiten zu können. Aus Username und Passwort wird jetzt ein `UsernamePasswordAuthenticationToken` erzeugt, welches der `authenticate` Methode des LDAPAuthenticationManagers übergeben wird. Dieses Objet repräsentiert eine versuchte Authentication, die noch geprüft werden muss.

# LDAPAuthenticationManager
Der LDAPAuthenticationManager ist für die eigentliche Durchführung der Authentifizierung zuständig. Er implementiert das interface `AuthenticationManager`, welches die Methode `authenticate` implementiert haben möchte. Diese Methode nimmt eine `Authentication` entgegen (in unserem Fall das `UsernamePasswordAuthenticationToken`) und gibt eine Authentication wieder zurück (In unsrem Fall eine `AtlasAuthentication`). Diese Methode prüft Benutzernamen und Passwort, und setzt das Feld `authenticated` in der Authentication auf `true`, wenn alles passt. Im unserem Fall holt die Methode sich Benutzernamen und Passwort aus dem `UsernamePasswordAuthenticationToken` und versucht dann zunächst eine Authentifizierung mit dem THM LDAP. Wenn das nicht möglich ist, wird eine Authentifizierung mit unserer Datenbank probiert. Funktioniert beides nicht, wird eine `InvalidCredentialsException` geworfen. War die Authentifizierung erfolgreich, werden die `UserDetails` aus der Datenbank bzw. dem LDAP geholt und aktualisiert. Danach wird eine neue `AtlasAuthentication` mit dem entsprechenden Nutzer erstellt und `authenticated` auf true gesetzt.

## initLdap()
Die Methode initLdap() initialisiert eine Verbindung mit dem LDAP Server der THM. Zurückgegeben wird eine LdapTemplate die bereits mit der URL und dem root Verzeichnis des Servers ausgestattet ist. Mit dieser Template können sowohl Nutzer authentifiziert werden als auch Nutzerdaten aus dem LDAP zur Verwendung in der Datenbank abgerufen werden.

## findUserDn()
Die Anmeldung via LDAP ist nur mit dem vollständigen Distinguished-Name (DN) des Nutzers möglich. Der DN ist der vollständige Pfad vom Root-Verzeichnis des Servers zum Speicherort des Nutzers. Da die meisten Nutzer ihren DN nicht kennen und er nicht aus dem Nutzernamen ableitbar ist muss im LDAP nach dem Nutzer gesucht werden. findUserDn() verwendet dazu den Nutzernamen (uid) des Nutzers und sucht ausgehend von Root nach allen Objekten die der Klasse "gifb-person" zugeordnet sind und deren uid mit dem des Nutzers übereinstimmt. Zurückgegeben wird der vollständige DN des Nutzers

## getUserProperties()
Die Methode getUserProperties() sucht genau wie findUserDn() von Root ausgehend nach dem Nutzer, gibt jedoch nicht dessen DN zurück sondern alle Attribute die für den AtlasUser wichtig sind. Das sind der vollständige Name und die E-Mail.

# Atlas Authentication


# Spring Security
# AtlasAuthfilter
# SecurityConfig
# UserDetailsService
# AtlasUser