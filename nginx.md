/etc/nginx/sites-availableに「planets_production」というファイルを以下の様に作成

```nginx
upstream planets_production {
  server unix:/var/rails/planets_production/current/tmp/sockets/unicorn.sock fail_timeout=0;
}

server {
  listen 80;

  server_name planets-nine.com
  keepalive_timeout 5;

  root /var/rails/planets_production/current/public;

  access_log /var/log/nginx/planets_production_access.log;
  error_log /var/log/nginx/planets_production_error.log;

  client_max_body_size 100m;

  location / {
    #if (-f /var/rails/planets_production/shared/system/maintenance.html)
    #  return 503;
    #}

    auth_basic  "Welcome Planets Nine";
    auth_basic_user_file "/var/rails/planets_production/.htpasswd";

    proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    proxy_set_header Host $http_host;
    proxy_redirect off;
    if (!-f $request_filename) {
      proxy_pass http://planets_production;
    }
  }

  location ^~ /images/ {
    allow all;
  }

  location ^~ /assets/ {
    allow all;
    gzip_http_version 1.0;
    gzip_static on;
    expires     365d;
    add_header  Last-Modified "";
    add_header  Cache-Control public;
  }

  error_page 500 502 504 /500.html;
  location = /500.html {
    root /var/rails/planets_production/current/public;
  }

  error_page 503 @maintenance;
  location @maintenance {
    rewrite ^(.*)$ /system/maintenance.html break;
  }
}
```

シンボリックリンクを作成
```
$ sudo ln -s /etc/nginx/sites-available/planets_production /etc/nginx/sites-enabled/
```
ネームサーバーの設定
```
http://tweeeety.hateblo.jp/entry/20140222/1393059332
```