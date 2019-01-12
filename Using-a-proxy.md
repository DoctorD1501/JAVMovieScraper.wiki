In order to use a proxy with JAVMovieScraper. You can use the following JVM arguments

HTTP:
  * http.proxyHost
  * http.proxyPort

HTTPS:
  * https.proxyHost
  * https.proxyPort

A full command can look like:
java -jar -Dhttp.proxyHost=<PROXY_IP> -Dhttp.proxyPort=<PROXY_PORT> -Dhttps.proxyHost=<PROXY_IP> -Dhttps.proxyPort=<PROXY_PORT> JAVMovieScraper.jar