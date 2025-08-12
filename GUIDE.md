# Installer et activer Brotli sur Nginx

## 📌 Description
Ce projet montre comment compiler et installer le module **ngx_brotli** sur un serveur Nginx afin d'activer la compression Brotli.
Brotli permet de réduire la taille des réponses HTTP, améliorant la vitesse de chargement des pages.

## 🛠 Prérequis
- Un serveur Linux (Debian/Ubuntu)
- `gcc`, `make`, `cmake`, `git`
- Accès sudo
- Code source Nginx
- Code source ngx_brotli

## 📂 Structure
- `scripts/compile_brotli.sh` → compile Brotli et ses dépendances
- `scripts/compile_nginx_with_brotli.sh` → compile le module Brotli pour Nginx
- `scripts/test_brotli.sh` → teste la compression avec `curl`
- `nginx.conf.example` → exemple de configuration

## 🚀 Installation

### 1. Compiler Brotli
```bash
cd /path/to/ngx_brotli
git submodule update --init --recursive
cd deps/brotli
mkdir out && cd out
cmake ..
make
## 2. Compiler Nginx avec le module Brotli
cd /path/to/nginx-1.18.0
make clean
./configure --with-compat --add-dynamic-module=/path/to/ngx_brotli
make modules

## 3. Copier les modules compilés
sudo cp objs/ngx_http_brotli_*.so /usr/lib/nginx/modules/

## 4. Charger les modules dans nginx.conf
### On ouvre /etc/nginx/nginx.conf et tout en haut on met :
load_module modules/ngx_http_brotli_filter_module.so;
load_module modules/ngx_http_brotli_static_module.so;
## Étape 5 : Activer Brotli
### Dans le bloc http { ... } :
brotli on;
brotli_comp_level 6;
brotli_types text/plain text/css application/javascript application/json application/xml+rss;
## Étape 6 : Vérifier et redémarrer


