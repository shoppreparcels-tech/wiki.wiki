step 1 : generate domain.com.csr and domain.com.key file in server copy that .csr and .key file somewhere 
```` openssl req -nodes -newkey rsa:2048 -keyout shoppre.com.key -out shoppre.com.csr ````

##use this csr file in cloudflare

step 2: [cloudflare](https://dash.cloudflare.com/abcd32427dsahdkjsaaccountid/domain.com.com)  
(login cloudflare > SSL/TLS > origin server > Create certificate > selct option (*Use_my_private_key_and_CSR) > paste here domain.com.csr file  > clickcreate > here will get pem file save it in server domain.com.pem > click ok

step 3: got to bigrock login

buy ssl positive wildcard for *.domain.com [https://www.bigrock.in/](https://www.bigrock.in/comodo-ssl-certificate)

step 4: got to list orders : [list orders](https://manage.bigrock.in/servlet/ListAllOrdersServlet?formaction=listOrders)

click on domain.com >  ssl > issue certificate > paste csr file here > verification choose cname verfication > add cname to your cloudflare account > after 4-5 hours it will get activate > got domain.com.crt file

###Configuration in  server [refer here](http://nginx.org/en/docs/http/configuring_https_servers.html)

ssh to server where all ssl files saved (specially .crt and .key important)

cd /etc/nginx/conf.d/

````
server {

 server_name    staging-ses.domain.com;
 listen 443 ssl;
 ssl_certificate     /home/user/ssl/domain.com.crt;
 ssl_certificate_key  /home/user/ssl/domain.com.key;

 client_max_body_size 20M;

  location / {
    proxy_redirect off;
    proxy_set_header   X-Real-IP         $remote_addr;
    proxy_set_header   X-Forwarded-For   $proxy_add_x_forwarded_for;
    proxy_set_header   X-Forwarded-Proto $scheme;
    proxy_set_header   Host              $http_host;
    proxy_pass http://127.0.0.1:1587;
  }


````


############[REFER HERE Doc.google.com](https://docs.google.com/document/d/1_fZYjQ5yFgKybxpuVgrhEM_Qr947ZGsDaeSkiBczMw4/edit)############




