
A network architecture in Cloud Hub and VPC

- https://docs.mulesoft.com/runtime-manager/cloudhub-networking-guide
- https://www.whishworks.com/blog/mulesoft/cloudhub-dedicated-load-balancer
- https://www.ricston.com/blog/using-mulesofts-anypoint-platform-apis-to-provision-cloudhub-dedicated-load-balancer/
- https://blogs.mulesoft.com/api-integration/security/how-to-choose-the-cidr-block-for-your-vpc/

- A, CNAME, ALIAS, and URL records are all possible solutions to point a host name (“name”) to your site. However, they have small differences that affect how the client reaches your site.

- A and CNAME records are standard DNS records. ALIAS and URL records are custom DNS records provided by DNSimple’s DNS hosting. Both of them are translated internally into A records to ensure compatibility with the DNS protocol.

https://blogs.mulesoft.com/api-integration/cloud/how-to-distribute-your-api-traffic-with-mulesoft-load-balancers/?utm_source=linkedin&utm_medium=referral

These are the main differences:

- The A record maps a name to one or more IP addresses when the IP are known and stable.
- The CNAME record maps a name to another name. It should only be used when there are no other records on that name.
- The ALIAS record maps a name to another name, but can coexist with other records on that name.
- The URL record redirects the name to the target name using the HTTP 301 status code.
Important rules:

The A, CNAME, and ALIAS records cause a name to resolve to an IP. Conversely, the URL record redirects the name to a destination. The URL record is a simple and effective way to apply a redirect for one name to another name, for example redirecting www.example.com to example.com.
The A name must resolve to an IP. The CNAME and ALIAS records must point to a name.

