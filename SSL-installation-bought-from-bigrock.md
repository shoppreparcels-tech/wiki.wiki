step 1 : generate domain.com.csr and domain.com.key file first from cloudflare (login > )
https://dash.cloudflare.com/abcd32427dsahdkjsaaccountid/domain.com.com > SSL/TLS > origin server > Create certificate > selct option (Use my private key and CSR)



$ openssl req -nodes -newkey rsa:2048 -keyout shoppre.com.key -out shoppre.com.csr





refer here (http://nginx.org/en/docs/http/configuring_https_servers.html)