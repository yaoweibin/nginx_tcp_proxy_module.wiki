tcp {

    timeout 1d;
    proxy_read_timeout 1d;
    proxy_send_timeout 1d;

    server {
       listen 8080;
       proxy_pass 127.0.0.1:8081;
    }
}