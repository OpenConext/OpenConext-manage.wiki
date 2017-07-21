# Backdoor access

When federated login is broken and the fix requires access to the Metadata-registry you are in a catch-22 situation. You can access the Metadata-registry without federated login if you disable the shibboleth AuthType in the apache configuration.

Issue the following commands and the security falls back to basic authentication:

    cd /etc/httpd/conf.d/
    mv metadata-registry.conf metadata-registry.conf.shib
    mv metadata-registry.conf.backdoor metadata-registry.conf
    service httpd restart

See the ansible environment variables for the correct username / password