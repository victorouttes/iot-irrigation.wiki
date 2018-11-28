# Django em produção

1. criar servidor ubuntu no vps
2. criar usuario sudo não-root e seguir o resto do procedimento com ele
3. ajustar o timezone:
```
sudo locale-gen --no-purge --lang pt_BR
sudo dpkg-reconfigure tzdata
```
4. atualizar os pacotes:
```
sudo apt-get update 
sudo apt-get -y upgrade
```
5. instalar os pre-requisitos:
```
sudo apt-get install python3-pip nginx supervisor git git-core libpq-dev python-dev
```
Se quiser, pode instalar e fazer o restante via virtualenv.

6. instale o nginx:
```
sudo apt install nginx
```
Tente acessar seu site para ver se o nginx responde na porta 80!

7. exclua o site default do nginx:
```
sudo rm /etc/nginx/sites-enabled/default
```

8. crie a configuração para o site novo:
```
sudo vi /etc/nginx/sites-available/nome-site.com.br
```

9. adicione a configuração a seguir. Os arquivos estáticos do django ficarão dentro da pasta 'html' do nginx, que serve os arquivos pra fora.
```
server {
 listen 80;
 server_name nome-site.com.br;

 location / {
 proxy_pass http://localhost:8000; 
 #As proximas linhas passam o IP real para o gunicorn nao achar que sao acessos locais
 proxy_pass_header Server;
 proxy_set_header X-Forwarded-Host $server_name;
 proxy_set_header X-Real-IP $remote_addr;
 proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
 proxy_set_header Host $http_host;
 }

 location /static {
   alias /usr/share/nginx/html/staticfiles;
 }
```

10. criar o link simbólico para o sites-enabled:
```
sudo ln -s /etc/nginx/sites-available/nome-site.com.br /etc/nginx/sites-enabled/nome-site.com.br
```

11. fazer a clonagem do projeto git para a pasta home/usuario

12. alterar o arquivo settings.py do projeto django, observando:
```
DEBUG = False
ALLOWED_HOSTS = ['nome-site.com.br']
STATIC_ROOT = '/usr/share/nginx/html/staticfiles'  # para o django saber pra onde vai mandar os arquivos estaticos quando executar o comando collectstatic
```

13. dentro da pasta raiz do projeto, execute o comando a seguir para o django copiar todos os arquivos estaticos para o nginx:
```
python3 manage.py collectstatic
```
Se der problema de permissão para escrita na pasta do nginx, de permissão para a pasta /usr/share/nginx/html/!

14. instale o gunicorn, para ser o servidor do django (o nginx é o servidor dos arquivos estáticos!):
```
sudo apt install gunicorn3
```

15. para testar, entre na pasta raiz do projeto e execute:
```
gunicorn3 projeto.wsgi:application
```

Agora que o django está no ar na porta 8000 e o nginx está fazendo proxy da porta 80 para a 8000, bem como servindo os arquivos estáticos, teste seu site. Deverá estar funcionando perfeitamente.