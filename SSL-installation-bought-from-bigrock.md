step 1 : generate domain.com.csr and domain.com.key file in server copy that .csr and .key file somewhere 

##use this csr file in cloudflare
step 2: [cloudflare](https://dash.cloudflare.com/abcd32427dsahdkjsaaccountid/domain.com.com) (login > )
 > SSL/TLS > origin server > Create certificate > selct option (Use my private key and CSR)  



$ openssl req -nodes -newkey rsa:2048 -keyout shoppre.com.key -out shoppre.com.csr





refer here (http://nginx.org/en/docs/http/configuring_https_servers.html)