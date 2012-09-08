The Heroku routing stack uses a collection of IP addresses that can change at any time, and using `A` records to point to your app is not supported. To ensure your domain always points correctly to the routing mesh, configure subdomains (e.g. `www` in `www.example.org`) using a `CNAME` record:

<table>
  <tr>
    <th style="text-align: left">If the app is on…</th>
    <th style="text-align: left">Then CNAME the subdomain to</th>
  </tr>
  <tr>
    <td style="text-align: left"><a href="cedar">Cedar</a></td>
    <td style="text-align: left">yourapp.heroku<b>app</b>.com</td>
  </tr>
  <tr>
    <td style="text-align: left"><a href="bamboo">Bamboo</a></td>
    <td style="text-align: left">yourapp.heroku.com</td>
  </tr>
</table>

Naked (or bare/apex) domains (e.g. `example.org`) should be avoided because of their [availability and uptime consequences](avoiding-naked-domains-dns-arecords).