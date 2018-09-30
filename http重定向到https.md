server {  
    listen  80;  
    server_name test.com;  
    rewrite ^(.*)$  https://$host$1 permanent;  
}  