# Week 2 Web App

A small static website used to practise deploying the same application with two web servers, Nginx and Apache, on one Ubuntu virtual machine, with every file tracked in Git.

## Files
- `index.html`, `about.html`, `404.html`, `style.css` - the website
- `nginx.conf` - Nginx virtual host for http://webapp.local (port 80)
- `apache.conf` - Apache virtual host for http://apacheapp.local:8080
- `.htaccess` - turns on mod_rewrite and redirects /home to / with a 301
- `.gitignore` - keeps logs, backups and Python cache out of the repo

## Deployment notes
1. Install Nginx and Apache with apt. Apache is moved to port 8080 in /etc/apache2/ports.conf so both servers can run at the same time without fighting over port 80.
2. Copy `nginx.conf` to /etc/nginx/sites-available/webapp, link it into sites-enabled, check it with `nginx -t` and reload.
3. Copy `apache.conf` to /etc/apache2/sites-available/apacheapp.conf, enable it with `a2ensite`, enable mod_rewrite with `a2enmod rewrite`, check with `apache2ctl configtest` and restart.
4. Add `127.0.0.1 webapp.local apacheapp.local` to /etc/hosts so the names resolve locally.
5. Test with `curl -I`: the homepage should return 200, a missing page 404, and /home on Apache a 301 to /.

## Workflow
Work happens on the `develop` branch and is merged into `main` once tested.
