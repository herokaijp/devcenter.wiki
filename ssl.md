SSL is a cryptographic protocol that provides end-to-end data encryption and
data integrity for all web requests. Apps that transmit sensitive data should
enable SSL to ensure all information is transmitted securely.

Piggyback SSL (myapp.heroku.com and myapp.herokuapp.com only)
-------------------------------------

You can access any Heroku app over SSL at: `https://myapp.heroku.com/` or `https://myapp.herokuapp.com/` depending on the stack used. 

An app-specific SSL certificate is not required for Piggyback SSL. The
`*.heroku.com` and `*.herokuapp.com` wildcard SSL certificates are used for all apps. You can view
information about the `*.heroku.com` certificate by visiting <https://www.heroku.com/> and
clicking the lock icon in your browser.

Custom-domain SSL (www.yourdomain.com)
--------------------------------------

Heroku all provides SSL for your custom domain with our [SSL Endpoint add-on](ssl-endpoint).

The steps for setting up custom domain SSL with your Heroku app are as follows

1.  [Acquire SSL certificate](#acquirecert)
3.  [Install the SSL Endpoint add-on](#chooseaddon)
2.  [Add the cert it to your application](#addcert)
4.  [Configure DNS](#configuredns)

### <a name="acquirecert">Acquire SSL Certificate</a>

All custom domain SSL options require generating an SSL certificate.  If prompted during the SSL certificate process, specify the Apache 2.x web-server.

You must also remove the passphrase from your certificate so Heroku can automatically load it on your behalf (do this before adding your chain or intermediate certificate):

    :::term
    $ mv site.key site.orig.key
    $ openssl rsa -in site.orig.key -out site.key
 
For testing, use these instructions to generate a [self-signed certificate](ssl-certificate-self).
In production, to remove the warnings, you will need to [purchase an SSL certificate](ssl-certificate).

### <a name="chooseaddon">Add your SSL add-on</a>

    :::term
    $ heroku addons:add ssl:endpoint
    Adding ssl:endpoint to myapp...done.
    
This enables your app to use the `certs` command to manage your SSL endpoint.
    
### <a name="addcert">Add the certificate to your app</a>

<div class="callout">The <code>certs</code> command for the SSL Endpoint command is available in the Heroku client version <a href="https://devcenter.heroku.com/changelog-items/34">v2.25.0 and up</a>. If the command is not available please upgrade your heroku client version.</div>

Using the certificate you generated in the previous step, upload it to Heroku:

    :::term
    $ heroku certs:add final.crt site.key
    Added certificate to www.yourdomain.com, expiring in 2012/08/27 22:16:39 -0700

### <a name="configuredns">Configure DNS</a>

Next, add a CNAME record in the DNS configuration that points from the domain name that will host secure traffic e.g. `www.mydomain.com` to the SSL endpoint hostname, e.g. `tokyo-2121.herokussl.com`. Consult your DNS provider for instructions on how to do this. The target should be the fully qualified domain name for the SSL endpoint associated with the domain.

## Legacy SSL Add-ons

Documentation for the legacy SSL add-ons, `ssl:hostname`, `ssl:sni` and `ssl:ip` [can be found here](ssl-legacy). If you are using one of these add-ons, consider upgrading to SSL Endpoint (see next section). The legacy add-ons have been deprecated with the `ssl:endpoint` add-on and will be fully replaced in the future:

* `ssl:hostname` is directly replaced by `ssl:endpoint`. The feature set for `ssl:endpoint` is a superset of `ssl:hostname`
* `ssl:sni` will not be supported on the Cedar stack and thus will naturally be phased out as applications are migrated to the Cedar stack
* `ssl:ip` has serious availability and uptime implications. Its use [has been discouraged for some time](avoiding-naked-domains-dns-arecords). 

## <a name="migrating">Upgrade From Legacy SSL Plans</a>

It is straightforward to upgrade to SSL Endpoint from a legacy SSL plan. No downtime is required.

If you are currently using one of the existing SSL plans, `ssl:hostname`, `ssl:sni` or `ssl:ip` there are many good reasons to upgrade, for example:

* If you are using `ssl:ip` because you want the remote IP address forwarded to your app, you can upgrade to `ssl:endpoint` and get the same feature for 1/5th of the cost.
* If you are using `ssl:hostname`, you will get all the same features, plus the new features at the same cost
* `ssl:sni` is only available on the Bamboo and Aspen stacks. If you are using `ssl:sni` and you plan to migrate your apps to Cedar, you will need to upgrade to `ssl:endpoint`.
    
### Upgrade steps

You can easily upgrade to `ssl:endpoint` without any disruptions to your application.

Start by adding `ssl:endpoint` to your app:

    :::term
    $ heroku addons:add ssl:endpoint --app myapp

Now upload the *same* certificate and private key that you are currently using on the existing SSL setup:

    :::term
    $ heroku certs:add my_existing.crt my_existing.key --app myapp
    -----> Adding certificate to myapp... done. 
           myapp now served by tokyo-2121.herokussl.com.
           Certificate details:
               subject: C=US; ST=CA; L=SF; O=Heroku; CN=www.mydomain.com
               start date: 2011-11-01 21:53:18 GMT
               expire date: 2012-10-31 21:53:18 GMT
               common name(s): www.mydomain.com
               issuer: C=US; ST=CA; L=SF; O=Heroku; CN=www.mydomain.com
               SSL certificate is trusted.

Now, your new endpoint is ready to receive traffic.

Go to your DNS provider and update the records for your domain name so that you end up with a single CNAME entry pointing to your new SSL endpoint address (e.g. tokyo-2121.herokussl.com).

Once the change propagates, your users will be routed to the new endpoint and you can de-provision the old plan.