FROM httpd:2.4

# 1) cgid-module aan (CGI), maar GEEN tweede ScriptAlias toevoegen
RUN sed -ri 's|#(LoadModule cgid_module modules/mod_cgid.so)|\1|' /usr/local/apache2/conf/httpd.conf \
 # 2) Sta CGI-uitvoering toe in de bestaande cgi-bin directory
 && printf '\n<Directory "/usr/local/apache2/cgi-bin">\n  Options +ExecCGI\n  Require all granted\n</Directory>\n' >> /usr/local/apache2/conf/httpd.conf \
 # 3) ServerName om de waarschuwing te onderdrukken
 && echo 'ServerName localhost' >> /usr/local/apache2/conf/httpd.conf

# Statische site en CGI-scripts
COPY ./www/ /usr/local/apache2/htdocs/
COPY ./cgi-bin/ /usr/local/apache2/cgi-bin/

# Zorg dat CGI’s uitvoerbaar zijn
RUN chmod +x /usr/local/apache2/cgi-bin/*.cgi || true

