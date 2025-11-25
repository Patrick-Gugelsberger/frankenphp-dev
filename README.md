# frankenphp-dev
A PHP dev environment using frankenphp and Podman/Docker

## Recommendations
This Caddy configuration uses .lan TLD by default as recommended by [RFC6762](https://datatracker.ietf.org/doc/html/rfc6762#page-67). <br>
By default, even modern browsers don't recognize this as a TLD and will start a search for the .lan domain. <br> 
In Firefox, .lan can be added as a TLD by adding "browser.fixup.domainsuffixwhitelist.lan" as a boolean in "about:config".

## Caddy Options
If you want http instead of https, change the wildcards in the Caddyfile from *.lan or *.public.lan to http://*.lan or http://*.public.lan <br>
If you want any other TLD than .lan, change the Caddyfile matchers and regular expressions.