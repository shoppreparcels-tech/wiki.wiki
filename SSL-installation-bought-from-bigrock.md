step 1 : generate domain.com.csr and domain.com.key file in server copy that .csr and .key file somewhere 
```` openssl req -nodes -newkey rsa:2048 -keyout shoppre.com.key -out shoppre.com.csr ````

##use this csr file in cloudflare

step 2: [cloudflare](https://dash.cloudflare.com/abcd32427dsahdkjsaaccountid/domain.com.com)  
(login cloudflare > SSL/TLS > origin server > Create certificate > selct option (*Use_my_private_key_and_CSR) > paste here domain.com.csr file  > clickcreate > here will get pem file save it in server domain.com.pem > click ok

step 3: got to bigrock login

buy ssl positive wildcard for *.domain.com [https://www.bigrock.in/](https://www.bigrock.in/comodo-ssl-certificate)











refer here (http://nginx.org/en/docs/http/configuring_https_servers.html)