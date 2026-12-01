# IAW-2.2 · Instal·la dos CMS i un desplegament Docker
**0376 IAW · RA2 · 3 hores**

## Què aconseguiràs?

Instal·laràs dos gestors de continguts diferents sobre l'entorn LAMP que ja tens operatiu de l'activitat A01: **WordPress** i **Joomla**. Els dos els publicaràs al navegador del teu ordinador, cada un amb la seva base de dades, el seu usuari i el seu lloc, i comprovaràs que funcionen de debò (portada, administració i taules creades).

Després faràs el mateix CMS principal **amb Docker**: imatges oficials, contenidors, xarxa i volums, publicat al port 8080. Així veuràs que hi ha dues maneres de tenir el mateix producte en marxa i que no s'assemblen gens pel que fa a on viuen els fitxers i les dades.

Acabaràs comparant les dues peces: els dos CMS entre ells i les dues vies de desplegament. Aquesta comparativa és la base de la resta de l'activitat A02.

## Abans de començar

Necessites una **VM Debian neta** amb l'A01 complet: Apache, PHP i MariaDB operatius i el mòdul `rewrite` carregat. **No** hi ha d'haver cap CMS instal·lat, cap lloc de pràctiques anteriors, cap entrada pròpia a `/etc/hosts` ni Docker. Si reutilitzes una VM vella, neteja-la o torna a importar una còpia nova. La VM ha de tenir **sortida a internet** (la necessiten `apt`, `wget` i Docker Hub): comprova-ho amb `ping -c1 deb.debian.org`. Si et falta alguna eina, instal·la-la amb `sudo apt install -y wget unzip`.

1. Al terminal del teu **ordinador**, connecta't així:
```bash
ssh alumne@127.0.0.1 -p 8022
```
> [!IMPORTANT]
> `alumne` és el nom d'usuari de l'exemple. Si el teu usuari de Debian té un altre nom, substitueix-lo. `sudo` et pot demanar la contrasenya: no l'escriguis mai al lliurament.

2. Totes les comandes de l'enunciat s'executen **dins de Debian**, excepte les que porten l'etiqueta «ordinador».
3. Els ports web els has d'obrir a la **configuració de xarxa de la VirtualBox**, amb la màquina **aturada**. Taula de reenviaments:

| Servei | Des del teu ordinador | Destinació dins de Debian | Estat |
|---|---|---|---|
| SSH | 127.0.0.1:8022 | 22 | **Ja existeix** (no el toquis) |
| WordPress tradicional | http://127.0.0.1:80 | 80 | **El crees en aquesta activitat** |
| Joomla tradicional | http://127.0.0.1:8081 | 8081 | **El crees en aquesta activitat** |
| WordPress amb Docker | http://127.0.0.1:8080 | 8080 | **El crees en aquesta activitat** |

> [!IMPORTANT]
> A la VirtualBox: *Configuració → Xarxa → Adaptador 1 → Avançat → Reenviament de ports*. Afegeix tres regles (si alguna ja existeix, no la dupliquis; de partida només hi ha la de l'SSH, el 8022). Omple cada regla així:
>
> | Camp | Valor |
> |---|---|
> | Nom | `WordPress80` / `Joomla8081` / `WordPress8080` |
> | Protocol | TCP |
> | Adreça IP amfitrió | `127.0.0.1` |
> | Port amfitrió | 80 / 8081 / 8080 |
> | Adreça IP convidada | **en blanc** |
> | Port convidat | 80 / 8081 / 8080 |
>
> L'error habitual és posar `127.0.0.1` a *Adreça IP convidada*: la regla es crea però no funciona mai (la VM té una altra adreça dins de la xarxa NAT). Si a l'adaptador diu **«Xarxa NAT»** en lloc de «NAT», la pestanya de reenviament està desactivada: les regles es posen a *Preferències → Xarxa*. Si una regla ja existeix però no funciona, esborra-la i torna-la a crear. Desa, **arrenca la VM** i comprova que l'SSH continua entrant. La base de dades **no** es reenvia: es gestiona sempre des de dins de Debian. Si algun d'aquests ports ja està ocupat a l'ordinador per un altre programa i la regla no es pot crear, avisa el professorat: no canvisis ports pel teu compte.

> [!TIP]
> Abans de començar, fes una **instantània** de la VM. Si una instal·lació es trenca, tornes enrere en un minut en lloc de refer-ho tot.

## Com has de treballar i lliurar

Desa una còpia d'**aquest mateix document** com `IAW-2.2_COGNOMS_NOM.md`. Completa únicament on s'especifica i lliura **només aquest fitxer**. Enganxa fragments curts de comandes i de sortides, no captures ni pàgines senceres. Els fitxers de configuració, els llocs i els contenidors es queden a Debian: al document només hi va el que es demana.

No lliuris contrasenyes, claus ni hashes: substitueix-los per `[OCULT]`.

**Nom i cognoms:** …

## 1. Prepara l'entorn: LAMP, bases de dades i Docker · E1

### Què has de saber abans de començar

Cada CMS necessita **la seva pròpia base de dades** i **el seu propi usuari de base de dades**. No es comparteixen: si un lloc es trenca o es restaura, no ha de tocar l'altre. L'usuari només rep permisos sobre la seva base de dades (principi de mínim privilegi).

**Docker** empaqueta una aplicació amb tot el que necessita dins d'una **imatge**. Quan la imatge s'executa, es converteix en un **contenidor**, un procés aïllat que comparteix el nucli de Debian. Les peces que faràs servir:

| Concepte | Què és |
|---|---|
| Imatge | Plantilla de només lectura, descarregada d'un registre (les oficials viuen a Docker Hub) |
| Contenidor | Una execució concreta d'una imatge |
| Volum | Emmagatzematge que **sobreviu** si el contenidor s'esborra |
| Xarxa | Xarxa virtual on els contenidors es veuen pel nom del servei |
| Publicació de port | `8080:80` vol dir «el port 8080 del host va al 80 del contenidor» |

Per executar `docker` sense `sudo`, l'usuari ha de pertànyer al grup `docker`. El canvi de grup no s'aplica a la sessió oberta: t'has de desconnectar i tornar a entrar.

### Què has de fer

1. Comprova que l'A01 continua operatiu. A Debian 13 les eines d'Apache són a `/usr/sbin`, que no és al `PATH` de l'usuari: per això les comandes van amb `sudo`, que sí que el troba.

```bash
sudo apache2 -v
```

```bash
php --version
php -m
```

> [!NOTE]
> `php -m` mostra el PHP de **línia d'ordres**; el que serveix les pàgines és el mòdul d'Apache. Si les dues llistes difereixen, mana la d'Apache: comprova `ls /etc/php/*/apache2/conf.d/` o obre una pàgina `<?php phpinfo();` temporal a `/var/www/html`.

```bash
sudo systemctl is-active apache2 mariadb
mariadb --version
```

```bash
sudo apache2ctl -M | grep rewrite
```

> [!IMPORTANT]
> Si `mariadb` no existeix («ordre no trobada») o `grep rewrite` no torna res, l'A01 no està complet: `sudo apt install -y mariadb-server mariadb-client` + `sudo systemctl enable --now mariadb`, i `sudo a2enmod rewrite && sudo systemctl reload apache2`. Si no vols resoldre-ho tu, avisa el professorat abans de continuar.

2. Crea **dues bases de dades i dos usuaris**, un per a cada CMS. Entra al client de MariaDB i executa l'SQL. Substitueix cada `<CONTRASENYA_…>` per una contrasenya teva (tria-la tu) i **no l'escriguis al document**: al lliurament, allà on hi hagi la contrasenya, escriu `[OCULT]`.

```bash
sudo mariadb
```

```sql
CREATE DATABASE wp_iaw CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
CREATE USER 'wp_iaw'@'localhost' IDENTIFIED BY '<CONTRASENYA_WP>';
GRANT ALL PRIVILEGES ON wp_iaw.* TO 'wp_iaw'@'localhost';

CREATE DATABASE joomla_iaw CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
CREATE USER 'joom_iaw'@'localhost' IDENTIFIED BY '<CONTRASENYA_JOOM>';
GRANT ALL PRIVILEGES ON joomla_iaw.* TO 'joom_iaw'@'localhost';

FLUSH PRIVILEGES;
```

3. Comprova que els permisos han quedat bé, sense sortir del client:

```sql
SHOW GRANTS FOR 'wp_iaw'@'localhost';
SHOW GRANTS FOR 'joom_iaw'@'localhost';
```

> [!IMPORTANT]
> MariaDB pot incloure a la sortida `IDENTIFIED BY PASSWORD '…'` amb el **hash** de la contrasenya. Al lliurament, substitueix **només** el valor entre cometes per `[OCULT]`; la resta de la línia es pot deixar tal com surt.

Surt del client amb `exit` (o `Ctrl+D`): el prompt ha de tornar a ser el del teu usuari (`alumne@…:~$`). Les comandes següents són de shell, no SQL.

4. Instal·la Docker i dona accés al teu usuari:

```bash
sudo apt update
sudo apt install -y docker.io
sudo systemctl enable --now docker
sudo usermod -aG docker $USER
```

5. **Tanca la sessió SSH i torna a entrar** perquè el grup nou s'apliqui. L'`exit` es dona **dins de Debian** (sessió SSH oberta); quan acabis, has de tornar al prompt del teu ordinador. Després, **des de l'ordinador**, torna a connectar-te i comprova que Docker funciona sense `sudo` i que tens espai per a les imatges:

```bash
exit
```

```bash
ssh <EL_TEU_USUARI>@127.0.0.1 -p 8022
docker --version
docker ps
docker compose version || docker-compose --version
df -h /
```

> [!IMPORTANT]
> `ssh <EL_TEU_USUARI>@127.0.0.1 -p 8022` és la mateixa comanda de l'inici, amb el teu usuari en lloc de l'exemple. Aquesta comanda es dona **des de l'ordinador**, no dins de Debian.

6. Només si la comprovació del pas 5 ha fallat, instal·la `compose`. `docker.io` **no** inclou `compose`: instal·la el paquet Debian `docker-compose` **del repositori que ja tens configurat**, no afegeixis cap repositori nou.

```bash
sudo apt install -y docker-compose
docker-compose --version
```

Anota a la taula quina forma tens i si has hagut d'instal·lar el paquet. A l'E3 faràs servir sempre la mateixa forma.

### Escriu la teva resposta aquí

**Comprovació de l'A01** (una fila per comprovació):

| Comprovació | Comanda | Resultat obtingut | Correcte? |
|---|---|---|---|
| Versió d'Apache | `sudo apache2 -v` | … | … |
| Versió de PHP i extensions carregades | `php --version` · `php -m` | … | … |
| Serveis actius i versió de MariaDB | `sudo systemctl is-active apache2 mariadb` · `mariadb --version` | … | … |
| Mòdul de reescriptura | `sudo apache2ctl -M \| grep rewrite` | … | … |

**Bases de dades i usuaris creats:**

| CMS | Base de dades | Usuari | Permisos comprovats amb `SHOW GRANTS` |
|---|---|---|---|
| WordPress | … | … | … |
| Joomla | … | … | … |

```text
Sortida de SHOW GRANTS (fragment; si surt `IDENTIFIED BY PASSWORD '…'`, el valor entre cometes va a [OCULT]):

```

**Docker:**

| Comprovació | Comanda | Resultat obtingut |
|---|---|---|
| Versió de Docker | `docker --version` | … |
| `docker ps` funciona sense `sudo`? | `docker ps` | … |
| Forma de `compose` disponible | `docker compose version` / `docker-compose --version` | … |
| Instal·lació de `compose` (si ha calgut) | `sudo apt install -y docker-compose` | … |
| Espai lliure al disc | `df -h /` | … |

## 2. Instal·la dos CMS pel navegador · E2

### Què has de saber abans de començar

Un **instal·lador web** és una aplicació PHP que obre el navegador, et demana els paràmetres (base de dades, administrador, títol del lloc) i, en acabar, **escriu el fitxer de configuració** i **crea les taules** a la base de dades. És el que faràs servir aquí per als dos CMS.

Cada lloc necessita:
- Una **carpeta** amb els fitxers, que és el `DocumentRoot` del lloc.
- Permisos correctes: el procés d'Apache (`www-data`) ha de poder escriure-hi.
- Una **manera de publicar-lo**: el lloc per defecte d'Apache (port 80) o un **vhost** en un port propi (8081).

Pàgines oficials que has de consultar (no blogs ni resums):

| CMS | Informació | Enllaç |
|---|---|---|
| WordPress | Què és | https://wordpress.org/about/ |
| WordPress | Requisits | https://wordpress.org/about/requirements/ |
| WordPress | Descàrrega | https://wordpress.org/download/ |
| WordPress | Llicència | https://wordpress.org/about/license/ |
| Joomla | Què és | https://www.joomla.org/about-joomla.html |
| Joomla | Requisits tècnics | https://downloads.joomla.org/technical-requirements |
| Joomla | Descàrrega | https://downloads.joomla.org/ |
| Joomla | Llicència (GPL v2 o posterior) | https://www.gnu.org/licenses/old-licenses/gpl-2.0.html |

WordPress té una adreça de descàrrega estable (`latest.tar.gz`). Joomla no: el nom del paquet porta la versió. Obre la pàgina de descàrregues, copia **l'enllaç sencer** del paquet `.zip` de la versió estable (inclou la versió i sovint un `?format=zip` final) i enganxa'l **entre cometes** a la comanda `wget`.

> [!TIP]
> Si l'instal·lador o la pàgina de salut del CMS et diu que falta una **extensió de PHP**, instal·la només aquella (per exemple `sudo apt install php-xml`) i anota-ho a la taula de resposta. La imatge de Docker de l'E3 ja les porta totes.
>
> Instal·lar una extensió pot actualitzar el paquet de PHP i deixar mòduls de dues versions: aleshores Apache respon **500** amb `PHP Startup: Unable to load dynamic library`. Amb `systemctl reload` no n'hi ha prou: fes `sudo systemctl restart apache2` i comprova les extensions carregades amb `php -m` (recorda: `php -m` mostra el PHP de línia d'ordres; si el lloc continua en 500, revisa el costat d'Apache amb `ls /etc/php/*/apache2/conf.d/` o amb una pàgina `<?php phpinfo();` temporal a `/var/www/html`).

### Què has de fer

**WordPress, al port 80**

1. Descarrega i descomprimeix el paquet oficial dins de Debian:

```bash
cd /tmp
wget https://wordpress.org/latest.tar.gz
tar xzf latest.tar.gz
```

2. Buida la pàgina per defecte d'Apache i copia-hi el WordPress. Aquesta carpeta serà el `DocumentRoot` del lloc:

```bash
sudo rm -f /var/www/html/index.html
sudo cp -r /tmp/wordpress/. /var/www/html/
sudo chown -R www-data:www-data /var/www/html
```

3. Des de l'**ordinador**, obre http://127.0.0.1:80 i completa l'instal·lador amb els paràmetres de la taula de resposta: base de dades `wp_iaw`, usuari `wp_iaw`, la contrasenya que has triat, títol del lloc i un usuari administrador.

> [!IMPORTANT]
> Si al port 80 no veus el WordPress sinó una altra pàgina, comprova quin lloc respon al port amb `sudo apache2ctl -S`: pot haver-hi un altre vhost activat al 80. Desactiva'l (`sudo a2dissite <lloc>`) i deixa actiu el del `DocumentRoot /var/www/html` (`sudo a2ensite 000-default`). Després, `sudo apache2ctl configtest && sudo systemctl reload apache2` i torna a carregar la pàgina: sense recarregar, no veuràs cap canvi.

4. El WordPress necessita `.htaccess` per als enllaços permanents. Obre el vhost del port 80 amb:

```bash
sudo nano /etc/apache2/sites-available/000-default.conf
```

Dins del `<VirtualHost *:80>` ha d'haver-hi aquest bloc `<Directory>`:

```apache
<Directory /var/www/html>
    Options FollowSymLinks
    AllowOverride All
    Require all granted
</Directory>
```

> [!IMPORTANT]
> A Debian 13, de partida **no n'hi ha cap** (o n'hi ha un de comentat amb camí `/var/www/`): si no hi és, afegeix-lo tal com surt; si n'hi ha un de comentat, descomenta'l i canvia'n el camí per `/var/www/html`. El `AllowOverride None` que et trobaràs és a `/etc/apache2/apache2.conf`, dins de `<Directory /var/www/>`: **no cal tocar-lo**, el bloc del vhost el substitueix per a aquest lloc.

> [!IMPORTANT]
> Canvia **només** el vhost del 80. No toquis el del 8081 (Joomla) ni cap altre lloc activat.

Comprova la sintaxi:

```bash
sudo apache2ctl configtest
```

Ha de dir `Syntax OK` (l'avís `AH00558 … ServerName` és normal en una Debian sense `ServerName`: **no és un error, ignora'l**). Llavors sí, recarrega:

```bash
sudo systemctl reload apache2
```

Si el `configtest` **no** diu `Syntax OK`, **no recarreguis**: revisa el fitxer.

Després, des de l'administració del WordPress, ves a *Configuració → Enllaços permanents*, tria «Nom de l'entrada» i desa. Obre una entrada o una pàgina: la URL ha de carregar sense error 404.

**Joomla, al port 8081**

5. Descarrega el paquet amb **l'enllaç sencer** que has copiat de la web oficial, entre cometes, i prepara la carpeta:

```bash
cd /tmp
wget "<ENLLAÇ_DEL_PAQUET_JOOMLA>"
ls -l /tmp/Joomla_*
sudo apt install -y unzip
sudo mkdir -p /var/www/joomla
sudo unzip -q /tmp/Joomla_*.zip -d /var/www/joomla
sudo chown -R www-data:www-data /var/www/joomla
```

> [!TIP]
> `wget` desa el fitxer amb el nom de l'últim tros de l'enllaç, **sense** el `?format=zip` ni la ruta: per això la comanda `unzip` usa el comodí `/tmp/Joomla_*.zip` i no has de teclejar el nom. Comprova el nom exacte amb `ls -l /tmp/Joomla_*` abans de continuar.

6. Fes que Apache escolti també el port 8081. Obre el fitxer amb `sudo nano /etc/apache2/ports.conf` i afegeix-hi la línia `Listen 8081` **just després de `Listen 80`, fora de qualsevol bloc `<IfModule>`**:

```apache
Listen 8081
```

7. Crea el vhost. Desa'l amb `sudo nano /etc/apache2/sites-available/joomla.conf`:

```apache
<VirtualHost *:8081>
    DocumentRoot /var/www/joomla
    <Directory /var/www/joomla>
        Options FollowSymLinks
        AllowOverride All
        Require all granted
    </Directory>
    ErrorLog ${APACHE_LOG_DIR}/joomla-error.log
    CustomLog ${APACHE_LOG_DIR}/joomla-access.log combined
</VirtualHost>
```

8. Activa'l i comprova la sintaxi abans de recarregar:

```bash
sudo a2ensite joomla
sudo apache2ctl configtest
```

> [!IMPORTANT]
> Ha de sortir `Syntax OK`; l'avís `AH00558 … ServerName` és normal i **no** és un error: ignora'l. Si `configtest` **no** diu `Syntax OK`, **no recarreguis**: revisa el fitxer. Un error de sintaxi fa que el `reload`/`restart` avorti i Apache continue amb la configuració anterior: el lloc antic seguirà responent, però els canvis **no** s'aplicaran. Si abans has aturat Apache, aleshores sí que no arrencarà.

```bash
sudo systemctl reload apache2
```

9. Des de l'**ordinador**, obre http://127.0.0.1:8081 i completa l'instal·lador de Joomla: nom del lloc, compte d'administrador, base de dades `joomla_iaw`, usuari `joom_iaw` i prefix de taules `jos_`. En acabar, l'instal·lador et demanarà d'eliminar la carpeta `installation`: prova el botó de la interfície i, si falla (error de token o 403) i la carpeta hi continua, esborra-la a mà:

```bash
sudo rm -rf /var/www/joomla/installation
```

Torna a obrir http://127.0.0.1:8081: ha de mostrar la portada del lloc i no l'instal·lador.

Les administracions són: WordPress → `http://127.0.0.1/wp-admin/`; Joomla → `http://127.0.0.1:8081/administrator/`. Ves-hi des de l'ordinador i entra-hi amb l'usuari administrador que has creat: és la prova «Puc entrar a l'administració» de la taula de resposta.

**Verificació dels dos llocs**

10. Comprova que cada instal·lació ha creat les seves taules a la base de dades que li toca:

```bash
sudo mariadb -e "SELECT table_schema, COUNT(*) AS taules FROM information_schema.tables WHERE table_schema IN ('wp_iaw','joomla_iaw') GROUP BY table_schema;"
```

> [!IMPORTANT]
> La consulta només llista les bases que **tenen** taules. Si una de les dues no surt a la sortida, vol dir que en té 0: la instal·lació d'aquell CMS ha fallat.

11. Revisa els registres d'errors per si alguna cosa ha quedat a mitges, i fes les proves de funcionament des de l'ordinador:

```bash
sudo tail -n 20 /var/log/apache2/error.log
sudo tail -n 20 /var/log/apache2/joomla-error.log
```

> [!IMPORTANT]
> Els errors del Joomla **no** van a l'`error.log` general: el seu vhost els desa a `joomla-error.log`. Si només mires el primer, pots pensar que no hi ha errors quan el Joomla està en 500.

### Escriu la teva resposta aquí

**Paràmetres de cada instal·lació:**

| Camp | WordPress | Joomla |
|---|---|---|
| URL des de l'ordinador | … | … |
| Carpeta del lloc (DocumentRoot) | … | … |
| Base de dades / usuari | … | … |
| Títol o nom del lloc | … | … |
| Usuari administrador | … | … |
| Extensió de PHP que has hagut d'instal·lar (o «cap») | … | … |
| Nombre de taules creades | … | … |

```text
Sortida del recompte de taules:

```

**Proves de funcionament** (marca el resultat de cada prova):

| Prova | WordPress | Joomla |
|---|---|---|
| La portada carrega des de l'ordinador | … | … |
| Puc entrar a l'administració (`/wp-admin/` / `/administrator/`) | … | … |
| La pàgina no mostra errors de connexió a la base de dades | … | … |
| Els enllaços permanents de WordPress carreguen (URL amigable, sense 404) | … | — (no aplica) |

Sortida de `sudo apache2ctl -S` (s'hi ha de veure el port 80 servit per `000-default.conf` i el 8081 per `joomla.conf`; el `DocumentRoot` de cada lloc el tens a la taula de dalt i al fitxer del vhost):

```text

```

```text
Fragment dels registres d'errors (Apache i Joomla; últimes línies, sense avisos irrellevants):

```

**Si alguna cosa no ha funcionat, què has fet per resoldre-ho?** …

## 3. Desplega WordPress amb Docker · E3

### Què has de saber abans de començar

Amb Docker no instal·les el CMS dins de Debian: **descarregues una imatge** que ja porta Apache, PHP i les extensions, i la poses en marxa. Necessites com a mínim dos contenidors:

- **Bases de dades** (`mariadb`): la imatge crea la base de dades i l'usuari a partir de variables d'entorn la primera vegada que arrenca.
- **Aplicació** (`wordpress`): la imatge oficial porta el codi del CMS i es connecta a l'altre contenidor **pel nom del servei**, no per `localhost`.

Tres decisions que has d'entendre:

| Decisió | Per què |
|---|---|
| Publicar al **8080** i no al 80 | El port 80 ja el té l'Apache de Debian amb el WordPress tradicional |
| **No** publicar el port de MariaDB | La base de dades només ha de ser accessible des dels contenidors; exposar-la a l'ordinador no aporta res i afegeix risc |
| Fer servir **volums** | Si el contenidor es recrea, els fitxers i les dades han de continuar existint |

`docker compose` descriu tots els contenidors en un sol fitxer i els arrenca junts, amb la seva xarxa i els seus volums.

### Què has de fer

1. Crea una carpeta de treball **fora** de `/var/www` i el fitxer de composició:

```bash
mkdir -p ~/iaw-docker
cd ~/iaw-docker
nano compose.yaml
```

2. Enganxa-hi aquest contingut. Substitueix els marcadors per contrasenyes teves: `<CONTRASENYA_WP_DOCKER>` ha de ser **la mateixa** a les dues bandes (`MARIADB_PASSWORD` i `WORDPRESS_DB_PASSWORD`) i `<CONTRASENYA_ROOT>` ha de ser **una altra** (root de MariaDB). Cap contrasenya va al lliurament: allà escriuràs `[OCULT]`.

```yaml
services:
  wp-db:
    image: mariadb:latest
    restart: unless-stopped
    environment:
      MARIADB_DATABASE: wp_docker
      MARIADB_USER: wp_docker
      MARIADB_PASSWORD: "<CONTRASENYA_WP_DOCKER>"
      MARIADB_ROOT_PASSWORD: "<CONTRASENYA_ROOT>"
    volumes:
      - db_data:/var/lib/mysql

  wp:
    image: wordpress:latest
    restart: unless-stopped
    depends_on:
      - wp-db
    ports:
      - "8080:80"
    environment:
      WORDPRESS_DB_HOST: wp-db:3306
      WORDPRESS_DB_NAME: wp_docker
      WORDPRESS_DB_USER: wp_docker
      WORDPRESS_DB_PASSWORD: "<CONTRASENYA_WP_DOCKER>"
    volumes:
      - wp_data:/var/www/html

volumes:
  db_data:
  wp_data:
```

3. Arrenca els contenidors i comprova l'estat:

```bash
docker compose up -d
docker compose ps
```

> [!IMPORTANT]
> Si la teva comprovació de l'E1 ha detectat `docker-compose` en lloc de `docker compose`, fes servir aquesta forma a totes les comandes d'aquest apartat. No barregis les dues. A més, **el canvi de nom del fitxer només cal si la teva versió és la 1.x** (ho pots veure amb `docker-compose --version`): en aquest cas, `mv compose.yaml docker-compose.yml`, perquè la sèrie 1.x no llegeix `compose.yaml`.

4. Des de l'**ordinador**, obre http://127.0.0.1:8080 i completa l'instal·lador. Com que el `compose.yaml` ja porta les variables `WORDPRESS_DB_*`, la imatge ha escrit el `wp-config.php` i l'instal·lador **no et demanarà les dades de la base de dades**: només títol del lloc, usuari i contrasenya de l'administrador. Comprova-ho amb:

```bash
docker compose exec wp printenv WORDPRESS_DB_HOST
```

Ha de sortir `wp-db`. A la taula de resposta, explica en una línia per què l'amfitrió és `wp-db` i no `localhost`.

5. Comprova que les dades són **dins dels volums**, que la xarxa és la de compose i que el port de la base de dades **no** queda publicat:

```bash
docker volume ls
docker network ls
docker compose exec wp-db ls /var/lib/mysql | head -n 5
docker compose port wp-db 3306
docker compose logs --tail=20 wp
```

El `ls` de dins del contenidor ha de mostrar fitxers de dades (per exemple `ibdata1` i una carpeta `wp_docker`): si hi són, viuen al volum. `docker compose port wp-db 3306` ha de respondre que **no** està publicat (si no imprimeix cap línia, o diu que no hi ha cap port públic, és correcte).

6. Comprova que el WordPress de Docker i el tradicional **conviuen** sense treure's el port: torna a obrir http://127.0.0.1:80 i http://127.0.0.1:8081.

7. (Prova de volums) Atura i esborra **només** el contenidor `wp` i torna'l a crear; després comprova que el lloc continua instal·lat:

```bash
docker compose stop wp
docker compose rm -f wp
docker compose up -d wp
```

En obrir altre cop http://127.0.0.1:8080 ha de sortir la portada del lloc, **no** l'instal·lador. És aquesta observació la que has d'usar a la darrera pregunta de resposta.

### Escriu la teva resposta aquí

| Element | Què has fet servir |
|---|---|
| Imatge del CMS (nom i etiqueta) | … |
| Imatge de la base de dades (nom i etiqueta) | … |
| Nom dels contenidors | … |
| Port publicat (host:contenidor) | … |
| Volums creats | … |
| Xarxa creada per compose | … |
| Nom del servei de base de dades dins de la xarxa | … |
| Per què l'amfitrió de la BD és `wp-db` i no `localhost` (una línia) | … |
| Contrasenyes | `[OCULT]` |

```text
Sortida de docker compose ps i de docker compose logs (fragments):

```

**Proves de funcionament:**

| Prova | Resultat |
|---|---|
| El lloc del 8080 carrega i mostra la portada | … |
| Puc entrar a l'administració del 8080 (`/wp-admin/`) | … |
| Les dades són en un volum (`ls /var/lib/mysql` dins del contenidor) | … |
| El port 3306 de la base de dades **no** està publicat (`docker compose port`; sortida buida = no publicat) | … |
| El lloc tradicional del 80 i el del 8081 continuen respondent | … |

```text
Què passaria amb la base de dades del Docker si aturessis i esborressis només el contenidor wp? Explica-ho en dues línies amb el que has observat als volums:

```

## 4. Compara els CMS i les dues vies de desplegament · E4

### Què has de saber abans de començar

Comparar vol dir aplicar **els mateixos criteris** a totes les opcions i deixar clar en què es diferencien. Aquí tens dues comparacions diferents:

- **Els dos CMS:** WordPress i Joomla són tots dos programari lliure i tots dos serveixen per publicar contingut, però tenen públics i filosofies diferents.
- **Les dues vies:** la instal·lació tradicional i la de Docker fan servir el mateix producte, però canvien completament **on viuen els fitxers i les dades**, com s'atura i es reinicia el servei i com es fa una còpia.

Sobre les còpies i les actualitzacions, tingues present el que has vist:
- **Tradicional:** els fitxers són a `/var/www/...` i les dades a MariaDB. Una còpia és un `tar` de la carpeta més un `mysqldump` de la base de dades.
- **Docker:** els fitxers i les dades són als **volums**; una còpia surt del contenidor (dump des de dins) o dels volums. Esborrar un contenidor no esborra res si el volum no es toca.

### Què has de fer

1. Compara els dos CMS amb criteris fixos. Cada cel·la, una valoració breu i comparable.
2. Compara les dues vies de desplegament amb les qüestions que et planteja la taula.
3. Tanca amb una recomanació pròpia: per a la resta de l'activitat A02, quina via fóra la més còmoda i per què.

### Escriu la teva resposta aquí

**Els dos CMS:**

| Criteri | WordPress | Joomla |
|---|---|---|
| Ús principal (per a quin tipus de lloc) | … | … |
| Llicència | … | … |
| Facilitat d'ús per a qui comença | … | … |
| Estructura del contingut (entrades i categories / articles i menús) | … | … |
| Ecosistema d'extensions i plantilles | … | … |
| Comunitat i suport | … | … |
| Versió que has instal·lat | … | … |

**Les dues vies:**

| Qüestió | Instal·lació tradicional | Desplegament amb Docker |
|---|---|---|
| Com s'atura i es reinicia el servei | … | … |
| On viuen els fitxers del CMS | … | … |
| On viuen les dades de la base de dades | … | … |
| Com es fa una còpia de seguretat | … | … |
| Com s'actualitza el CMS | … | … |
| Ports publicats a l'ordinador | … | … |
| Què cal per reinstal·lar-ho tot des de zero | … | … |
| Dependència de la configuració de Debian | … | … |

**Recomanació per a la resta de l'activitat (dues o tres línies):** …

## Com es puntua aquesta pràctica

Cadascun dels quatre apartats val **0, 1 o 2 punts**. Total: **8 punts**. 